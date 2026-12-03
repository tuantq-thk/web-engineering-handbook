# 📥 Project case: CSV import & data quality platform

Case này luyện bounded memory, batch processing, resumability và data quality.
Đọc [PHP](../02-php-internals.md), [Queue & cache reliability](../06-queue-cache-reliability.md)
và [Testing & debugging](../08-testing-debugging.md) trước.

## 1. Scope và contract

User upload file, chọn schema/mapping, hệ thống validate theo batch, persist row
hợp lệ, lưu row lỗi và hiển thị progress/report. File gốc immutable để có thể
replay; validator deterministic là nguồn quyết định cuối cùng.

Không xử lý toàn bộ file trong HTTP request. Request chỉ tạo import record và
đưa job vào queue sau khi upload đã hoàn tất.

## 2. Invariant

- Một import có identity, tenant, file checksum và schema version.
- Không đọc toàn bộ file vào memory.
- Retry batch không tạo duplicate row.
- Row lỗi có source row number, error code và message có thể giải thích.
- Chỉ user đúng tenant được xem file, progress và error report.
- Summary chỉ `completed` khi mọi batch đã terminal.
- File upload bị lỗi không tạo import nửa vời.

## 3. Flow

```text
Upload → checksum/virus scan → create import
→ split batch → validate → persist valid rows
→ collect errors → aggregate summary → report
```

### Upload và phân batch

Lưu file ngoài web root/object storage, metadata trong `imports`. Tính checksum
để nhận diện upload lại và chống file bị thay đổi. Có thể tạo batch theo byte
offset hoặc row range; row number phải ổn định để resume và report.

### Worker

Worker mở stream, đọc chunk giới hạn, validate, ghi valid rows theo batch và cập
nhật checkpoint. Không giữ transaction cho cả file; transaction theo batch giúp
rollback phạm vi nhỏ và retry được.

## 4. Data model

```text
imports
import_batches
import_rows
import_errors
import_summaries
```

| Bảng | Nội dung cần có |
|---|---|
| imports | tenant, object key, checksum, schema version, status |
| import_batches | row range, status, attempt, checkpoint, timestamps |
| import_rows | import id, source row number, row hash, normalized data |
| import_errors | batch/row, error code, field, safe message |
| import_summaries | total, accepted, rejected, skipped |

Unique key `(import_id, source_row_number)` chống insert lặp. Nếu business cho
phép cùng một source row xuất hiện lại trong file, thêm row hash/version vào
policy thay vì bỏ unique một cách mù quáng.

## 5. Validation contract

Tách syntax validation, schema validation và business validation. Ví dụ CSV có
đủ cột là syntax; `email` hợp lệ là schema; customer tồn tại và không bị khóa là
business rule. Error code ổn định để UI, report và retry không phụ thuộc câu chữ.

AI có thể gợi ý mapping cột hoặc giải thích lỗi, nhưng không được tự quyết định
row hợp lệ. Mapping AI phải được user confirm và được lưu thành version.

## 6. Failure modes

| Failure | Xử lý |
|---|---|
| process chết giữa batch | batch về retryable, resume từ checkpoint |
| DB timeout | rollback batch, retry có giới hạn |
| row lỗi | lưu error, tiếp tục row khác theo policy |
| file trùng checksum | reuse hoặc yêu cầu confirm, không import mù |
| queue down | import pending, hiển thị degraded state |
| schema version cũ | chạy migration/adapter, không đoán mapping |
| report quá lớn | stream report hoặc tạo artifact async |

Poison batch phải vào failed/dead-letter với lý do rõ ràng; không retry vô hạn.

## 7. Memory và throughput

Pipeline phải bounded ở parser, validation buffer, DB insert và report writer.
`Generator` không đủ nếu ORM hoặc logger vẫn giữ toàn bộ rows. Đo memory peak,
throughput theo batch, DB connection time và queue lag với file lớn.

Cursor/chunk strategy phải có ordering ổn định. Nếu dùng OFFSET cho dữ liệu đang
thay đổi, checkpoint có thể bỏ sót hoặc xử lý trùng; ưu tiên immutable file và
row range rõ ràng.

## 8. Test matrix

- file rỗng, header-only và file malformed;
- quoted comma, newline trong field, encoding và BOM;
- 999/1.000/1.001 rows quanh batch boundary;
- một row lỗi giữa batch không làm mất row hợp lệ;
- worker chết trước và sau commit;
- retry cùng batch không duplicate;
- upload lại cùng checksum;
- user tenant khác không đọc file/error report;
- file lớn giữ memory trong ngưỡng định trước;
- report có đúng source row number và error code.

## 9. Observability

Metric gồm import throughput, batch duration, accepted/rejected ratio, retry count,
queue lag, memory peak, DB time và report generation time. Log phải có
`import_id`, `batch_id`, tenant scope và attempt; không log raw row chứa PII.

Progress là dữ liệu eventually consistent. UI phải hiển thị timestamp/last known
state và không hứa phần trăm chính xác nếu tổng row chưa biết.

## 10. Trade-off

Transaction từng batch tăng khả năng resume nhưng file có thể partial success.
Transaction toàn file dễ hiểu nhưng không phù hợp file lớn và lock lâu. Chọn theo
business policy: import financial cần staging + approval; import analytics có thể
chấp nhận rejected rows và partial success.

## 11. API contract và Laravel boundary

```text
POST /imports                 (metadata + upload reference)
GET  /imports/{import}
GET  /imports/{import}/errors?cursor=
POST /imports/{import}/cancel
```

Request chỉ tạo import và dispatch job sau khi object storage upload/scan đã xác
nhận. Form Request kiểm tra schema selection; Policy scope tenant/file; service
không nhận path tùy ý từ client. Job payload chứa `import_id`, schema version và
batch id; worker mở stream bằng storage abstraction, không serialize UploadedFile
hoặc cả row list vào queue.

Cancel là state transition có race với worker: worker phải kiểm tra cancellation
trước mỗi batch và transaction không được commit batch mới sau khi import đã
terminal. Nếu cancel không thể rollback partial rows, API phải nói rõ partial
result và cung cấp cleanup/replay policy.

Hard mode: file 10 GB, một batch poison, storage callback mất sau upload, schema
đổi giữa hai retry. Design phải giữ memory bounded, retry hữu hạn và report được
exact source row/error code.

## Câu hỏi interview

- Làm sao chứng minh memory không tăng theo tổng số dòng?
- Nếu job chết sau khi insert nhưng trước khi đánh dấu batch completed?
- Vì sao checksum chưa đủ để dedupe nếu schema version thay đổi?
- Khi nào row lỗi làm cả import fail?
- Làm sao rollback một import đã partial success?

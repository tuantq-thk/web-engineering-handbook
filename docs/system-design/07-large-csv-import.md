# System design: import CSV lớn

## 1. Functional requirements, scope và NFR

### Functional scope

Upload 10GB CSV, validate rows, persist valid records, report errors, resume/retry, avoid duplicate and keep web request fast.

### NFR và estimation

| Thông số | Giả định | Ý nghĩa |
|---|---:|---|
| Concurrent imports | 100 | Queue admission/backpressure và tenant quota |
| File size | tối đa 10GB | Không được đọc toàn file vào PHP memory |
| Rows/import | tối đa 1M | Checkpoint theo batch/row |
| Error visibility | per-row | Có thể tải report lỗi mà không log toàn payload |
| Consistency | partial success có chủ đích | Batch đã commit không rollback vì row ở batch sau lỗi |

`10GB / 1M rows ≈ 10KB/row` chỉ là phép chia upper-bound để sizing; thực tế cần giới hạn field length và batch size.

## 2. Model

```text
imports(id, owner_id, status, object_key, checksum, total_rows, processed_rows, version)
import_rows(import_id, row_number, payload_hash, status, error_code, UNIQUE(import_id,row_number))
import_errors(import_id, row_number, code, message)
```

### Vai trò từng model/object

| Model/object | Dùng để làm gì | Lưu ý |
|---|---|---|
| `imports` | Lifecycle, progress, checkpoint và ownership | status/version để cancel/resume/claim |
| `import_rows` | Idempotency và trạng thái từng row | row number khác natural business key |
| `import_errors` | Error report có code ổn định | không lưu raw secret/full payload không cần thiết |
| Object storage | Giữ file private để worker stream nhiều lần | checksum, retention, cleanup orphan |

## 3. Flow/code

```php
foreach (csvRows($objectKey) as $rowNumber => $row) {
    $normalized = $parser->normalize($row);
    $batch->push($importId, $rowNumber, $normalized);
    if ($batch->full()) {
        PersistImportBatch::dispatchSync($batch->flush());
    }
}
```

Web request stores private object + creates import; worker streams object, validates batch, writes checkpoint and errors. Unique row key makes retry safe; business upsert needs separate natural key.

```mermaid
flowchart LR
    U[Upload request] --> O[(Private object)]
    O --> J[Import worker]
    J --> R[Stream rows]
    R --> V{Validate batch}
    V -->|valid| T[(Business DB)]
    V -->|invalid| E[(Import errors)]
    T --> C[(Checkpoint)]
    E --> C
    C -->|retry| J
    J -. poison/infrastructure .-> DLQ[Failed job / resume]
```

## 4. Failure/concurrency/security

Reject checksum/encoding/column mismatch; quarantine malicious file; duplicate worker uses lease/version; DB transaction per batch not whole file; client sees `processing/partial/failed/completed`.

Limit file/row/field size, tenant quota, parser CPU and object access. Monitor throughput, memory slope, checkpoint age, error rate, orphan files and retry count.

## 5. Testing

Test quoted newline, encoding/BOM, malformed row, duplicate retry, crash after DB commit, object provider down, cancel/resume và 10GB memory profile. Assert checkpoint chỉ tăng sau commit.

## 6. Monitoring

Theo dõi rows/s, checkpoint age, batch duration, memory high-water mark, error ratio theo code, DB lock wait, object read latency, orphan object và cancel latency.

## 7. Trade-offs

Chunking giữ memory bounded nhưng cho phép partial success. All-or-nothing dễ hiểu với user nhưng transaction rất dài, khó resume và dễ giữ lock quá lâu.

## 8. Interview walkthrough và checkpoint contract

Mỗi batch có boundary độc lập:

1. Đọc stream từ object storage.
2. Parse và normalize.
3. Validate row/batch.
4. Ghi business rows + `import_rows` + checkpoint trong một transaction.
5. Chỉ tăng checkpoint sau commit.
6. Retry bắt đầu từ checkpoint gần nhất.

Row identity là `(import_id, row_number, payload_hash)` để phân biệt retry cùng input với file bị thay đổi.

```php
DB::transaction(function () use ($import, $batch) {
    foreach ($batch as $row) {
        $result = $validator->validate($row);
        ImportRow::firstOrCreate(
            ['import_id' => $import->id, 'row_number' => $row->number],
            ['payload_hash' => $row->hash(), 'status' => $result->status]
        );
        if ($result->valid) $catalog->upsert($result->value, ['tenant_id', 'sku']);
    }
    $import->advanceCheckpoint($batch->lastNumber());
});
```

## 9. Failure matrix và test oracle

### Test oracle

Phải phân biệt bốn loại lỗi:

- Syntax/encoding error của file.
- Row validation error.
- Business conflict/natural-key duplicate.
- Infrastructure failure.

Test crash trước/sau business commit, worker lease hết hạn, duplicate natural key, quoted newline, UTF-8/BOM, cancel trong batch commit và resume sau provider outage.

Checkpoint chỉ tăng sau transaction commit; retry cùng batch không tạo business row duplicate; file 10GB không làm memory tăng tuyến tính theo toàn file.

## 10. Monitoring chi tiết

Dashboard gồm:

- Throughput rows/s và batch duration.
- Checkpoint age và cancel latency.
- Memory high-water mark và DB lock wait.
- Error ratio theo code.
- Object read latency và orphan object.

Alert import stalled theo checkpoint age, không theo tổng runtime vì file có kích thước khác nhau.

## Laravel implementation

Lưu ý Laravel:

- Request chỉ tạo import và upload object.
- Job đọc stream bằng `Storage::readStream()`.
- Không gọi `Storage::get()` cho file lớn.
- Chia batch và commit từng batch.
- Dùng after-commit để job không chạy trước metadata import.

```php
final class ProcessImport implements ShouldQueue
{
    public function handle(ImportReader $reader): void
    {
        foreach ($reader->rows($this->importId) as $batch) {
            ProcessImportBatch::dispatchSync($this->importId, $batch);
        }
    }
}
```

Laravel validation từng row phải có giới hạn field length và error code ổn định. Test memory profile bằng fixture lớn, `Queue::fake()` chỉ test dispatch; cần integration test thật với stream, transaction rollback và retry cùng checkpoint.

## 11. Hardcore production cases

| Tình huống | Cách xử lý |
|---|---|
| 100 import bắt đầu cùng lúc | Admission queue theo tenant, giới hạn concurrent worker và object read |
| File có một field dài bất thường | Giới hạn bytes trước parse/normalize, reject row có code rõ |
| Business upsert deadlock | Batch nhỏ, thứ tự key ổn định, retry transaction có giới hạn |
| Worker chết sau commit batch | Checkpoint sau commit; retry đọc lại batch và unique row/upsert |
| User cancel giữa batch | Cancel flag kiểm tra giữa batch; không rollback batch đã commit |
| Object storage chập chờn | Resume từ checkpoint, retry read có deadline, không tải lại toàn file vào RAM |

Không coi `processed_rows` là số row đã **thành công** nếu có partial errors; nên tách `read_rows`, `valid_rows`, `invalid_rows`, `committed_rows` để progress không gây hiểu nhầm.

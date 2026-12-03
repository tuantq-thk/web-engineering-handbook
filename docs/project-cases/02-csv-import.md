# 📥 CSV import platform

## Flow

```text
Upload → import record → batch jobs → validate → persist → report
```

## Database

`imports`, `import_batches`, `import_rows`, `import_errors`, `import_summaries`.

Lưu `source_row_number`, `row_hash`, `batch_id`, `status` và `error_code` để resume, retry và giải thích lỗi.

## AI opportunity

AI có thể gợi ý mapping cột và giải thích lỗi; validator xác định vẫn là nguồn quyết định cuối cùng.

## Contract vận hành

File gốc immutable và có checksum. Mỗi batch có range row, trạng thái, attempt,
checkpoint và error count. Worker đọc theo chunk bounded; retry chỉ xử lý batch
chưa hoàn tất. Unique key trên import_id và source_row_number bảo vệ khỏi duplicate.

## Failure và oracle

Upload lỗi không tạo import nửa vời; row lỗi được báo cùng số dòng và mã lỗi;
process restart resume từ checkpoint; file 1 triệu dòng không làm memory tăng theo
tổng số dòng; summary chỉ chuyển completed khi mọi batch đã terminal.


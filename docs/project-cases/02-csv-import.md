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


# 🐘 PHP chuyên sâu

## Các trục cần hiểu

- PHP-FPM worker và lifecycle.
- OPcache.
- Copy-on-write, reference và memory.
- Generator và streaming.
- Exception hierarchy.
- Strict types, union/intersection types và enum.
- Long-running worker và memory leak.

## Case: đọc CSV lớn

```php
function rows(string $path): Generator
{
    $handle = fopen($path, 'rb');
    while (($row = fgetcsv($handle)) !== false) {
        yield $row;
    }
    fclose($handle);
}
```

Điểm phỏng vấn: generator giúp không nạp toàn bộ file vào memory, nhưng không tự giải quyết transaction, duplicate hoặc retry.

## Trace memory end-to-end

`yield` chỉ trì hoãn việc tạo từng row; nó không bảo đảm toàn bộ pipeline bounded.
Nếu `persist()` gom 100.000 row vào array, memory vẫn tăng. Khi review import/export,
trace đủ chuỗi:

```text
file handle → parser → validation → batch buffer → database write → response
```

Mỗi cạnh phải trả lời: dữ liệu nằm ở đâu, kích thước tối đa bao nhiêu, lỗi có
resume được không và tài nguyên được đóng ở đâu.

## PHP runtime checklist

| Chủ đề | Câu hỏi kiểm tra |
|---|---|
| PHP-FPM | worker bị giữ bởi I/O nào, `pm.max_children` tác động ra sao? |
| OPcache | deploy có invalidate code cũ không? |
| Memory | copy-on-write bị phá khi nào, array nào phình lớn? |
| Exception | lỗi nào retry được, lỗi nào phải dừng? |
| Worker dài hạn | static/global state có bị giữ qua job không? |

## Test oracle cho CSV

- quote, newline trong field, encoding và EOF giữ đúng format;
- xử lý 1.000.000 dòng với memory không tăng theo tổng số dòng;
- retry batch không tạo duplicate nhờ khóa `(import_id, source_row_number)`;
- dòng lỗi không làm mất dòng hợp lệ và có thể truy vết bằng row number.


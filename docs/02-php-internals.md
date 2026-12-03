# 🐘 PHP chuyên sâu

Đây là bản đồ PHP theo cùng cấu trúc với Laravel. Laravel chỉ
được hiểu đúng khi nắm process model, memory, type system, object model, Composer,
serialization, stream và performance của PHP bên dưới.

## Lộ trình bài viết

| Nhóm | Bài | Câu hỏi trung tâm |
| --- | --- | --- |
| Start here | [PHP best practices](php-internals/00-best-practices.md) | Làm sao chọn practice đúng theo boundary, failure và evidence? |
| Runtime | [Process, runtime & memory](php-internals/01-runtime-process-memory.md) | FPM, CLI và worker giữ state ra sao? |
| Memory | [COW, references & GC](php-internals/02-memory-cow-gc.md) | Khi nào array/object làm memory tăng? |
| Type | [Types, coercion & enums](php-internals/03-types-coercion-enums.md) | PHP quyết định type ở compile/runtime thế nào? |
| Object model | [Objects, interfaces & traits](php-internals/04-object-model.md) | Inheritance, composition và lifecycle khác gì? |
| Callable | [Closures, generators & fibers](php-internals/05-closures-generators-fibers.md) | Callback giữ state và resource thế nào? |
| Failure | [Errors & exceptions](php-internals/06-errors-exceptions.md) | Throwable nào recover/retry/report? |
| Metadata | [Reflection & attributes](php-internals/07-reflection-attributes.md) | Framework discovery dựa trên metadata ra sao? |
| Dependencies | [Composer & autoload](php-internals/08-composer-autoload.md) | Class được tìm và load như thế nào? |
| Boundaries | [Serialization & security](php-internals/09-serialization-security.md) | Payload cũ và object graph có rủi ro gì? |
| I/O | [Streams, files & CSV](php-internals/10-streams-io-csv.md) | Làm sao giữ memory bounded? |
| Performance | [OPcache & profiling](php-internals/11-opcache-performance.md) | Đo bottleneck và deploy code cache thế nào? |
| Quality | [Testing & debugging](php-internals/12-testing-debugging.md) | Bằng chứng PHP behavior được tạo ra sao? |

Mỗi bài đi theo thứ tự: bản chất → flow runtime → API tối giản → hooks/điểm can
thiệp → ưu nhược → case production → failure/recovery → verification → tài liệu
gốc. Snippet là PHP 8.3+ trừ khi bài ghi assumption khác.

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
| --- | --- |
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

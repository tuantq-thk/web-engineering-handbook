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


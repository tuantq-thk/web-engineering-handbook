# PHP closures, generators và fibers

## Closures và capture

Closure là object callable có scope/capture riêng. Capture by value lấy snapshot tại
thời điểm tạo; capture by reference chia sẻ mutable variable và dễ tạo bug khi
callback chạy trễ/retry.

```php
$prefix = 'A';
$fn = fn (string $id): string => $prefix.':'.$id;
```

Callback trong transaction, retry hoặc queue có thể chạy nhiều lần. Không capture
request/service client mutable rồi giả định exactly-once; truyền scalar ID và resolve
dependency ở execution boundary.

## Generator và fiber

Generator lazy-yield data, giảm peak memory nhưng giữ execution state/resource. Đóng
file/cursor bằng `try/finally`; downstream vẫn có thể gom lại toàn bộ dữ liệu.
Fiber cho phép suspend/resume execution primitive, nhưng concurrency semantics đến
từ scheduler/runtime/framework; Fiber không tự biến blocking I/O thành async.

## Hooks, ưu nhược và case

`Closure::bind`/reflection có thể đổi scope nhưng nên dành cho framework/testing.
Generator tốt cho CSV/export/DB iteration; bất lợi là debugging/exception propagation
và connection lifetime. Test early termination, thrown exception, client disconnect,
retry callback và memory plateau.

## So sánh execution primitive

| Primitive | Giải quyết | Không giải quyết |
|---|---|---|
| Closure | callback/captured value | durability/retry safety |
| Generator | lazy iteration | parallelism/transaction |
| Fiber | suspend/resume | async I/O tự động |
| Queue job | durable boundary | exactly-once |

Generator giữ cursor/file/database connection tới khi exhausted hoặc đóng. Dùng
`try/finally`; nếu client disconnect hoặc consumer dừng sớm, cleanup vẫn phải chạy.
Fiber chỉ là low-level control-flow primitive; framework scheduler mới quyết định
fairness, cancellation và exception propagation.

## Case business

Export CSV dùng generator để bounded memory; import business logic vẫn cần row key,
checkpoint, duplicate policy và transaction batch. Không biến generator thành nơi
commit từng row thiếu idempotency.

## Sample: generator + batch persistence

```php
function csvRows(string $path): Generator
{
    $handle = fopen($path, 'rb');
    try {
        while (($row = fgetcsv($handle)) !== false) {
            yield $row;
        }
    } finally {
        fclose($handle);
    }
}

$batch = [];
foreach (csvRows($path) as $rowNumber => $row) {
    $batch[] = normalize($row, $rowNumber);
    if (count($batch) === 500) {
        persistIdempotently($batch);
        $batch = [];
    }
}
if ($batch !== []) { persistIdempotently($batch); }
```

Generator chỉ kiểm soát parser memory; `persistIdempotently` mới quyết định transaction,
unique key và retry. Nếu consumer dừng sớm, finally đóng file.

## Fiber và business logic

Fiber có thể tạm dừng một computation nhưng không cung cấp cancellation, fairness,
non-blocking socket hay transaction. Chỉ dùng khi framework/event loop sở hữu scheduler;
business code nên giữ synchronous rõ ràng hoặc chuyển durable work sang queue.

## Tips/tricks

- Capture by value cho snapshot; tránh capture by reference trong retry/async callback.
- Callback retry cần operation ID; closure không tự tạo exactly-once.
- Generator phù hợp export/import tuần tự, không thay pagination/parallel partition.
- Test exception giữa iteration, early break, client disconnect và resource cleanup.

## Tài liệu gốc

- [Anonymous functions](https://www.php.net/manual/en/functions.anonymous.php)
- [Generators](https://www.php.net/manual/en/language.generators.php)
- [Fibers](https://www.php.net/manual/en/language.fibers.php)

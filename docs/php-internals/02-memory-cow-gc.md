# PHP memory: zval, copy-on-write, reference và garbage collection

## Copy-on-write

Gán array thường chia sẻ storage cho tới khi một bên mutate; lúc đó PHP tách bản
copy. Vì vậy truyền array lớn by value có thể rẻ ở read-only path nhưng đắt khi
thay đổi. `&` reference làm semantics khó đoán và có thể phá tối ưu.

```php
$rows = range(1, 1_000_000);
$alias = $rows;       // thường chưa copy toàn bộ
$alias[0] = -1;       // có thể trigger copy
```

Object assignment không copy object; hai variable trỏ cùng object. Muốn snapshot
cần clone/deep copy có chủ đích, và `clone` không tự clone nested object.

## GC và leak

Reference count xử lý tree đơn giản; cycle như A → B → A chờ cycle collector. Leak
thực tế còn đến từ static cache, global registry, closure capture, listener và
collection giữ model/relations quá lâu.

Ưu điểm của immutable/value-object và bounded batch là memory reasoning rõ hơn;
nhược điểm là tạo object/copy nhiều có thể tăng CPU. Đừng tối ưu bằng reference
trước khi có profile.

## Hooks và verification

Đo `memory_get_usage(true)`, `memory_get_peak_usage(true)`, RSS process và số item
đã xử lý. Snapshot trước/sau từng batch; test `unset`, generator, cycle và worker
restart. `gc_collect_cycles()` chỉ xử lý cycle đã đủ điều kiện, không giải phóng
buffer còn được giữ bởi reference khác.

## Case production

Export query dùng `get()` rồi map thành array thường làm peak memory tỷ lệ dataset.
Đổi sang `lazyById/cursor`, serialize từng row và stream response; vẫn phải kiểm tra
DB connection lifetime, client disconnect và retry/resume semantics.

## So sánh array, object và generator

| Cấu trúc | Copy/đọc | Mutation | Use case |
|---|---|---|---|
| Array | hash table, overhead cao | có thể COW copy | config/result nhỏ-vừa |
| Object | assignment chia sẻ object | mutate cùng instance | entity/service state |
| Generator | lazy state | giữ frame/resource | stream/batch lớn |

Đừng dùng reference `&` để “tiết kiệm memory” trước khi profile; nó làm aliasing và
side effect khó thấy. Value object immutable dễ reasoning hơn, nhưng có thể tạo allocation
nhiều; chọn theo profile và lifetime.

## Sample phát hiện retention

Chụp memory sau mỗi 1.000 item, clear collection/model relation, `unset` buffer và
gọi `gc_collect_cycles()` chỉ như phép chẩn đoán. Nếu slope vẫn tăng, tìm static cache,
closure capture, event listener hoặc logger context giữ payload.

## Sample: đo COW và object sharing

```php
$before = memory_get_usage(true);
$left = range(1, 100_000);
$shared = $left;
$afterAssignment = memory_get_usage(true);
$shared[0] = -1;
$afterMutation = memory_get_usage(true);

printf("assignment=%d mutation=%d\n",
    $afterAssignment - $before,
    $afterMutation - $afterAssignment,
);

$object = new stdClass();
$alias = $object;
$alias->status = 'changed'; // $object cũng thấy thay đổi
```

Memory figures phụ thuộc allocator/PHP build nên chỉ dùng để so sánh cùng môi trường.
Array COW không có nghĩa mọi nested object được copy; object assignment vẫn chia sẻ
identity. `clone` chỉ shallow-copy và cần clone nested value khi snapshot là yêu cầu.

## Case business: cache pricing

Copy một array pricing lớn để sửa một item có thể tạo peak memory đột biến. Nếu pricing
cần immutable snapshot, dùng value object/DTO theo aggregate hoặc persistent cache có
version; nếu chỉ cần lookup, không mutate bản copy. Không đổi sang reference để né
copy nếu business logic cần ownership rõ.

## Tips/tricks

- Dùng `WeakReference`/weak map cho registry không nên giữ object sống vô hạn.
- Tìm leak bằng retention slope theo N iteration, không chỉ gọi `gc_collect_cycles()`.
- Collection Eloquent có thể giữ relation graph lớn; `unset` parent chưa chắc giải phóng
  nếu logger/closure/event vẫn capture child.
- Generator giảm peak memory nhưng không giảm tổng I/O/DB work.
- Liên quan: [runtime process](01-runtime-process-memory.md), [streams](10-streams-io-csv.md).

## Tài liệu gốc

- [PHP references](https://www.php.net/manual/en/language.references.php)
- [PHP garbage collection](https://www.php.net/manual/en/features.gc.php)
- [PHP memory functions](https://www.php.net/manual/en/ref.memory.php)

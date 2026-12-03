# SPL, iterators và data structures

## Bản chất

PHP array là ordered hash map, không phải vector thuần. Access pattern và cardinality quyết định nên dùng array, SplFixedArray, SplQueue, SplPriorityQueue, SplObjectStorage, iterator hay generator.

```php
$queue = new SplQueue();
$queue->enqueue(['id' => 1, 'attempt' => 0]);
$job = $queue->dequeue();
```

SplQueue không phải queue production: process crash mất state, không có ACK/retry. Dùng làm in-memory buffer bên trong job; durability thuộc database/broker.

## So sánh

| Structure | Access pattern | Trade-off |
|---|---|---|
| array | map/list nhỏ-vừa | memory overhead, COW |
| SplQueue | FIFO | process-local, không durable |
| SplPriorityQueue | priority | tie/order cần policy |
| Generator | sequential lazy | không random access |
| DB cursor | large sequential | connection lifetime |

## Case business

Batch import dùng SplQueue làm bounded worklist nhưng phải cap queue size, có backpressure và checkpoint. Priority retry cần tránh starvation; low-priority job không được chờ vô hạn.

## Tips và verification

- Đo memory/access pattern trước khi đổi array sang SPL.
- iterator_to_array có thể phá toàn bộ memory advantage.
- Test empty queue, priority tie, early termination và serialization boundary.
- Liên quan: COW/GC và streams/CSV.

## Tài liệu gốc

- [SPL](https://www.php.net/manual/en/book.spl.php)
- [Iterators](https://www.php.net/manual/en/class.iterator.php)
- [SplQueue](https://www.php.net/manual/en/class.splqueue.php)
- [SplPriorityQueue](https://www.php.net/manual/en/class.splpriorityqueue.php)

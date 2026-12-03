# PHP processes, signals và concurrency

## Bản chất

PHP process không tự chia sẻ memory an toàn giữa process. pcntl_fork tạo child với copy-on-write address space; file/socket/DB connection sau fork cần policy cẩn thận. Signal là asynchronous notification, không phải transaction.

```php
$running = true;
pcntl_async_signals(true);
pcntl_signal(SIGTERM, function () use (&$running): void {
    $running = false;
});
while ($running && ($job = nextJob()) !== null) {
    handle($job);
}
```

Signal handler nên đặt cờ nhẹ; cleanup/commit diễn ra main loop. Không exit giữa transaction hoặc đang ghi file nếu chưa có recovery plan.

## So sánh coordination

| Cách | Phạm vi | Rủi ro |
|---|---|---|
| single process | đơn giản | crash mất state |
| fork/process | CPU isolation | memory/FD complexity |
| DB lock | durable coordination | contention/deadlock |
| Redis lock | distributed-ish | TTL/fencing/partition |
| queue broker | durable delivery | at-least-once/latency |

Fiber không tự tạo parallelism; async library/event loop mới sở hữu socket scheduler. Không dùng fork trong web request nếu orchestrator không quản lý child/output lifecycle.

## Case business

Worker nhận SIGTERM trong lúc xử lý payment: stop nhận job mới, finish hoặc release theo visibility policy, persist state/idempotency, rồi exit. Supervisor restart; retry không tạo capture mới.

## Tips và verification

- Test signal trước/sau commit, child crash, orphan process, lock timeout và duplicate.
- Re-open/reconnect DB/socket sau fork nếu library không đảm bảo fork safety.
- Dùng process ID, operation ID và generation/fencing token trong log.
- Liên quan: runtime, queue và outbox.

## Tài liệu gốc

- [PCNTL](https://www.php.net/manual/en/book.pcntl.php)
- [Signals](https://www.php.net/manual/en/pcntl.signal.php)
- [PHP Fibers](https://www.php.net/manual/en/language.fibers.php)

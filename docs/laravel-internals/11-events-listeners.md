# Events, listeners và queued listeners

Event mô tả fact đã xảy ra; listener xử lý reaction. Một event có nhiều listener,
nhưng listener không nên là nơi duy nhất tạo invariant của command.

```php
final class OrderPaid
{
    public function __construct(public int $orderId) {}
}

final class SendReceipt implements ShouldQueue
{
    public function handle(OrderPaid $event): void
    {
        // side effect retryable
    }
}
```

Queued listener được serialize, chạy trễ và có thể chạy trùng. Payload nên là id
nhỏ + version, không serialize model graph lớn.

## After commit

Listener đọc dữ liệu vừa ghi có thể chạy trước commit nếu event dispatch trong
transaction. Dùng after-commit behavior/config phù hợp; vẫn cần idempotency vì
after commit không làm external service atomic với database.

## Verification

- test event được dispatch đúng lần;
- integration test listener với queue thật/fake phù hợp;
- test transaction rollback không phát side effect sai;
- test listener retry và duplicate event;
- cân nhắc outbox khi mất event là unacceptable.

## API dispatch và fake

```php
OrderPaid::dispatch($order->id);
event(new OrderPaid($order->id));
Event::fake([OrderPaid::class]);
Event::assertDispatched(OrderPaid::class, fn ($event) => $event->orderId === 7);
```

Event fake chứng minh event được dispatch, không chứng minh listener side effect
đã chạy. Integration test cần chạy listener/queue thật hoặc test riêng behavior.

`ShouldDispatchAfterCommit` phù hợp event chỉ nên phát sau transaction commit;
queued listener có thể dùng after-commit handling. Đây là timing guarantee, không
phải exactly-once guarantee.

## Event, job hay outbox?

| Cơ chế | Phù hợp | Điểm cần kiểm soát |
|---|---|---|
| synchronous event | reaction nhẹ trong process | latency, exception propagation |
| queued listener | side effect async | retry, duplicate, serialization |
| direct job | command rõ, không cần fan-out event | coupling caller với worker |
| outbox | DB write và publish cần reliable | dispatcher, dedupe, cleanup |

Wildcard listener và observer tiện cho audit nhưng dễ tạo side effect ẩn; log
listener registration và test event count khi refactor.

## Flow và ưu/nhược điểm

Synchronous event đơn giản và lỗi propagate ngay nhưng kéo dài request. Queued
listener giảm latency và tách failure nhưng eventual, serialize payload và retry
duplicate. Outbox thêm bảng/dispatcher nhưng bảo vệ tốt hơn boundary DB write →
message publish.

## API kiểm tra

```php
OrderPaid::dispatch($order->id);
Event::fake([OrderPaid::class]);
Event::assertDispatched(OrderPaid::class);
```

Fake chỉ chứng minh dispatch, không chứng minh listener gửi email. Test listener
riêng, test transaction rollback và integration test với queue khi cần.

## Case: payment event

Ghi payment_events unique theo provider event id trong transaction, rồi phát
outbox. Nếu listener chạy lại, unique/dedupe không fulfill lần hai. Không đặt
“đã gửi email” trong memory hoặc chỉ dựa vào event fake.

## Registration và discovery

Listener có thể được đăng ký rõ trong provider, auto-discovered theo convention,
hoặc gom qua event subscriber. Wildcard listener tiện cho audit/telemetry nhưng
dễ tạo side effect ẩn và khó đoán thứ tự; test event count và listener registration
khi refactor.

## Event versioning và replay

Event serialized vào queue phải tương thích với code mới; payload nên nhỏ, immutable
và chứa version/schema khi cần. Replay event không phải replay miễn phí: listener
phải idempotent, side effect cần dedupe, operator cần giới hạn thời gian/tenant.

| Câu hỏi | Cần ghi rõ |
|---|---|
| Event order? | có guarantee hay eventual? |
| Replay? | từ đâu, ai được phép, có dry-run không? |
| Listener fail? | retry, DLQ, manual repair? |
| Event obsolete? | version/adapter/migration? |

## Hooks, ưu nhược và best practice

Seam gồm event discovery/manual registration, subscriber, wildcard listener, model event, ShouldQueue, ShouldHandleEventsAfterCommit, afterCommit, listener middleware và Event::fake. Event tách producer khỏi consumer, nhưng thứ tự listener không nên là business transaction.

Queued listener tăng durability và giảm latency request, đổi lại có eventual consistency, retry và duplicate. Version payload, idempotency key, after-commit dispatch, failed listener alert và replay/backfill path; invariant quan trọng phải ở DB/use case.

## Tài liệu gốc

- [Laravel events](https://laravel.com/docs/13.x/events)
- [Eloquent model events](https://laravel.com/docs/13.x/eloquent#events)
- [Laravel queues](https://laravel.com/docs/13.x/queues)

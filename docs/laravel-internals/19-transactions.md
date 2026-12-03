# Transaction boundary và side effect

## Bản chất

Database transaction chỉ atomic với resource nằm trong database transaction đó.
Nó không rollback email, payment provider, HTTP call, cache hoặc message đã gửi.

```text
DB write + DB constraint       nằm trong transaction
Email/payment/cache/provider   nằm ngoài transaction
```

## API cơ bản

```php
DB::transaction(function () use ($data) {
    $order = Order::create($data);
    $order->items()->createMany($items);
});
```

Transaction callback throw exception thì DB rollback; return value được trả ra.
Không nuốt exception rồi trả success nếu invariant chưa hoàn tất.

## Deadlock retry

Retry transaction chỉ an toàn khi callback idempotent và không chứa external side
effect. Giữ transaction ngắn, lock bảng theo cùng thứ tự, retry hữu hạn với jitter.

```php
DB::transaction(fn () => $this->reserve($order), attempts: 3);
```

API signature có thể khác theo version; kiểm tra framework version trước khi copy.

## Trước và sau commit

| Thời điểm | Có thể đọc state chưa commit? | Có thể rollback DB? |
|---|---:|---:|
| trong callback | có | có |
| trước commit | worker khác có thể chưa thấy | có |
| sau commit | state durable | không bằng transaction cũ |
| external call success | provider đã mutate | cần compensation |

Dispatch job/event trong transaction có rủi ro worker chạy trước commit. Dùng
after-commit behavior hoặc outbox. After commit chỉ đảm bảo timing; vẫn cần retry,
dedupe và idempotency.

## Outbox pattern

```text
transaction:
  update order
  insert outbox_messages(unique aggregate/event key)
commit
dispatcher:
  publish message
  mark published/attempt
```

Nếu dispatcher crash sau publish trước mark, message có thể trùng; consumer phải
idempotent. Outbox đổi distributed atomicity thành retryable delivery + dedupe.

## Case: payment

Không giữ transaction trong lúc gọi provider. Ghi payment intent pending, commit,
gọi provider với idempotency key, xử lý webhook/reconciliation. Nếu provider capture
thành công nhưng process chết, retry lookup reference trước khi capture lại.

## Anti-pattern

- Gửi email bên trong transaction.
- Gọi API ngoài rồi mới mở transaction để ghi kết quả mà không có reconciliation.
- Dùng cache lock thay unique constraint.
- Bắt mọi exception trong transaction rồi trả HTTP 200.
- Transaction quá dài bao gồm file parsing hoặc network wait.

## Test/evidence

Test rollback, unique constraint, deadlock retry, dispatch timing, outbox duplicate,
provider timeout và compensation. Log transaction id/order id; đo lock duration và
deadlock count.

## Hooks, ưu nhược và best practice

Nắm nested transaction/savepoint theo driver, deadlock retry, multiple connection, afterCommit, beforeCommit và dispatchAfterCommit. Transaction bảo vệ DB atomicity trên một connection; không rollback được HTTP, mail, queue hoặc object storage.

Transaction làm invariant mạnh hơn nhưng giữ lock lâu và gây contention. Callback ngắn, không gọi downstream trong transaction, dùng outbox/after-commit, retry deadlock có giới hạn và test rollback/commit/deadlock với DB thật.

## Tài liệu gốc

- [Laravel database transactions](https://laravel.com/docs/13.x/database#database-transactions)
- [Database concurrency](https://laravel.com/docs/13.x/database#using-multiple-database-connections)
- [Laravel events after commit](https://laravel.com/docs/13.x/events#dispatching-events-after-database-transactions)
- [Laravel queues](https://laravel.com/docs/13.x/queues)

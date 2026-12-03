# Reliable workflows: idempotency, outbox và compensation

## Bản chất delivery

Database transaction không commit atomic cùng queue broker, email, payment hay HTTP
provider. Mục tiêu thực tế thường là at-least-once delivery + idempotent consumer,
không phải exactly-once.

```text
command → DB state + outbox trong một transaction
→ publisher claim/publish → consumer inbox/dedupe
→ external idempotency/reconcile → workflow state
```

## Idempotency ở HTTP command

Bảng idempotency nên có scope actor/tenant/operation, hash payload chuẩn hóa, trạng
thái, resource ID hoặc response snapshot, expiry và unique constraint.

1. Authenticate/authorize và validate trước khi claim.
2. Canonicalize payload rồi hash; cùng key khác hash là conflict.
3. Claim key trong transaction bằng unique constraint.
4. Tạo resource và lưu kết quả cùng transaction.
5. Dispatch sau commit hoặc ghi outbox trong cùng transaction.

Unique key chỉ có hiệu lực trong scope và retention của nó. Không replay snapshot
mù nếu quyền hiện tại của actor đã thay đổi.

## Transactional outbox

```php
DB::transaction(function () use ($order, $eventId): void {
    $order->update(['status' => 'paid']);

    DB::table('outbox_messages')->insert([
        'id' => $eventId,
        'event_type' => 'OrderPaid.v1',
        'aggregate_id' => $order->getKey(),
        'payload_json' => json_encode(['order_id' => $order->getKey()], JSON_THROW_ON_ERROR),
        'available_at' => now(),
        'attempts' => 0,
    ]);
});
```

Publisher claim bằng lease hữu hạn, không giữ transaction mở khi gọi broker. Update
result phải fence bằng `claim_token`; worker cũ không được đánh dấu message của
worker mới sau khi lease hết hạn. Crash sau publish trước `published_at` tạo duplicate
được, vì consumer phải dedupe event ID.

## Inbox, retry và ambiguous result

Consumer insert unique `(consumer_name, event_id)` rồi áp dụng DB change trong cùng
transaction và ACK sau commit. Provider timeout sau khi request đã gửi là ambiguous:
retry bằng cùng provider idempotency key hoặc query/reconcile, không tạo key mới.

| Failure | Cách xử lý |
|---|---|
| Transient timeout/429 | bounded backoff + jitter + deadline |
| Permanent schema/auth | fail fast, quarantine/DLQ, owner |
| Publish rồi crash | publish lại, consumer dedupe |
| Consumer commit rồi mất ACK | broker giao lại, inbox bỏ qua |
| Compensation fail | trạng thái `needs_review`, manual recovery |

## Hooks/API Laravel và giới hạn

- `afterCommit`, `dispatchAfterCommit`, `ShouldDispatchAfterCommit`: tránh đọc state
  chưa commit, nhưng không đóng khoảng hở commit → broker.
- `ShouldBeUnique`: giảm enqueue trùng, không thay unique DB/inbox/provider key.
- `$tries`, `backoff`, `retryUntil`: điều khiển attempt, không tạo idempotency.
- Cache lock: serialize work trong phạm vi lock store, không phải distributed commit.

## Saga và compensation

Saga commit từng bước cục bộ; bước sau fail thì chạy hành động bù nghiệp vụ, không
rollback side effect đã gửi. Mỗi transition cần operation ID, timeout, retry, state
quan sát được và manual repair. Compensation cũng có thể fail.

## Verification

Dừng process ở các window trước/sau DB commit, publish, consumer commit và ACK. Pass
khi retry không tạo business effect thứ hai, outbox không mất intent, inbox không áp
dụng lại, provider timeout được reconcile và DLQ có runbook redrive an toàn.

## Tài liệu gốc

- [Laravel queues](https://laravel.com/docs/13.x/queues)
- [Database transactions](https://laravel.com/docs/13.x/database#database-transactions)
- [Events after commit](https://laravel.com/docs/13.x/events#dispatching-events-after-database-transactions)
- [Atomic locks](https://laravel.com/docs/13.x/cache#atomic-locks)

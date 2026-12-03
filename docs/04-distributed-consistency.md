# 🌐 Distributed consistency và transactional outbox

Database transaction chỉ atomic trong một database. Khi flow chạm queue, webhook,
search, email hoặc service khác, hệ thống trở thành distributed system với timeout,
duplicate, reorder và partial failure. Bài này tập trung vào cách giữ consistency
mà không giả vờ có exactly-once.

## 1. Local transaction không bao phủ side effect ngoài database

```text
DB commit ──X── HTTP provider ──X── queue ──X── search index
```

Nếu ghi order thành công rồi publish event thất bại, database và downstream lệch.
Nếu publish trước rồi DB rollback, downstream nhận event không tồn tại. Gọi provider
trong transaction cũng không giải quyết được vì DB không rollback được provider.

Chọn source of truth và trạng thái `unknown` cho mỗi boundary. `timeout` chỉ nói
client chưa biết kết quả, không nói side effect chưa xảy ra.

## 2. Transactional outbox

```text
business command
      ↓ same DB transaction
aggregate/state + outbox_messages
      ↓ committed
relay/queue publisher → consumer → projection/provider
```

Outbox record cần có:

```text
id, aggregate_type, aggregate_id, event_type, payload_version
dedupe_key, available_at, attempts, status, last_error, created_at
```

Business row và outbox phải commit cùng transaction. Relay có thể publish trùng;
consumer phải idempotent bằng `event_id`/`dedupe_key`. Outbox giải quyết “commit mà
không publish”, không tự tạo exactly-once delivery.

## 3. Inbox, consumer và ordering

Consumer có thể lưu `inbox_messages(consumer, event_id)` với unique key trước khi
chạy side effect local. Nếu side effect và inbox record cùng database, transaction
bảo vệ retry. Nếu provider ngoài database, cần provider idempotency key hoặc
reconciliation.

Ordering chỉ được đảm bảo trong scope đã chọn: aggregate, tenant, partition hoặc
toàn hệ thống. Event có `occurred_at` không đủ để sort vì clock và network delay;
dùng sequence/version và transition guard.

```text
OrderCreated(v1) → PaymentAuthorized(v2) → OrderPaid(v3)
                              ↘ duplicate/out-of-order → ignore/reconcile
```

Event cũ không được làm state mới lùi. Khi không thể xử lý vì thiếu predecessor,
lưu pending event với TTL/DLQ thay vì retry vô hạn.

## 4. Delivery semantics và idempotency

| Semantics | Thực tế | Yêu cầu |
|---|---|---|
| At-most-once | có thể mất event | chỉ dùng cho telemetry không critical |
| At-least-once | có thể duplicate | consumer idempotent + dedupe |
| Exactly-once | thường chỉ trong phạm vi local transaction | không hứa cho network side effect |

Idempotency key phải gắn với business operation, không chỉ request UUID. Cùng key
khác payload phải trả conflict; cùng key cùng payload phải trả cùng logical result.
Lưu request hash và response/status đủ lâu theo retry window.

## 5. Laravel implementation

```php
DB::transaction(function () use ($order) {
    $order->markPaid();

    OutboxMessage::create([
        'dedupe_key' => "order-paid:{$order->id}:{$order->version}",
        'aggregate_id' => $order->id,
        'event_type' => 'OrderPaid.v1',
        'payload_version' => 1,
        'payload' => ['order_id' => $order->id],
    ]);
});
```

Relay claim message bằng lease/`SELECT ... FOR UPDATE SKIP LOCKED` nếu database hỗ
trợ, publish ngoài transaction và mark delivered sau đó. Nếu process chết sau
publish trước mark, message chạy lại; consumer dedupe là bắt buộc.

Job chỉ nhận ID/version, re-check aggregate và tenant khi chạy. `after_commit`
dispatch tránh worker thấy transaction chưa commit; nhưng vẫn cần outbox nếu queue
broker có thể down hoặc dispatch call không durable.

## 6. Saga và compensation

Saga chia workflow thành local transaction + event/command; mỗi step có compensation.
Compensation không phải rollback database cũ:

```text
reserve stock → authorize payment → create fulfillment
       ↓ fail                ↓ fail
release stock ← refund/void ← cancel fulfillment
```

Mỗi compensation có thể fail, nên state cần `compensating`, `manual_review` hoặc
`unknown`. Không tự refund vô hạn khi provider timeout; reconcile provider trước.

Chọn orchestration khi cần central state/visibility/approval; choreography khi các
service độc lập và event contract ổn định. Cả hai đều cần correlation id, timeout,
dedupe và dead-letter policy.

## 7. Reconciliation là một đường dữ liệu chính

Reconciliation không phải cron “dọn lỗi”. Nó cần:

- input snapshot/window rõ;
- query local và provider/event source;
- mapping identity ổn định;
- phân loại missing, duplicate, out-of-order, amount mismatch, unknown;
- action policy: retry, compensate, freeze, manual review;
- audit kết quả và metric age.

Ví dụ payment reconciliation không được chỉ đếm số row; phải so sánh provider
reference, amount/currency, capture/refund state và timestamp window.

## 8. Failure matrix

| Failure | State đúng | Recovery |
|---|---|---|
| DB commit ok, relay down | outbox pending | relay retry/backlog alert |
| publish ok, relay crash | consumer có thể nhận duplicate | inbox/idempotent handler |
| provider timeout | unknown | query/reconcile bằng idempotency key |
| event sai thứ tự | pending/ignored có audit | replay khi predecessor đến |
| consumer poison | DLQ với attempt/error | fix + replay từ event cụ thể |
| schema event cũ | version adapter | giữ backward compatibility |
| delete aggregate sớm | không mất audit/reference | tombstone/retention policy |

## 9. Testing và observability

Test crash point trước/sau DB commit, trước/sau publish, duplicate, reorder, poison
payload, provider timeout, consumer retry và schema version. Oracle gồm số side effect,
state cuối, outbox age, inbox uniqueness và reconciliation parity.

Metric cần có:

- outbox pending age/count;
- relay publish failure/duplicate;
- consumer lag/retry/DLQ;
- unknown state age;
- event ordering/version conflict;
- compensation success/failure;
- reconciliation mismatch và oldest mismatch age.

## 10. Trade-off và checklist

Outbox tăng storage/relay complexity nhưng đáng giá cho business event quan trọng.
Broker “exactly once” không loại bỏ duplicate từ provider hoặc side effect ngoài
broker. Saga tránh distributed transaction nhưng chấp nhận eventual consistency và
compensation complexity.

- [ ] Source of truth và owner của từng state đã rõ.
- [ ] Business state + outbox commit cùng transaction.
- [ ] Consumer idempotent và có unique dedupe key.
- [ ] Event có version, correlation id và transition guard.
- [ ] Provider timeout map thành `unknown`, không tự kết luận failed.
- [ ] Có DLQ replay và reconciliation runbook.
- [ ] Có compatibility cho event/schema cũ.
- [ ] Có metric age, lag, duplicate và mismatch.

## Câu hỏi interview

- Vì sao outbox không tạo exactly-once?
- Nếu consumer chạy side effect rồi crash trước inbox commit thì sao?
- Khi nào dùng saga thay vì giữ transaction lâu hơn?
- Làm sao replay event mà không gửi lại email/refund?
- Reconciliation query nào giúp phân biệt missing event và delayed event?

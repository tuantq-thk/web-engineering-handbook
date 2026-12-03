# 🛒 Project case: Order & payment platform

Case này luyện correctness khi có concurrency, retry và payment provider không
đồng bộ. Đọc [Database & concurrency](../04-database-concurrency.md) và
[Business logic & API](../05-business-logic-api.md) trước.

## 1. Scope và actor

Trong scope: customer tạo order, reserve inventory, tạo payment intent, nhận
webhook, fulfillment và refund. Ngoài scope: tax engine, shipping rate và ledger
kế toán hoàn chỉnh.

Actor gồm customer, payment provider, fulfillment worker, support operator và
reconciliation job. Tài sản cần bảo vệ là tiền, inventory, order data và audit log.

## 2. Invariant

- Không bán vượt inventory đã available.
- `order_no` và provider reference là duy nhất.
- Một business operation không tạo hai payment intent.
- Webhook trùng không nhân side effect.
- Webhook sai thứ tự không làm state lùi bất hợp lệ.
- Giá trong `order_items` là snapshot tại thời điểm order.
- Refund không vượt số tiền đã capture.
- Mọi thao tác operator có audit actor, reason và timestamp.

Invariant quan trọng phải được bảo vệ bằng database constraint hoặc transition
atomic, không chỉ bằng validation trong controller.

## 3. State machine

```text
pending ──payment success──> paid ──reserve/fulfill──> processing
   │                           │                         │
   └──cancel/expire────────> cancelled              shipped → completed
                               │
                               └──refund──> refunded
```

Payment state và order state không nên gộp thành một cột. Provider có thể trả
`authorized`, `captured`, `failed`, `refunded`, còn order cần biết fulfillment
đang ở đâu. Mỗi transition có actor, precondition, event id và side effect riêng.

## 4. Data model

```text
users
orders
order_items
products
inventory_reservations
inventory_movements
payment_intents
payment_events
refunds
outbox_messages
```

| Bảng | Field/constraint | Mục đích |
|---|---|---|
| orders | `order_no UNIQUE`, `status`, `total_minor` | identity và monetary snapshot |
| order_items | `unit_price_minor`, `quantity` | không phụ thuộc giá hiện tại |
| inventory_reservations | `order_id`, `product_id`, `expires_at` | reserve có thời hạn |
| payment_intents | `idempotency_key UNIQUE`, `provider_ref` | chống tạo payment trùng |
| payment_events | `provider_event_id UNIQUE`, raw hash | dedupe và audit |
| refunds | `payment_intent_id`, `amount_minor` | bảo vệ double refund |
| outbox_messages | aggregate id, event type, attempts | publish sau commit |

Tiền dùng integer minor unit, không dùng floating point. Index phải phục vụ
query thực tế như `(user_id, created_at)`, `(status, updated_at)` và provider
event lookup.

## 5. Create order path

1. Validate item, quantity và price reference.
2. Mở transaction.
3. Insert order bằng idempotency key của customer.
4. Atomic reserve: chỉ thành công nếu available quantity đủ.
5. Insert order items với price snapshot.
6. Ghi outbox/event cho payment intent sau commit.
7. Commit và trả order ở trạng thái `pending`.

Không gọi payment provider trong DB transaction. Nếu request timeout sau commit,
client retry cùng key phải đọc kết quả cũ thay vì tạo order mới.

## 6. Payment và webhook

Payment provider là hệ thống ngoài nên có trạng thái `unknown`: timeout không
được tự map thành `failed`. API lưu provider request/reference; worker hoặc webhook
reconciliation xác nhận trạng thái sau đó.

Webhook handler:

1. Verify signature trên raw request body.
2. Kiểm tra timestamp/replay window.
3. Insert `provider_event_id` unique trong transaction.
4. Nếu duplicate, trả success mà không chạy lại side effect.
5. Map event vào transition hợp lệ.
6. Ghi audit và outbox cho fulfillment/refund.

Nếu webhook `paid` đến trước response API, event vẫn hợp lệ; lookup phải tìm được
payment intent theo provider reference. Nếu event đến sai thứ tự, handler ghi nhận
và đưa vào reconciliation thay vì ép state lùi.

## 7. Failure và compensation

| Failure | Kết quả đúng |
|---|---|
| Reserve hết hàng | order không paid, không tạo movement âm |
| Provider timeout | payment `unknown`, reconciliation tiếp tục |
| Webhook duplicate | 2xx nhưng không double fulfill |
| Email lỗi | order/payment không rollback, job retry |
| Fulfillment thất bại | retry hoặc manual review, không tự refund thiếu policy |
| Refund timeout | giữ trạng thái pending, query provider trước retry |
| DB deadlock | retry transaction hữu hạn nếu command idempotent |

Compensation không phải rollback. Sau khi provider đã capture, database không thể
hoàn tác bằng transaction cũ; phải có refund operation và audit riêng.

## 8. Permission và abuse control

Customer chỉ đọc order thuộc account/tenant của mình. Support operator cần policy
theo action, reason bắt buộc và audit. Không tin `user_id` trong body nếu identity
đã có trong session/token. Rate limit create order, webhook và refund endpoint;
chống replay webhook bằng event id và timestamp.

## 9. Test matrix

| Case | Oracle |
|---|---|
| Hai customer mua item cuối | chỉ một reserve thành công |
| Retry cùng idempotency key | một order, cùng response |
| Cùng key khác payload | conflict, không mutate |
| Webhook trùng 5 lần | một payment transition, một fulfillment |
| Webhook `paid` trước API response | order cuối cùng paid hợp lệ |
| Sai signature | 4xx, không ghi event |
| Email lỗi sau commit | job retry, order vẫn đúng |
| Refund lặp | tổng refund không vượt capture |
| Customer đọc order tenant khác | 404/403 theo contract, không leak |

## 10. Observability và reconciliation

Mỗi request/job/event phải có `request_id`, `order_id`, `payment_intent_id` và
provider event id. Theo dõi payment unknown, webhook lag, duplicate rate, reserve
failure, queue lag, refund pending và reconciliation mismatch.

Reconciliation định kỳ so sánh provider events với local payment state. Đây là
đường phục hồi cho webhook mất, không phải lý do bỏ qua idempotency.

## 11. Trade-off

Baseline phù hợp là modular monolith + relational database + outbox. Chỉ tách
payment/fulfillment thành service khi cần ownership hoặc scale độc lập và đã có
observability. Đổi lại eventual consistency, network timeout, contract versioning
và operational cost sẽ tăng.

## 12. API contract và Laravel boundary

```text
POST /orders
GET  /orders/{order}
POST /orders/{order}/cancel
POST /payments/{payment}/refunds
POST /webhooks/{provider}
```

Form Request validate shape; Policy kiểm tra owner/operator; use case quyết định
price snapshot, inventory và idempotency. Controller không gọi provider trực tiếp
trong transaction. `DB::transaction` chỉ bao quanh local state; outbox dispatch
after-commit. Webhook xác minh raw body/signature trước khi parse business payload
và trả response nhanh sau khi ghi event durable.

Hard mode: capture thành công nhưng worker chết trước khi ghi `paid`, webhook đến
trước create response, hoặc refund provider trả timeout. Local state phải chuyển
`unknown`, giữ provider reference và để reconciliation kết luận; không đánh đồng
timeout với failure.

## Câu hỏi interview

- Vì sao không giữ transaction mở trong lúc gọi provider?
- Nếu payment capture thành công nhưng process crash trước khi lưu local state?
- Có thể dùng unique constraint thay cho idempotency service không?
- Khi nào reservation hết hạn và ai hoàn inventory?
- Refund và order cancellation khác nhau ở state, permission và audit thế nào?

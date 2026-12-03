# System design: hệ thống đặt hàng

## 0. Interview brief

Thiết kế order service cho web/mobile: tạo giỏ/order, giữ giá và tồn kho, thanh toán bất đồng bộ, xem trạng thái, hủy/refund theo policy. Không bao gồm warehouse routing chi tiết ở baseline.

## 1. Functional requirements

- Customer tạo order từ cart; giá/discount/tax được snapshot.
- Một order có state machine: pending → paid → fulfilling → completed hoặc cancelled/refunded.
- Retry request không tạo duplicate order.
- Admin/customer xem lịch sử và audit transition.
- Payment/email/inventory là dependency có thể chậm hoặc lỗi.

Out of scope: recommendation, full warehouse optimization, multi-region active-active.

## 2. Non-functional requirements và estimation

### Ý nghĩa các thông số

| Thông số | Giả định | Ý nghĩa thiết kế |
|---|---:|---|
| Customers | 1M | Quy mô user, không phải số request đồng thời |
| Orders/day | 100k | Số order trung bình mỗi ngày |
| Peak write | 20 order/s | Tải tạo order cao nhất; dùng để sizing DB/lock/queue |
| Read traffic | 200 RPS | Tải đọc order/detail; có thể phục vụ bằng replica/cache |
| Create latency | p95 < 500ms | 95% request tạo order hoàn thành dưới 500ms, chưa chờ payment provider |
| Payment SLA | eventual < 5 phút | 99% payment pending/unknown phải được resolve trong cửa sổ này |
| Durability | không mất order intent | Client retry/crash không được làm mất ý định đặt hàng |

### Tính nhanh

| Phép tính | Kết quả | Đang đo cái gì |
|---|---:|---|
| `100,000 orders/day × 365` | `36.5M orders/year` | Số order tích lũy để sizing storage/ID/audit |
| `36.5M × 5KB` | `≈182.5GB/year` | Raw order + item + audit, chưa index/replica |
| `raw × index/replica/backup factor` | storage thực tế | Dung lượng DB, backup và replica cần cấp |

`5KB` là average record size giả định; `factor` phải đo từ index, WAL/binlog, replica và retention thực tế.

Con số 5KB chỉ là giả định để sizing, không phải dung lượng đã đo. Baseline một primary DB + read replica + queue đủ; chỉ shard khi lock contention, tenant hotspot hoặc storage growth được đo thấy.

## 3. Data model

```text
orders(id, tenant_id, customer_id, status, currency, subtotal, total, version, idempotency_key UNIQUE(scope), created_at)
order_items(id, order_id, sku, quantity, unit_price_snapshot, discount_snapshot)
payments(id, order_id, operation_id UNIQUE, provider_ref, status, amount)
order_events(id, order_id, version, type, payload, created_at)
outbox_messages(id, aggregate_id, type, payload, published_at, attempts)
```

### Vai trò từng model

| Model | Dùng để làm gì | Field/constraint quan trọng |
|---|---|---|
| `orders` | Aggregate chính và source of truth của trạng thái mua hàng | `status`, money minor units, `version`, unique idempotency scope |
| `order_items` | Snapshot SKU/giá tại thời điểm checkout | FK `order_id`, quantity dương, không đọc lại giá catalog |
| `payments` | Theo dõi từng payment operation | unique `operation_id`, provider reference, amount/currency |
| `order_events` | Audit/state history và repair/replay | unique `(order_id, version)`, payload versioned |
| `outbox_messages` | Cầu nối durable từ DB transaction sang queue | `published_at`, `attempts`, claim để publisher retry an toàn |

Constraint: money integer minor units; `orders.version` tăng mỗi transition; unique idempotency theo actor/tenant/operation; foreign key order_items.

## 4. API

```text
POST /v1/orders              Idempotency-Key required
GET  /v1/orders/{id}
POST /v1/orders/{id}/cancel
POST /v1/orders/{id}/payment-intent
GET  /v1/orders/{id}/events
```

Create response trả order `pending_payment`, không chờ email/payment capture. Error có stable code: `idempotency_conflict`, `inventory_unavailable`, `invalid_transition`.

## 5. Main flow

1. Authenticate + resolve tenant; validate cart and idempotency key.
2. Re-price server-side; mở transaction.
3. Claim idempotency key, create order/items snapshot, reserve inventory atomic.
4. Ghi outbox `OrderCreated.v1` và commit.
5. Worker tạo payment intent/capture với provider idempotency key.
6. Verify webhook, transition payment/order trong transaction.
7. Publish notification/search/inventory side effects after commit.

```mermaid
flowchart LR
    A[Client checkout] --> B[Validate + re-price]
    B --> C[(DB transaction)]
    C --> D[Reserve inventory]
    D --> E[Create order + outbox]
    E --> F[Commit]
    F --> G[Payment worker]
    G --> H{Webhook / lookup}
    H --> I[Transition order]
    I --> J[Notify + fulfillment]
    D -. unavailable .-> K[409 inventory_unavailable]
    G -. timeout .-> L[unknown + reconcile]
```

**Cách đọc:** đường liền là happy path; đường nét đứt là nhánh failure không được nuốt hoặc map sai thành success/failed.

## 6. Failure và concurrency

| Failure | Thiết kế |
|---|---|
| client retry | replay result cùng key; khác payload = conflict |
| two checkout same SKU | atomic decrement/row lock + constraint |
| payment timeout | pending/unknown + reconcile, không charge key mới |
| webhook duplicate | provider event unique/inbox |
| worker crash | outbox/job retry + idempotent transition |
| stale order update | version/conditional update |

## 7. Security

Policy theo customer/tenant/order; không nhận price/owner/tenant từ body. Audit actor/action/reason; encrypt/avoid log payment data; rate-limit create/cancel; verify webhook raw bytes.

## 8. Scaling và code skeleton

```php
DB::transaction(function () use ($data, $key) {
    $order = Idempotency::claimOrReplay($key, $data->hash());
    $reservation = Inventory::reserveAtomically($data->lines);
    $order = Orders::createSnapshot($data, $reservation);
    Outbox::record('OrderCreated.v1', $order->id);
});
```

Read path dùng replica/cache có version; write path luôn primary. Queue partition theo order/tenant nếu cần ordering; metrics order state age, payment pending age, reservation conflict, outbox lag.

## 9. Testing

| Nhóm test | Case bắt buộc | Oracle |
|---|---|---|
| Idempotency | same key / different payload | replay / 409, chỉ một order |
| Concurrency | hai checkout cùng SKU | inventory không âm |
| Failure | payment timeout-after-commit | `unknown` + reconcile |
| Integration | duplicate webhook/outbox retry | transition idempotent |
| Regression | old payload/rollback | không sai state cũ |

## 10. Monitoring

Theo dõi create p95/p99, inventory reservation conflict, pending-payment age, outbox lag, webhook lag, refund age và invalid transition. Alert theo **state age** thay vì chỉ đếm HTTP 5xx.

## 11. Trade-offs

Modular monolith + DB transaction rẻ và đủ ở baseline. Microservice/order saga chỉ đáng chọn khi team ownership, scale hoặc blast radius yêu cầu; đổi lại phải vận hành distributed transaction, tracing và reconciliation.

## 12. Interview walkthrough và state machine

```text
draft → pending_payment → paid → fulfilling → completed
             │                └→ payment_failed
             └→ cancelled     paid → refund_pending → refunded
```

Không cho client tự gửi các field authority:

- `status`, `total`, `unit_price`, `tenant_id`.
- Use case đọc cart hiện tại và re-price từ catalog/promotion.
- Order lưu snapshot rồi mới phát event.
- `paid → cancelled` phải kiểm tra fulfillment và tạo refund nếu đã capture.

```php
final class PlaceOrder
{
    public function handle(Command $command): Order
    {
        return DB::transaction(function () use ($command) {
            $existing = $this->idempotency->claim($command->key, $command->hash());
            if ($existing->completed()) return $existing->resource();

            $quote = $this->pricing->quote($command->cartId, $command->actor);
            $reservation = $this->inventory->reserve($quote->lines);
            $order = $this->orders->createSnapshot($quote, $reservation);
            $this->outbox->add('OrderCreated.v1', $order->id);
            return $this->idempotency->complete($command->key, $order);
        });
    }
}
```

## 13. Interview drill và test oracle

- Hai request cùng idempotency key phải trả cùng `order_id`; hai key khác nhau tranh cùng SKU thì tối đa một request reserve được số lượng cuối.
- Crash sau commit nhưng trước response phải replay được; crash sau payment capture nhưng trước local update phải chuyển sang `unknown` và reconcile, không tự charge lần hai.
- Hủy đồng thời với payment webhook phải có thứ tự/transition hợp lệ; không được sinh entitlement khi order đã bị hủy.
- Test invariant ở database (`UNIQUE`, check amount dương, FK) và test use case; không chỉ test controller happy path.

## 14. Operational checklist

Dashboard cần có order create latency/error, inventory reservation conflict, pending-payment age, outbox lag, webhook lag, refund age và tỷ lệ invalid transition. Alert theo **age** của state (ví dụ pending quá 5 phút), không chỉ theo số lượng request lỗi.

## 15. Áp dụng vào Laravel

- Dùng Form Request cho input shape và Policy cho quyền trên cart/order; không để Controller quyết định giá hoặc tenant.
- Bọc việc tạo snapshot, reservation và outbox trong `DB::transaction()`. `lockForUpdate()` chỉ dùng sau khi transaction đã mở và trên đúng row cần serialize.
- Dispatch event/job bằng `->afterCommit()` hoặc bật after-commit cho queue connection để worker không đọc order chưa commit.
- Dùng unique index cho idempotency và reservation; `Cache::lock()` chỉ giảm tranh chấp, không thay constraint của database.

```php
DB::transaction(function () use ($quote) {
    $stock = Stock::query()->lockForUpdate()->findOrFail($quote->sku);
    abort_if($stock->available < $quote->quantity, 409, 'out_of_stock');
    $stock->decrement('available', $quote->quantity);
    $order = Order::create($quote->snapshot());
    OrderCreated::dispatch($order)->afterCommit();
});
```

Laravel-specific tests: `RefreshDatabase`, `Event::fake()`, `Queue::fake()`, test unique constraint bằng hai request và test worker chạy sau commit; không chỉ assert HTTP 201.

## 16. Hardcore production cases

| Tình huống | Cách xử lý đúng | Laravel implementation |
|---|---|---|
| Flash sale làm một SKU thành hot row | Chia inventory bucket hoặc admission queue; không tăng lock timeout vô hạn | rate limit checkout, queue reservation, theo dõi lock wait |
| Queue backlog tăng đột biến | Ưu tiên payment/checkout, pause campaign, autoscale theo age | queue riêng, Horizon supervisor riêng, timeout khớp `retry_after` |
| Provider trả 429 hàng loạt | Circuit/backoff có jitter, giữ trạng thái pending/unknown | provider adapter + bounded retry, scheduler reconcile |
| Client retry sau commit nhưng response mất | Replay snapshot, không tạo order mới | unique idempotency + response durable |
| Giá đổi giữa cart và checkout | Re-price server-side và snapshot giá | Pricing service trong transaction boundary |

Không dùng `sleep()` trong request để chờ inventory/payment. Khi burst vượt khả năng commit, trả `429/202` có nghĩa rõ ràng hoặc xếp hàng; không giả vờ request đã thành công.

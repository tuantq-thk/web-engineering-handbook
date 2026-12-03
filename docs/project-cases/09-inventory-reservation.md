# 📦 Project case: Inventory, reservation & fulfillment

Case này luyện concurrency trên stock hữu hạn, reservation có TTL và phân biệt
business truth với read model. Đây là nền tảng của commerce, ticketing và booking.

## 1. Scope và invariant

Customer xem availability, giữ hàng trong một khoảng thời gian, checkout và nhận
fulfillment. Admin điều chỉnh stock; warehouse phát sinh movement.

- Không confirm nhiều reservation hơn stock có thể fulfill.
- Mỗi command có idempotency key; retry không tạo reservation thứ hai.
- Reservation hết hạn chỉ hoàn stock một lần.
- `available` là projection tính được từ ledger/reservation, không phải số client gửi.
- Manual adjustment có actor, reason và audit; không sửa trực tiếp history.

## 2. State machine và data model

```text
available → reserved → committed → fulfilled
                 └────→ expired/cancelled
```

```text
products, stock_locations, inventory_ledger
reservations, reservation_items, fulfillment_orders
```

| Model | Vai trò |
|---|---|
| `inventory_ledger` | Immutable movement: receive, reserve, release, adjust |
| `reservations` | Ý định giữ hàng, owner, status, `expires_at`, idempotency key |
| `reservation_items` | SKU, location, requested và reserved quantity |
| `fulfillment_orders` | Cam kết kho sau payment/order confirmation |

Nếu dùng counter `available_quantity`, update phải atomic với điều kiện `>= qty`.
Nếu dùng ledger, cần projection và reconciliation. Không để hai mô hình cùng làm
source of truth mà không định nghĩa rõ ai thắng khi lệch.

## 3. API và main flow

```text
GET  /products/{product}/availability
POST /reservations                 {items, idempotency_key}
POST /reservations/{reservation}/commit
POST /reservations/{reservation}/cancel
```

Resolve actor → validate SKU → transaction với lock/conditional update → ghi
reservation + ledger/outbox → commit → trả `reserved` hoặc `sold_out`. Không giữ
database lock trong lúc gọi payment. `commit` kiểm tra reservation còn active và
payment/order reference hợp lệ.

## 4. Laravel implementation và concurrency

Form Request validate quantity; Policy kiểm tra owner/tenant; service mở transaction
và dùng `UPDATE stock SET available = available - ? WHERE sku_id = ? AND available >= ?`.
Unique `(actor_id, idempotency_key)` bảo vệ retry. Nếu cần nhiều SKU, lock theo thứ
tự SKU tăng dần để giảm deadlock; retry deadlock có giới hạn và command phải idempotent.

Expiry worker không “tin” job chạy đúng giờ: `UPDATE ... WHERE status = reserved AND
expires_at <= now()` là authority. Clock dùng UTC; hiển thị theo timezone chỉ là UI.

## 5. Failure, burst và testing

| Tình huống | Thiết kế đúng |
|---|---|
| Hai người mua item cuối | một conditional update thành công |
| Worker expiry chạy trùng | một transition, một release |
| Payment timeout | reservation `unknown`, reconcile trước release |
| Redis availability stale | checkout đọc authority hoặc fail closed |
| Warehouse mất kết nối | không đánh dấu fulfilled; giữ pending và retry |
| Flash sale 100x | queue admission, per-SKU serialization hoặc oversell policy rõ |

Property test kiểm tra `committed + reserved_active <= stock`; concurrency test
chạy nhiều worker rồi kiểm tra invariant sau cùng. Thêm test retry, deadlock, TTL
boundary, partial multi-SKU và reconciliation.

## 6. Monitoring, trade-off và câu hỏi

Theo dõi oversell (phải bằng 0), expiry lag, stock mismatch, lock wait, commit p95,
sold-out ratio và queue age. Counter đơn giản nhanh nhưng khó audit; ledger audit
tốt hơn nhưng cần projection, compaction và reconciliation.

- Khi nào chọn pessimistic lock, optimistic lock hay queue theo SKU?
- Payment capture thành công nhưng reservation commit timeout thì reconcile gì?
- Làm sao chứng minh không oversell khi scale nhiều region?
- TTL có nên kéo dài khi user checkout và ai trả phí stock bị giữ?

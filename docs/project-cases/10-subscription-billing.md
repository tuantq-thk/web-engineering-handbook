# 💰 Project case: Subscription billing & entitlements

Case này luyện recurring billing, webhook không đồng bộ, proration, entitlement
và dunning. Sai ở đây có thể thành charge sai hoặc cấp quyền vượt hợp đồng.

## 1. Business truth và invariant

Provider là source of truth cho payment attempt; local system là source of truth
cho entitlement sau policy. Không gộp `subscription_status` và `entitlement_status`.

Không double grant khi webhook trùng; invoice dùng minor unit; cancel không xóa
history; plan cũ vẫn render được invoice cũ; entitlement có `effective_at` rõ ràng.

## 2. Model và state

```text
plans, plan_versions, subscriptions, subscription_items
invoices, payment_attempts, provider_events
entitlements, dunning_actions, outbox_messages
```

```text
trialing → active → past_due → suspended → cancelled
                 └────────────→ recovered
```

`plan_versions` immutable giữ giá/feature tại thời điểm mua. `entitlements` có
`effective_from`, `effective_until`, source subscription và version để kiểm tra
quyền theo thời gian, không chỉ đọc plan hiện tại.

## 3. API và flow

```text
POST /subscriptions/checkout
POST /subscriptions/{id}/change-plan
POST /subscriptions/{id}/cancel
GET  /subscriptions/{id}
POST /webhooks/{provider}
```

Checkout tạo local intent, gọi provider ngoài transaction, lưu provider ref và trả
`pending`. Webhook verify raw signature, insert unique event, transition invoice/
subscription, rồi outbox entitlement change. `past_due` có grace-period policy;
không cắt quyền chỉ vì một timeout chưa rõ kết quả.

## 4. Laravel boundary và proration

Form Request kiểm tra plan/change window; Policy kiểm tra actor. Use case tính
proration bằng money value object, lưu inputs và rounding mode để audit. Dunning
job retry bounded; adapter chuẩn hóa `accepted`, `failed`, `unknown`.

Đổi plan giữa kỳ phải chốt: charge ngay, credit phần còn lại hay áp dụng kỳ sau.
Lưu `effective_at` và calculation snapshot; không để retry ở ngày khác cho ra
kết quả khác do dùng `now()`.

## 5. Edge case, testing và monitoring

- webhook invoice paid đến trước subscription created: lưu pending/reconcile;
- event sai thứ tự: transition guard, không lùi state;
- charge thành công nhưng response mất: query provider bằng idempotency key;
- timezone/DST: kỳ billing dùng billing timezone, lưu instant UTC;
- plan archive: existing subscriber vẫn đọc plan version;
- entitlement cache stale: sensitive check fail closed hoặc revalidate.

Test double/out-of-order webhook, proration boundary, rounding, grace period,
cancel/reactivate, provider timeout và permission. Theo dõi invoice aging, payment
unknown, webhook lag, entitlement mismatch, dunning recovery và failure theo provider.

## 6. Trade-off và câu hỏi

Provider-managed subscription giảm code nhưng tăng coupling; local ledger kiểm soát
tốt nhưng đòi reconciliation. Entitlement synchronous rõ correctness, event-driven
dễ scale nhưng cần fail-safe.

- Provider và local lệch thì hệ thống nào thắng trong từng field?
- Vì sao webhook không trực tiếp bật feature trong controller?
- Làm sao rollback một proration đã charge sai?
- Grace period là rủi ro doanh thu hay reliability requirement trong case nào?

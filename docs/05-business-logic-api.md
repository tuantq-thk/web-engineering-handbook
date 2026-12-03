# 🔌 Business logic và API

Business logic là nơi chuyển intent thành state transition có thể kiểm chứng. Database
bảo vệ invariant dữ liệu, nhưng use case vẫn phải bảo vệ actor, policy, side effect,
idempotency và error contract.

## 1. Boundary và responsibility

```text
HTTP/CLI/Job → FormRequest/DTO → Policy → UseCase
            → transaction + domain transition → outbox/event
            → Resource/response
```

| Layer | Chịu trách nhiệm | Không nên làm |
|---|---|---|
| Controller | transport, status code, correlation id | tính business rule dài |
| Form Request | shape, type, basic bounds | quyết định resource ownership |
| Policy | actor/resource/action | tin `user_id` từ body |
| Use case | invariant, transition, transaction | serialize cả request vào job |
| Database | constraint, FK, unique, atomicity | thay thế mọi authorization |
| Outbox/job | side effect/retry/reconcile | tự ý thay đổi state không guard |

Business rule nên có một owner rõ. Nếu status có thể đổi từ controller, observer,
job và command khác nhau mà không chung transition function, hệ thống sẽ có state
không thể giải thích.

## 2. State machine mẫu

```text
pending → paid → processing → shipped → completed
   └──────────────→ cancelled
```

Mỗi transition cần actor, precondition, side effect, rollback strategy và audit.

Transition contract nên trả về state/result có version; không trả boolean mơ hồ.
Side effect sau commit qua outbox. Nếu provider ngoài DB timeout, dùng `unknown`
và reconciliation thay vì tự map thành `failed`.

## 3. Idempotency và command semantics

Frontend disable button chỉ là UX. Backend cần idempotency key, unique constraint và state transition an toàn.

Idempotency record nên có actor/tenant, operation, payload hash, status, response
reference và expiry. Cùng key khác payload là conflict; cùng key cùng payload trả
logical result cũ. Key không nên chỉ là random UUID mới mỗi lần retry.

## 4. API contract tối thiểu

```http
POST /orders
Idempotency-Key: <client-generated-key>
```

- `201` cho order mới; retry cùng key và cùng payload trả lại kết quả cũ.
- Cùng key nhưng payload khác là conflict, không chạy command lần hai.
- Validation, authorization, conflict và dependency failure cần mã lỗi ổn định.

Write API cần nêu rõ commit boundary, response state, `409` cho conflict, `202` cho
command async, `Retry-After` khi rate limit và 404/403 policy để tránh resource leak.
Read API cần cursor, filter và sort allow-list.

## 5. Transition contract

| Transition | Actor | Precondition | Side effect | Retry |
|---|---|---|---|---|
| pending → paid | webhook verifier | event hợp lệ | ghi event, phát domain event | idempotent |
| paid → processing | worker | chưa fulfillment | tạo fulfillment | retryable |
| paid → cancelled | operator/system | policy cho phép | refund hoặc compensation | audit |

Không cho phép gọi trực tiếp “set status”; mỗi transition phải kiểm tra trạng thái,
actor và version nếu có cạnh tranh.

## 6. Transaction và side-effect boundary

```php
DB::transaction(function () use ($order, $actor) {
    $order->transitionTo('paid', actor: $actor);
    OutboxMessage::record(OrderPaid::from($order));
});
```

Không gọi payment/email/webhook trong transaction. Dispatch job after commit; payload
chỉ chứa id/version/tenant context. Worker re-check policy/lifecycle vì quyền có thể
đổi sau lúc dispatch. Nếu response mất sau commit, retry phải query bằng idempotency key.

## 7. Error contract và observability

Chuẩn hóa validation, unauthorized, forbidden, not-found, conflict, rate-limited,
dependency-timeout, unknown và internal. Log request id, actor/tenant hash,
operation, aggregate/version và outcome; không log secret/raw payment payload.

Metric cần có transition conflict, idempotency conflict, command latency, dependency
unknown, outbox lag, retry/DLQ và authorization denial.

## 8. Bài test bắt buộc

- duplicate request đồng thời;
- key reuse với payload khác;
- transition sai thứ tự;
- unauthorized user đọc/sửa order;
- side effect thất bại sau DB commit;
- response timeout nhưng command đã thành công.

Thêm property/integration test cho transition graph, rollback, duplicate concurrent
request, stale version, tenant isolation, outbox replay và mixed-version worker.
Oracle là state/version/event count/side-effect count, không chỉ status code.

## 9. Trade-off và câu hỏi senior

- Synchronous command đơn giản hơn nhưng dễ timeout; async cần status contract.
- 404 tránh enumeration nhưng làm client khó phân biệt not-found/forbidden.
- Idempotency table tăng storage nhưng rẻ hơn duplicate payment/order.

Hỏi: “Nếu response mất sau commit, retry trả gì?”, “Nếu authorization đổi giữa
dispatch và execution?” và “Nếu transition hợp lệ nhưng notification fail?”.


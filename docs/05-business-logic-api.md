# 🔌 Business logic và API

## Business logic không nên nằm rải rác

Controller nhận request và điều phối; use case bảo vệ nghiệp vụ; model/database bảo vệ constraint; policy bảo vệ quyền.

## State machine mẫu

```text
pending → paid → processing → shipped → completed
   └──────────────→ cancelled
```

Mỗi transition cần actor, precondition, side effect, rollback strategy và audit.

## Idempotency

Frontend disable button chỉ là UX. Backend cần idempotency key, unique constraint và state transition an toàn.

## API contract tối thiểu

```http
POST /orders
Idempotency-Key: <client-generated-key>
```

- `201` cho order mới; retry cùng key và cùng payload trả lại kết quả cũ.
- Cùng key nhưng payload khác là conflict, không chạy command lần hai.
- Validation, authorization, conflict và dependency failure cần mã lỗi ổn định.

## Transition contract

| Transition | Actor | Precondition | Side effect | Retry |
|---|---|---|---|---|
| pending → paid | webhook verifier | event hợp lệ | ghi event, phát domain event | idempotent |
| paid → processing | worker | chưa fulfillment | tạo fulfillment | retryable |
| paid → cancelled | operator/system | policy cho phép | refund hoặc compensation | audit |

Không cho phép gọi trực tiếp “set status”; mỗi transition phải kiểm tra trạng thái,
actor và version nếu có cạnh tranh.

## Bài test bắt buộc

- duplicate request đồng thời;
- key reuse với payload khác;
- transition sai thứ tự;
- unauthorized user đọc/sửa order;
- side effect thất bại sau DB commit;
- response timeout nhưng command đã thành công.


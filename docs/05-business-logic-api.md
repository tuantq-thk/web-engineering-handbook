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


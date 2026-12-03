# 🧭 Web Engineering Interview Roadmap

> Bản đồ học từ “biết dùng framework” đến “sở hữu một business flow trong production”.

## Vai trò của file này

Đây là roadmap và bản đồ điều hướng, không phải nơi chép lại toàn bộ kiến thức.
Mỗi nguyên lý chỉ được giải thích một lần trong bài nền; mỗi project case dùng
nguyên lý đó để đưa ra quyết định cụ thể.

```text
Roadmap → năng lực nền → project case → failure lab → evidence → interview story
```

## Chuẩn đầu ra

Sau mỗi chủ đề, bạn phải tạo được một artifact có thể kiểm tra:

- mô tả requirement và assumption;
- business invariant và state machine;
- schema/API hoặc flow diagram;
- ít nhất hai failure case;
- test oracle hoặc reproduction script;
- metric, alert và rollback/mitigation;
- một đoạn giải thích trade-off trong 3–5 phút.

Đọc xong một chương nhưng chưa tạo được artifact và chưa cố tình làm hệ thống
thất bại thì mới chỉ có familiarity, chưa có engineering evidence.

## Bản đồ năng lực

| Năng lực | Câu hỏi trung tâm | Bài nền | Project áp dụng |
|---|---|---|---|
| Tư duy | Làm sao biến câu hỏi mơ hồ thành contract? | [Khung tư duy](01-thinking-framework.md) | Tất cả case |
| PHP runtime | Dữ liệu và worker tiêu tốn tài nguyên ở đâu? | [PHP internals](02-php-internals.md) | CSV import |
| Laravel | Request và side effect đi qua boundary nào? | [Laravel internals](03-laravel-internals.md) | Order, task |
| Data correctness | Invariant được bảo vệ ở đâu? | [Database & concurrency](04-database-concurrency.md) | Order, payment |
| Business API | Retry/duplicate chuyển thành state nào? | [Business logic & API](05-business-logic-api.md) | Order, payment |
| Reliability | Dependency lỗi thì user và worker ra sao? | [Queue & cache](06-queue-cache-reliability.md) | CSV, notification |
| Security | Actor nào được làm gì trên asset nào? | [Security](07-security.md) | Tất cả case |
| Verification | Làm sao chứng minh fix đúng và không regression? | [Testing & debugging](08-testing-debugging.md) | Tất cả case |
| Operability | Deploy, observe, rollback thế nào? | [Production engineering](09-production-engineering.md) | Tất cả case |
| AI boundary | Model được đề xuất gì, code quyết định gì? | [AI engineering](10-ai-engineering.md) | Knowledge search, incident |
| System design | Khi scale và failure thay đổi, kiến trúc tiến hóa ra sao? | [System design](11-system-design.md) | Tất cả case |

## Thứ tự học theo project

### Track A — Order & payment

Mục tiêu là chứng minh correctness dưới concurrency và external failure.

1. [Database & concurrency](04-database-concurrency.md)
2. [Business logic & API](05-business-logic-api.md)
3. [Queue & cache reliability](06-queue-cache-reliability.md)
4. [Order & payment case](project-cases/01-order-payment.md)

### Track B — CSV import & data quality

Mục tiêu là xử lý dữ liệu lớn, bounded memory, resume và retry không duplicate.

1. [PHP internals](02-php-internals.md)
2. [Queue & cache reliability](06-queue-cache-reliability.md)
3. [Testing & debugging](08-testing-debugging.md)
4. [CSV import case](project-cases/02-csv-import.md)

### Track C — Knowledge base & AI search

Mục tiêu là chứng minh permission, retrieval quality và AI fail-safe.

1. [Security](07-security.md)
2. [AI engineering](10-ai-engineering.md)
3. [Production engineering](09-production-engineering.md)
4. [Knowledge base case](project-cases/03-knowledge-ai-search.md)

### Track D — Monitoring & incident assistant

Mục tiêu là biến log/metric thành workflow điều tra có approval và audit.

1. [Testing & debugging](08-testing-debugging.md)
2. [Production engineering](09-production-engineering.md)
3. [AI engineering](10-ai-engineering.md)
4. [Monitoring assistant case](project-cases/04-monitoring-assistant.md)

### Các case mở rộng để luyện system design

- [Task management](project-cases/05-task-management.md): authorization, optimistic locking, activity history.
- [Notification platform](project-cases/06-notification-platform.md): fan-out, preference, provider retry.
- [URL shortener](project-cases/07-url-shortener.md): key generation, redirect latency, cache và abuse.
- [Multi-tenant API](project-cases/08-multi-tenant-api.md): isolation, quota, noisy neighbor và migration.

## Project case không phải bài lý thuyết thứ hai

Bài nền trả lời “nguyên lý hoạt động thế nào”. Case phải trả lời “với domain này,
ta chọn gì và chấp nhận rủi ro nào”. Vì vậy mỗi case dùng cùng một phiếu:

```text
Actor / asset
Functional requirements / out-of-scope
Business invariant
State machine
Source of truth
Schema / constraints / indexes
Write path / read path
External dependencies
Failure / retry / compensation
Concurrency boundary
Authorization / tenant scope
Test oracle
Metric / alert / audit
Migration / rollback
Trade-off / next scaling trigger
```

Nếu một case chỉ có công nghệ và sơ đồ box-arrow nhưng thiếu failure hoặc oracle,
case đó chưa đạt mức production design.

## Các bài interview và communication

- [System design](11-system-design.md): trình bày constraint, flow và trade-off.
- [Behavioral interview](12-behavioral-interview.md): biến project evidence thành câu chuyện.
- [Mock interview](13-mock-interview.md): luyện trả lời có cấu trúc và tự phản biện.
- [Study plan](14-study-plan.md): phân bổ artifact theo tám tuần.
- [Capstone](15-capstone.md): gom các năng lực thành một hệ thống hoàn chỉnh.

## Lộ trình 8 tuần

| Tuần | Năng lực | Artifact bắt buộc |
|---|---|---|
| 1 | Data model, index, query plan | EXPLAIN report và schema có constraint |
| 2 | Concurrency, lock, deadlock | Demo oversell và deadlock retry |
| 3 | API, state, idempotency | Order API và webhook contract |
| 4 | Queue, cache, retry | Job có timeout, DLQ và duplicate test |
| 5 | PHP/Laravel runtime | Request lifecycle note và query profile |
| 6 | Security, testing, debugging | Feature/security tests và incident note |
| 7 | System design, AI boundary | Case design có capacity và evaluation |
| 8 | Interview communication | 3 project presentations và 6 STAR stories |

## Definition of Done cho handbook

Một bài được xem là hoàn chỉnh khi người đọc có thể:

1. giải thích khái niệm bằng ngôn ngữ của mình;
2. chỉ ra invariant hoặc security property liên quan;
3. tái hiện ít nhất một failure;
4. viết test có oracle cụ thể;
5. nói rõ khi nào giải pháp không phù hợp;
6. liên hệ nó với một project case;
7. nêu evidence đã kiểm chứng và phần còn là assumption.

## Nguyên tắc chống học thuộc

- Không chọn Redis, Kafka, microservices hoặc AI chỉ vì chúng xuất hiện trong câu hỏi.
- Không gọi transaction, retry hay cache là “an toàn” nếu chưa chỉ ra boundary.
- Không dùng frontend disable button làm cơ chế correctness.
- Không gọi một demo là production-ready nếu chưa có test, metric và rollback.
- Ưu tiên một modular monolith có invariant rõ hơn một kiến trúc phân tán chỉ đẹp trên diagram.

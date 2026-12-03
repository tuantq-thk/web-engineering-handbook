# 🧭 Web Engineering Interview Roadmap

## Tài liệu ôn luyện tư duy, case thực tế và phỏng vấn Senior PHP/Laravel

**Đối tượng:** Lập trình viên PHP/Laravel muốn nâng cấp tư duy backend, full-stack và system design.

**Mục tiêu:** Không chỉ trả lời được “Laravel có hàm gì”, mà phải giải thích được cách xây dựng hệ thống đúng đắn khi có lỗi, đồng thời, tải lớn và người dùng thao tác sai.

**Cách sử dụng:** Mỗi chủ đề nên được học theo chu trình `Hiểu khái niệm → Tự code → Tạo lỗi có chủ đích → Viết test → Giải thích thành tiếng → Ghi lại trade-off`. Không học bằng cách chỉ đọc danh sách câu hỏi.

**Tiêu chuẩn hoàn thành:** Có thể trình bày một chủ đề trong 5–10 phút, đưa ra ví dụ code hoặc schema, nêu ít nhất hai failure case, và giải thích khi nào không nên dùng giải pháp đó.

> 📌 **Định hướng tài liệu:** Đây là handbook ôn luyện theo project. Mỗi kiến thức phải được gắn với một quyết định nghiệp vụ, một thiết kế dữ liệu, một failure case và một cách kiểm chứng.

## 📚 Mục lục

- [🧠 1. Tư duy kỹ thuật và khung trả lời](#-1-tư-duy-cốt-lõi-cần-đạt)
- [🗄️ 2. Database và concurrency](#-2-database-và-concurrency)
- [🔌 3. API và business logic](#-3-api-và-nghiệp-vụ)
- [⚙️ 4. Queue, cache và bất đồng bộ](#-4-queue-cache-và-xử-lý-bất-đồng-bộ)
- [🏗️ 5. Kiến trúc và phân rã hệ thống](#-5-kiến-trúc-và-phân-rã-hệ-thống)
- [🔐 6. Security và threat modeling](#-6-security)
- [🧪 7. Testing và debugging](#-7-testing-và-debugging)
- [📐 8. System design](#-8-các-bài-system-design-nên-luyện)
- [💼 9. Portfolio theo project](#-9-portfolio-nên-xây-dựng)
- [🤖 10. AI engineering trong web system](#-21-ai-engineering-trong-web-system)
- [🧩 11. Project case thực tế](#-22-project-case-thực-tế)
- [🛠️ 12. Production và vận hành](#-15-production-engineering-và-vận-hành)
- [🎤 13. Behavioral interview](#-17-behavioral-interview-và-câu-chuyện-kinh-nghiệm)
- [📅 14. Lộ trình và capstone](#-10-lộ-trình-ôn-luyện-8-tuần)
- [✅ 15. Checklist cuối](#-11-checklist-trước-phỏng-vấn)

### Cách đọc nhanh

| Nếu mục tiêu là... | Đọc trước |
|---|---|
| Backend Senior Laravel | Database → Business logic → Queue → Testing |
| Full-stack | API → State management → Security → Performance |
| System design | Project case → Consistency → Scaling → Operability |
| AI-enabled developer | AI engineering → RAG → Tool calling → Evaluation |
| Chuẩn bị phỏng vấn gấp | Câu trả lời mẫu → 20 câu hỏi → Case project |

---

## 1. Tư duy cốt lõi cần đạt

Một ứng viên mạnh không bắt đầu bằng tên công nghệ. Họ bắt đầu bằng:

1. Làm rõ yêu cầu.
2. Nêu giả định và giới hạn.
3. Thiết kế giải pháp đơn giản nhất đáp ứng yêu cầu.
4. Phân tích lỗi, cạnh tranh tài nguyên và bảo mật.
5. Nêu trade-off.
6. Đề xuất cách kiểm thử và theo dõi sau triển khai.

Khung suy nghĩ tổng quát:

```text
Requirement
→ Data model
→ API / interface
→ Main flow
→ Error flow
→ Concurrency
→ Security
→ Performance
→ Testing
→ Monitoring
→ Trade-off
```

### Mô hình trả lời câu hỏi kỹ thuật

Khi interviewer hỏi một câu hỏi mở, sử dụng cấu trúc sau:

```text
Context: Bài toán đang giải quyết là gì?
Assumption: Quy mô, dữ liệu và giới hạn được giả định ra sao?
Baseline: Giải pháp đơn giản nhất là gì?
Risk: Giải pháp có thể hỏng trong trường hợp nào?
Improvement: Cải thiện bằng kỹ thuật nào?
Trade-off: Đổi lại chi phí hoặc độ phức tạp nào?
Verification: Kiểm thử và theo dõi kết quả ra sao?
```

Ví dụ không nên trả lời: “Dùng Redis để nhanh hơn.”

Nên trả lời: “Trước tiên tôi đo latency và xác định điểm nghẽn. Nếu dữ liệu đọc nhiều, ít thay đổi và có thể chấp nhận stale data trong một khoảng thời gian, tôi dùng Redis với TTL và chiến lược invalidation. Nếu dữ liệu cần nhất quán tuyệt đối, tôi không dùng cache làm nguồn sự thật.”

### Ba tầng năng lực

| Tầng | Đặc điểm | Dấu hiệu trong phỏng vấn |
|---|---|---|
| Implementer | Biết dùng framework và viết chức năng | Trả lời được API, syntax, convention |
| Problem solver | Biết xử lý lỗi và edge case | Nêu được validation, retry, transaction, test |
| System owner | Hiểu tác động toàn hệ thống | Nói được trade-off, vận hành, migration, rollback |

Mục tiêu Senior không phải biết mọi thứ ở tầng System Architect, nhưng phải chứng minh được mình có thể sở hữu một luồng nghiệp vụ từ yêu cầu đến production.

---

## 2. Database và concurrency

Đây là nhóm kiến thức phân biệt lập trình viên CRUD với lập trình viên có tư duy hệ thống.

### Cần nắm

- Index và composite index.
- `EXPLAIN` và slow query.
- Transaction và isolation level.
- Race condition.
- Optimistic locking và pessimistic locking.
- `SELECT ... FOR UPDATE`.
- Deadlock và lock timeout.
- Unique constraint.
- Cursor pagination.
- Tính nhất quán dữ liệu.

### Case: Hai người mua sản phẩm cuối cùng

Luồng cơ bản:

```text
Request
→ Begin transaction
→ Lock product row
→ Kiểm tra tồn kho
→ Tạo order
→ Trừ tồn kho
→ Commit
```

Điểm cần nhấn mạnh:

- Transaction giúp gom thao tác thành một đơn vị nguyên tử.
- Transaction không tự giải quyết mọi race condition.
- Cần lock hoặc constraint phù hợp.
- Cần xử lý deadlock và retry có giới hạn.
- Không nên chỉ kiểm tra tồn kho ở application layer rồi mới update.

### Câu hỏi phỏng vấn

- Vì sao query có index nhưng vẫn chậm?
- Khi nào dùng optimistic locking?
- Vì sao deadlock xảy ra?
- Transaction isolation level ảnh hưởng thế nào?
- Offset pagination có vấn đề gì khi dữ liệu rất lớn?

### Bài tập thực hành

1. Tạo bảng `products` với `stock` và viết hai phiên bản xử lý mua hàng: phiên bản có race condition và phiên bản an toàn.
2. Dùng hai connection hoặc hai process để tái hiện lỗi bán vượt tồn kho.
3. Dùng `EXPLAIN` trước và sau khi thêm index; ghi lại sự thay đổi.
4. Tạo deadlock bằng cách cập nhật hai bản ghi theo thứ tự ngược nhau, sau đó thiết kế retry có giới hạn.
5. So sánh offset pagination và cursor pagination với bảng có từ một triệu bản ghi.

### Điểm dễ mất trong phỏng vấn

- Nói “dùng transaction” nhưng không giải thích lock nằm ở đâu.
- Chỉ kiểm tra dữ liệu ở PHP mà không có constraint trong database.
- Quên rollback và xử lý exception.
- Dùng `lockForUpdate()` ngoài transaction rồi tưởng rằng lock vẫn có hiệu lực.
- Không phân biệt consistency, isolation và durability.

---

## 3. API và nghiệp vụ

### Cần nắm

- REST và HTTP status code.
- Validation và error response thống nhất.
- Authentication và authorization.
- Policy và resource ownership.
- Pagination, filter và sort.
- API versioning.
- Idempotency.
- Rate limiting.
- Webhook.
- Retry an toàn.

### Case: User bấm thanh toán nhiều lần

Giải pháp cần xem xét:

- Client gửi `idempotency_key`.
- Lưu key với unique constraint.
- Kiểm tra request đã xử lý hay chưa.
- Dùng transaction cho việc tạo đơn.
- Thiết kế trạng thái đơn hàng rõ ràng.
- Retry không được tạo thêm giao dịch.
- Không phụ thuộc duy nhất vào việc disable button ở frontend.

### Case: IDOR

API `/orders/123` không được chỉ kiểm tra user đã đăng nhập. Cần kiểm tra:

```text
Authenticated
→ Có quyền truy cập resource?
→ Resource có thuộc user hoặc tenant hiện tại?
→ Có cần audit thao tác không?
```

### Thiết kế trạng thái nghiệp vụ

Đừng để trạng thái đơn hàng là các chuỗi rời rạc được thay đổi tùy ý. Hãy xác định state machine:

```text
pending → paid → processing → shipped → completed
   │         │          │
   └──────→ cancelled ←─┘
```

Mỗi chuyển trạng thái cần trả lời:

- Ai được phép thực hiện?
- Điều kiện trước khi chuyển là gì?
- Có thể chuyển ngược không?
- Có tạo side effect không?
- Nếu side effect thất bại thì trạng thái chính có giữ nguyên không?
- Có cần lưu lịch sử thay đổi không?

### Bài tập thực hành

1. Thiết kế response lỗi thống nhất gồm `code`, `message`, `details`, `request_id`.
2. Viết API tạo order có idempotency key và unique index.
3. Thiết kế webhook có chữ ký, chống replay và xử lý duplicate event.
4. Viết policy để bảo vệ resource của user và tenant.

---

## 4. Queue, cache và xử lý bất đồng bộ

### Cần nắm

- Khi nào dùng queue.
- Retry và exponential backoff.
- Job timeout.
- Job bị chạy trùng.
- Dead-letter queue.
- Cache invalidation.
- Cache stampede.
- Redis lock.
- Dispatch sau khi transaction commit.

### Case: Gửi email và đồng bộ CRM sau khi đăng ký

```text
Tạo user trong transaction
→ Commit thành công
→ Dispatch event/job
→ Worker gửi email
→ Worker đồng bộ CRM
→ Retry khi lỗi
→ Ghi log và monitoring
```

Không nên xử lý toàn bộ công việc trong HTTP request vì làm tăng thời gian phản hồi và khiến lỗi dịch vụ phụ ảnh hưởng trực tiếp đến người dùng.

Điểm quan trọng: không để job đọc dữ liệu chưa commit. Trong Laravel, cần cân nhắc dispatch sau khi transaction commit.

### Phân biệt at-most-once và at-least-once

Trong hệ thống queue, job có thể:

- **At-most-once:** Có thể mất job nhưng hạn chế chạy trùng.
- **At-least-once:** Cố gắng chạy lại khi lỗi, nhưng có khả năng chạy trùng.

Phần lớn hệ thống thực tế chấp nhận at-least-once, vì vậy business operation phải idempotent. Ví dụ gửi email, tạo payment hoặc cộng điểm không được giả định rằng job chỉ chạy đúng một lần.

### Bài tập thực hành

1. Tạo job gọi API bên thứ ba, giả lập timeout và 500 response.
2. Thêm retry, backoff, timeout và log context.
3. Tạo unique business key để ngăn job xử lý cùng một order hai lần.
4. Thiết kế cache-aside cho danh sách sản phẩm và invalidation khi cập nhật.
5. Viết kịch bản khi Redis bị mất kết nối: chức năng nào được degrade, chức năng nào phải fail fast?

---

## 5. Kiến trúc và phân rã hệ thống

### Cần nắm

- Separation of concerns.
- SOLID thực dụng.
- Service/Use Case.
- Dependency Injection.
- Interface đúng thời điểm.
- Strategy, Factory, Adapter.
- Modular monolith.
- Khi nào chưa nên dùng microservices.
- Boundary giữa domain và infrastructure.

### Case: Nhiều payment provider

Thiết kế nên có:

- Payment contract.
- Adapter cho từng provider.
- Factory hoặc strategy để chọn provider.
- Webhook handler.
- Idempotency.
- Trạng thái thanh toán.
- Audit log.
- Retry và reconciliation.

Không nên tạo một `PaymentService` chứa hàng trăm `if/else` cho từng nhà cung cấp.

### Repository Pattern

Không nên dùng Repository chỉ để bọc lại:

```php
$repository->find($id);
```

Nếu abstraction không che giấu logic phức tạp, không cho phép thay đổi data source và không giúp kiểm soát boundary, nó có thể chỉ làm code dài hơn.

### Cách quyết định có cần abstraction hay không

Hãy hỏi:

1. Logic này có thay đổi theo thời gian không?
2. Có nhiều implementation thật sự hay chỉ có một implementation?
3. Abstraction có bảo vệ business rule không?
4. Test có dễ hơn đáng kể không?
5. Người đọc code có hiểu hơn không?

Nếu phần lớn câu trả lời là “không”, abstraction có thể là over-engineering.

### Case mở rộng: Modular monolith hay microservices?

Ưu tiên modular monolith khi:

- Team nhỏ.
- Domain chưa ổn định.
- Chưa có năng lực vận hành distributed system.
- Các module cần transaction đồng bộ.
- Chi phí network và monitoring chưa đáng để đánh đổi.

Chỉ tách service khi có boundary rõ, nhu cầu scale độc lập, ownership độc lập hoặc yêu cầu triển khai riêng biệt. Microservices không tự động làm hệ thống tốt hơn; nó chuyển độ phức tạp từ codebase sang network, deployment và vận hành.

---

## 6. Security

### Cần nắm

- SQL Injection.
- XSS.
- CSRF.
- SSRF.
- Mass assignment.
- Broken access control.
- IDOR.
- File upload attack.
- Password hashing.
- Token expiry và revocation.
- Secret management.
- Rate limiting.
- Tenant isolation.

### Cách suy nghĩ

Với mỗi endpoint, hãy hỏi:

1. Ai được gọi?
2. Người đó được xem dữ liệu nào?
3. Có thể sửa hoặc xóa dữ liệu của người khác không?
4. Input nào có thể gây hại?
5. Có cần giới hạn tốc độ không?
6. Có cần audit không?

### Threat modeling tối thiểu

Với một tính năng mới, lập bảng:

| Tài sản cần bảo vệ | Người có thể tấn công | Cách tấn công | Biện pháp |
|---|---|---|---|
| Dữ liệu đơn hàng | User khác | Đoán ID | Policy, ownership, tenant scope |
| File upload | Attacker | Upload file thực thi | MIME check, extension allowlist, storage ngoài web root |
| Token | Attacker | Replay token | Expiry, rotation, revocation |
| API | Bot | Gửi request hàng loạt | Rate limit, validation, monitoring |

Điểm cao đến từ việc bạn chủ động nêu threat model trước khi interviewer gợi ý.

---

## 7. Testing và debugging

### Cần nắm

- Unit test.
- Feature test.
- Integration test.
- Database test.
- Queue test.
- Regression test.
- Mock đúng chỗ.
- Log có context.
- Reproduce bug.
- Root cause analysis.

### Quy trình xử lý bug

```text
Reproduce
→ Thu thập log và metric
→ Khoanh vùng
→ Xác định root cause
→ Fix tối thiểu
→ Viết regression test
→ Deploy
→ Theo dõi sau deploy
```

Một câu trả lời yếu là: “Em sửa lỗi rồi test lại”.

Một câu trả lời tốt phải chứng minh được:

- Lỗi xảy ra trong điều kiện nào.
- Vì sao lỗi xảy ra.
- Làm sao đảm bảo lỗi không quay lại.
- Có ảnh hưởng dữ liệu cũ không.
- Theo dõi thế nào sau khi release.

### Kim tự tháp kiểm thử thực dụng

```text
Nhiều: Unit test nhanh, kiểm tra rule thuần
       Feature test kiểm tra HTTP và authorization
Ít hơn: Integration test với MySQL, Redis, queue
Ít nhất: End-to-end test cho luồng quan trọng
```

Không nên mock mọi thứ. Mock boundary bên ngoài như payment provider hoặc email service; dùng database thật cho các vấn đề liên quan đến query, transaction, constraint và locking.

### Câu hỏi tự kiểm tra khi debug production

- Có phải lỗi mới xuất hiện sau deployment không?
- Tất cả user bị ảnh hưởng hay chỉ một tenant?
- Có mất dữ liệu hay chỉ request thất bại?
- Có thể rollback an toàn không?
- Log có chứa request ID, user ID và business ID không?
- Có cần tạm thời bật feature flag hoặc rate limit không?

---

## 8. Các bài system design nên luyện

1. Hệ thống đặt hàng.
2. Hệ thống thanh toán.
3. Hệ thống rút gọn URL.
4. Hệ thống upload và xử lý video.
5. Hệ thống notification.
6. Hệ thống task management.
7. Hệ thống import CSV lớn.
8. Hệ thống gửi email hàng loạt.
9. Hệ thống monitoring log và gửi Chatwork.
10. API chịu tải cao.
11. Hệ thống chống tạo đơn trùng.
12. Hệ thống phân quyền multi-tenant.

Với mỗi bài, hãy tự trả lời đủ:

```text
Functional requirements
Non-functional requirements
Data model
API
Main flow
Failure flow
Concurrency
Security
Scaling
Testing
Monitoring
Trade-off
```

### Template trình bày trong 30 phút

| Thời gian | Nội dung |
|---|---|
| 0–3 phút | Làm rõ requirement và scope |
| 3–7 phút | Traffic, storage, latency, consistency |
| 7–15 phút | API, data model, main flow |
| 15–22 phút | Failure, concurrency, security |
| 22–27 phút | Scaling, monitoring, deployment |
| 27–30 phút | Trade-off và hướng mở rộng |

Nếu chưa rõ yêu cầu, đừng vội vẽ kiến trúc. Một thiết kế đúng cho 100 request/giây có thể là thiết kế sai cho 100.000 request/giây.

---

## 9. Portfolio nên xây dựng

### Order System

- Đặt hàng.
- Trừ tồn kho.
- Payment.
- Idempotency.
- Queue và retry.
- Notification.
- Transaction và lock.
- Audit log.
- Feature test.

### Task Management System

- Multi-user.
- Role và permission.
- Priority.
- Deadline.
- Notification.
- Activity history.
- Search và filter.
- API.
- Dashboard.
- Optimistic update.

### CSV Import System

- Upload file.
- Validate dữ liệu.
- Chia batch.
- Queue.
- Progress.
- Failed rows.
- Retry.
- Duplicate detection.
- Import report.

README của mỗi project nên giải thích:

- Vì sao chọn kiến trúc này.
- Những lỗi nào đã xử lý.
- Nếu tải tăng 10 lần thì thay đổi gì.
- Có thể dùng giải pháp đơn giản hơn không.
- Đã test những case nào.

### Tiêu chí đánh giá portfolio

| Tiêu chí | Điểm mạnh cần thể hiện |
|---|---|
| Correctness | Constraint, transaction, state transition đúng |
| Reliability | Retry, timeout, idempotency, recovery |
| Security | Auth, authorization, validation, secret handling |
| Maintainability | Module rõ, naming tốt, ít coupling |
| Testability | Test business rule và failure case |
| Operability | Log, metric, health check, migration/rollback |
| Communication | README giải thích quyết định và trade-off |

---

## 10. Lộ trình ôn luyện 8 tuần

| Tuần | Trọng tâm | Kết quả cần đạt |
|---|---|---|
| 1 | Index, query plan, transaction | Phân tích được query chậm và lỗi consistency |
| 2 | Lock, deadlock, pagination | Giải thích được race condition và locking |
| 3 | API, auth, policy, idempotency | Thiết kế được API an toàn |
| 4 | Queue, Redis, retry, cache | Xử lý được job lỗi và chạy trùng |
| 5 | SOLID, use case, modular monolith | Phân rã được nghiệp vụ phức tạp |
| 6 | Testing, debugging, monitoring | Có quy trình xử lý bug hoàn chỉnh |
| 7 | System design | Trình bày được một hệ thống từ đầu đến cuối |
| 8 | Mock interview | Trả lời mạch lạc, có trade-off và ví dụ |

### Lịch học mỗi ngày

- 30 phút đọc lý thuyết.
- 45 phút code một case nhỏ.
- 30 phút viết test hoặc phân tích failure case.
- 15 phút tự trả lời phỏng vấn bằng lời nói.

### Đầu ra bắt buộc mỗi tuần

- Một file ghi chú khái niệm bằng ngôn ngữ của chính mình.
- Một đoạn code có thể chạy.
- Một test cho happy path.
- Hai test cho failure hoặc edge case.
- Một sơ đồ flow.
- Một câu trả lời phỏng vấn dài tối đa 3 phút.
- Một mục “nếu scale gấp 10 lần thì sao?”.

### Cách chấm điểm câu trả lời

Tự chấm từ 0 đến 2 điểm cho mỗi tiêu chí:

| Tiêu chí | 0 điểm | 1 điểm | 2 điểm |
|---|---|---|---|
| Làm rõ bài toán | Trả lời ngay | Có vài giả định | Hỏi đúng constraint |
| Tính đúng đắn | Nói chung chung | Có flow chính | Xử lý edge case và consistency |
| Failure handling | Không đề cập | Có retry | Có timeout, retry, recovery, monitoring |
| Security | Quên | Có auth | Có authorization, threat model, audit |
| Trade-off | Chỉ có một đáp án | Nêu được ưu nhược | Biết chọn theo context |
| Giao tiếp | Lan man | Tương đối rõ | Cấu trúc, ưu tiên, kết luận rõ |

Mục tiêu ban đầu: đạt ít nhất 9/12 điểm cho một case.

---

## 11. Checklist trước phỏng vấn

- Tôi có giải thích được transaction bằng ví dụ thực tế không?
- Tôi có phân biệt authentication và authorization không?
- Tôi có giải thích được idempotency không?
- Tôi có biết job thất bại xử lý thế nào không?
- Tôi có biết query chậm phải điều tra từ đâu không?
- Tôi có thể thiết kế API chống duplicate không?
- Tôi có thể nói về một bug thật mình từng xử lý không?
- Tôi có thể giải thích trade-off của giải pháp không?
- Tôi có project thể hiện concurrency, queue, testing và security không?
- Tôi có thể trình bày hệ thống trong 15–30 phút không?

### 20 câu hỏi mock interview cốt lõi

1. Transaction khác gì với lock?
2. Vì sao deadlock xảy ra và xử lý ra sao?
3. Khi nào dùng optimistic locking?
4. Làm sao chống tạo đơn trùng?
5. Vì sao không nên gửi email trực tiếp trong HTTP request?
6. Job chạy trùng có nguy hiểm không?
7. Cache invalidation nên xử lý thế nào?
8. API pagination cho dữ liệu lớn nên thiết kế ra sao?
9. Authentication khác authorization thế nào?
10. Làm sao chống IDOR?
11. Khi nào dùng Repository Pattern?
12. Khi nào modular monolith tốt hơn microservices?
13. Làm sao thiết kế payment provider abstraction?
14. Mock và integration test khác nhau thế nào?
15. Query chậm sẽ điều tra theo trình tự nào?
16. Migration có thể gây downtime không?
17. Nếu deploy lỗi thì rollback thế nào?
18. Log production cần có những context nào?
19. Nếu Redis down thì hệ thống phản ứng ra sao?
20. Nếu traffic tăng 10 lần, thành phần nào sẽ nghẽn trước?

Mỗi câu nên có: định nghĩa ngắn, ví dụ thực tế, failure case và trade-off.

---

## 12. Những câu trả lời cần tránh

### “Dùng microservices cho dễ scale”

Sai vì scale không chỉ là tách service. Cần phân tích traffic, bottleneck, database, cache, queue và khả năng vận hành.

### “Dùng Redis vì nhanh”

Sai nếu chưa xác định dữ liệu nào được cache, TTL bao lâu, invalidation ra sao và Redis down thì hệ thống thế nào.

### “Dùng transaction là an toàn”

Chưa đủ. Cần biết isolation, lock, thứ tự cập nhật và deadlock.

### “Dùng interface để code clean”

Interface chỉ có giá trị khi tạo boundary có ý nghĩa hoặc nhiều implementation thực tế.

### “Frontend disable button để chống double submit”

Đây chỉ là UX. Backend vẫn cần idempotency và unique constraint.

### “Test bằng tay là đủ”

Không đủ cho business rule quan trọng, regression và concurrency-sensitive flow.

---

## 🐘 PHP chuyên sâu cần ôn cho Senior Laravel

Laravel interview không chỉ kiểm tra API của framework. Người phỏng vấn muốn biết bạn có hiểu nền tảng mà framework đang chạy trên đó hay không.

### PHP runtime và memory

Cần hiểu:

- Request lifecycle của PHP-FPM.
- Worker process, `pm.max_children`, process recycling.
- Copy-on-write.
- Reference và value semantics.
- Garbage collection và circular reference.
- Object lifecycle.
- Opcode và OPcache.
- Memory leak trong long-running worker.
- Sự khác nhau giữa PHP-FPM và Octane.

### PHP language và type system

- Strict types.
- Union/intersection types.
- Nullable type.
- Variance của parameter và return type.
- Exception hierarchy.
- Closure, generator và iterator.
- Trait và composition.
- Attribute và reflection.
- Enum và value object.
- Serialization và backward compatibility.

### Câu hỏi sâu thường gặp

- Vì sao code chạy trong HTTP request nhưng lỗi khi chạy queue worker lâu ngày?
- `==` khác `===` như thế nào và tại sao nên tránh type juggling?
- Generator giúp giảm memory trong trường hợp nào?
- OPcache giúp gì và khi deploy cần invalidate ra sao?
- Vì sao static state gây khó khăn cho testing và long-running process?

### Bài tập PHP

1. Viết một CSV reader dùng generator và so sánh memory với `file()`.
2. Tạo một value object bất biến cho Money.
3. Viết exception hierarchy cho payment domain.
4. Tạo một queue worker giả lập chạy 10.000 jobs và theo dõi memory.
5. Dùng strict types và static analysis để phát hiện lỗi type trước runtime.

---

## 🟠 Laravel internals và khả năng giải thích framework

### Request lifecycle

Bạn cần trình bày được flow ở mức khái niệm:

```text
public/index.php
→ bootstrap application
→ service providers
→ HTTP kernel
→ middleware pipeline
→ router
→ controller/action
→ response middleware
→ terminate/send response
```

Không cần học thuộc từng dòng source code, nhưng phải biết mỗi tầng chịu trách nhiệm gì và lỗi nằm ở đâu khi request không đến controller.

### Các cơ chế Laravel nên hiểu bản chất

- Service container và binding.
- Singleton khác transient binding.
- Service provider: `register` và `boot`.
- Facade và giải quyết dependency phía sau facade.
- Middleware pipeline.
- Route model binding.
- Form Request authorization và validation.
- Eloquent relationship và eager loading.
- Dirty checking và persistence.
- Events, listeners và queued listeners.
- Job lifecycle, retry và failed job.
- Cache, lock và atomic operation.
- Scheduler và overlap prevention.
- Notification và channel failure.
- Config/cache route/view cache.

### Câu hỏi kiểm tra chiều sâu

- Vì sao xảy ra N+1 query và phát hiện bằng cách nào?
- `with()` khác `load()` ở thời điểm thực hiện query nào?
- Vì sao dispatch job trong transaction có thể đọc dữ liệu cũ?
- Khi nào nên dùng event, khi nào gọi service trực tiếp?
- Vì sao không nên gọi `env()` trực tiếp ngoài file config?
- Container resolve một dependency có interface bằng cách nào?

### Bài tập Laravel

1. Viết một feature hoàn chỉnh từ migration đến policy và feature test.
2. Tạo N+1 query có chủ đích, dùng query log để chứng minh và sửa bằng eager loading.
3. Viết custom validation rule và test các boundary case.
4. Tạo job có retry, timeout, backoff và failed handler.
5. Viết integration test cho transaction và unique constraint.

---

## 15. Production engineering và vận hành

Senior cần hiểu điều gì xảy ra sau khi merge code.

### Cần nắm

- Deployment strategy.
- Backward-compatible migration.
- Rollback application và rollback database.
- Feature flag.
- Health check và readiness check.
- Structured logging.
- Metrics: latency, error rate, throughput, saturation.
- Distributed tracing.
- Alert theo symptom thay vì chỉ theo log.
- Backup, restore và data retention.
- Incident response.

### Migration an toàn

Với bảng lớn, tránh migration gây lock dài trong giờ cao điểm. Quy trình an toàn thường là:

```text
Add nullable column
→ Deploy code ghi cả field cũ và mới
→ Backfill theo batch
→ Đọc field mới
→ Xóa dependency field cũ ở release sau
→ Xóa column khi chắc chắn an toàn
```

Không nên đổi tên hoặc xóa column ngay trong cùng release với code mới nếu còn instance cũ đang chạy.

### Incident case

> Sau khi deploy, tỷ lệ lỗi API tăng từ 0,2% lên 8%. Bạn làm gì?

Khung trả lời:

1. Xác nhận phạm vi và mức độ ảnh hưởng.
2. Kiểm tra deployment, error rate, latency và log theo request ID.
3. Dừng rollout hoặc rollback nếu nguyên nhân có liên quan rõ ràng.
4. Bảo vệ dữ liệu: tránh retry vô hạn hoặc ghi trùng.
5. Thông báo stakeholder với impact và thời gian cập nhật tiếp theo.
6. Sau khi phục hồi, viết incident timeline và action items.

Điểm quan trọng: rollback là biện pháp giảm impact, không phải root cause analysis.

---

## 16. System design chuyên sâu: các trục phải phân tích

Khi thiết kế hệ thống, luôn tách các trục sau thay vì chỉ vẽ server và database:

### Correctness

- Dữ liệu nào là source of truth?
- Invariant nào không được phá vỡ?
- Có cần transaction không?
- Có chấp nhận eventual consistency không?

### Availability

- Thành phần nào có thể down?
- Có graceful degradation không?
- Có retry storm không?
- Có single point of failure không?

### Performance

- Latency mục tiêu là p95 hay average?
- Read/write ratio là bao nhiêu?
- Bottleneck ở CPU, memory, database, network hay external API?

### Scalability

- Scale ngang hay scale dọc?
- Database có read replica không?
- Queue có partition hoặc nhiều worker không?
- Cache có tạo consistency issue không?

### Operability

- Làm sao biết hệ thống đang hỏng?
- Làm sao debug một request qua nhiều service?
- Làm sao deploy và rollback?
- Làm sao backfill hoặc sửa dữ liệu sai?

### Case: CSV import một triệu dòng

Không nên đọc toàn bộ file vào memory hoặc xử lý trong HTTP request. Một thiết kế tốt cần:

```text
Upload file
→ Lưu object storage
→ Tạo import record
→ Dispatch batch jobs
→ Stream/chunk từng phần
→ Validate và ghi failed rows
→ Cập nhật progress
→ Retry batch lỗi
→ Tạo report hoàn tất
```

Phải quyết định rõ duplicate được bỏ qua, cập nhật hay làm import thất bại toàn bộ.

---

## 17. Behavioral interview và câu chuyện kinh nghiệm

Senior không chỉ được đánh giá bằng kiến thức. Họ được đánh giá bằng cách chịu trách nhiệm và ra quyết định.

### Khung STAR+

```text
Situation: Bối cảnh và mức độ ảnh hưởng
Task: Trách nhiệm của bạn
Action: Bạn đã phân tích và hành động thế nào
Result: Kết quả đo được
Learning: Bạn thay đổi quy trình hoặc thiết kế gì sau đó
```

### Sáu câu chuyện nên chuẩn bị

1. Một bug production nghiêm trọng.
2. Một lần tối ưu query hoặc response time.
3. Một lần bất đồng trong code review.
4. Một lần phải làm rõ requirement mơ hồ.
5. Một lần release gặp sự cố.
6. Một lần bạn cải thiện quy trình hoặc chất lượng team.

Mỗi câu chuyện nên có số liệu nếu có: thời gian phản hồi, số request, số bản ghi, tỷ lệ lỗi, thời gian khắc phục hoặc số giờ tiết kiệm.

### Cách nói về thất bại

Không đổ lỗi cho đồng đội. Hãy nói:

- Điều gì đã xảy ra.
- Quyết định nào chưa tốt.
- Dấu hiệu cảnh báo nào đã bị bỏ qua.
- Bạn đã khắc phục ra sao.
- Quy trình nào được thay đổi để tránh lặp lại.

---

## 18. Câu trả lời mẫu có lập luận

### “Khi nào dùng cache?”

> Tôi dùng cache khi dữ liệu được đọc nhiều hơn ghi, việc tính toán hoặc truy vấn có chi phí đáng kể, và hệ thống chấp nhận được một mức stale data nhất định. Tôi xác định TTL, key, invalidation và behavior khi cache down trước khi triển khai. Cache không phải source of truth; database vẫn là nguồn dữ liệu chính. Với dữ liệu cần consistency tuyệt đối như số dư tài khoản, tôi không dùng cache để quyết định giao dịch.

### “Có nên dùng microservices không?”

> Tôi không quyết định chỉ dựa trên xu hướng. Tôi xem boundary domain, ownership của team, nhu cầu scale độc lập, yêu cầu deploy độc lập và năng lực vận hành. Nếu domain chưa ổn định hoặc team nhỏ, modular monolith thường giảm độ phức tạp. Microservices phù hợp khi lợi ích của việc tách service lớn hơn chi phí network, observability, deployment và eventual consistency.

### “Bạn xử lý duplicate request thế nào?”

> Tôi phân biệt duplicate ở UX và duplicate ở backend. Frontend có thể disable button để cải thiện trải nghiệm, nhưng backend phải dùng idempotency key, unique constraint và state transition có kiểm soát. Nếu thao tác gọi external provider, tôi lưu mapping giữa business operation và provider request để retry không tạo giao dịch mới.

### “Bạn debug query chậm thế nào?”

> Tôi bắt đầu bằng metric thực tế và query cụ thể, sau đó dùng slow query log hoặc profiler để xác định query. Tôi kiểm tra execution plan, cardinality, index, số dòng scan, sort và lock. Sau khi sửa, tôi benchmark lại trên dữ liệu gần production và thêm test hoặc monitoring để tránh regression. Tôi không thêm index mù vì index cũng có chi phí ghi và storage.

---

## 19. Capstone 30 ngày

Chọn một hệ thống Order hoặc Task Management và triển khai theo bốn sprint.

### Sprint 1: Correctness

- Requirement và state machine.
- Schema và constraint.
- API happy path.
- Transaction.
- Feature test.

### Sprint 2: Reliability

- Queue.
- Retry và timeout.
- Idempotency.
- Failed jobs.
- Audit log.

### Sprint 3: Security và performance

- Policy và tenant isolation.
- Rate limit.
- Index và query profiling.
- Cache có lý do rõ ràng.
- Input và file security.

### Sprint 4: Production readiness

- Docker compose.
- Health check.
- Structured log.
- Metrics cơ bản.
- Migration/rollback plan.
- README và system design document.
- Mock interview 30 phút.

### Definition of Done

- Có thể chạy từ README trên máy mới.
- Có test cho happy path, duplicate, unauthorized và failure.
- Có sơ đồ kiến trúc.
- Có quyết định kỹ thuật và trade-off.
- Có hướng dẫn tạo lỗi để chứng minh test.
- Có kế hoạch scale và vận hành.

---

## 🤖 21. AI engineering trong web system

AI không nên được trình bày như một chatbot gắn thêm vào hệ thống. Trong phỏng vấn, hãy chứng minh bạn biết biến AI thành một capability có kiểm soát trong business flow.

### Các lớp cần phân tích

```text
Business problem
→ Data quality
→ Model/provider
→ Prompt/context
→ Tool/action
→ Guardrail
→ Evaluation
→ Cost/latency
→ Observability
```

### Các use case thực tế

- Tóm tắt ticket và lịch sử trao đổi.
- Phân loại feedback và gán priority.
- Sinh draft trả lời customer service.
- Tìm kiếm knowledge base bằng semantic search.
- Trích xuất dữ liệu từ PDF/CSV/email.
- Phát hiện duplicate task hoặc duplicate report.
- Sinh SQL nhưng phải chạy qua policy và read-only boundary.
- Phân tích log và gợi ý root cause.

### RAG cần hiểu ở mức hệ thống

```text
Documents
→ Clean/normalize
→ Chunk theo ngữ nghĩa
→ Embedding
→ Vector store
→ Retrieval/filter by permission
→ Reranking
→ Prompt assembly
→ LLM answer
→ Citation/evaluation
```

Các câu hỏi quan trọng:

- Chunk theo độ dài cố định hay theo heading/business unit?
- Làm sao không trả tài liệu mà user không có quyền xem?
- Khi tài liệu thay đổi, embedding cũ xử lý thế nào?
- Làm sao đo retrieval có tìm đúng context không?
- Nếu model hallucinate thì hệ thống fail safe ra sao?
- Chi phí và latency được kiểm soát thế nào?

### Tool calling và AI action

LLM không nên có quyền gọi database hoặc mutation tùy ý. Hãy tạo tool có contract rõ:

```php
final class CreateTaskTool
{
    public function __invoke(CreateTaskInput $input, Actor $actor): ToolResult
    {
        // Validate input, authorize actor, execute use case,
        // return structured result.
    }
}
```

Mỗi tool cần có:

- Schema input rõ ràng.
- Authorization.
- Idempotency.
- Giới hạn phạm vi dữ liệu.
- Audit log.
- Confirmation cho thao tác nguy hiểm.
- Structured output thay vì text tự do.

### AI evaluation

Không thể chỉ nói “đã test bằng cách hỏi vài câu”. Cần có dataset đánh giá:

| Tiêu chí | Câu hỏi cần trả lời |
|---|---|
| Correctness | Câu trả lời có đúng nghiệp vụ không? |
| Groundedness | Có dựa đúng tài liệu/context không? |
| Permission | Có lộ dữ liệu ngoài quyền không? |
| Consistency | Cùng input có kết quả quá khác nhau không? |
| Latency | p95 có đạt mục tiêu không? |
| Cost | Chi phí mỗi request và mỗi user là bao nhiêu? |
| Safety | Prompt injection và dữ liệu độc hại được xử lý thế nào? |

### AI case: trợ lý quản lý task

> User hỏi: “Task nào sắp trễ và tôi cần ưu tiên gì hôm nay?”

Thiết kế tốt:

1. Lấy user identity từ session, không tin `user_id` do model tự sinh.
2. Query task bằng SQL có policy/tenant scope.
3. Tính deadline, severity và dependency bằng business service.
4. Chỉ đưa dữ liệu đã được phép vào context.
5. LLM diễn giải kết quả, không tự quyết định dữ liệu nguồn.
6. Trả link task và lý do ưu tiên.
7. Log prompt metadata, latency, token usage và feedback.

Nguyên tắc: **AI nên giải thích và hỗ trợ quyết định; business rule quan trọng vẫn phải nằm trong code có thể kiểm thử.**

---

## 🧩 22. Project case thực tế xuyên suốt

Phần này là trung tâm của tài liệu. Khi luyện phỏng vấn, không học từng công nghệ tách rời; hãy dùng các project sau để liên kết database, business logic, AI và vận hành.

### Case A — Order và payment platform

#### Business rules

- Một order có nhiều item.
- Giá tại thời điểm mua phải được snapshot.
- Không được bán vượt tồn kho.
- Một payment intent chỉ tạo một lần theo idempotency key.
- Payment webhook có thể đến trễ, trùng hoặc sai thứ tự.
- Không tự động hoàn tiền nếu chưa có policy rõ.

#### Database model

```text
users
orders
order_items
products
inventory_movements
payment_intents
payment_events
refunds
outbox_messages
```

Các constraint nên thảo luận:

- `orders.order_no` unique.
- `payment_intents.idempotency_key` unique theo merchant/account.
- `order_items(order_id, product_id)` tùy business rule.
- Số lượng và tiền không âm.
- Foreign key và index theo access pattern.

#### Câu hỏi phỏng vấn

- Nếu webhook `paid` đến trước response của API thì sao?
- Nếu payment provider retry webhook 5 lần thì sao?
- Nếu trừ kho thành công nhưng gửi email thất bại thì sao?
- Nếu hai sản phẩm cùng update một inventory aggregate thì lock thế nào?

#### Giá trị AI có thể thêm

- Phát hiện order bất thường.
- Tóm tắt lý do refund.
- Gợi ý sản phẩm nhưng không can thiệp giá và tồn kho.
- Phân loại ticket thanh toán.

### Case B — CSV import và data quality platform

#### Business rules

- Import phải có một identity rõ ràng.
- File lớn không xử lý trong HTTP request.
- Một dòng lỗi không nhất thiết làm hỏng toàn bộ file.
- Retry batch không được tạo duplicate.
- User chỉ xem import của tenant mình.

#### Database model

```text
imports
import_batches
import_rows
import_errors
import_summaries
```

Nên lưu `source_row_number`, `row_hash`, `batch_id`, trạng thái và error code để có thể giải thích chính xác dòng nào lỗi.

#### Câu hỏi phỏng vấn

- Khi nào commit từng batch, khi nào commit toàn bộ?
- Làm sao resume import bị dừng ở batch 37?
- Làm sao xử lý file được upload hai lần?
- Có nên lưu toàn bộ raw row không?

#### Giá trị AI có thể thêm

- Gợi ý mapping cột nguồn vào schema đích.
- Phát hiện dữ liệu bất thường.
- Giải thích lỗi validation bằng ngôn ngữ tự nhiên.
- Sinh data quality report, nhưng kết quả cuối vẫn dựa trên validator xác định.

### Case C — Knowledge base và AI search

#### Business rules

- Tài liệu có version và trạng thái publish.
- User chỉ tìm thấy tài liệu mình được phép xem.
- Tài liệu bị thu hồi không được trả về từ index.
- Kết quả phải trích dẫn nguồn.
- Khi không đủ evidence, AI phải nói không biết.

#### Database model

```text
documents
document_versions
document_permissions
chunks
embeddings
retrieval_logs
ai_feedback
```

Metadata permission phải đi cùng vector/chunk hoặc được filter trước khi context đưa vào model. Không được retrieval toàn bộ rồi mới hy vọng model tự bỏ qua dữ liệu nhạy cảm.

#### Câu hỏi phỏng vấn

- Làm sao re-index khi tài liệu đổi?
- Làm sao đánh giá search tốt hay xấu?
- Khi vector database down thì fallback thế nào?
- Làm sao chống prompt injection trong tài liệu?
- Làm sao audit câu trả lời AI?

### Case D — Monitoring và incident assistant

#### Business rules

- Chỉ cảnh báo lỗi có action rõ ràng.
- Gom các lỗi trùng trong một khoảng thời gian.
- Không gửi hàng nghìn notification cho cùng một incident.
- Log phải che secret và dữ liệu nhạy cảm.

#### Giá trị AI

- Gom nhóm log tương tự.
- Tóm tắt timeline incident.
- Đề xuất query điều tra.
- So sánh với incident lịch sử.
- Tạo draft postmortem.

AI không được tự động restart production hoặc sửa dữ liệu nếu chưa có approval và guardrail riêng.

### Template phân tích mọi project

```text
1. Actor và use case
2. Business invariant
3. State machine
4. Data model và constraint
5. Write path
6. Read path
7. Failure path
8. Concurrency
9. Authorization/tenant isolation
10. Queue/cache/external service
11. AI opportunity và AI boundary
12. Test strategy
13. Observability
14. Migration/rollback
15. Scale và trade-off
```

---

## 🌐 23. Biến tài liệu thành trang HTML trên Git

Hoàn toàn ổn. Markdown hiện tại rất phù hợp để đưa lên Git và render thành trang tài liệu.

### Lựa chọn đề xuất

| Lựa chọn | Phù hợp khi | Ưu điểm |
|---|---|---|
| GitHub Pages + Jekyll | Muốn đơn giản, ít cấu hình | Native với GitHub |
| MkDocs Material | Muốn handbook có search, navigation, dark mode | Nhanh, đẹp, phù hợp tài liệu kỹ thuật |
| Docusaurus | Muốn site tài liệu lớn, versioning, React | Mạnh và mở rộng tốt |
| Mintlify | Muốn giao diện docs hiện đại, deploy nhanh | UX tốt, cấu hình đơn giản |
| Next.js + MDX | Muốn kiểm soát UI/SEO tuyệt đối | Linh hoạt nhất nhưng cần nhiều code |

### Khuyến nghị cho tài liệu này

Chọn **MkDocs Material** nếu mục tiêu là nhanh chóng biến handbook thành một website đọc tốt:

- Markdown làm source of truth.
- Navigation theo domain.
- Search toàn văn.
- Dark mode.
- Code highlight.
- Admonition như note/warning/tip.
- Mermaid diagram.
- Table of contents tự động.
- GitHub Pages hoặc Cloudflare Pages.

### Cấu trúc repository đề xuất

```text
web-engineering-handbook/
├── docs/
│   ├── index.md
│   ├── 00-roadmap.md
│   ├── 01-thinking-framework.md
│   ├── 02-database-concurrency.md
│   ├── 03-business-logic-api.md
│   ├── 04-queue-cache-reliability.md
│   ├── 05-laravel-internals.md
│   ├── 06-security.md
│   ├── 07-testing-debugging.md
│   ├── 08-system-design.md
│   ├── 09-ai-engineering.md
│   ├── 10-project-cases/
│   │   ├── order-payment.md
│   │   ├── csv-import.md
│   │   ├── knowledge-ai-search.md
│   │   └── monitoring-assistant.md
│   └── assets/
├── mkdocs.yml
├── requirements.txt
├── README.md
└── CONTRIBUTING.md
```

### Quy tắc tổ chức nội dung

- Một file tập trung một năng lực.
- Case project là nơi kết nối nhiều năng lực.
- Mỗi bài có `Problem → Model → Flow → Failure → Test → Trade-off`.
- Code sample phải chạy được hoặc ghi rõ pseudocode.
- Không biến AI thành phần quảng cáo; phải nêu permission, evaluation và cost.
- Tài liệu có version và changelog.

### Kết luận về Git Pages

Đưa tài liệu lên Git là hướng rất tốt vì:

- Có lịch sử thay đổi.
- Có thể review bằng pull request.
- Có thể chia nhỏ bài viết.
- Có thể tự động build HTML.
- Có thể dùng làm portfolio khi phỏng vấn.
- Dễ liên kết với repository code thực hành.

Điểm cần lưu ý: Markdown đơn lẻ đã đọc được trên GitHub, nhưng để có trải nghiệm như một website tài liệu hoàn chỉnh thì nên dùng MkDocs Material hoặc Docusaurus thay vì chỉ dựa vào giao diện mặc định của GitHub.

---

## ✅ 24. Kết luận

Mục tiêu không phải là biết thật nhiều framework. Mục tiêu là chuyển từ:

```text
Biết dùng Laravel
```

sang:

```text
Biết bảo vệ tính đúng đắn của hệ thống
khi có lỗi, đồng thời, tải lớn và người dùng thao tác sai
```

Thứ tự ưu tiên phù hợp:

```text
Database/concurrency
→ API/idempotency
→ Queue/cache/retry
→ Security
→ Testing/debugging
→ Architecture/system design
→ TypeScript/React nâng cao
```

Đây là nền tảng giúp một lập trình viên PHP/Laravel tạo khác biệt rõ ràng trong phỏng vấn Senior Backend hoặc Full-stack.


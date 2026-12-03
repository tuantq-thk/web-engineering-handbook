# 🟠 Laravel: bản đồ các cơ chế

Đây là index của cụm bài Laravel. Mỗi bài tập trung vào một cơ chế,
đi từ mental model đến sample, failure mode, verification và tips production.

## Request path tổng quát

```text
entry point → container/bootstrap → providers → middleware
→ router/binding → Form Request → use case/model
→ database/external service → response → queued side effect
```

Đừng học các cơ chế như danh sách API rời rạc. Khi debug một feature, luôn truy
theo bốn câu hỏi: dependency được resolve ở đâu, quyền được kiểm tra ở đâu,
transaction kết thúc lúc nào, và side effect có thể chạy lại không.

## Lộ trình đọc

| # | Bài | Câu hỏi trung tâm |
|---|---|---|
| — | [Best practices](laravel-internals/00-best-practices.md) | Chọn Laravel practice đúng theo boundary, driver và failure thế nào? |
| 0 | [Version baseline](laravel-internals/00-version-baseline.md) | Sample này áp dụng cho runtime/version nào? |
| 1 | [Mental model](laravel-internals/01-mental-model.md) | Laravel composition graph hoạt động thế nào? |
| 2 | [Container & binding](laravel-internals/03-container-binding.md) | Object được tạo và thay thế ra sao? |
| 3 | [Service providers](laravel-internals/04-service-providers.md) | `register` và `boot` khác nhau ở đâu? |
| 4 | [Request lifecycle](laravel-internals/02-request-lifecycle.md) | Một request đi qua những boundary nào? |
| 5 | [Facades](laravel-internals/05-facades.md) | Static-looking call resolve dependency nào? |
| 6 | [Middleware pipeline](laravel-internals/06-middleware.md) | Thứ tự và boundary của middleware là gì? |
| 7 | [Route model binding](laravel-internals/07-route-binding.md) | Resolve model có đồng nghĩa authorize không? |
| 8 | [Form Requests](laravel-internals/08-form-requests.md) | Authorization và validation nên đặt ở đâu? |
| 9 | [Relationships & eager loading](laravel-internals/09-eloquent-relationships.md) | Làm sao tránh N+1 và query thừa? |
| 10 | [Dirty checking](laravel-internals/10-dirty-persistence.md) | Model biết gì về thay đổi và persistence? |
| 11 | [Events & listeners](laravel-internals/11-events-listeners.md) | Side effect chạy khi nào và có retry không? |
| 12 | [Jobs](laravel-internals/12-jobs-retry.md) | Retry, timeout và failed job vận hành ra sao? |
| 13 | [Cache & locks](laravel-internals/13-cache-locks.md) | Cache/lock bảo vệ được điều gì? |
| 14 | [Scheduler](laravel-internals/14-scheduler.md) | Làm sao chống overlap và chạy lại an toàn? |
| 15 | [Notifications](laravel-internals/15-notifications.md) | Channel failure và delivery status xử lý thế nào? |
| 16 | [Application caches](laravel-internals/16-application-caches.md) | Config, route, view cache ảnh hưởng deploy ra sao? |
| 17 | [Runtime](laravel-internals/18-runtime.md) | FPM, worker và Octane khác nhau thế nào? |
| 18 | [Transactions](laravel-internals/19-transactions.md) | DB commit và external side effect liên hệ ra sao? |
| 19 | [Exceptions](laravel-internals/20-exceptions.md) | Failure nào retry, render, report hay fail? |
| 20 | [Verification lab](laravel-internals/17-verification-lab.md) | Làm sao chứng minh các claim bằng test? |
| 21 | [Runnable labs](laravel-internals/21-labs.md) | Làm sao tái hiện và chứng minh behavior? |
| 22 | [Auth boundaries](laravel-internals/22-auth-and-boundaries.md) | Principal, tenant, policy và representation liên hệ ra sao? |
| 23 | [API contracts & HTTP state](laravel-internals/23-api-contracts-http-state.md) | JSON, session, cookie, redirect và stream là contract gì? |
| 24 | [Advanced database](laravel-internals/24-advanced-database.md) | Connection, replica, raw SQL và migration rollout chọn thế nào? |
| 25 | [External resilience](laravel-internals/25-external-resilience-webhooks.md) | Timeout, retry, webhook và reconciliation ra sao? |
| 26 | [Search/index consistency](laravel-internals/26-search-indexing.md) | Projection stale nhưng không leak quyền thế nào? |
| 27 | [Operations/performance/release](laravel-internals/27-operations-performance-deployment.md) | Đo, deploy và rollback bằng evidence nào? |
| 28 | [Queue orchestration/observers](laravel-internals/28-queue-orchestration-observers.md) | Workflow state và lifecycle hook khác nhau thế nào? |
| 29 | [Extensibility/packages](laravel-internals/29-extensibility-packages.md) | Public seam và compatibility contract nằm ở đâu? |
| 30 | [Storage/mail/realtime](laravel-internals/30-storage-mail-realtime.md) | Bytes, delivery và broadcast failure xử lý thế nào? |
| 31 | [Data lifecycle/upgrades](laravel-internals/31-data-lifecycle-upgrade.md) | Retention, pruning và rolling compatibility ra sao? |
| 32 | [PHP foundation](laravel-internals/32-php-foundation.md) | Composer, type, reflection và serialization hỗ trợ framework thế nào? |
| 33 | [First-party package map](laravel-internals/33-first-party-package-map.md) | Package mở rộng capability nhưng boundary nào vẫn thuộc app? |
| 34 | [Runtime helpers & diagnostics](laravel-internals/34-runtime-helpers-diagnostics.md) | Helper, context và telemetry thay đổi failure model thế nào? |
| 35 | [Multi-tenancy & isolation](laravel-internals/35-multi-tenancy-isolation.md) | Tenant context và defense-in-depth chống cross-tenant ra sao? |
| 36 | [Reliable workflows & outbox](laravel-internals/36-reliable-workflows-outbox.md) | Idempotency, outbox, inbox và compensation bảo vệ side effect thế nào? |
| 37 | [Security threat modeling](laravel-internals/37-security-threat-modeling.md) | Control nào thật sự chặn abuse và chứng minh bằng negative test? |
| 38 | [Bootstrap, tooling & frontend](laravel-internals/38-bootstrap-tooling-frontend.md) | Composition root và tool boundary ảnh hưởng proof ra sao? |

## Vì sao thứ tự này?

Container là nơi object được compose; provider đăng ký composition; lifecycle dùng
composition đó để xử lý request. Facade chỉ là một cửa vào container. Sau đó mới
đến các boundary HTTP (middleware, binding, Form Request), persistence (Eloquent,
dirty state), rồi side effect (event, job, cache, scheduler, notification). Cuối
cùng verification kiểm tra toàn bộ flow.

Mỗi bài giữ cùng bố cục:

```text
Bản chất → Flow nội bộ → API tối giản → Ưu/nhược điểm
→ Case thực tế → Tips/tricks → Test/evidence
```

## Cách dùng cụm bài

1. Chọn một feature như order, task hoặc CSV import.
2. Đọc mental model và lifecycle để xác định boundary.
3. Đọc đúng bài cơ chế mà feature dùng.
4. Viết failure case trước khi thêm abstraction.
5. Chạy verification lab và ghi lại evidence.

Các bài này không thay thế [Database & concurrency](04-database-concurrency.md),
[Queue & cache reliability](06-queue-cache-reliability.md) hay [Security](07-security.md);
chúng giải thích Laravel thực thi các boundary đó như thế nào.

## Coverage so với `ref/`

| Nhóm trong ref | Trạng thái trong handbook |
|---|---|
| Topics 01–04: PHP/runtime/container/routing | core articles 01–08 + runtime + PHP foundation |
| Topics 05–10: Eloquent, app systems, architecture, ops, testing, reliability | core articles + transactions/jobs/operations |
| Topics 11–18: API/auth/tenant/realtime/storage/HTTP/cache | articles 22, 23, 30 và các bài security/cache |
| Topics 19–21: packages/deploy/tooling | articles 27, 29, 31; tooling và local feedback loop là track hỗ trợ |
| Topics 22–24: search/resilience/representation | articles 25, 26, 23 |
| Topics 26–31: advanced DB/config/performance/data lifecycle/upgrade/security | articles 24, 27, 31 và security track |
| Topics 25–27: first-party auth/frontend, advanced DB, config/secrets | articles 22–24, 27, 29, 33 |
| Topics 32–34: bootstrap/starter kits/orchestration/observers | articles 18, 28, 29, 34 |
| Tenant isolation, reliable workflows, threat modeling, local/bootstrap tooling | articles 35–38; các bài này là cross-cutting application boundary |
| First-party packages: Cashier, Reverb, Pulse, Telescope, AI SDK, MCP | package map + extension track; không trộn implementation detail vào core internals |

## Quality gate cho từng bài

Một bài được xem là đủ chất lượng khi trả lời được cả sáu lớp sau, không chỉ liệt kê
API:

1. **Bản chất**: abstraction bảo vệ invariant nào, và không bảo vệ invariant nào?
2. **Flow**: input đi qua boundary nào; state nào được tạo, commit, queue hoặc render?
3. **API tối giản**: một snippet nhỏ có thể đọc độc lập, kèm version/driver assumption.
4. **Failure model**: retry, timeout, duplicate, stale state, partial success hoặc
   security boundary được xử lý ra sao?
5. **Case thực tế**: một tình huống production có trade-off và cách chọn rõ ràng.
6. **Evidence**: test, query/HTTP assertion, log/metric hoặc runtime check chứng minh
   claim; phân biệt framework guarantee với application policy.

Link trong mục “Tham khảo chuẩn” trỏ tới tài liệu first-party Laravel/PHP tương ứng.
Các link này là điểm bắt đầu để tra contract; chúng không thay thế việc kiểm tra
`composer.lock`, PHP version, driver và package version của project thật.

Nguồn `ref/api-catalog` ghi baseline Laravel 13.44.1 (29-11-2026). Khi áp dụng
sample, đối chiếu `composer.lock`, PHP version và driver thật; bài viết phân biệt
framework guarantee, application policy và runtime proof.

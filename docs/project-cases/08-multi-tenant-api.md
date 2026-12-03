# 🏢 Project case: Multi-tenant API

Case này luyện tenant isolation, authorization, noisy neighbor và schema evolution.
Kết hợp [Security](../07-security.md), [Business logic & API](../05-business-logic-api.md)
và [Production engineering](../09-production-engineering.md).

## Tenant model

Actor có identity, tenant membership, role và có thể có scope theo resource.
Mọi query/read/write phải mang tenant scope từ server-side context; không nhận
tenant id từ body/query rồi tin thẳng.

Ba chiến lược storage:

| Strategy | Ưu điểm | Chi phí/rủi ro |
|---|---|---|
| shared tables + tenant_id | rẻ, dễ scale ban đầu | cần guardrail chống leak |
| schema per tenant | isolation tốt hơn | migration/provision phức tạp |
| database per tenant | isolation mạnh | vận hành và connection cost cao |

Chọn theo compliance, tenant size, noisy-neighbor risk và năng lực vận hành.

## Invariant và boundary

- Không đọc/ghi resource khác tenant dù id trùng.
- Role policy được kiểm tra ở use case, không chỉ UI.
- Cache, search index, file path và background job đều chứa tenant scope.
- Export/report không vượt quyền và có audit.
- Một tenant noisy không chiếm hết DB pool, queue và rate limit.

## Flow và failure

Resolve identity → membership/role → tenant scope → resource policy → use case →
transaction/outbox. Queue payload phải chứa tenant id đã được server xác định và
worker re-check resource ownership; không tin payload cũ sau khi membership bị revoke.

Rate limit có thể theo tenant và actor; connection pool/queue quota cần bảo vệ
system-wide. Khi tenant provision lỗi, trạng thái phải retryable và không cấp
quyền một phần.

## Test matrix

- cùng resource id giữa hai tenant: không leak;
- tenant member bị revoke giữa request/job: action bị từ chối;
- cache key thiếu tenant: test negative bắt được;
- export lớn của một tenant: tenant khác vẫn có latency budget;
- migration thêm column/index: code cũ và mới chạy song song;
- support operator cross-tenant: permission, reason và audit bắt buộc.

## Trade-off

Shared table cần code review, default scope và database constraint/process guardrail
nghiêm hơn. Tách database giảm blast radius nhưng khiến cross-tenant reporting,
migration và observability khó hơn. Không gọi isolation là “đã xong” nếu chỉ có
middleware mà background job và cache chưa có cùng boundary.

## API contract và implementation boundary

```text
GET  /api/v1/tenants/{tenant}/projects
POST /api/v1/projects
GET  /api/v1/projects/{project}
POST /api/v1/exports
```

Server resolve actor → membership → tenant context; route parameter chỉ là candidate để kiểm tra,
không phải authority. Form Request validate; Policy/use case authorize; repository/query luôn có
tenant scope; Resource không expose cross-tenant relation. Job/export/cache key đều mang tenant
context và re-check membership khi chạy.

## Noisy neighbor và quota

Tách quota theo tenant/actor cho request, export rows, storage, queue concurrency và DB workload.
Tenant lớn không được chiếm hết shared pool; dùng priority/weighted queue, per-tenant rate limit,
chunk export và circuit/load-shedding khi quota vượt. Theo dõi top tenant theo CPU, lock wait,
queue age, storage và error rate.

## Provisioning, deletion và lifecycle

Provision tenant cần state machine `pending → provisioning → active` hoặc `failed/retryable`; không
cấp quyền một phần khi schema/seed/index chưa sẵn sàng. Deletion cần retention/legal hold, revoke
token, stop job, purge/cache/object policy và audit. Tenant suspend phải ảnh hưởng command, export,
webhook và worker, không chỉ middleware HTTP.

## Definition of done

Cần có tenant isolation integration test, cache/job/export negative test, support-operator audit,
quota/load test với noisy tenant, migration compatibility, provisioning retry và deletion/recovery
runbook. “Có `tenant_id` trong bảng” chưa đủ nếu một access path không enforce scope.

## Hard mode và rollout

Khi tenant lớn chiếm DB pool, rate limit riêng chưa đủ: cần budget connection,
queue concurrency, export rows và lock time. Khi chuyển shared table sang schema
per-tenant, dùng dual-compatible repository, backfill/checksum và canary một tenant;
không đổi isolation strategy trong một migration không rollback được.

Tenant suspend/revoke phải kiểm tra HTTP, queue, webhook, signed URL, cache và
search. Dashboard cần top tenant theo CPU, lock wait, storage, queue age và denied
requests để operator thấy blast radius trước khi toàn hệ thống suy giảm.

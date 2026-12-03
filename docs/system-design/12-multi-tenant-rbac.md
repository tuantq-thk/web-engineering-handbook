# System design: phân quyền multi-tenant

## 1. Functional requirements, scope và NFR

### Functional scope

Users belong to tenants/workspaces with roles/permissions; HTTP, job, console, export, cache, file và search đều phải isolate tenant.

### NFR và estimation

| Thông số | Giả định | Ý nghĩa |
|---|---:|---|
| Tenants | 1M | Membership/index/cache cardinality |
| Tenant shape | có hot enterprise tenant | Phải chống noisy neighbor |
| Isolation | zero cross-tenant read/write | Sai một record là security incident |
| Authorization | strong/current | Role revoke phải có hiệu lực theo policy |
| Offboarding | auditable | Xóa/disable phải truy vết và retry-safe |

## 2. Model

```text
tenants(id, status, plan)
users(id)
memberships(tenant_id, user_id, role, UNIQUE)
roles/permissions or policy mappings
projects(id, tenant_id, ...)
audit_events(id, tenant_id, actor_id, action, target, metadata)
```

Every tenant-owned table has non-null tenant_id; composite unique/FK prevents cross-tenant relation. Index `(tenant_id, common_filter, created_at)`.

### Vai trò từng model

| Model | Dùng để làm gì | Boundary cần giữ |
|---|---|---|
| `tenants` | Root context, plan và lifecycle/offboarding | active/suspended/deleting |
| `memberships` | User thuộc tenant và role nào | unique `(tenant_id,user_id)` |
| `roles/permissions` | Policy vocabulary | invalidate cache khi đổi role |
| Tenant-owned tables | Resource business của tenant | non-null `tenant_id`, scoped FK/index |
| `audit_events` | Evidence cho action/security/offboarding | append-only, tenant + actor + target |

## 3. Flow/API

Resolve trusted host/route → authenticate → membership/role → scoped query → policy → use case → representation. Never accept tenant_id/role from body as authority.

```mermaid
flowchart LR
    R[Request / job] --> T[Resolve trusted tenant]
    T --> A[Authenticate actor]
    A --> M[Load membership]
    M --> P[Policy / permission]
    P --> S[Scoped query tenant_id]
    S --> U[Use case + audit]
    U --> O[Response / job side effect]
    P -. deny .-> F[403/404 fail closed]
```

```php
$project = Project::query()->whereBelongsTo($tenant)->findOrFail($id);
Gate::authorize('update', $project);
$project->update($request->safe()->all());
```

## 4. Failure/concurrency/security

Global scope is guardrail, not security: raw query/bulk/export/cache/file/search bypass candidates. Tenant context scoped/clear finally; queue payload tenant ID then re-resolve. Role change should invalidate session/cache/token ability by policy.

Test user A access B, parent/child mismatch, host spoof/proxy headers, job after membership revoke, cache key collision, signed file URL, search filter omission, concurrent role update and offboarding.

## 5. Scaling

Shared schema cheapest but highest scope risk/noisy neighbor. Database/schema per tenant improves blast radius but complicates routing/migration/pool. Hybrid placement for enterprise; don't choose isolation model by tenant count alone.

## 6. Testing

Test user A access B, parent/child mismatch, host spoof/proxy headers, job after membership revoke, cache key collision, signed file URL, search filter omission, concurrent role update và offboarding.

## 7. Monitoring

Theo dõi cross-tenant deny spikes, missing tenant context, scope bypass audit, membership cache age, hot tenant, noisy-neighbor resource và audit write failure.

## 8. Trade-offs

Shared schema rẻ và dễ migrate nhưng scope risk/noisy-neighbor cao. Database/schema per tenant tăng isolation nhưng phức tạp routing, migration và connection pool. Hybrid chỉ nên xuất hiện khi compliance, blast radius hoặc noisy-neighbor evidence yêu cầu.

## 9. Interview walkthrough và authorization pipeline

Đây là pipeline bắt buộc cho mọi request, job và export:

```text
resolve tenant → authenticate actor → load membership
→ authorize action → scoped query → execute use case → audit
```

Tenant context không nên là mutable global sống lâu trong worker. Queue chỉ chứa tenant ID; worker resolve lại tenant và membership/policy tại thời điểm thực thi để role revoke có hiệu lực.

```php
final class UpdateProject
{
    public function handle(Tenant $tenant, User $actor, int $id, array $input): Project
    {
        $project = Project::query()
            ->where('tenant_id', $tenant->id)
            ->whereKey($id)
            ->firstOrFail();
        Gate::forUser($actor)->authorize('update', $project);
        $project->update($input);
        Audit::record($tenant, $actor, 'project.updated', $project->id);
        return $project->refresh();
    }
}
```

Global scope chỉ là guardrail; phải review raw SQL, `find($id)`, bulk update, cache, object storage, search index, notification và export. Cache key tối thiểu chứa tenant và permission dimension; signed URL phải bind object ownership và expiry.

## 10. Test oracle và vận hành

### Test oracle

- User A đọc/sửa resource tenant B: bị deny, không leak ID/existence ngoài policy.
- Parent/child mismatch: không thể ghép project tenant A với task tenant B.
- Job sau role revoke: re-authorize tại thời điểm chạy.
- Cache/search/export/file URL: mọi key và query đều có tenant boundary.
- Offboarding: cleanup/audit retry-safe, không xóa nhầm tenant khác.

### Vận hành

Theo dõi:

- Cross-tenant deny spikes và missing tenant context.
- Scope bypass audit và audit write failure.
- Membership cache age.
- Hot tenant và noisy-neighbor resource.

Chỉ chọn database-per-tenant/hybrid khi compliance, blast radius hoặc noisy-neighbor evidence yêu cầu.

## 11. Laravel implementation

Pipeline Laravel nên tách như sau:

- Middleware resolve tenant từ trusted host/route.
- Bind `Tenant` vào request context và clear sau request/job.
- Policy/Gate quyết định action.
- Form Request validate input.
- Query scope tenant rõ ràng.
- Global scope chỉ là defense-in-depth.

```php
public function authorize(): bool
{
    return $this->user()->can('update', $this->route('project'));
}

public function rules(): array
{
    return ['name' => ['required', 'string', 'max:120']];
}
```

Queue payload chỉ chứa `tenant_id`/resource ID.

- Job re-resolve tenant và authorization trước khi chạy.
- Test `assertForbidden`/`assertNotFound` cho tenant B.
- Test cache key tenant prefix, signed URL và raw query bypass.
- Test queue sau role revoke.
- Horizon có thể tách/tag queue theo tenant để quan sát noisy neighbor.

## 12. Hardcore production cases

| Tình huống | Cách xử lý |
|---|---|
| Enterprise tenant chiếm hết DB pool | Quota/concurrency per tenant, isolate queue/read model hoặc placement riêng |
| Host header bị spoof qua proxy | Trust proxy đúng, resolve tenant từ allowlisted host/token |
| Role revoke khi job đang chạy | Re-authorize lúc execution; resource mutation vẫn có tenant constraint |
| Cache key thiếu tenant | Prefix tenant + permission dimension; test collision |
| Export lớn chứa dữ liệu nhạy cảm | Async export, policy trước query, object private, signed URL ngắn |
| Offboarding chạy hai lần | State machine + tombstone/audit, cleanup idempotent |

Global scope chỉ là defense-in-depth; raw query, `DB::table`, cache, file, search và queue đều phải nằm trong isolation review.

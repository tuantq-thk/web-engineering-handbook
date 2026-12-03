# 🔒 Database security, privacy & tenant isolation

Database là nơi dữ liệu tập trung nhất, nên một lỗi query, credential hoặc backup có
thể làm lộ toàn bộ tenant. Bảo mật database không chỉ là chống SQL injection; cần
kiểm soát identity, row scope, secret, backup, replica, export và lifecycle.

## 1. Threat model và data classification

Phân loại trước khi chọn storage/access:

| Class | Ví dụ | Kiểm soát tối thiểu |
|---|---|---|
| Public | catalog công khai | integrity, availability |
| Internal | task, operational metadata | tenant/auth scope |
| Confidential | email, contract, source code | encryption, audit, retention |
| Restricted | payment/health/identity | least privilege, masking, strict export |
| Secret | password, token, private key | hash/secret manager, không lưu plaintext |

Threat model cần xét:

- query thiếu tenant predicate;
- IDOR qua numeric/public identifier;
- support/operator cross-tenant access;
- SQL injection hoặc unsafe dynamic sort/filter;
- backup, replica, dump và log chứa PII;
- credential bị lộ hoặc role quá rộng;
- search/cache/object storage sao chép dữ liệu nhưng thiếu policy;
- restore vào môi trường dev mà không mask.

## 2. Identity, role và least privilege

Tách role:

```text
application runtime → read/write business tables
worker → scope theo queue/use case
reporter → read-only projection
migration → schema privilege theo release
break-glass operator → time-bound + approval + audit
```

Không dùng một superuser cho app, migration, reporting và backup. Credential phải có
rotation, expiry, secret manager, connection audit và revoke path. Service account
không nên có quyền `DROP`, đọc raw restricted table hoặc truy cập database khác nếu
không cần.

## 3. Tenant isolation

### Shared table

Mọi query resource phải bắt đầu từ server-side tenant context:

```sql
SELECT id, name
FROM projects
WHERE tenant_id = :resolved_tenant
  AND id = :resource_id;
```

Không nhận `tenant_id` từ body/query làm authority. Composite unique/index phải có
tenant scope. Cache key, job payload, export, search document, object path và audit
đều phải mang scope tương ứng.

### Row-level security

RLS có thể là defense-in-depth cho shared database, nhưng cần kiểm tra connection
pool/session context, bypass role, migration/report query và background worker. Không
gọi RLS là hoàn tất nếu application vẫn có endpoint/export/cache làm leak.

### Schema/database per tenant

Isolation mạnh hơn nhưng cần bảo vệ provisioning, migration fan-out, connection
routing, cross-tenant support và disaster recovery. Tenant lớn có thể cần boundary
riêng; tenant nhỏ có thể dùng shared pool. Quyết định dựa trên compliance, noisy
neighbor và năng lực vận hành.

## 4. PII, encryption và key management

Phân biệt:

- password: hash bằng password hashing algorithm, không reversible encryption;
- token cần verify: hash hoặc lưu fingerprint + secret manager;
- PII cần search exact: tokenization/deterministic encryption có leakage trade-off;
- dữ liệu cần đọc: envelope encryption + KMS/key version;
- backup/export: encryption độc lập, access audit và retention.

Encryption at rest không bảo vệ khỏi app role đã được cấp quyền đọc. Cần field-level
access, masking trong admin/report, redaction ở log/prompt và key rotation có thể
đọc dữ liệu cũ bằng key version.

## 5. Query safety và dynamic filtering

Bind value không bind được column/table/order direction. Dynamic query phải allow-list:

```php
$sort = match ($request->string('sort')->toString()) {
    'newest' => ['created_at', 'desc'],
    'name' => ['name', 'asc'],
    default => ['id', 'desc'],
};

Project::query()
    ->where('tenant_id', $actor->tenantId())
    ->orderBy($sort[0], $sort[1]);
```

Không để client gửi raw SQL, column name, relationship path hoặc arbitrary export
filter. Policy phải chạy trước query/serialization; Resource không vô tình expose
relation nhạy cảm qua eager loading.

## 6. Audit và privileged access

Audit cần ghi:

```text
actor/service, tenant, action, resource, before/after or diff
reason, approval, request_id, policy_version, timestamp, outcome
```

Không ghi raw secret hoặc toàn bộ PII nếu không cần. Audit store nên append-only,
retention riêng, access hẹp và có cảnh báo khi admin đọc/export hàng loạt. Support
cross-tenant phải có reason, scope, approval/time limit và audit trước/sau.

Application log không thay thế audit: log có thể sampling, rotate, bị sửa hoặc thiếu
business before/after. Database trigger có thể bắt direct SQL nhưng thiếu ngữ cảnh
actor/policy; use case audit có ngữ cảnh nhưng bulk/script phải có guardrail riêng.

## 7. Deletion, retention và legal hold

Data deletion phải đi qua lifecycle:

```text
requested → verified → blocked by hold? → queued → purged → verified
```

Kiểm tra source table, child table, cache, search index, object storage, embeddings,
exports, replicas và backup retention. “Xóa row chính” chưa phải xóa dữ liệu.

Legal hold giữ dữ liệu cần thiết nhưng không nên giữ PII vô hạn ngoài scope. Nếu audit
cần giữ actor event, có thể pseudonymize identity trong khi giữ integrity; policy phải
nói rõ field nào được xóa và field nào bắt buộc giữ.

## 8. Backup, replica và environment safety

Backup phải encrypted, immutable, access-controlled và có restore drill. Không copy
production dump vào local/dev nguyên bản. Mask/tokenize PII nhưng giữ distribution,
constraint và relationship đủ để test.

Replica/read model/search index cũng là data copy. Cần inventory data flow:

```text
primary → replica → backup
        ↘ queue/search/cache/export
```

Mỗi copy phải có owner, retention, deletion behavior và audit. Khi revoke user,
đừng quên cache/search/export async đang giữ snapshot cũ.

## 9. Laravel implementation checklist

- Middleware resolve identity/tenant nhưng Policy/use case vẫn authorize action.
- Global scope tiện nhưng không thay thế query review và background job scope.
- Form Request allow-list filter/sort; không trust field authorization từ input.
- API Resource chỉ expose field cần thiết, không serialize model graph mù.
- Job payload chứa tenant/resource ID và worker re-check quyền/lifecycle.
- Migration không log secret/sample PII; seed/dev dùng masked fixture.
- `DB::listen`/query log redact bindings nhạy cảm.
- Export async có signed URL ngắn hạn, audit, row limit và revoke policy.

## 10. Test oracle

| Test | Oracle |
|---|---|
| ID trùng giữa hai tenant | không đọc/ghi chéo |
| cache key thiếu tenant | negative test phải fail |
| worker chạy sau revoke | không thực hiện mutation |
| operator cross-tenant | cần role/reason/approval/audit |
| sort/filter injection | chỉ allow-list, không query tùy ý |
| backup restore dev | PII đã mask, invariant vẫn đúng |
| deletion request | không còn source/copy ngoài legal hold |
| audit sink down | command block hoặc durable outbox theo risk |

Security test phải chạy qua HTTP, job, export, search, cache và direct service path;
chỉ test controller không chứng minh isolation.

## 11. Monitoring và incident response

Theo dõi privileged query, cross-tenant denial, export volume, unusual read pattern,
backup access, key rotation, failed deletion, audit lag và query error theo role.

Khi nghi ngờ leak:

1. xác định data class, tenant, time window và access path;
2. revoke credential/token hoặc disable export/tool;
3. preserve audit/evidence, không xóa log mù;
4. xác định rows/copies đã bị đọc;
5. rotate key nếu cần và đánh giá backup/replica exposure;
6. notify theo policy/compliance;
7. thêm negative regression test và verify purge/cache invalidation.

## 12. Trade-off và checklist

RLS tăng defense-in-depth nhưng làm debug/connection context phức tạp. Encryption
giảm exposure nhưng ảnh hưởng query/search và key operations. Masking bảo vệ dev
nhưng có thể phá test distribution. Database-per-tenant isolation mạnh nhưng tăng
migration, connection và recovery cost.

- [ ] Data classification và owner đã rõ.
- [ ] Runtime/migration/report/break-glass role tách nhau.
- [ ] Tenant scope đi qua DB, cache, queue, search, export và object storage.
- [ ] PII/secret không xuất hiện trong log, dump, prompt hoặc fixture.
- [ ] Delete/retention/legal hold có verification.
- [ ] Backup/restore và key rotation đã được drill.
- [ ] Có HTTP + job + export + search isolation test.
- [ ] Privileged access có reason, approval và audit.

## Câu hỏi interview

- Vì sao `tenant_id` trong query chưa đủ để đảm bảo tenant isolation?
- RLS có thể fail trong connection pool/background worker như thế nào?
- Làm sao xóa PII nhưng vẫn giữ audit integrity?
- Encryption at rest không bảo vệ được trường hợp nào?
- Khi phát hiện export lộ dữ liệu, recovery và evidence flow ra sao?

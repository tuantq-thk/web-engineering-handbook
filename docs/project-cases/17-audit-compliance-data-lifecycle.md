# 🔐 Project case: Audit, compliance & data lifecycle

Case này luyện audit trail đáng tin, retention, legal hold, privacy deletion và
access review. Audit log không phải application log: nó là bằng chứng có schema,
integrity và quyền truy cập riêng.

## 1. Requirements và data classification

Phân loại PII, secret, financial, operational và public data. Mỗi loại có owner,
purpose, retention, encryption, residency và deletion policy. Audit phải trả lời:
ai làm gì, trên resource nào, trước/sau ra sao, qua request nào, lúc nào và policy
đã áp dụng.

```text
audit_events, data_classifications, retention_policies
legal_holds, deletion_requests, access_reviews
```

Audit event append-only, có actor/service identity, resource version, reason,
request/correlation id và schema version. Không ghi raw password/token; snapshot
PII cần redaction hoặc field-level encryption.

## 2. Flow và API

```text
command → authorization → business transaction
        → audit/outbox → immutable audit store
```

```text
GET  /audit-events?resource=&cursor=
POST /privacy/deletion-requests
POST /legal-holds
POST /access-reviews
```

Audit ghi cùng transaction khi cần chứng minh mutation đã commit; hoặc outbox durable
nếu sink riêng, nhưng phải nêu rõ cửa sổ mất dữ liệu và reconciliation. Deletion
request không xóa ngay khi đang legal hold; trả trạng thái pending và evidence.

## 3. Laravel implementation và security

Authorization Policy chạy trước mutation; domain event mang actor snapshot cần thiết,
không serialize toàn request. Global model observer tiện nhưng dễ bỏ sót bulk SQL,
queue và direct DB; ưu tiên explicit audit trong use case cho action nhạy cảm.

Encrypt at rest/in transit, key rotation có version, restrict audit reader và tách
tenant. Audit query cursor/pagination, export async có watermark; mọi support access
cross-tenant bắt buộc reason + approval.

## 4. Edge case, testing và operations

- clock lệch: server timestamp + event sequence, giữ original time riêng;
- audit sink down: block high-risk command hoặc durable local outbox;
- bulk update: audit theo batch và số lượng, kèm query/actor scope;
- user deletion: pseudonymize actor nhưng giữ integrity của event;
- retention purge: dry-run, approval, tombstone và recovery window;
- compromised admin: audit không cho chính actor sửa/xóa history.

Test missing actor, failed transaction không có false audit, duplicate outbox,
legal hold, key rotation, tenant isolation và purge dry-run. Theo dõi audit lag,
outbox age, failed write, access-review overdue, retention violations và export volume.

## 5. Trade-off và câu hỏi

Audit synchronous mạnh về evidence nhưng tăng latency; async giảm coupling nhưng
có loss window. Immutable store bảo vệ history nhưng chi phí storage và privacy
deletion khó hơn.

- Khi nào command phải fail nếu audit không ghi được?
- Làm sao xóa PII mà không phá tính toàn vẹn của audit?
- Vì sao application log không đủ cho compliance?

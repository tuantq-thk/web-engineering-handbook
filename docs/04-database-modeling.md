# 🧱 Database modeling và schema design

Schema tốt làm invariant dễ chứng minh, query dễ đo và migration có đường lui.
Schema xấu thường bị che bằng service layer, cache và comment — tới khi concurrency,
reporting hoặc recovery xảy ra thì mọi giả định lộ ra cùng lúc.

## 1. Bắt đầu từ business invariant

Đừng bắt đầu bằng việc vẽ bảng. Bắt đầu bằng:

```text
Actor → resource → lifecycle → invariant → query/write path → retention
```

Ví dụ order:

- một order thuộc đúng tenant/actor;
- item giữ price snapshot, không đọc giá hiện tại;
- tổng line amount + discount + tax có policy rounding;
- payment event không duplicate;
- order không quay về state cũ;
- dữ liệu financial không bị hard delete tùy tiện.

Sau đó map mỗi rule tới field, constraint, transaction và test oracle.

## 2. Entity, value và event

Phân biệt:

| Loại | Ví dụ | Cách lưu |
|---|---|---|
| Entity | Order, User, Subscription | identity ổn định, lifecycle |
| Value object | Money, Email, Address snapshot | immutable/validated theo ngữ nghĩa |
| Relationship | Membership, OrderItem | foreign key + cardinality |
| Event | OrderPaid, UserRevoked | immutable, versioned, replayable |
| Projection | balance, search document | rebuild được từ source/event |

Đừng dùng một bảng vừa làm current state vừa làm audit history vừa làm event queue.
Mỗi vai trò có mutation, retention và recovery khác nhau. Projection được phép
rebuild; source of truth cần bảo vệ và audit.

## 3. Keys và uniqueness

Chọn key theo access pattern và boundary:

- surrogate numeric/UUID cho identity nội bộ;
- public opaque ID để tránh enumeration;
- natural key khi business thật sự ổn định;
- composite key khi uniqueness thuộc tenant/version/time scope;
- idempotency key cho command, không nhầm với entity ID.

Unique constraint phải phản ánh đúng semantics. “Email unique” có thể là global,
tenant-scoped, case-insensitive hoặc chỉ active user. Normalize trước khi unique và
test collision. Không giải quyết uniqueness bằng `SELECT exists` rồi `INSERT` riêng.

## 4. Null, default và enum

Mỗi nullable field phải có nghĩa rõ:

| Giá trị | Có thể mang nghĩa |
|---|---|
| `NULL` | unknown/chưa được xác định |
| empty string | đã biết là rỗng |
| `0` | giá trị số thật |
| default | giá trị ngầm định tại thời điểm insert |
| status | state có transition, không phải nhãn tùy ý |

Không dùng `NULL` để biểu diễn quá nhiều trạng thái. Nếu workflow có `pending`,
`unknown`, `failed`, `cancelled`, hãy dùng state machine và transition guard thay vì
chồng nghĩa lên null/default.

Enum database giúp chặn giá trị sai nhưng migration khó hơn khi thêm state; string
code linh hoạt hơn nhưng cần check constraint/allow-list. Cả hai đều cần versioning
để worker cũ không crash khi gặp state mới.

## 5. Money, time và precision

Money lưu integer minor unit + currency + rounding policy. Không dùng float cho
balance, tax hoặc invoice. Nếu cần tỷ lệ, lưu scale/decimal được kiểm soát và test
rounding boundary.

Time lưu instant UTC; giữ timezone/business calendar nếu kỳ hạn phụ thuộc địa phương.
Không dùng `DATE` cho một deadline cần thứ tự tuyệt đối. Test DST missing/duplicated
hour, leap day, month-end và clock skew.

```text
effective_at_utc + business_timezone + calculation_version
```

Invoice/proration cần snapshot plan/rate tại thời điểm tính; không join giá hiện tại
để tái dựng lịch sử.

## 6. Relationship, delete và lifecycle

Chọn delete semantics theo business:

| Semantics | Dùng khi | Cảnh báo |
|---|---|---|
| Restrict | child phải tồn tại cùng parent | operator cần workflow cleanup |
| Cascade | child vô nghĩa nếu parent mất | dễ xóa hàng loạt |
| Set null | relation optional, cần giữ record | actor/history có thể mất identity |
| Tombstone/archive | cần audit/replay | query phải lọc rõ |
| Retention purge | compliance/cost | legal hold và backup riêng |

Soft delete không tự giải quyết uniqueness, foreign key hay PII deletion. Nếu giữ
history, lưu actor snapshot/actor id policy rõ; đừng để user deletion làm audit mất
ngữ nghĩa cần thiết.

## 7. Tenant isolation trong schema

Shared table thường cần `tenant_id` ở mọi resource có boundary tenant, composite
unique/index đúng scope và query policy bắt buộc. Nhưng `tenant_id` trong bảng chưa
đủ: cache key, object path, job payload, search index, export và audit cũng phải giữ
scope.

```sql
CREATE UNIQUE INDEX projects_tenant_slug
ON projects (tenant_id, slug);
```

Nếu dùng database/schema per tenant, migration/provisioning/reporting/recovery phức
tạp hơn. Chọn theo compliance, tenant size, noisy-neighbor risk và năng lực vận hành,
không chọn chỉ vì nghe “isolation mạnh”.

## 8. JSON, polymorphic và bảng quan hệ

JSON phù hợp metadata ít query hoặc payload cần giữ nguyên; field dùng authorization,
unique, join, sort, retention hoặc reporting nên có column/table rõ. Polymorphic
relation tiện nhưng foreign key integrity yếu hơn; dùng khi trade-off được chấp nhận
và có index `(morph_type, morph_id)`.

Đừng biến schema thành document khổng lồ khiến mọi update lock một row nóng. Tách
child/append-only table khi history hoặc fan-out tăng; ngược lại đừng normalize mọi
field khiến một read đơn giản thành hàng chục join.

## 9. Index và constraint matrix

Mỗi bảng nên có matrix:

| Access path | Predicate/order | Index | Constraint | Oracle |
|---|---|---|---|---|
| list tasks | tenant/status/created | composite cursor index | tenant scope | không leak/miss |
| reserve SKU | sku + available | SKU key | available >= 0 | không oversell |
| webhook | provider/event | unique event id | dedupe | một side effect |
| ledger | account/time | account index | debit=credit | cân bằng |

Index không thay thế constraint; constraint không thay thế query plan. Review cả hai
trong cùng một access path.

## 10. Laravel schema và domain boundary

Migration khai báo structure/index/constraint. Form Request kiểm tra input shape.
Policy kiểm tra actor. Domain/use case enforce transition và transaction. Model
casts/value objects bảo vệ representation nhưng không nên chứa toàn bộ workflow.

```php
Schema::create('subscriptions', function (Blueprint $table) {
    $table->id();
    $table->foreignId('tenant_id')->constrained();
    $table->string('status', 32);
    $table->unsignedBigInteger('plan_version_id');
    $table->timestampTz('effective_at');
    $table->timestampsTz();

    $table->index(['tenant_id', 'status', 'effective_at']);
});
```

Đừng nhầm migration tạo index với việc query chắc chắn nhanh; benchmark và `EXPLAIN`
trên workload thật vẫn cần thiết. Đừng nhầm model event với audit/outbox đáng tin
cậy cho bulk SQL hoặc transaction boundary phức tạp.

## 11. Schema review và evolution

Trước khi merge schema:

1. ghi invariant và owner;
2. liệt kê read/write path hiện tại;
3. xác định null/default/encoding/time/money semantics;
4. thêm constraint/index và đo write cost;
5. kiểm tra old/new worker compatibility;
6. viết backfill/checksum/reconciliation plan;
7. định nghĩa retention, backup và delete semantics;
8. chuẩn bị rollback hoặc forward-fix.

Schema review không chỉ hỏi “có normalize không”; phải hỏi “khi dữ liệu sai, ai
phát hiện, ai sửa, sửa bằng entry mới hay overwrite, và restore có giữ được audit không?”.

## 12. Test oracle

- insert/update vi phạm unique/foreign/check bị database từ chối;
- tenant khác không đọc được row dù id trùng;
- nullable/default không làm state transition sai;
- money/time boundary không đổi tổng hoặc thứ tự;
- delete/recreate không phá history/permission;
- backfill chạy lại cho cùng kết quả;
- projection rebuild khớp source;
- restore giữ constraint và invariant.

## 13. Câu hỏi interview

- Khi nào chọn JSON thay vì bảng quan hệ?
- Vì sao `tenant_id` không đủ để đảm bảo isolation?
- Soft delete phá uniqueness và retention như thế nào?
- Làm sao lưu tiền và timezone không mất precision?
- Vì sao entity, audit history và projection không nên dùng chung một bảng?

## 14. Security-by-schema

Schema review phải hỏi dữ liệu này có thể bị đọc, sửa, export hoặc khôi phục bởi ai.
Tối thiểu cần có:

- `tenant_id`/owner scope rõ ở resource boundary;
- không lưu secret plaintext hoặc token có thể dùng lại;
- PII field có classification, retention và masking policy;
- audit cho support/admin access nhạy cảm;
- foreign key/check constraint giảm trạng thái bất hợp lệ;
- backup/replica/search projection có cùng policy bảo vệ.

Database constraint không thay thế authorization, nhưng nó giới hạn blast radius khi
application bug. Authorization cũng không thay thế encryption/backup access control;
operator có quyền database vẫn có thể đọc dữ liệu nếu không có defense-in-depth.

# Advanced database access và migrations

## Khi Eloquent chưa đủ

Query Builder/raw SQL, multiple connections, read/write split, replica lag, CTE,
window function và analytical workload cần được chọn theo query plan/invariant.
Raw SQL không được bypass authorization, tenant scope hoặc parameter binding.

```php
DB::select('select * from orders where tenant_id = ?', [$tenantId]);
DB::connection('analytics')->table('orders')->count();
```

Values bind được; identifiers phải allowlist. Ghi engine, index, cardinality,
EXPLAIN và connection khi tối ưu.

## Connection consistency

Transaction atomic trên connection callback đang dùng. Read replica có lag; đọc
ngay sau write cần primary/sticky-read policy. Ghi hai database không trở thành
atomic chỉ vì gọi hai lần `DB::transaction()`; dùng outbox/saga/reconciliation.

## Migration expand/contract

```text
add nullable/new column → dual write → backfill checkpoint
→ switch read → verify → remove old column ở release sau
```

Migration production phải cân nhắc lock, DDL duration, replica, rollback và code
đang chạy song song. Constraint mới cần rollout compatible; không drop column ngay
khi old worker/job payload còn tồn tại.

## Schema và data lifecycle

Unique/foreign/check constraint là authority; validation chỉ cải thiện UX. Pruning,
archive, orphan cleanup và retention cần policy, dry-run, batch, audit, legal hold
và index/cache/search cleanup.

## Case: read-after-write

Create order ghi primary rồi redirect tới GET có thể đọc replica stale. Policy đúng
là sticky primary trong một khoảng hoặc trả resource từ write result; không tăng
sleep tùy tiện để “chờ replica”. Đo replica lag và test topology thật.

## Hooks, ưu nhược và best practice

Query Builder, raw expression, DB::transaction, connection, read/write split, schema inspection, migration và pruning là các seam. Bind value bằng parameter; identifier phải allowlist; EXPLAIN cùng connection/driver mới có ý nghĩa.

Raw SQL/replica/CTE cho performance và workload chuyên biệt nhưng giảm portability, tăng coupling và dễ bypass scope. Dùng constraint làm authority, expand/contract migration, đo replica lag và test DDL/read-after-write trên topology gần production.

## Deep dive: query, connection và rollout

Query Builder/raw SQL không tự mang model scope, policy hay cast. Khi rời Eloquent, phải tái lập tenant predicate, authorization và audit ở repository/use case. Identifier động phải đi qua allowlist mapping; chỉ bind value.

| Quyết định | Ưu điểm | Chi phí/rủi ro |
|---|---|---|
| Eloquent | model event/relationship | query shape khó tối ưu |
| Query Builder | kiểm soát SQL/aggregate | bypass event/scope/cast |
| Raw SQL | tận dụng engine | coupling/injection nếu sai |
| Replica | scale read | stale read/routing |
| Read model | query ổn định | lag/rebuild cost |

Read-after-write nên dùng primary/sticky read hoặc trả resource từ write result; sleep không phải consistency strategy. Hai DB transaction riêng không tạo 2PC. Migration cần lock budget, expand/contract, backfill checkpoint và old worker compatibility.

EXPLAIN phải chạy với cardinality, parameter và connection gần production. Index giảm read cost nhưng tăng write cost; composite index phải khớp equality-prefix và ordering thật.

## API card và case production

Query Builder/raw SQL phải tự thêm tenant predicate, authorization và value binding; connection name không tự đảm bảo replica đã catch up.

Ví dụ: `DB::connection('read')->table('orders')->where('tenant_id', $tenantId)->whereIn('status', $statuses)->orderByDesc('created_at')->limit($limit)->get()`.

Migration rollout: add nullable/index → reader tương thích → dual write/backfill → switch read → enforce constraint → remove old path. Mỗi bước cần lock/rollback/observability budget.

Verification: EXPLAIN với dữ liệu gần production, deadlock/lock timeout, replica lag, concurrent write, old worker payload và migration trong rolling deploy. SQLite không đủ chứng minh index, isolation hoặc DDL semantics của MySQL/PostgreSQL.

## Tham khảo chuẩn

- [Laravel database](https://laravel.com/docs/13.x/database)
- [Laravel queries](https://laravel.com/docs/13.x/queries)
- [Laravel migrations](https://laravel.com/docs/13.x/migrations)
- [Eloquent pruning](https://laravel.com/docs/13.x/eloquent#pruning-models)

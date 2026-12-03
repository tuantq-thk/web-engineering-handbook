# 📈 Database performance, indexing & query tuning

Database chậm không đồng nghĩa cần thêm cache hoặc shard. Trước hết phải xác định
query nào, trên workload nào, đọc bao nhiêu row, chờ lock hay chờ IO. Tối ưu đúng
là giảm work cần làm và giữ correctness dưới tải.

## 1. Performance model

```text
request latency = queue wait + pool wait + lock wait
                + parse/plan + IO/CPU + network + serialization
```

Đừng chỉ đo thời gian trong controller. Cần phân biệt:

- application queue/pool wait;
- database execution time;
- lock/serialization wait;
- rows examined/returned;
- replica lag và network RTT;
- PHP hydration/serialization sau khi DB trả kết quả.

NFR phải ghi rõ p50/p95/p99, concurrency, dataset size, read/write ratio, freshness
và error budget. Query nhanh trên 1.000 rows chưa chứng minh query ổn trên 100 triệu rows.

## 2. Đọc execution plan

```sql
EXPLAIN ANALYZE
SELECT id, status, created_at
FROM orders
WHERE tenant_id = :tenant
  AND status = :status
  AND created_at >= :from
ORDER BY created_at DESC, id DESC
LIMIT 50;
```

Review các tín hiệu:

| Tín hiệu | Câu hỏi |
|---|---|
| access type/scan | Có full table scan ngoài dự kiến không? |
| rows examined | Vì sao đọc nhiều hơn trả về quá lớn? |
| selectivity | Predicate có lọc được dữ liệu không? |
| filesort/temp | Sort/group có spill ra disk không? |
| actual vs estimated | Statistics có stale hoặc cardinality sai không? |
| loops | Nested loop có nhân work theo dataset không? |

`EXPLAIN` không phải benchmark. Chạy trên dataset và parameter distribution gần
production, warm/cold cache được ghi rõ, rồi so sánh p95 chứ không chỉ một lần chạy.

## 3. Index theo access pattern

Index phục vụ query cụ thể, không phải bảng column list. Composite index cần cân
nhắc equality, range, ordering và covering column:

```sql
CREATE INDEX orders_tenant_status_created_id
ON orders (tenant_id, status, created_at DESC, id DESC);
```

Trade-off:

- thêm index giảm read nhưng tăng write amplification;
- index rộng tăng storage, cache pressure và vacuum/maintenance;
- low-cardinality column đứng đầu chưa chắc hữu ích;
- function trên column có thể làm index không dùng được;
- index phù hợp một query có thể làm planner query khác tệ hơn.

Đo write latency, index size, buffer hit và unused index trước khi giữ index mới.

## 4. N+1, hydration và query shape trong Laravel

```php
$orders = Order::query()
    ->with(['customer:id,name', 'items:id,order_id,sku,quantity'])
    ->where('tenant_id', $tenantId)
    ->orderByDesc('id')
    ->cursorPaginate(50);
```

`with()` giảm N+1 nhưng eager loading quan hệ lớn có thể tạo memory spike. Chọn
column cần dùng, aggregate ở SQL khi phù hợp, chunk/cursor cho batch và tránh gọi
accessor làm query ẩn trong loop. Không giải quyết N+1 bằng cache trước khi biết
query shape và invalidation policy.

Test query count bằng `DB::listen` hoặc query assertion; query count ổn định không
đủ nếu mỗi query scan hàng triệu rows.

## 5. Pagination, search và aggregation

Offset pagination càng sâu càng tốn skip work và không ổn định khi insert/delete.
Cursor pagination cần total ordering, index khớp và cursor signed.

Aggregation realtime trên bảng OLTP lớn có thể gây contention. Các lựa chọn:

| Cách | Phù hợp | Đánh đổi |
|---|---|---|
| Query trực tiếp | dữ liệu nhỏ/latest | load lên primary |
| Read replica | dashboard eventual | lag |
| Summary table | metric lặp lại | refresh/reconcile |
| Event projection | scale đọc | eventual + rebuild |
| OLAP/warehouse | phân tích lớn | freshness/ETL cost |

Không dùng `COUNT(*)` realtime cho mọi request nếu sản phẩm chỉ cần khoảng hoặc
last-known count. API phải nói rõ `as_of`/freshness.

## 6. Pool, timeout và backpressure

Tăng PHP worker mà không tính DB connection pool có thể làm DB chết nhanh hơn. Ước
lượng:

```text
max_db_connections >= web_workers + queue_workers + admin/maintenance headroom
```

Đây là budget tổng, còn phụ thuộc persistent connection, replica và pooler. Đặt
statement timeout, lock timeout và request deadline; không retry query chậm vô hạn.

Khi DB saturation:

1. giảm concurrency/queue admission;
2. tắt batch/report không critical;
3. dùng cached/stale read theo contract;
4. bảo vệ critical write path;
5. tìm query/lock gây saturation;
6. rollback release hoặc index/query plan thay đổi.

## 7. Slow query triage

Runbook nên thu thập query fingerprint, bind shape đã redact, plan, rows examined,
lock wait, connection, deploy version và thời điểm bắt đầu. Phân loại:

- query plan regression;
- data growth/cardinality drift;
- missing/unused index;
- lock contention;
- pool exhaustion;
- PHP hydration/serialization;
- downstream/network, không phải DB execution.

Không copy production data chứa PII sang local bừa bãi để benchmark. Dùng synthetic
dataset có cùng distribution hoặc masked snapshot được kiểm soát.

## 8. Migration và rollout hiệu năng

Index/migration online vẫn có IO, metadata lock, replica lag và storage impact. Rollout:

```text
measure baseline → create online/low-impact → observe
→ canary query path → compare p95/plan/write cost → keep or remove
```

Giữ plan baseline và rollback command. Nếu planner đổi sau statistics refresh, cần
biết cách force/fix query hoặc index mà không tăng timeout để che vấn đề.

## 9. Test oracle và monitoring

Load test phải có dataset scale, hot tenant/key, concurrent writes, long pagination,
cache cold/warm, replica lag và lock contention. Oracle:

- p95/p99 trong budget;
- rows examined và query count không vượt ngưỡng;
- error/timeout không tăng;
- DB CPU/IO/connection/lock wait dưới headroom;
- correctness không đổi sau tối ưu;
- write amplification và storage growth chấp nhận được.

Dashboard cần slow query top, plan hash, lock wait, deadlock, pool saturation,
replica lag, cache hit và query latency theo endpoint/tenant.

## 10. Checklist review

- [ ] Có baseline trước tối ưu.
- [ ] Có workload/dataset/parameter rõ.
- [ ] Đọc execution plan, không chỉ đo một query.
- [ ] Index phục vụ access pattern và có write-cost review.
- [ ] Query shape Laravel không N+1/hydration spike.
- [ ] Pagination có ordering/index ổn định.
- [ ] Pool, timeout, lock và backpressure có budget.
- [ ] Rollout index/query có canary và rollback.
- [ ] Load test có oracle correctness + performance.

## 11. Data modeling ảnh hưởng performance và correctness

### Normalize, denormalize hay JSON?

| Lựa chọn | Nên dùng khi | Rủi ro |
|---|---|---|
| Normalize | cần constraint, update nhất quán, quan hệ rõ | join/read nhiều hơn |
| Denormalize | read model ổn định, đo được bottleneck | write fan-out, stale data |
| JSON/document | schema linh hoạt, field ít query | constraint/index/query khó hơn |
| Event/ledger | audit, replay, history immutable | projection/rebuild complexity |

Đừng đưa field business quan trọng vào JSON chỉ vì migration dễ hơn. Nếu cần unique,
foreign key, range query, authorization hoặc reporting, field đó thường nên có schema
rõ và constraint rõ. Denormalized value phải ghi source, refresh/reconcile policy.

### Soft delete và temporal data

`deleted_at IS NULL` trong mọi query có thể làm index và uniqueness phức tạp. Cần
quyết định resource đã xóa có được recreate cùng key không, audit giữ bao lâu và
foreign key xử lý thế nào. Dữ liệu có hiệu lực theo thời gian nên lưu `valid_from`,
`valid_until` hoặc version; không overwrite khiến invoice/history thay đổi theo giá
hiện tại.

## 12. Partitioning và retention

Partition theo thời gian giúp purge và scan window, nhưng không tự làm mọi query
nhanh. Query phải có partition key để partition pruning; unique constraint và foreign
key có thể bị giới hạn tùy engine. Trước khi partition, kiểm tra:

- query nào không có partition key;
- hot partition/uneven distribution;
- index local/global;
- transaction cross-partition;
- backup/restore và migration tooling;
- retention purge có tạo lock/IO spike không.

Retention nên là policy có thể kiểm chứng: dữ liệu nào hết hạn, purge theo batch nào,
legal hold có chặn không, backup có retention riêng không. Không gọi `DELETE` hàng
triệu row một lần trong giờ peak; dùng chunk, partition drop hoặc archive theo engine.

## Câu hỏi interview

- Vì sao thêm index có thể làm hệ thống chậm hơn?
- `EXPLAIN` đẹp nhưng production vẫn chậm thì điều tra gì?
- Eager loading có thể gây vấn đề gì?
- Khi nào summary table tốt hơn query trực tiếp?
- Vì sao tăng worker có thể làm DB fail?

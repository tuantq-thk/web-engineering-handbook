# 🗄️ Database và concurrency

## 0. Mental model

Database không chỉ là nơi lưu dữ liệu; nó là lớp bảo vệ invariant cuối cùng.

## 0.1 Case atomic inventory

```sql
UPDATE products
SET stock = stock - :quantity
WHERE id = :id AND stock >= :quantity;
```

Sau đó kiểm tra affected rows. Đây là một cách atomic update; với flow phức tạp hơn cần transaction, lock và constraint phù hợp.

`affected_rows = 1` là thành công; `0` phải được map thành hết hàng hoặc resource
không tồn tại theo contract. Không đọc `stock` trước rồi mới quyết định trừ, vì
khoảng giữa hai câu lệnh tạo race condition.

## 0.2 Chọn cơ chế theo invariant

| Tình huống | Cơ chế | Rủi ro còn lại |
|---|---|---|
| Trừ một counter | atomic `UPDATE ... WHERE` | phải xử lý affected rows |
| Đọc rồi sửa nhiều bảng | transaction + lock | deadlock, lock duration |
| Phát hiện ghi đè | version column | cần retry và UX conflict |
| Không cho duplicate | unique constraint | map duplicate thành response |
| Đồng bộ ngoài DB | outbox/event log | eventual consistency |

Transaction chỉ tạo boundary atomic theo isolation level; nó không làm API ngoài
thành transactional và không ngăn mọi race nếu câu lệnh/lock sai.

## 0.3 Deadlock và test concurrency

Giữ transaction ngắn, truy cập nhiều bảng theo cùng thứ tự và index đúng predicate.
Deadlock có thể retry hữu hạn với backoff nếu operation idempotent; phải log để
phân biệt deadlock với lỗi nghiệp vụ.

Tạo hai worker cùng mua quantity cuối cùng. Oracle: tổng quantity bán không vượt
stock, chỉ một request thành công, rollback không để lại movement mồ côi. Chạy
thêm case duplicate key, deadlock và hai transaction đọc khác nhau.

## 0.4 Phạm vi cần luyện

- Index theo access pattern.
- `EXPLAIN`.
- Transaction/isolation.
- Optimistic/pessimistic lock.
- Deadlock và retry.
- Unique constraint.
- Cursor pagination.

## 0.5 Câu hỏi khởi động

- Transaction có tự chống race condition không?
- Lock giữ trong phạm vi nào?
- Vì sao thêm index có thể làm write chậm?
- Khi nào chấp nhận eventual consistency?

## 1. Invariant, source of truth và transaction boundary

Trước khi chọn lock, viết ra invariant bằng câu có thể kiểm tra:

| Invariant | Cách bảo vệ ưu tiên |
|---|---|
| Stock không âm | conditional update + `CHECK`/constraint |
| Email unique trong tenant | unique index đúng scope |
| Tổng debit = credit | transaction + journal validation |
| Một webhook không double side effect | unique event id + state transition |
| Không ghi đè bản sửa mới | version/compare-and-set |

`SELECT` để hiển thị không phải source of truth. Cache, search index, read replica
và counter projection chỉ là read model; mutation phải quay về authority. Mỗi
transaction cần trả lời: bắt đầu ở đâu, commit điều gì, và side effect nào được
đẩy sang outbox sau commit.

Không mở transaction qua network call, HTTP provider, user input chậm hoặc queue
wait. Transaction chỉ bảo vệ local database; nó không rollback được payment,
email, webhook hay message đã gửi.

## 2. Isolation level và MVCC

Isolation là trade-off giữa anomaly, lock và throughput; không có mức “cao nhất là
luôn đúng” miễn phí.

| Isolation | Có thể gặp | Phù hợp |
|---|---|---|
| Read uncommitted | dirty read | hầu như không dùng cho business state |
| Read committed | non-repeatable/phantom read | CRUD phổ biến, cần hiểu predicate |
| Repeatable read | snapshot/predicate behavior tùy engine | read transaction ổn định |
| Serializable | ít anomaly hơn, nhiều wait/deadlock | critical invariant với tải vừa |

MVCC cho reader thấy snapshot và giảm reader-writer blocking, nhưng không tự ngăn
hai writer cùng sửa business state. Isolation level phải được kiểm chứng trên engine
thật bằng test, không suy ra từ tên level giữa MySQL/PostgreSQL.

Ví dụ hai request cùng đọc `stock = 1`, sau đó cùng ghi `stock = 0` có thể gây lost
update nếu dùng read-modify-write. Conditional update hoặc `FOR UPDATE` mới bảo vệ
được invariant.

## 3. Pessimistic, optimistic và atomic concurrency

### Atomic update

Dùng khi invariant quy về một predicate:

```sql
UPDATE inventory
SET available = available - :qty
WHERE sku_id = :sku
  AND available >= :qty;
```

`affected_rows = 1` là success. `0` phải được phân biệt theo contract giữa
not-found, sold-out hoặc stale version; không suy diễn bằng một query race khác.

### Pessimistic lock

```sql
SELECT id, available
FROM inventory
WHERE sku_id = :sku
FOR UPDATE;
```

Phù hợp khi cần đọc nhiều field rồi update nhiều bảng trong cùng transaction.
Lock giữ tới commit/rollback; index sai có thể làm engine lock nhiều row hoặc gap.
Luôn lock nhiều resource theo thứ tự ổn định, đặt timeout và theo dõi lock wait.

### Optimistic lock

```sql
UPDATE tasks
SET title = :title, version = version + 1
WHERE id = :id AND version = :expected_version;
```

Affected rows bằng 0 nghĩa là conflict hoặc resource không tồn tại. Trả `409` kèm
state hiện tại để client merge/reload; không retry mù vì retry có thể biến conflict
thành silent overwrite.

| Cơ chế | Ưu điểm | Nhược điểm |
|---|---|---|
| Atomic update | nhanh, lock ngắn | khó khi invariant nhiều bảng |
| Pessimistic lock | dễ biểu diễn critical section | contention, deadlock |
| Optimistic version | throughput tốt khi conflict ít | cần UX merge và retry có chủ đích |
| Queue theo key | serialize hot key | tăng latency, queue operational cost |

## 4. Deadlock, lock wait và retry

Deadlock không đồng nghĩa database hỏng; nó là dấu hiệu hai transaction tạo chu
trình chờ. Ví dụ T1 lock A rồi B, T2 lock B rồi A. Cách xử lý:

1. truy cập bảng/row theo cùng thứ tự;
2. dùng index đúng predicate để giảm lock footprint;
3. giữ transaction ngắn;
4. cấu hình lock timeout hữu hạn;
5. retry ít lần với backoff/jitter **chỉ khi command idempotent**;
6. log transaction shape, query fingerprint, wait time và correlation id.

Không retry vô hạn trong HTTP request. Nếu retry transaction đã ghi side effect
ngoài DB, cần idempotency hoặc chuyển side effect sang outbox.

## 5. Laravel implementation

```php
$result = DB::update(
    'UPDATE inventory
     SET available = available - ?
     WHERE sku_id = ? AND available >= ?',
    [$quantity, $skuId, $quantity],
);

if ($result !== 1) {
    throw new SoldOut($skuId);
}
```

Với nhiều bảng:

```php
DB::transaction(function () use ($order, $items) {
    foreach ($items->sortBy('sku_id') as $item) {
        $stock = Inventory::query()
            ->where('sku_id', $item->skuId)
            ->lockForUpdate()
            ->firstOrFail();

        if ($stock->available < $item->quantity) {
            throw new SoldOut($item->skuId);
        }

        $stock->decrement('available', $item->quantity);
    }

    $order->markReserved();
});
```

`lockForUpdate()` không có ý nghĩa nếu query không nằm trong transaction hoặc
transaction dùng connection khác. Không serialize Eloquent model đang lock vào job;
job nên nhận ID/version và đọc lại state khi chạy.

Optimistic update:

```php
$updated = Task::query()
    ->whereKey($taskId)
    ->where('version', $expectedVersion)
    ->update(['title' => $title, 'version' => DB::raw('version + 1')]);

abort_if($updated !== 1, 409, 'Task was changed by another request.');
```

Unique index, foreign key, `CHECK`, `NOT NULL` và length constraint phải được tạo ở
database. Validation Laravel cải thiện UX nhưng không thay thế race-safe constraint.

## 6. Query plan, index và pagination

Index phải phục vụ access pattern thực tế, không tạo theo từng column một cách máy
móc. Kiểm tra:

```sql
EXPLAIN ANALYZE
SELECT id, status, created_at
FROM tasks
WHERE workspace_id = :workspace
  AND status = :status
ORDER BY created_at DESC, id DESC
LIMIT 50;
```

Composite index thường phải bắt đầu bằng equality/filter quan trọng rồi tới sort,
nhưng phải đo cardinality và workload thật. Index tăng read speed nhưng tăng write
amplification, storage, vacuum/maintenance và lock cost của migration.

Offset pagination chậm và dễ duplicate/miss khi dữ liệu thay đổi. Cursor cần order
total ổn định, ví dụ `(created_at, id)`, và query lexicographic:

```sql
WHERE (created_at, id) < (:last_created_at, :last_id)
ORDER BY created_at DESC, id DESC
LIMIT 50;
```

Cursor phải ký/validate; không để client sửa tenant/filter ngoài authority.

## 7. Những race condition thường bị bỏ sót

| Case | Lỗi phổ biến | Cách kiểm chứng |
|---|---|---|
| Webhook duplicate | chạy fulfillment hai lần | unique provider event + replay test |
| Retry sau timeout | tạo order/payment thứ hai | idempotency key + same-response oracle |
| Read replica lag | đọc thấy state cũ rồi ghi sai | critical read từ primary hoặc version check |
| Cache stale | đã revoke nhưng vẫn authorize | purge SLA + negative test |
| Job stale | member đã bị revoke vẫn chạy | re-check policy/resource ở worker |
| Clock/DST | deadline lệch ngày | UTC instant + timezone boundary test |
| Bulk update | bỏ qua observer/audit | explicit command + batch audit oracle |

## 8. Concurrency test và test oracle

Đừng chỉ viết unit test tuần tự. Cần có:

- nhiều worker cùng trừ item cuối: tổng không vượt stock;
- hai update cùng version: đúng một thành công, một `409`;
- deadlock nhân tạo: retry hữu hạn, không duplicate;
- process chết trước/sau commit: state và outbox reconcile được;
- duplicate/out-of-order event: state transition không lùi;
- lock timeout: response rõ, không giữ connection;
- read replica lag: endpoint có consistency contract đúng.

Một test tốt ghi rõ **oracle**: row count, balance, version, state transition, event
count, side-effect count và latency/lock budget. “Không throw exception” không phải
oracle đủ mạnh cho concurrency.

## 9. Observability và vận hành

Theo dõi:

- transaction duration và p95/p99;
- lock wait/deadlock/serialization failure;
- DB connection pool saturation;
- slow query theo fingerprint và rows examined;
- replica lag, cache stale/rejection;
- retry count, idempotency conflict và unknown state;
- constraint violation theo endpoint/release.

Runbook cần có cách kill traffic, giảm concurrency, tạm dừng worker, replay outbox,
reconcile projection và xác định transaction gây lock. Không tăng timeout vô hạn để
che slow query hoặc deadlock.

## 10. Trade-off và câu trả lời senior

- Strong consistency chỉ đặt ở critical write path; read model có thể eventual nếu
  UI hiển thị freshness rõ ràng.
- Database lock bảo vệ local invariant; distributed lock chỉ thêm lớp coordination,
  không thay thế unique constraint/transaction.
- Redis lock nhanh nhưng có expiry/fencing risk; database constraint bền hơn cho
  uniqueness.
- Scale read replica không chữa write contention hoặc hot row.
- Shard/partition chỉ nên làm sau khi đo bottleneck, vì cross-shard transaction và
  reconciliation đắt hơn rất nhiều.

## 11. Checklist review

- [ ] Invariant viết được thành constraint, conditional update hoặc state transition.
- [ ] Transaction boundary không chứa network call hoặc queue wait.
- [ ] Lock order, timeout và retry policy được ghi rõ.
- [ ] Mọi retryable command có idempotency semantics.
- [ ] Optimistic conflict có `409`/merge contract, không overwrite im lặng.
- [ ] Query list có index, order ổn định và cursor nếu cần.
- [ ] Có concurrency test với oracle định lượng.
- [ ] Có metric lock/connection/replica lag và runbook phục hồi.

## 12. Các anomaly cần nhận diện

Không phải race nào cũng nhìn thấy bằng “hai request cùng update một row”.

| Anomaly | Ví dụ | Cách xử lý |
|---|---|---|
| Lost update | hai user ghi đè cùng version | optimistic version/atomic update |
| Write skew | hai bác sĩ cùng off-call, mỗi người update row riêng | constraint/serializable/lock predicate |
| Phantom | transaction kiểm tra “chưa có booking” rồi insert | unique index hoặc serializable |
| Read skew | đọc balance và ledger từ snapshot khác nhau | cùng snapshot/primary/read model |
| Stale read | replica chưa nhận commit | read-after-write route hoặc version token |
| Double spend | hai command cùng dùng available balance | atomic debit + invariant constraint |

Write skew đặc biệt nguy hiểm vì mỗi transaction có thể update một row “hợp lệ”,
nhưng tổng trạng thái lại vi phạm business rule. `FOR UPDATE` trên các row đang có
không đủ nếu row “chưa tồn tại”; cần lock predicate/serializable hoặc unique key.

## 13. Gap lock, predicate lock và advisory lock

Lock behavior phụ thuộc database engine, index và isolation. Query range có thể khóa
gap hoặc predicate để ngăn insert cạnh tranh; query không có index phù hợp có thể
khóa rộng hơn dự kiến. Vì vậy phải dùng `EXPLAIN`, test trên engine production-like
và đo lock footprint, không suy luận từ SQL nhìn có vẻ đúng.

Advisory lock hữu ích cho một critical section theo business key không tương ứng một
row, ví dụ `tenant:42:billing-close`. Nhưng nó không thay thế database constraint:

- process crash/connection drop phải tự release đúng semantics;
- lock key phải canonical và có timeout;
- không lock qua network call dài;
- cần fencing/version nếu worker cũ có thể tiếp tục sau expiry;
- vẫn cần unique/index để bảo vệ dữ liệu khi lock bị bypass.

## 14. Hot row và contention budget

Một counter global, một tenant lớn hoặc một SKU bán chạy có thể biến database thành
điểm serialize. Thêm worker không làm một hot row xử lý song song được. Các hướng:

1. shard counter theo bucket rồi aggregate;
2. queue serialize theo key và trả trạng thái pending;
3. dùng append-only ledger rồi materialize projection;
4. pre-allocate quota để giảm tranh chấp;
5. partition workload theo tenant/SKU;
6. từ chối hoặc degrade khi contention vượt budget.

Mỗi hướng hy sinh thứ gì đó: read phức tạp, latency, eventual consistency hoặc độ
chính xác tức thời. Đo lock wait, rows affected, queue age và retry rate trước khi
chọn, không gọi mọi hot row là vấn đề cần sharding.

## 15. Replica lag và consistency contract

Read replica phù hợp với query không cần latest state; không phù hợp để quyết định
charge, reserve, permission revoke hoặc duplicate prevention ngay sau write.

Một số contract phổ biến:

| Contract | Cách triển khai |
|---|---|
| Read-your-writes | route trong thời gian ngắn về primary hoặc gửi LSN/version token |
| Monotonic read | client giữ version/cursor, không nhận snapshot cũ hơn |
| Eventual read | hiển thị `last_updated/indexed_at`, chấp nhận lag |
| Critical read | primary/strong consistency, budget latency rõ |

Không giải quyết replica lag bằng retry đọc vô hạn; điều đó có thể tạo thundering
herd và làm primary quá tải. Hãy đặt deadline, fallback và UI semantics.

## 16. Serializable và retry đúng cách

Serializable giảm anomaly nhưng có thể trả serialization failure dưới contention.
Đây là lỗi retryable ở **toàn bộ transaction**, không phải chỉ retry câu SQL cuối:

```php
for ($attempt = 1; $attempt <= 3; $attempt++) {
    try {
        return DB::transaction(fn () => $this->closeBillingPeriod($periodId));
    } catch (SerializationFailure|DeadlockFound $e) {
        if ($attempt === 3) {
            throw $e;
        }

        usleep(random_int(10_000, 80_000) * $attempt);
    }
}
```

Đoạn retry chỉ an toàn nếu `closeBillingPeriod` không gửi email/payment trong
transaction, hoặc mọi side effect có idempotency/outbox. Retry không được nuốt lỗi
nghiệp vụ và phải có deadline tổng của request/job.

## 17. Proof checklist cho một design concurrency

Khi review, yêu cầu người thiết kế trả lời bằng trace cụ thể:

1. T1 và T2 đọc gì?
2. Lock/constraint nào được tạo ở thời điểm nào?
3. T1 commit thì T2 thấy gì?
4. Nếu T1 crash sau statement thứ hai thì row/event nào còn?
5. Nếu response mất, retry dùng key/version nào?
6. Nếu replica/cache còn stale, endpoint nào fail closed?
7. Metric nào chứng minh invariant vẫn đúng dưới burst?

Nếu chỉ trả lời “dùng transaction” mà không mô phỏng interleaving T1/T2, thiết kế
chưa chứng minh được correctness.

## 18. Multi-region, failover và clock

Multi-region không chỉ là thêm replica. Phải chọn write authority, conflict policy
và consistency contract:

| Mô hình | Ưu điểm | Rủi ro |
|---|---|---|
| Single writer | invariant đơn giản | write latency/region outage |
| Region-local writer | latency thấp | conflict, merge, duplicate |
| Active-passive | failover dễ hiểu hơn | RPO/RTO và promotion lag |
| Multi-primary | availability/write locality | distributed conflict rất khó |

Không dùng application clock làm thứ tự tuyệt đối. `created_at` có thể lệch giữa
region; dùng database sequence, logical version hoặc provider timestamp kèm sequence.
Khi failover, phải biết request nào đã commit nhưng client chưa nhận response; replay
và reconciliation dựa trên idempotency key, không dựa vào retry mù.

## 19. Lock-free không có nghĩa là race-free

Atomic counter, compare-and-set và append-only event có thể giảm lock, nhưng invariant
vẫn phải được chứng minh. Ví dụ:

```sql
UPDATE wallets
SET available_minor = available_minor - :amount,
    version = version + 1
WHERE id = :id
  AND version = :expected_version
  AND available_minor >= :amount;
```

Nếu affected rows bằng 0, client phải đọc lại state và quyết định conflict/insufficient
funds. Không quay về `SELECT balance` rồi update vì đã mất tính atomic.

Lock-free pattern phù hợp hot counter đơn giản; journal/ledger phù hợp audit và replay;
queue theo key phù hợp khi cần serialize workflow. Mỗi pattern có cost về read model,
latency và recovery.

## 20. Những lỗi làm Laravel transaction mất tác dụng

- Gọi HTTP/payment/email bên trong `DB::transaction`.
- Dispatch job trước commit hoặc serialize model chưa commit.
- Dùng nhiều connection/database nhưng tưởng là một transaction.
- Catch exception rồi không rethrow khiến transaction commit nửa vời.
- Query model qua read replica trong lúc đang lock trên primary.
- Dùng `updateOrCreate` cho hot unique path mà không có unique index.
- Chạy `Model::withoutEvents()` rồi quên audit/outbox thay thế.
- Retry closure có side effect ngoài DB.
- Dùng `lockForUpdate()` ngoài transaction.
- Dựa vào validation để bảo vệ uniqueness thay vì constraint.

Review phải trace connection, transaction boundary, event dispatch và queue timing;
không kết luận từ tên method `transaction()` rằng toàn flow đã atomic.

## 21. Constraint-driven design

Constraint là executable specification của domain. Mỗi rule quan trọng nên có một
lớp bảo vệ gần source of truth nhất:

```text
UX validation → application policy → transaction → database constraint
```

Ví dụ “một active subscription cho mỗi tenant” cần unique partial/index strategy
phù hợp engine; validation chỉ giúp thông báo sớm nhưng không ngăn hai request cùng
đi qua. Khi database không hỗ trợ constraint mong muốn, phải nói rõ race window,
lock/serialization strategy và reconciliation.

Review schema theo các câu hỏi:

- `NULL` có nghĩa là unknown, not applicable hay chưa xử lý?
- uniqueness scope là global, tenant, time window hay version?
- foreign key khi resource bị xóa là restrict, cascade, set null hay tombstone?
- decimal/amount/currency/rounding có được biểu diễn lossless không?
- audit/history có được update/delete hay correction bằng entry mới?
- constraint có chạy được trong mixed-version migration không?

## 22. Evidence of correctness

Một thiết kế concurrency không hoàn chỉnh nếu chỉ có diagram và unit test tuần tự.
Evidence nên xếp theo độ mạnh:

```text
constraint/property → integration transaction test
→ concurrent stress test → fault injection
→ production invariant/reconciliation monitor
```

Mỗi invariant cần có test oracle độc lập với implementation. Ví dụ không kiểm tra
“method reserve trả true”, mà kiểm tra `committed + active_reserved <= stock` sau khi
100 worker chạy đồng thời, retry và crash tại các điểm khác nhau.

Khi test fail, lưu seed, interleaving, transaction trace, database engine/version,
isolation level và timing. Nếu không lưu được, lỗi concurrency sẽ khó tái hiện hơn
bug thông thường.


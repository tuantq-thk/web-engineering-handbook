# 🧪 Database testing & correctness lab

Database test tốt không chỉ xác nhận query trả đúng fixture nhỏ. Nó phải chứng minh
invariant dưới concurrency, retry, migration, replica lag, crash và dữ liệu bẩn gần
production.

## 1. Test pyramid cho database

```text
unit/value object
  → query/constraint integration
  → transaction/use-case integration
  → concurrent stress/fault injection
  → staging load/restore/reconciliation
```

| Tầng | Bắt gì | Không chứng minh được |
|---|---|---|
| Unit | money, mapper, state transition | lock/engine behavior |
| Integration | SQL, FK, unique, transaction | production load |
| Use case | policy + DB + outbox | multi-node timing đầy đủ |
| Concurrency | race/deadlock/version | mọi interleaving có thể có |
| Load/failure | saturation/recovery | semantic correctness nếu thiếu oracle |

Test phải chạy trên database engine/version gần production. SQLite in-memory tiện
cho unit nhưng không đại diện cho lock, isolation, JSON, index hoặc constraint của
MySQL/PostgreSQL production.

## 2. Invariant/property test

Property test tạo nhiều state/input rồi kiểm tra rule không đổi:

- stock không âm và không oversell;
- ledger mỗi journal entry cân bằng debit/credit;
- một idempotency key chỉ có một logical result;
- version không giảm;
- projection rebuild khớp source;
- tenant không đọc resource ngoài scope;
- outbox/inbox dedupe không tạo side effect thứ hai.

Không chỉ assert exception. Sau test cần query database để kiểm tra row count, state,
balance, event count, audit và projection. Với dữ liệu ngẫu nhiên, lưu seed để replay.

## 3. Concurrency harness

Harness tối thiểu cần:

1. tạo state boundary, ví dụ stock = 1 hoặc version = 7;
2. mở N worker/process thật, không chỉ gọi method tuần tự;
3. barrier để các transaction bắt đầu gần đồng thời;
4. inject delay sau read/before commit để mở race window;
5. retry theo policy production;
6. crash một worker trước/sau commit;
7. thu thập result, exception, timing và transaction trace;
8. chạy invariant checker sau khi tất cả hoàn tất.

Các case nên có: same row, different rows with shared invariant, duplicate command,
out-of-order event, deadlock, lock timeout, replica stale và cache stale.

## 4. Fault injection

Inject failure tại từng boundary:

```text
before DB begin
after first write
before commit
after commit/before response
after outbox insert/before relay
after publish/before ack
provider accepted/before local update
```

Oracle phải nói rõ state `failed`, `pending`, `unknown` hay `manual_review`. Không
được để test tự động coi mọi timeout là failed rồi che mất double side effect.

## 5. Laravel test patterns

```php
it('does not oversell the last unit', function () {
    $sku = Inventory::factory()->create(['available' => 1]);

    $results = runConcurrently(20, fn () =>
        app(ReserveStock::class)->handle($sku->id, 1, idempotencyKey())
    );

    expect(successfulReservations($results))->toBe(1);
    expect($sku->fresh()->available)->toBe(0);
    expect($sku->fresh()->available)->toBeGreaterThanOrEqual(0);
});
```

Trong test thực tế, `runConcurrently` phải tạo process/connection đủ độc lập; gọi
20 lần trong một process không tạo ra cùng race. Test transaction phải assert outbox
được commit cùng state và không dispatch trước commit.

Test negative tenant:

```php
$otherTenantProject = Project::factory()->for($otherTenant)->create();

actingAs($userFromTenantA)
    ->getJson("/api/projects/{$otherTenantProject->id}")
    ->assertNotFound();
```

Response 404 hay 403 là contract cần chọn; oracle bắt buộc là không leak resource,
metadata hoặc timing khác biệt đáng kể ngoài policy.

## 6. Migration and compatibility test

Mỗi migration quan trọng cần test matrix:

| App | Schema | Kết quả |
|---|---|---|
| old | before | baseline |
| old | expanded | vẫn đọc/ghi được |
| new | expanded | feature mới hoạt động |
| old worker | expanded | queue không crash |
| new worker | mixed data | fallback/adapter đúng |
| new | contracted | chỉ sau observation window |

Backfill test phải kiểm tra checkpoint, retry, duplicate, concurrent edit, checksum,
partial failure và rollback/forward-fix. Không chỉ assert số row cuối; cần kiểm tra
semantic mapping và dữ liệu không bị truncate.

## 7. Load test và capacity oracle

Workload phải có:

- steady state và burst;
- read/write ratio thực tế;
- hot tenant/SKU/account;
- connection pool đầy;
- lock contention/deadlock;
- cache cold/warm;
- replica lag;
- long-running report/batch cùng OLTP.

Oracle gồm p95/p99, throughput, error/timeout, lock wait, deadlock, rows examined,
DB CPU/IO, connection saturation, replica lag và business invariant. Average latency
không được che p99 hoặc chỉ số correctness.

## 8. Data fixtures và production-like realism

Fixture tốt phải mô phỏng:

- skew: một tenant lớn hơn nhiều tenant khác;
- duplicate/near-duplicate và dữ liệu legacy;
- timezone/DST, Unicode, null/empty semantics;
- long text/blob và payload lớn;
- orphan/soft-deleted/expired resource;
- state cũ từ nhiều version;
- hot key và burst timestamp.

Không dùng production PII nguyên bản. Mask/tokenize nhưng giữ cardinality, distribution,
foreign key và index selectivity đủ gần để benchmark có ý nghĩa.

## 9. Reconciliation và invariant monitor

Một số invariant nên chạy định kỳ ngoài test:

```text
sum(active reservations) + committed <= stock
sum(debit) = sum(credit) per journal
outbox delivered/failed/pending age trong SLA
projection version không vượt source
tenant_id của cache/search/export khớp resource
```

Monitor không tự sửa dữ liệu mù. Khi phát hiện mismatch, lưu snapshot, freeze action
liên quan nếu cần, tạo reconciliation run và phân loại root cause trước correction.

## 10. Testing anti-pattern

| Anti-pattern | Vấn đề | Thay bằng |
|---|---|---|
| chỉ dùng SQLite | khác engine/lock | container DB production-like |
| fixture nhỏ | plan/lock không đại diện | scale + skewed dataset |
| sleep để test race | flaky, không kiểm soát | barrier + controlled delay |
| assert HTTP 200 | không chứng minh state | invariant/state/side-effect oracle |
| retry test một lần | bỏ qua duplicate/crash | fault matrix + replay |
| mock mọi provider | không biết timeout semantics | contract + sandbox/reconcile |
| reset DB giữa mọi test | bỏ qua migration/restore | migration/backup drill riêng |

## 11. Checklist release

- [ ] Mỗi critical invariant có oracle tự động.
- [ ] Concurrency test dùng nhiều connection/process.
- [ ] Deadlock/timeout/retry có test và giới hạn.
- [ ] Outbox/inbox duplicate và out-of-order đã test.
- [ ] Migration mixed-version đã test.
- [ ] Load test có hot key, burst và pool saturation.
- [ ] Fixture không chứa PII nhưng giữ distribution.
- [ ] Restore/reconciliation có test định kỳ.
- [ ] Failure evidence lưu seed/trace/version.

## Câu hỏi interview

- Vì sao test tuần tự xanh nhưng production vẫn oversell?
- Làm sao tạo race window ổn định thay vì `sleep(1)`?
- Oracle nào chứng minh outbox không mất event và không duplicate side effect?
- Khi nào SQLite test tạo false confidence?
- Làm sao test migration khi old worker vẫn chạy?

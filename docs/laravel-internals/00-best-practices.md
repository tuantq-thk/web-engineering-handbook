# Laravel best practices: architecture, reliability và production

> Baseline: Laravel 13.x theo catalog nội bộ, PHP 8.3+, nhưng mọi API cần đối chiếu `composer.lock`, driver và runtime thật.

## Mental model trước khi chọn API

Laravel là composition graph + request pipeline + persistence/side-effect system. Mỗi feature cần trả lời:

1. Dependency được resolve ở đâu và lifetime là gì?
2. Actor/tenant/resource được xác định và authorize ở đâu?
3. Transaction commit ở boundary nào?
4. Side effect có thể duplicate, stale, reorder hoặc mất không?
5. Evidence nào chứng minh behavior trên driver/runtime thật?

```text
entry → bootstrap/container/providers → middleware/router/binding
→ request validation/policy → use case → DB transaction
→ outbox/queue/external effect → response/notification/reconciliation
```

## 1. Application structure và dependency

- Controller/command/job nên orchestration mỏng.
- Use case/application service giữ workflow và transaction boundary.
- Domain object/value object giữ invariant thuần.
- Repository/adapter cách ly query/external provider khi cần variation.
- Provider là composition root; binding ở đó, không rải `app()`.
- Constructor injection cho dependency thật; facade ở framework/application boundary.

```php
final class CreateOrder
{
    public function __construct(
        private OrderRepository $orders,
        private PriceCalculator $prices,
        private Connection $db,
    ) {}

    public function handle(CreateOrderData $input): Order
    {
        return $this->db->transaction(fn () => $this->orders->create(
            $input->withTotal($this->prices->calculate($input)),
        ));
    }
}
```

Đừng tạo interface pass-through cho mọi class; abstraction chỉ đáng giá khi có variation, external boundary, policy hoặc test seam.

## 2. Container và provider

- `bind` cho transient; `singleton` cho stateless/immutable shared service; `scoped` cho request/job lifecycle trong worker/Octane.
- Contextual binding khi implementation phụ thuộc consumer.
- `resolving/afterResolving` cho instrumentation/configuration, không chứa business mutation.
- `extend` cho decoration; `tag` cho nhiều implementation; `rebinding` cho dependency reload.
- `register()` bind/config; `boot()` nối route/view/event/macro sau khi service sẵn sàng.
- Không query tenant, gọi network hoặc dispatch job trong provider boot.

**So sánh:** singleton giảm boot cost nhưng có thể leak request state; scoped an toàn hơn cho context nhưng cần runtime hỗ trợ flush; transient dễ reasoning nhưng tốn allocation.

## 3. HTTP boundary

Thứ tự thường là auth → tenant/context → route binding → Form Request → policy → use case. Middleware không phải business invariant duy nhất vì job/CLI có thể bypass HTTP.

```php
$order = $tenant->orders()->whereKey($id)->firstOrFail();
$request->authorize('update', $order);
$order = $updateOrder->handle($order, $request->safe()->all());
return new OrderResource($order->fresh());
```

- Binding chọn resource; policy authorize action; validation giới hạn input; use case giữ state transition.
- `tenant_id/user_id/role` trong body không phải source of truth.
- 401 = chưa authenticate; 403 = đã authenticate nhưng bị deny; 404 có thể dùng để giảm enumeration theo contract.
- Streaming/download authorize trước khi gửi headers.

## 4. Form Request và validation

- `authorize()` chỉ quyết định access, không validate business transition.
- `prepareForValidation()` normalize input, không tự nâng privilege.
- `rules()` allowlist nested input; thêm size/count/depth bounds.
- `safe()/validated()` là output boundary; không `$request->all()` vào mass assignment.
- `after()`/validator hook cho cross-field check nhẹ; domain invariant vẫn ở use case/DB.
- File upload cần quarantine/content validation/private storage, không tin MIME/extension client.

## 5. Route binding và authorization

Implicit binding tiện nhưng không tự scoped tenant. Dùng relation/explicit binding cho nested resource; `withTrashed`/`missing` cần policy/response rõ. Binding không khóa row và không thay optimistic concurrency.

**Tip:** luôn test parent A + child B, soft delete, alternate key, UUID/ULID, missing model và gọi cùng use case từ job/command.

## 6. Eloquent và query shape

- `with/withOnly/load/loadMissing/withCount/withExists/withWhereHas` theo đúng response contract.
- Select foreign key cần cho relation.
- Bật `preventLazyLoading` trong test/development để bắt N+1.
- `chunkById/lazyById/cursor` cho dataset lớn; `get()` chỉ khi cardinality bounded.
- `upsert/bulk update` nhanh nhưng có thể bypass model events/observers.
- Global scope là guardrail, không phải security boundary; raw query/bulk path phải tự scope.
- Resource dùng `whenLoaded` để không lazy-load ngầm.

```php
$orders = Order::query()
    ->select(['id', 'tenant_id', 'customer_id', 'status', 'created_at'])
    ->withOnly('customer:id,name')
    ->withCount('items')
    ->where('tenant_id', $tenantId)
    ->latest('id')
    ->cursorPaginate(50);
```

## 7. Dirty state và persistence

`isDirty/getDirty` trước save; `wasChanged/getChanges` sau save; `getOriginal/getRawOriginal` khác cast/snapshot semantics. Dirty checking không phải optimistic locking.

- Audit cần biết snapshot trước/sau.
- Concurrent update cần version/conditional update/lock.
- Cast JSON/timezone/money phải test null/raw/canonical value.
- `saveQuietly/updateQuietly` chỉ dùng khi side effect đã có explicit path.

## 8. Transaction và outbox

Transaction chỉ atomic trên connection của nó. Không gọi payment/email/HTTP/storage trong transaction dài.

```php
DB::transaction(function () use ($order, $eventId): void {
    $order->update(['status' => 'paid']);
    OutboxMessage::create(['id' => $eventId, 'type' => 'OrderPaid.v1']);
});

// publisher/consumer xử lý retry + dedupe sau commit
```

- `afterCommit` giải quyết timing/visibility, không đóng commit→broker gap.
- Outbox bảo vệ intent; inbox/unique key bảo vệ consumer duplicate.
- Deadlock retry chỉ khi callback không có external side effect hoặc side effect idempotent.
- Hai database transaction không phải distributed transaction.

## 9. Jobs, events và listeners

- Job nhận ID/version, không serialize service/model graph lớn.
- Timeout job < visibility timeout; provider timeout < overall deadline.
- `tries/backoff/retryUntil/maxExceptions/failed` là attempt policy, không phải idempotency.
- `ShouldBeUnique` giảm enqueue duplicate; `WithoutOverlapping` bảo vệ running overlap; cả hai không thay DB constraint.
- Event/listener eventual consistency; version payload, after-commit và replay path.
- Observer phù hợp cache/audit phụ; invariant quan trọng không nằm duy nhất trong observer.

## 10. Cache, locks và rate limit

- Key phải có namespace/version/tenant/resource; không cache private response bằng key chung.
- Cache freshness policy: TTL, stale-while-revalidate, negative cache, invalidation.
- Lock cần shared store, TTL, owner token, release trong finally và fencing cho work dài.
- Rate limit key theo actor/tenant/IP abuse model; có response `Retry-After`.
- Cache fake không chứng minh atomicity/driver failure; test Redis/shared driver.

**Sai lầm:** dùng cache lock thay unique constraint; dùng `remember()` để giải quyết authorization; retry khi lock hết hạn mà không có fencing.

## 11. Scheduler và notifications

Scheduler là trigger, không phải exactly-once. `withoutOverlapping/onOneServer` giảm duplicate nhưng task vẫn phải idempotent/checkpoint. Công việc dài nên enqueue job.

Notification channel có semantics khác nhau: database write, mail accepted, broadcast có thể mất. Queue sau commit, redact PII, channel-specific retry và delivery status thật.

## 12. External HTTP và webhook

- Có connect timeout, total timeout, payload cap, deadline tổng và retry budget.
- Retry chỉ transient + idempotent; timeout sau commit là ambiguous, cần reconcile.
- Webhook verify raw bytes, timestamp/replay window, inbox unique event ID, ACK sau durable intent.
- Không tin redirect URL/provider response để cấp quyền.

```php
$response = Http::connectTimeout(2)
    ->timeout(8)
    ->retry([100, 250, 500], throw: false)
    ->withHeaders(['Idempotency-Key' => $operationId])
    ->post($url, $payload);
```

## 13. Multi-tenancy và security

Defense-in-depth: trusted tenant resolve → membership → scoped query → policy → DB composite constraint → partition cache/file/search/broadcast → negative test.

- Global scope không bảo vệ `DB::table`, raw SQL, export, queue hoặc file.
- Signed URL bảo vệ integrity/expiry, không tự đảm bảo authorization hiện tại.
- Rate limit route không bảo vệ job/console.
- Log correlation ID nhưng redact token/PII; audit actor/target/decision/reason.
- Threat model IDOR, replay, SSRF, upload abuse, exhaustion và credential stuffing.

## 14. Runtime và deploy

FPM request lifecycle khác queue worker/Octane. Singleton/static mutable state có thể leak giữa job/request; dùng scoped context, clear trong finally và test hai tenant liên tiếp.

Deploy: build immutable artifact → expand schema → cache config/routes/views → compatible reader/writer → drain/restart workers → smoke → observe → cleanup sau window.

- `composer.lock`/PHP/driver/package matrix là release input.
- Rollback code không rollback migration, cache, index hoặc old payload tự động.
- Health tách liveness/readiness; metric phải có owner/runbook.

## 15. Testing và evidence

| Claim | Test phù hợp | Fake chưa chứng minh |
|---|---|---|
| auth/tenant | HTTP matrix + direct use case | happy path |
| N+1 | query count + dataset | có `with()` trong code |
| retry | worker/integration | queue fake |
| lock | concurrent real driver | unit một process |
| transaction | real DB/driver | SQLite khác engine |
| deploy | cache/artifact/old payload smoke | unit pass |

Test failure trước happy path: duplicate, timeout trước/sau commit, stale read, wrong tenant, worker restart, client disconnect, provider 429/5xx.

## Decision guide nhanh

| Nếu mục tiêu là... | Chọn... | Đừng nhầm với... |
|---|---|---|
| thay implementation | container binding/interface | facade static call |
| bảo vệ resource | scoped query + policy | auth check |
| durable side effect | queue/outbox | `dispatchAfterResponse` |
| tránh double work | unique/lock + idempotency | TTL cache |
| scale read | eager/query/read model | tăng worker mù |
| giảm latency | cache có freshness policy | cache authorization |
| migration an toàn | expand/contract | drop/rename ngay |

## Checklist trước khi merge

- Có code path nào bypass HTTP middleware nhưng vẫn đúng authorization không?
- Input có canonicalize/allowlist/size bound không?
- Query có scope, selected columns và query budget không?
- State transition có constraint/version/lock không?
- Transaction có external I/O không?
- Retry có idempotency key/deadline không?
- Payload/worker cũ có tương thích không?
- Cache/file/search/broadcast có tenant boundary không?
- Test chứng minh driver/runtime nào và giới hạn evidence là gì?

## 16. Naming convention cho Laravel

| Layer | Naming nên dùng | Lý do |
|---|---|---|
| Action/use case | `CapturePayment`, `PublishInvoice` | nói business intent |
| Job | `SyncCustomerToCrm` | nói side effect/destination |
| Event | `OrderPaid`/`OrderPaidV1` | state fact + version |
| Policy | `update`, `viewReport` | actor action |
| Form Request | `UpdateOrderRequest` | input contract |
| Resource | `OrderResource` | representation boundary |
| Query scope | `scopePaid`, `forTenant` | query predicate rõ |
| Cache key | `orders:v2:{tenant}:{id}` | version/partition explicit |

Tránh `CommonService`, `Helper`, `ProcessData`, `HandleJob` mơ hồ. Tên `CreateOrder`
nên là command có invariant; tên `OrderRepository` không nên giả vờ là source of
truth nếu chỉ là query adapter. Event dùng past tense cho fact (`OrderPaid`), job dùng
imperative (`CapturePayment`), policy dùng action (`update`).

## 17. Readability và source reading

Đọc một feature theo trace: route → middleware → binding → Form Request → controller
→ use case → model/query → transaction → event/job → response. Mở test song song để
biết behavior nào là contract.

Review code theo 5 câu hỏi:

1. Ai sở hữu invariant?
2. Query có scope/column/relation budget không?
3. Side effect commit trước hay sau DB?
4. Retry/duplicate/stale state xử lý ở đâu?
5. Code path từ queue/CLI/export có bypass HTTP rule không?

Đọc framework source theo public API → contract/test → implementation detail. Không
copy private method hoặc assume một implementation của Redis/DB là framework guarantee.

## 18. So sánh API và lựa chọn

| Mục tiêu | Ưu tiên | Không dùng thay thế |
|---|---|---|
| Dependency | constructor injection | service locator rải rác |
| Resource access | scoped query + policy | `auth()->check()` |
| Validation | Form Request + safe data | `$request->all()` |
| Large read | cursor/lazy/chunkById | `get()` vô hạn |
| Durable work | queue/outbox | after response |
| Atomic DB | transaction + constraint | cache lock đơn độc |
| Freshness | cache policy + invalidation | cache authorization |
| External retry | deadline/idempotency/reconcile | retry mọi exception |
| Package extension | contract/provider | fork core thiếu lý do |

## 19. Performance checklist

- Đặt query budget cho endpoint/Resource; bật lazy-loading guard trong test.
- `select` field cần thiết, eager-load đúng relation, tránh nested over-fetch.
- Paginate/cursor/chunk dataset lớn; kiểm tra index bằng EXPLAIN.
- Tính worker concurrency × DB pool × provider quota trước khi scale.
- Cache read expensive với TTL/stale policy; đo hit/miss và invalidation lag.
- Job timeout nhỏ hơn visibility timeout; retry budget nằm trong deadline.
- Không gọi external service trong transaction; không giữ lock qua network.
- Đo p50/p95/p99, query/lock, queue age, RSS và downstream latency.

Performance fix tốt phải giữ correctness: query ít hơn nhưng không được bỏ tenant/policy; cache nhanh hơn nhưng không leak; retry nhiều hơn nhưng không double-charge.

## 20. Code review checklist theo failure

| Failure | Cần tìm |
|---|---|
| Duplicate | unique key/idempotency/inbox |
| Timeout | deadline/provider state/reconcile |
| Stale | version/updated_at/replica policy |
| Partial success | workflow state/compensation |
| Worker crash | durable intent/retry/checkpoint |
| Tenant leak | every query/side channel |
| Deploy drift | cache/old payload/worker reload |
| N+1 | Resource/accessor/lazy-load |

Happy path pass không đủ. Mỗi PR nên có ít nhất một negative test cho failure chính,
ghi rõ test fake hay real driver, và một runbook nếu failure cần operator.

## 21. Tips/tricks có điều kiện

- `withoutEvents/withoutGlobalScopes` chỉ dùng trong explicit admin/backfill path, kèm audit và test.
- `saveQuietly/updateQuietly` không được là cách né invariant; side effect phải rebuildable.
- `afterCommit` giải quyết thứ tự visibility, không đảm bảo broker không mất intent.
- `ShouldBeUnique` giảm enqueue duplicate, không thay unique DB/provider idempotency.
- `Cache::remember` không thay policy; authorize trước cache hoặc key theo policy scope.
- `dispatchSync` đưa latency/failure vào request; chỉ dùng cho việc nhỏ, deterministic.
- `rescue` chỉ cho optional read/telemetry; không nuốt payment/auth/invariant error.
- `onOneServer`/`withoutOverlapping` cần shared cache và TTL phù hợp.
- `Model::preventLazyLoading` dùng để bắt regression, nhưng query budget vẫn cần dataset.
- `MassPrunable` nhanh nhưng bypass model events; phải có audit/index cleanup path.
- `Storage::temporaryUrl` là bearer URL; TTL ngắn không thay revoke/authorization.
- `Mail::fake/Queue::fake` chứng minh dispatch, không chứng minh provider delivery.

## 22. Reading order theo vấn đề

| Khi gặp vấn đề | Đọc trước | Sau đó |
|---|---|---|
| request chậm | lifecycle, middleware, Eloquent | operations/performance |
| duplicate payment | transactions, jobs | outbox/external resilience |
| cross-tenant leak | auth/binding | multi-tenancy/security |
| N+1 | relationships/resources | verification/performance |
| worker state leak | runtime | container/scoped binding |
| deploy queue fail | caches/runtime | upgrade/reliable workflows |

## 23. Definition of done cho feature

- Request/command/queue entry point đều enforce đúng principal/tenant.
- Input validated và normalized; response allowlist field/relation.
- DB invariant có constraint/transaction/version strategy.
- External side effect có deadline, idempotency, retry/reconcile.
- Cache/search/file/broadcast partition đúng boundary.
- Old job/client/schema compatibility được kiểm tra.
- Metrics/log/audit không lộ PII và có owner/runbook.
- Feature test + negative/failure test + driver proof phù hợp.
- Tài liệu ghi rõ assumption/version/driver và giới hạn evidence.

## 24. Vertical slice sample: create order

```php
final class CreateOrder
{
    public function __construct(
        private OrderRepository $orders,
        private PriceCalculator $prices,
        private Connection $db,
    ) {}

    public function handle(CreateOrderData $data): Order
    {
        return $this->db->transaction(function () use ($data): Order {
            $order = $this->orders->createPending(
                tenantId: $data->tenantId,
                customerId: $data->customerId,
                total: $this->prices->calculate($data->lines),
            );

            $this->orders->recordOutbox($order->id, 'OrderCreated.v1');
            return $order;
        });
    }
}
```

HTTP controller chỉ authenticate/validate/gọi use case/serialize. Job/command có thể
gọi cùng use case nhưng phải tự resolve tenant/principal policy phù hợp. Repository
không nên âm thầm gửi email hoặc gọi payment.

## 25. Naming convention và module layout

| Laravel object | Naming | Trách nhiệm |
|---|---|---|
| Form Request | `UpdateOrderRequest` | input/authorization HTTP |
| Action/use case | `CapturePayment` | command + invariant workflow |
| Query | `OrdersForDashboard` | read shape/performance |
| Job | `SyncOrderToCrm` | durable attempt |
| Event | `OrderPaid` | fact đã xảy ra |
| Listener | `SendReceiptForOrderPaid` | reaction phụ |
| Policy | `update`, `viewInvoice` | actor/action decision |
| Resource | `OrderResource` | output allowlist |
| Scope | `scopePaid`, `forTenant` | reusable predicate |

Event dùng past tense vì biểu diễn fact; Job/Action dùng imperative vì yêu cầu hành
động. Tránh `CommonService`, `ProcessData`, `HandleEverything`. Nếu module lớn, tổ
chức theo feature/vertical slice để request, action, policy, resource, job và test
cùng boundary; không ép mọi code vào thư mục type-only.

## 26. Readability và cách đọc source

Trace feature theo chuỗi:

`route → middleware → binding → request → controller → use case → query/transaction → event/job → response`.

Đọc public docs/API contract trước; sau đó xem framework test; cuối cùng mới xem
implementation detail. Khi debug container, tìm binding/lifetime/resolution hook. Khi
debug Eloquent, log SQL/query count/connection/transaction. Khi debug queue, xem payload
restore/visibility/attempt/failed record.

Comment nên giải thích why/constraint/version assumption, không mô tả lại `save()` làm
gì. Tách refactor naming khỏi behavior/driver change để review diff có oracle rõ.

## 27. So sánh abstraction và lựa chọn

| Mục tiêu | Ưu tiên | Trade-off |
|---|---|---|
| DI | constructor binding | wiring nhiều hơn, dependency rõ |
| Facade | ergonomic app boundary | dependency bị che |
| Repository | query variation/read model | pass-through abstraction |
| Resource | response allowlist | cần explicit relation loading |
| Observer | audit/cache phụ | bypass bởi bulk/quiet/raw |
| Event/listener | decouple side effect | eventual/duplicate/replay |
| Job | durable attempt | retry/idempotency complexity |
| Outbox | không mất intent DB | publisher/retention vận hành |

Chọn abstraction theo failure/variation thật. Nếu repository chỉ gọi một method ORM
và không tạo policy/query seam, nó có thể làm trace khó hơn mà không tăng giá trị.

## 28. Performance/capacity checklist

- Endpoint: query count/time, selected columns, eager relation, payload bytes, p95/p99.
- Eloquent: `preventLazyLoading`, `whenLoaded`, `withOnly`, `withCount`, cursor/chunk.
- DB: EXPLAIN, index/cardinality, lock wait, pool size, replica lag.
- Queue: age, attempts, runtime, visibility, worker concurrency, memory.
- Cache: hit/miss, key cardinality, TTL/stale window, invalidation lag.
- HTTP provider: connect/total timeout, quota, retry budget, request ID.
- Octane/worker: state reset, RSS slope, restart/drain.

Tăng worker có thể làm DB pool/lock/downstream quota quá tải. Cache có thể giảm query
nhưng nếu key thiếu tenant/actor thì biến performance optimization thành data leak.

## 29. Failure-first design

Viết failure matrix trước implementation:

| Window | Có thể xảy ra | Recovery |
|---|---|---|
| DB rollback | order không tạo | client retry/idempotency |
| commit trước dispatch | intent pending | outbox publisher |
| publish trước mark | duplicate | inbox/unique consumer |
| provider timeout sau commit | unknown | provider lookup/reconcile |
| worker crash | retry | idempotent job/checkpoint |
| stale replica | read cũ | primary/sticky/read model |
| tenant bypass | data leak | scope/policy/constraint/test |

Happy path chỉ chứng minh một branch. Mỗi side effect phải có trạng thái pending/failed
hoặc reconciliation nếu kết quả không chắc chắn.

## 30. Cache/queue/event anti-confusion

- Cache là freshness optimization, không phải source of truth.
- Lock là coordination, không phải uniqueness guarantee.
- Queue là delivery attempt, không phải exactly-once.
- Event là fact/notification, không phải transaction rollback.
- `afterCommit` là ordering/visibility, không phải outbox durability.
- `ShouldBeUnique` là enqueue dedupe, không phải business idempotency.
- `withoutOverlapping` là running lock, không phải state transition.

## 31. Security và multi-tenancy review

Trace cùng một resource qua HTTP detail, export, download, queue, command, search,
cache và broadcast. Mỗi path phải có tenant scope + policy phù hợp; global scope hoặc
auth middleware không đủ.

Test IDOR, wrong parent/child, replay, SSRF redirect, upload size/content, rate-limit
exhaustion, disabled user, revoked token và log redaction. Signed URL có expiry nhưng
vẫn là bearer credential; authorize trước khi cấp.

## 32. Deploy/upgrade checklist

- `composer.lock`, PHP, Laravel, package, DB/queue/cache driver matrix.
- Config/route/view cache được build từ đúng environment.
- Old worker đọc payload mới; new worker đọc payload cũ.
- Migration expand/contract, không drop/rename sớm.
- Drain/restart queue/Octane sau artifact switch.
- Health tách liveness/readiness và không lộ secret.
- Smoke HTTP, queue, DB, cache, external sandbox.
- Observe error/p95/queue age/RSS trước cleanup.

## 33. Test oracle theo boundary

| Boundary | Test | Không đủ nếu chỉ dùng |
|---|---|---|
| HTTP/auth | feature matrix | unit controller |
| Validation | request rules/input shape | happy JSON |
| Eloquent | real DB/query budget | mocked model |
| Queue | serialize/worker retry | `Queue::fake()` |
| Cache lock | concurrent shared store | one-process fake |
| External | fake + sandbox/reconcile | fake only |
| Deploy | artifact/old payload smoke | unit pass |

## 34. Definition of done

- [ ] Naming mô tả actor/action/state/side effect.
- [ ] HTTP, job, command và export không có authorization bypass.
- [ ] Query có tenant scope, column/relation budget và index evidence.
- [ ] Transaction/constraint/version bảo vệ invariant.
- [ ] External call có timeout/deadline/idempotency/reconcile.
- [ ] Cache/queue/event semantics được ghi rõ.
- [ ] Old payload/schema/client compatibility đã test.
- [ ] Metrics/log/audit không leak PII và có runbook.
- [ ] Failure/negative test tồn tại, không chỉ happy path.

## 35. Full flow: order mutation an toàn

```php
final class UpdateOrderRequest extends FormRequest
{
    public function authorize(): bool
    {
        return $this->user()?->can('update', $this->route('order')) ?? false;
    }

    public function rules(): array
    {
        return ['note' => ['sometimes', 'string', 'max:500']];
    }
}

final class UpdateOrder
{
    public function handle(Order $order, array $data): Order
    {
        return DB::transaction(function () use ($order, $data): Order {
            $order->update($data);
            OutboxMessage::create(['type' => 'OrderUpdated.v1', 'aggregate_id' => $order->id]);
            return $order->fresh();
        });
    }
}
```

Request authorize là lớp HTTP; use case vẫn cần kiểm tra invariant nếu có job/command
caller. Outbox record nằm cùng transaction; resource serialize sau commit/state refresh.

## 36. Provider/container review bằng sample

```php
final class PaymentServiceProvider extends ServiceProvider
{
    public function register(): void
    {
        $this->app->singleton(PaymentGateway::class, function ($app) {
            return new StripeGateway($app['config']['services.stripe']);
        });
    }

    public function boot(): void
    {
        $this->loadRoutesFrom(__DIR__.'/../routes/web.php');
    }
}
```

`register` không gọi network/query/request state; `boot` chỉ nối framework integration.
Singleton chỉ hợp client stateless/config immutable; nếu client giữ tenant/request state,
dùng scoped hoặc tạo theo operation.

## 37. Eloquent query review

```php
$orders = Order::query()
    ->whereBelongsTo($tenant)
    ->where('status', OrderStatus::Paid)
    ->select(['id', 'tenant_id', 'customer_id', 'status', 'created_at'])
    ->withOnly('customer:id,name')
    ->withExists('items')
    ->cursorPaginate(50);
```

Review query theo 5 câu hỏi: predicate tenant ở đâu, index nào hỗ trợ, relation nào
được load, resource có lazy-load không, pagination có stable order không. `with()`
giảm N+1 nhưng không chữa query scope/authorization; Resource `whenLoaded` tránh
phát sinh query ngoài contract.

## 38. Queue reliability review

```php
final class SyncOrderToCrm implements ShouldQueue
{
    public int $tries = 5;
    public int $timeout = 30;

    public function backoff(): array
    {
        return [10, 30, 120];
    }

    public function handle(CrmClient $crm): void
    {
        $order = Order::findOrFail($this->orderId);
        $crm->upsert('order-'.$order->id, $order->toCrmPayload());
    }
}
```

Job thực tế cần idempotency ở CRM hoặc local operation table; `tries/backoff` chỉ
điều khiển attempt. Timeout phải nhỏ hơn visibility timeout, payload chỉ chứa ID,
và job cần xử lý deleted/missing model theo policy.

## 39. API contract và representation

- Resource là allowlist, không phải authorization.
- Include/filter/sort phải map qua allowlist, có query/cost budget.
- Error có stable code/details/request ID, client không parse message tự do.
- Cursor pagination cần unique tie-breaker.
- Private response có `Cache-Control` phù hợp; CDN không thay policy.
- Additive field vẫn có thể breaking với strict client hoặc query budget.

## 40. Cache/lock decision table

| Tình huống | Chọn | Điều kiện |
|---|---|---|
| expensive read | cache remember/flexible | stale policy + tenant key |
| prevent duplicate enqueue | unique job | shared lock + expiry |
| serialize critical section | atomic lock | TTL/owner/fencing |
| protect quota | rate limiter | stable abuse key |
| prevent data race | DB constraint/transaction | authority ở DB |

Không dùng cache TTL như lock, không dùng lock thay unique constraint và không dùng
cache hit để bỏ qua authorization.

## 41. Observability phải có action

Log: event/decision/error context; metric: count/latency/age; trace: boundary timing.
Structured fields nên có release SHA, route/job, operation ID, tenant pseudonym và
provider request ID; không log token/raw body/secret.

```php
Log::warning('payment_reconciliation_pending', [
    'operation_id' => $operationId,
    'provider_request_id' => $providerRequestId,
    'age_seconds' => $pendingAge,
    'release' => $releaseSha,
]);
```

Mỗi alert cần owner, threshold, mitigation, rollback và repair runbook. Log không có
action chỉ tăng chi phí; metric cardinality tenant/user quá cao có thể làm monitoring
chậm hoặc đắt.

## 42. Test sample theo boundary

```php
it('does not publish before the order commits', function () {
    Event::fake();

    DB::transaction(function () {
        $order = Order::factory()->create();
        OrderPaid::dispatch($order)->afterCommit();
        Event::assertNotDispatched(OrderPaid::class);
    });

    Event::assertDispatched(OrderPaid::class);
});
```

Đây là framework-level evidence về timing; không chứng minh broker delivery. Thêm
real queue/DB test cho serialization, retry, duplicate và failed job.

## 43. Upgrade-safe implementation

- Dùng API public/documented trước private internals.
- Đọc release notes/upgrade guide trước đổi middleware/provider/config.
- Schema expand trước code reader mới; cleanup sau worker/client drain.
- Giữ old job payload deserializable trong compatibility window.
- Test config/route/view cache và package discovery trên clean artifact.
- Ghi version/driver assumption cạnh sample nhạy version.

## 44. Anti-pattern nâng cao

- Global scope được dùng như security duy nhất.
- Observer là nơi duy nhất cập nhật ledger/payment invariant.
- Event listener được giả định chạy ngay và đúng một lần.
- `afterCommit` bị hiểu là outbox.
- `Queue::fake` được dùng làm proof provider/worker.
- `Cache::remember` được dùng để cache kết quả authorization.
- `withoutEvents`/`withoutGlobalScopes` không có audit/rebuild path.
- Tăng worker/timeout để che N+1, lock contention hoặc provider quota.
- Controller chứa query, transaction, provider call và representation cùng lúc.

## Liên quan

- [Laravel request lifecycle](01-mental-model.md)
- [Transactions](19-transactions.md)
- [Reliable workflows/outbox](36-reliable-workflows-outbox.md)
- [Security threat modeling](37-security-threat-modeling.md)
- [PHP best practices](../php-internals/00-best-practices.md)

## Tài liệu gốc

- [Laravel documentation](https://laravel.com/docs/13.x)
- [Service container](https://laravel.com/docs/13.x/container)
- [Validation](https://laravel.com/docs/13.x/validation)
- [Eloquent relationships](https://laravel.com/docs/13.x/eloquent-relationships)
- [Database transactions](https://laravel.com/docs/13.x/database#database-transactions)
- [Queues](https://laravel.com/docs/13.x/queues)
- [Cache locks](https://laravel.com/docs/13.x/cache#atomic-locks)
- [HTTP client](https://laravel.com/docs/13.x/http-client)
- [Deployment](https://laravel.com/docs/13.x/deployment)
- [Testing](https://laravel.com/docs/13.x/testing)

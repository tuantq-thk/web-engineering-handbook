> Track này dành cho câu hỏi technical core: database, concurrency, cache, security, queue, AI boundary và Laravel implementation.
>
> Đọc [Interview standards](00-interview-standards.md) trước để dùng chung rubric và cách trả lời.

# 🧠 Senior technical mock interview

Đây là bộ câu hỏi để luyện theo cách một Senior PHP/Laravel engineer trả lời trong
phỏng vấn. Mục tiêu không phải học thuộc từng chữ; mục tiêu là nói được **invariant,
boundary, failure, evidence và trade-off** một cách bình tĩnh, có thể triển khai.

## Công thức trả lời 3 phút

```text
10s assumption → 30s invariant → 60s design/flow
→ 40s failure/concurrency → 20s test/monitoring → 20s trade-off
```

Mở đầu bằng assumption nếu câu hỏi thiếu dữ kiện:

> “Tôi sẽ giả định một primary database, một tenant model và traffic read/write như sau.
> Nếu constraint khác, tôi sẽ đổi phần X; invariant Y vẫn giữ nguyên.”

Không mở đầu bằng tên công nghệ. Redis, Kafka, Horizon hay microservice chỉ là phương
tiện sau khi đã nói rõ vấn đề cần bảo vệ.

## Chuẩn review cho 20 câu Senior technical core

Một câu trả lời được xem là đủ “senior-grade” khi người nghe có thể suy ra được sáu điều:

1. **Invariant** — dữ liệu hoặc hành vi nào tuyệt đối không được sai.
2. **Boundary** — phần nào cần strong consistency, phần nào chấp nhận eventual consistency.
3. **Flow** — request/job đi qua những state nào, và commit xảy ra ở đâu.
4. **Failure window** — timeout, duplicate, crash, retry, deploy hoặc revoke quyền xảy ra
   ở thời điểm nào.
5. **Oracle** — test, metric hoặc reconciliation nào chứng minh hệ thống đúng.
6. **Trade-off** — cái giá về latency, throughput, chi phí, vận hành và độ phức tạp.

Với 20 câu này, mỗi câu nên đi theo khuôn: **invariant → Laravel boundary → ưu/nhược → edge
case → test oracle/metric → follow-up**. Không chỉ kể tên API; phải giải thích vì sao boundary
đó bảo vệ correctness và điều gì xảy ra khi dependency, worker hoặc client retry.

## Cách chuyển lý thuyết thành Laravel implementation

Khi trả lời, đi theo flow này thay vì nhảy thẳng vào một facade:

```mermaid
flowchart LR
    A[Business invariant] --> B[Consistency boundary]
    B --> C[Database constraint/state]
    C --> D[Laravel use case]
    D --> E[Queue/event/cache/policy]
    E --> F[Test oracle + metric]
    F --> G[Failure/recovery runbook]
```

| Câu hỏi | Cần nói rõ | Laravel thường dùng |
|---|---|---|
| Vì sao phải làm? | Invariant/risk nào cần bảo vệ? | Policy, state machine, constraint |
| Làm ở đâu? | Boundary atomic hay eventual? | `DB::transaction`, outbox, queue |
| Làm bằng gì? | API chỉ orchestration hay authority? | Eloquent/query builder/service/job |
| Nếu hỏng? | Retry/duplicate/timeout thấy state gì? | `tries`, `backoff`, idempotency, DLQ |
| Biết đúng bằng gì? | Oracle nào chứng minh behavior? | feature/integration/load test, metric |

**Nguyên tắc:** Laravel abstraction giúp triển khai nhanh, nhưng database constraint,
authorization boundary và external provider contract mới là nơi quyết định correctness.

## Mini glossary — thuật ngữ cần nói đúng

| Thuật ngữ | Dịch/nghĩa dễ hiểu | Khi dùng trong câu trả lời |
|---|---|---|
| **Invariant** | Bất biến, điều không được sai | “Inventory không được âm” |
| **Consistency boundary** | Ranh giới dữ liệu phải đúng cùng lúc | DB transaction/order aggregate |
| **Atomicity** | Hoặc làm hết, hoặc không làm gì | commit/rollback |
| **Idempotency** | Gọi lại nhiều lần nhưng kết quả như một lần | retry order/payment |
| **At-least-once delivery** | Queue có thể giao lại message | job phải replay-safe |
| **Optimistic concurrency** | Cập nhật nếu version chưa đổi | `WHERE version = ?` |
| **Pessimistic lock** | Khóa row trước khi sửa | `lockForUpdate()` |
| **Deadlock** | Hai transaction chờ nhau vô hạn | lock order/retry |
| **Backpressure** | Làm chậm/từ chối input khi downstream đầy | queue/provider quota |
| **Load shedding** | Bỏ tải ít quan trọng để giữ core path | 429/503/campaign pause |
| **Circuit breaker** | Tạm ngừng gọi dependency đang lỗi | provider outage |
| **Bulkhead** | Cô lập pool/queue để lỗi không lan | transactional vs campaign |
| **Hot key/hot row** | Một key/row bị truy cập quá nhiều | viral link/inventory SKU |
| **Eventual consistency** | Dữ liệu sẽ đúng sau một khoảng trễ | search/analytics/webhook |
| **Read model** | Bản dữ liệu tối ưu cho đọc | CQRS/search projection |
| **Outbox** | Bản ghi DB làm hàng đợi phát event durable | DB commit → queue |
| **Reconciliation** | Đối soát local với external authority | payment/ledger |
| **Canary** | Phát hành cho một phần traffic trước | release/AI model |
| **Expand/contract** | Mở schema tương thích rồi mới dọn schema cũ | zero-downtime migration |
| **Test oracle** | Tiêu chí xác định kết quả đúng | assertion/metric/invariant |
| **Groundedness** | AI answer bám vào evidence | RAG evaluation |
| **Prompt injection** | Nội dung cố điều khiển model trái policy | tài liệu độc hại/tool output |

Khi dùng thuật ngữ tiếng Anh, nên nói ngay nghĩa tiếng Việt một lần: “idempotency —
tính lặp an toàn”, sau đó mới dùng từ ngắn trong phần còn lại.

### Glossary theo từng câu hỏi

| Câu | Thuật ngữ | Dịch và cách hiểu khi triển khai |
|---:|---|---|
| 1 | isolation level, row lock, conditional update | Mức cô lập, khóa dòng, cập nhật có điều kiện |
| 2 | deadlock, lock timeout, bounded retry | Chờ vòng, hết thời gian khóa, retry có giới hạn |
| 3 | idempotency key, replay, payload hash | Khóa lặp an toàn, trả lại kết quả cũ, hash request |
| 4 | at-least-once, visibility timeout, poison job | Có thể giao lại, thời gian message bị ẩn, job lỗi vĩnh viễn |
| 5 | stale-while-revalidate, thundering herd, invalidation | Trả cache cũ trong lúc refresh, nhiều request cùng miss, làm cache hết hiệu lực |
| 6 | IDOR, scoped query, least privilege | Truy cập object trái phép, query theo scope, quyền tối thiểu |
| 7 | Repository, read model, abstraction seam | Lớp truy cập dữ liệu, projection cho đọc, điểm thay thế/test |
| 8 | blast radius, eventual consistency, ownership | Phạm vi ảnh hưởng, nhất quán sau, trách nhiệm sở hữu |
| 9 | EXPLAIN, cardinality, N+1 | Query plan, độ phân biệt index, query lặp theo relation |
| 10 | expand/contract, backfill, dual-write | Mở rộng/thu gọn schema, nạp dữ liệu cũ, ghi hai nơi tạm thời |
| 11 | fail-closed, failover, visibility | Từ chối khi không chắc, chuyển node, trạng thái message trong queue |
| 12 | saturation, admission control, load shedding | Mức bão hòa, kiểm soát nhận tải, bỏ tải ưu tiên thấp |
| 13 | retriever, ACL, prompt injection | Bộ tìm context, danh sách quyền, nội dung cố điều khiển model |
| 14 | groundedness, golden set, LLM judge | Bám evidence, bộ câu chuẩn, model đánh giá model |
| 15 | allowlist, capability, compensation | Danh sách cho phép, quyền giới hạn, hành động bù khi lỗi |
| 16 | canary, forward fix, compensating action | Phát hành thử, sửa tiến về trước, hành động bù dữ liệu |
| 17 | correlation ID, trace ID, structured log | ID nối flow, ID nối distributed trace, log có schema |
| 18 | mock, fake, integration/contract test | Đối tượng giả, bộ giả lập, test tích hợp/hợp đồng |
| 19 | webhook replay, inbox, ledger | Gửi lại event, bảng nhận event, sổ giao dịch bất biến |
| 20 | streaming, checkpoint, partial success | Đọc luồng, mốc resume, thành công từng phần |

### Glossary reliability liên quan

| Thuật ngữ | Dịch/nghĩa |
|---|---|
| **Incident commander** | Người điều phối incident, không nhất thiết là người sửa code |
| **Blast radius** | Phạm vi user/service bị ảnh hưởng |
| **SLO** | Mục tiêu độ tin cậy/dịch vụ cần đạt |
| **Error budget** | Mức lỗi cho phép trước khi phải ưu tiên reliability |
| **Retry budget** | Giới hạn retry để không tự tạo retry storm |
| **Poison job** | Job luôn thất bại do payload/logic, không nên retry vô hạn |
| **DLQ** | Dead-letter queue, nơi giữ message không xử lý được |
| **Read-after-write** | Đọc ngay sau ghi phải thấy dữ liệu vừa ghi |
| **Replica lag** | Độ trễ đồng bộ từ primary sang replica |
| **Hot row** | Một row chịu quá nhiều lock/update cạnh tranh |
| **Forward fix** | Sửa tiến về trạng thái đúng, thay vì rollback mù |
| **Dual-write** | Tạm ghi đồng thời vào schema/model cũ và mới |
| **Failover** | Chuyển sang node/provider/region dự phòng |
| **Capacity planning** | Ước lượng tài nguyên cần theo workload và headroom |
| **Feature flag** | Công tắc bật/tắt hoặc giới hạn rollout tính năng |
| **Cache poisoning** | Cache chứa dữ liệu sai/nhạy cảm do key hoặc input không an toàn |
| **Least privilege** | Cấp quyền tối thiểu cần thiết |
| **DST** | Daylight Saving Time, thay đổi giờ theo mùa |
| **Headroom** | Phần công suất dự phòng trước saturation |
| **Synthetic check** | Request giả lập để kiểm tra flow production định kỳ |

## 20 câu hỏi và câu trả lời mẫu

<details markdown="1">
<summary><strong>1. Transaction khác lock thế nào?</strong></summary>

**Trả lời mẫu:**

Transaction là boundary atomic/consistent của một nhóm thao tác database: tất cả commit
hoặc rollback. Lock là cơ chế serialize các transaction cạnh tranh trên cùng row/key.
Transaction không tự ngăn hai request cùng đọc một giá trị rồi cùng update; lock hoặc
conditional update/unique constraint mới giải quyết race đó.

Trong Laravel, tôi dùng `DB::transaction()` cho order snapshot + inventory reservation,
và `lockForUpdate()` bên trong transaction khi cần serialize stock row. Tôi giữ transaction
ngắn, không gọi payment provider hay HTTP bên trong. Với counter đơn giản, atomic SQL
update có thể tốt hơn giữ row lock lâu.

**Điểm cộng:** nói isolation level, deadlock retry, unique constraint và vì sao Redis lock
không thay thế database correctness.

**Ưu / nhược:**

- `DB::transaction()`: atomic và dễ reasoning; không rollback được HTTP/file/payment bên ngoài.
- `lockForUpdate()`: bảo vệ race trên row; làm giảm concurrency và có thể gây deadlock.
- Conditional update/unique index: mạnh ở database; cần thiết kế error/retry rõ.

```php
DB::transaction(function () use ($id) {
    $stock = Stock::query()->lockForUpdate()->findOrFail($id);
    abort_if($stock->available < 1, 409);
    $stock->decrement('available');
});
```

```mermaid
flowchart LR
    A[Request] --> B[Begin transaction]
    B --> C[Lock/conditional update]
    C --> D[Constraint check]
    D --> E[Commit]
    D -. conflict .-> F[Rollback + retry/409]
```

**Follow-up — câu hỏi:** isolation level nào, lock order ra sao và DB failover giữa
commit/response thì client nhận gì?

**Câu trả lời:**

- Chọn isolation theo anomaly cần ngăn; không mặc định tăng lên cao nhất vì lock/cost tăng.
- Lock các record theo thứ tự ổn định để giảm deadlock.
- Sau commit nhưng mất response, client retry bằng idempotency key và nhận replay; không
  suy diễn rollback từ việc HTTP request thất bại.

</details>

<details markdown="1">
<summary><strong>2. Deadlock xử lý ra sao?</strong></summary>

**Trả lời mẫu:**

Deadlock là khi transaction A giữ resource 1 chờ resource 2, transaction B giữ resource 2
chờ resource 1. Tôi không xử lý bằng cách tăng timeout vô hạn. Tôi xác định query/lock order,
giảm transaction duration, lock các record theo thứ tự ổn định và thêm retry bounded cho
deadlock.

Laravel có `DB::transaction($callback, attempts: 3)`, nhưng retry chỉ an toàn khi operation
không tạo external side effect hoặc side effect có idempotency key. Tôi monitor deadlock
count, lock wait và retry exhaustion; nếu deadlock tăng sau deploy, rollback hoặc sửa access
pattern trước khi scale worker.

**Ưu / nhược:** retry bounded hấp thụ deadlock transient; retry quá rộng làm tăng tải và
che lỗi access pattern. Lock order ổn định giảm deadlock nhưng có thể giảm throughput nếu
mọi request chạm cùng hot row.

```php
DB::transaction(fn () => $this->transfer($from, $to), attempts: 3);
```

**Follow-up — câu hỏi:** phân biệt deadlock với lock timeout thế nào, alert retry exhaustion
ra sao, và transaction có gọi provider bên ngoài hay không?

**Câu trả lời:** database error code/driver message phân biệt hai loại; metric cần giữ cả
error code, lock wait và retry count. Retry exhaustion phải tạo alert/runbook. External provider
không nằm trong transaction; persist operation trước, gọi provider ngoài, rồi apply kết quả
bằng idempotency/state guard.

</details>

<details markdown="1">
<summary><strong>3. Chống duplicate order thế nào?</strong></summary>

**Trả lời mẫu:**

Tôi dùng `Idempotency-Key` bắt buộc cho command tạo order. Lưu request hash và scope theo
actor/tenant/operation với unique index. Cùng key + cùng hash thì replay response/resource;
cùng key + khác hash trả `409`; key mới đi qua transaction tạo order đúng một lần.

Order idempotency không tự bảo vệ payment. Payment capture cần operation ID/provider
idempotency key riêng. Failure quan trọng là commit thành công nhưng response mất, hoặc
provider capture thành công nhưng app timeout; khi đó state local là `unknown` và cần
webhook/reconciliation, không charge lại bằng key mới.

**Ưu / nhược:** response snapshot replay nhanh và deterministic nhưng tốn storage, PII và
phải re-authorize khi đọc lại. Replay resource ID nhẹ hơn nhưng resource có thể đã đổi state.
Redis lock giảm contention; unique index mới là correctness boundary.

```php
$record = IdempotencyRecord::firstOrCreate(
    ['scope' => $actorId, 'key_hash' => hash('sha256', $key)],
    ['request_hash' => $requestHash, 'status' => 'pending'],
);
```

> **Lưu ý correctness:** `firstOrCreate()` không tự biến đoạn code thành atomic nếu database
> chưa có unique index tương ứng. Migration phải enforce unique `(scope, key_hash)`; khi hai
> request đua nhau, code cần bắt duplicate-key rồi đọc lại record, đồng thời kiểm tra
> `request_hash` trước khi replay. Redis lock chỉ là tối ưu contention, không thay constraint.

```mermaid
flowchart TD
    A[Request + key] --> B[Canonical hash]
    B --> C{Existing record?}
    C -->|same hash completed| D[Replay response]
    C -->|different hash| E[409 conflict]
    C -->|new/pending| F[Atomic create/claim]
    F --> G[Create resource once]
    G --> D
```

**Follow-up — câu hỏi:** key hết hạn, cùng key khác payload, crash sau provider capture và
order idempotency khác payment idempotency thế nào?

**Câu trả lời:** key hết hạn phải theo payment/order SLA, không prune khi còn ambiguous;
khác payload trả `409`. Crash sau capture chuyển local state sang `unknown` và reconcile.
Order key bảo vệ resource creation; payment key bảo vệ từng external operation, hai key
không được dùng lẫn.

</details>

<details markdown="1">
<summary><strong>4. Job chạy trùng có nguy hiểm không?</strong></summary>

**Trả lời mẫu:**

Có. Queue delivery thường là at-least-once; worker crash sau external POST nhưng trước ack
có thể khiến job chạy lại. Tôi phân loại side effect: read/query có thể retry trực tiếp,
DB write dùng unique/version, external write dùng provider idempotency key hoặc operation
record.

Laravel job nhận ID/version thay vì serialize graph lớn, kiểm tra state trước khi làm, khai
`tries`, `backoff`, `timeout`, `retryUntil` và `failed()`. Timeout phải nhỏ hơn visibility
timeout của driver. Tôi test crash/timeout-after-side-effect chứ không chỉ test job chạy một
lần.

```php
final class SendReceipt implements ShouldQueue
{
    public int $tries = 4;
    public array $backoff = [10, 60, 300];

    public function handle(ReceiptSender $sender): void
    {
        $operation = Delivery::claim($this->orderId, 'receipt');
        if ($operation->completed()) return;
        $sender->send(idempotencyKey: $operation->key());
        $operation->markCompleted();
    }
}
```

**Ưu / nhược:** state check giúp replay-safe; operation record/idempotency key bảo vệ
external side effect nhưng tăng schema và reconciliation. Retry nhanh hơn nhưng có thể tạo
retry storm nếu backoff không có jitter.

**Follow-up — câu hỏi:** job timeout sau khi provider nhận request lookup bằng key nào? Nếu
`failed()` không chạy vì process chết, cleanup bắt buộc nằm ở đâu?

**Câu trả lời:** lookup bằng operation/provider idempotency key và provider reference, không
tạo key mới. Cleanup bắt buộc phải được biểu diễn trong state/reconciliation/scheduler;
`failed()` chỉ là hook tiện ích, không phải durability boundary.

</details>

<details markdown="1">
<summary><strong>5. Cache invalidation ra sao?</strong></summary>

**Trả lời mẫu:**

Tôi bắt đầu bằng việc xác định source of truth, stale-data tolerance và revoke SLA. Cache
key phải chứa tenant/locale/permission dimension khi cần. Với write, tôi chọn invalidate
theo resource/version, write-through hoặc event-driven tùy semantics; TTL chỉ là safety net.

Nếu dữ liệu permission/payment cần strong correctness, cache không được là authority. Với
hot key, tôi dùng jitter TTL, stale-while-revalidate hoặc single-flight/lock để tránh
thundering herd. Laravel `Cache::remember()` và `Cache::lock()` hỗ trợ cơ chế này, nhưng
phải integration test với Redis thật vì fake không chứng minh eviction/lock behavior.

**Ưu / nhược:** TTL đơn giản và rẻ nhưng stale; versioned key/invalidation chính xác hơn
nhưng cần event/coordination. Stale-while-revalidate giữ latency tốt nhưng phải chấp nhận
window dữ liệu cũ.

```php
$key = "tenant:{$tenantId}:product:v{$product->version}";
$value = Cache::remember($key, now()->addMinutes(5), fn () => $product->toArray());
```

> **Lưu ý semantics:** đây là skeleton minh họa. Khi write product, version phải tăng cùng
> transaction và cache key cũ chỉ được coi là stale sau commit; nếu dùng event để invalidate,
> event phải durable (outbox) để tránh DB đã commit nhưng cache vẫn sống vô hạn.

**Follow-up — câu hỏi:** cache miss storm, invalidate sau rollback và permission đổi khi cache
còn TTL xử lý thế nào?

**Câu trả lời:** dùng single-flight/lock, jitter TTL và admission để bảo vệ DB. Chỉ invalidate
sau commit hoặc qua outbox; nếu rollback thì không publish invalidation giả. Permission-sensitive
data phải fail closed hoặc bypass cache khi membership/version đổi.

</details>

<details markdown="1">
<summary><strong>6. Chống IDOR thế nào?</strong></summary>

**Trả lời mẫu:**

IDOR không được giải quyết chỉ bằng đổi integer ID thành UUID. Tôi thực hiện pipeline:
resolve tenant → authenticate → scoped query → Policy authorize → serialize. Query phải
lọc tenant/ownership trước khi lấy resource; Policy kiểm tra action cụ thể.

Trong Laravel, dùng Form Request `authorize()`, Policy/Gate và query như
`whereBelongsTo($tenant)->whereKey($id)`. Review cả raw query, export, cache key, object
storage, search index, queue và signed URL. Test user A đọc ID tenant B phải bị deny mà
không leak existence ngoài policy.

**Ưu / nhược:** UUID làm enumeration khó hơn nhưng không thay authorization; scoped query +
Policy đúng hơn nhưng cần áp dụng ở mọi path. 404 cho resource không thuộc scope giảm leak
existence nhưng phải thống nhất với API contract.

```php
$task = Task::query()->whereBelongsTo($tenant)->findOrFail($id);
Gate::authorize('update', $task);
```

**Follow-up — câu hỏi:** raw SQL, export, signed URL, search index và queued job có bypass
tenant scope không? Test từng boundary thế nào?

**Câu trả lời:** có; global scope không bảo vệ mọi path. Tôi test API, raw query, export,
cache key, object key, search filter, signed URL và job sau role revoke bằng user A/B fixtures.
Query fail closed; signed URL vẫn re-check ownership khi phát hành.

</details>

<details markdown="1">
<summary><strong>7. Khi nào dùng Repository?</strong></summary>

**Trả lời mẫu:**

Tôi không tạo Repository chỉ vì framework có Model. Nếu query cần abstraction ổn định giữa
DB/read model/external source, hoặc domain cần test seam rõ, Repository có giá trị. Nếu nó
chỉ bọc `Model::find()` và chuyển tiếp mọi method, nó thêm indirection nhưng không thêm
boundary.

Tôi thường đặt business invariant ở use case/domain service, query/read concern ở query
object hoặc repository khi thật sự cần. Laravel Eloquent có thể dùng trực tiếp trong module
nhỏ; khi abstraction xuất hiện, tôi thêm vì caller cần nó, không vì convention.

```php
interface TaskReader
{
    public function forWorkspace(int $workspaceId, Cursor $cursor): TaskPage;
}

final class ListTasks
{
    public function handle(TaskReader $reader, Workspace $workspace): TaskPage
    {
        return $reader->forWorkspace($workspace->id, $this->cursor);
    }
}
```

**Ưu / nhược:** Repository tạo seam và che nguồn dữ liệu; nó thêm abstraction, mapping và
nguy cơ interface giả tạo. Eloquent trực tiếp nhanh để phát triển; khi query phức tạp hoặc
đổi read source, caller bị phụ thuộc implementation.

**Follow-up — câu hỏi:** nếu read model và write model khác nhau, interface nào ổn định? Test
repository bằng DB thật hay mock query builder?

**Câu trả lời:** ổn định business contract ở use case/port, không ép read và write dùng cùng
method shape. Test query/constraint bằng database thật; mock chỉ dùng cho branch/adapter
boundary. Nếu Repository chỉ bọc Eloquent thì bỏ nó.

</details>

<details markdown="1">
<summary><strong>8. Modular monolith hay microservices?</strong></summary>

**Trả lời mẫu:**

Baseline của tôi là modular monolith nếu một team, một database transaction boundary và
traffic chưa chứng minh cần phân tách. Tôi tách module bằng interface, policy, events và
queue; giữ ownership/data contract rõ để có đường tiến hóa.

```mermaid
flowchart LR
    C[Use case] --> M[Module contract]
    M --> D[(Shared DB boundary)]
    M --> E[Event/queue]
    E -. evidence: ownership + scale .-> S[Separate service]
```

Microservice đáng chọn khi có ownership độc lập, scaling profile khác biệt, compliance hoặc
blast radius cần cô lập. Giá phải trả là network timeout, distributed tracing, eventual
consistency, deployment coordination và reconciliation. Tôi sẽ nêu trigger cụ thể như queue
age, lock contention hoặc deploy coupling, không nói “microservice để scale” chung chung.

**Ưu / nhược:** monolith có transaction/debug/deploy đơn giản nhưng blast radius lớn;
microservice cô lập scale/ownership nhưng thêm network failure, eventual consistency và
operational cost.

```text
Module boundary trước → contract rõ → tách process khi evidence đủ
```

**Follow-up — câu hỏi:** database boundary ở đâu, ai sở hữu schema, distributed retry ra sao,
và trigger nào khiến bạn tách service?

**Câu trả lời:** mỗi service phải sở hữu data/contract và xử lý timeout/idempotency; không
chia service nhưng vẫn dùng shared table như transaction local. Trigger nên là evidence:
queue age/SLO, lock contention, deploy coupling, compliance hoặc team ownership; không phải
số lượng class.

</details>

<details markdown="1">
<summary><strong>9. Query chậm điều tra thế nào?</strong></summary>

**Trả lời mẫu:**

Tôi xác định route/query cụ thể và đo p50/p95/p99, query count, rows examined, lock wait
và dataset size. Sau đó xem `EXPLAIN`, index selectivity, N+1, eager loading, sort/pagination,
connection pool và replica lag. Không thêm index mù vì index cũng làm write chậm.

Trong Laravel tôi dùng query log/slow query log ở môi trường an toàn, kiểm tra eager load
và cursor pagination. Fix phải có before/after benchmark và regression test. Nếu read model
hay search projection là hướng đúng, tôi nêu rõ stale-data/rebuild trade-off.

**Ưu / nhược:** index giảm read latency nhưng làm write/storage tăng; eager loading giảm
N+1 nhưng có thể tạo payload/query quá lớn; read replica scale read nhưng có replica lag.

```php
Task::query()
    ->select(['id', 'workspace_id', 'status'])
    ->with('assignee:id,name')
    ->cursorPaginate(50);
```

**Follow-up — câu hỏi:** nếu EXPLAIN không dùng index, kiểm tra gì trước khi thêm index?

**Câu trả lời:** kiểm tra cardinality/selectivity, collation/type mismatch, function trên
column, parameter shape, stale statistics và lock wait. Sau đó benchmark với dataset thật;
index mới phải chứng minh read gain lớn hơn write/storage cost.

</details>

<details markdown="1">
<summary><strong>10. Migration không downtime ra sao?</strong></summary>

**Trả lời mẫu:**

Tôi dùng expand → migrate/backfill → switch → contract. Bước expand thêm column/index tương
thích ngược; deploy code đọc được cả schema cũ/mới; backfill theo batch có checkpoint; sau
khi traffic ổn mới bắt đầu ghi/đọc field mới; cuối cùng mới drop field cũ.

Tôi tránh transaction migration khổng lồ trên bảng nóng, đo lock/replication lag và có
rollback cho code. “Rollback migration” không phải lúc nào cũng an toàn sau khi dữ liệu mới
đã ghi; đôi khi rollback đúng là forward fix hoặc restore từ backup theo runbook.

**Ưu / nhược:** expand/contract an toàn và rollback-friendly nhưng kéo dài hai schema;
backfill batch giảm lock nhưng cần checkpoint/retry và có thể tốn thời gian.

```php
Schema::table('orders', function (Blueprint $table) {
    $table->string('status_v2')->nullable()->index();
});
```

**Follow-up — câu hỏi:** index online, replica lag và code cũ ghi lúc switch xử lý thế nào?

**Câu trả lời:** dùng migration hỗ trợ online theo engine, backfill batch có checkpoint và
monitor replica lag. Code dual-read/dual-write tạm thời, verify count/hash, rồi switch bằng
flag; chỉ drop field cũ sau khi mọi writer/consumer đã migrate.

</details>

<details markdown="1">
<summary><strong>11. Redis down thì sao?</strong></summary>

**Trả lời mẫu:**

Tôi phân loại Redis đang dùng cho cache, lock, rate limit hay queue. Nếu chỉ cache, fallback
DB/read model với rate limit và degraded response; không để cache miss storm đánh sập DB. Nếu
là lock/idempotency authority, không âm thầm chạy tiếp khi correctness không được bảo vệ.

Nếu Redis là queue backend, cần biết semantics mất message/visibility và kế hoạch failover;
không tuyên bố “Redis down vẫn an toàn” nếu chưa có durable broker hoặc outbox. Laravel
config phải có timeout ngắn, circuit/bulkhead và metric cache error/queue lag.

**Ưu / nhược:** fallback cache về DB giữ availability nhưng có thể tạo thundering herd;
fail-closed bảo vệ correctness nhưng trả lỗi nhiều hơn. Redis làm queue/lock authority thì
không thể coi như cache tùy chọn.

```php
try {
    return Cache::remember($key, 60, $loader);
} catch (RedisException $e) {
    return $this->degradedRead($request);
}
```

> **Lưu ý fail-closed:** fallback này chỉ hợp lệ cho cache/read không authoritative. Với lock,
> idempotency, permission hoặc rate limit bảo vệ abuse, phải từ chối hoặc chuyển sang authority
> khác; không catch mọi exception rồi âm thầm chạy business path.

**Follow-up — câu hỏi:** Redis failover, lock mất TTL, queue visibility và idempotency khi
broker reconnect xử lý thế nào?

**Câu trả lời:** cache có thể fallback có kiểm soát; lock mất TTL phải re-check state/fencing,
không tin lock đơn độc. Queue cần visibility/retry semantics và durable outbox. Broker reconnect
không được tạo side effect mới vì handler phải idempotent.

</details>

<details markdown="1">
<summary><strong>12. Traffic tăng 10 lần thì nghẽn ở đâu?</strong></summary>

**Trả lời mẫu:**

Tôi không đoán ngay. Tôi kiểm tra edge/LB, PHP-FPM worker/process memory, DB connection
pool/QPS/lock, Redis capacity, downstream quota, queue throughput và network egress. Với
read-heavy API, CDN/cache hit và hot key thường là bottleneck đầu; với write-heavy API,
primary DB/lock và external provider thường là bottleneck.

Mitigation theo thứ tự: rate limit/admission, load shed low priority, cache/read model,
queue slow work, scale stateless app, rồi mới partition/shard khi hotspot có evidence. Tôi
đo p99 và saturation, không chỉ average RPS.

```mermaid
flowchart LR
    C[Traffic burst] --> E[Edge/CDN rate limit]
    E --> A[Admission control]
    A --> H[Healthy API workers]
    A -. low priority .-> S[Load shed/429]
    H --> K[Cache/read model]
    K --> DB[(DB with bounded pool)]
```

**Ưu / nhược:** cache/CDN rẻ và hấp thụ burst read nhưng stale/hot-key risk; scale app dễ
nhưng không giải quyết DB bottleneck; queue làm request nhanh hơn nhưng tăng eventual lag.

**Follow-up — câu hỏi:** burst chỉ 30 giây thì warm capacity/admission ở đâu? Một tenant tạo
80% traffic thì quota/isolation thế nào?

**Câu trả lời:** CDN/cache và warm app capacity hấp thụ burst; rate limit/load shed ở edge/API
trước DB. Tenant quota, per-tenant queue/concurrency và read model riêng ngăn noisy neighbor;
chỉ shard khi hot partition được đo thấy.

</details>

<details markdown="1">
<summary><strong>13. RAG chống lộ dữ liệu thế nào?</strong></summary>

**Trả lời mẫu:**

RAG không tự tạo authorization. Mỗi document/chunk phải có tenant, owner, ACL và sensitivity
metadata; retrieval filter theo principal trước khi đưa context vào model. Tôi không lấy top-k
toàn hệ thống rồi lọc sau prompt vì đó là data leak risk và token waste.

Cần chống prompt injection trong tài liệu, giới hạn tool/data scope, redact PII, audit query
và document IDs, kiểm thử cross-tenant retrieval. Nếu không thể chứng minh ACL filter ở retriever,
tôi không coi hệ thống là production-safe.

**Ưu / nhược:** ACL filter ở retriever giảm leak risk; filter sau khi model đã thấy context
không an toàn. Chunk metadata tăng storage/index cost nhưng cần cho tenant isolation. Citation
giúp audit nhưng không chứng minh answer đúng tuyệt đối.

```php
$chunks = $vectorStore->search($query, filters: [
    'tenant_id' => $actor->tenant_id,
    'acl' => $actor->id,
]);
```

**Follow-up — câu hỏi:** document bị revoke sau index, embedding cache cũ và prompt injection
trong tài liệu xử lý thế nào?

**Câu trả lời:** retrieval filter theo ACL hiện tại trước khi top-k; revoke phát event xóa/
disable index và cache. Document được coi là untrusted input; tách instruction khỏi content,
scan injection pattern và không cho model tự mở rộng quyền.

</details>

<details markdown="1">
<summary><strong>14. Đánh giá AI answer ra sao?</strong></summary>

**Trả lời mẫu:**

Tôi tách quality thành retrieval correctness, answer groundedness, completeness, latency,
cost và safety. Golden set cần có câu hỏi bình thường, ambiguous, no-answer, stale document,
cross-tenant và prompt injection. Đánh giá offline bằng expected evidence/citation; online
theo feedback, escalation, refusal và incident rate.

LLM judge chỉ là tín hiệu, không phải ground truth duy nhất. Tôi lưu prompt/version/model/
retrieved IDs để reproduce, nhưng redact dữ liệu nhạy cảm. Release model cần canary và
rollback theo metric, giống một thay đổi production khác.

| Metric | Câu hỏi nó trả lời |
|---|---|
| Retrieval recall/precision | Có lấy đúng evidence không? |
| Groundedness | Answer có được support bởi context không? |
| No-answer/refusal rate | Model có biết không biết không? |
| Safety/ACL violation | Có lộ dữ liệu hoặc sai policy không? |
| Latency/cost | Có vận hành được ở scale thật không? |

**Ưu / nhược:** golden set tái lập regression; không đại diện toàn bộ production. LLM judge
scale tốt nhưng có bias; human review đắt nhưng cần cho high-risk sample.

**Follow-up — câu hỏi:** no-answer rate bao nhiêu chấp nhận được, metric nào chặn release,
và reproduce answer khi model/provider đổi ra sao?

**Câu trả lời:** không có một ngưỡng chung; đặt theo risk/use case và baseline. Chặn release
khi groundedness/safety/cross-tenant regression vượt error budget. Lưu model/version, prompt
hash, retrieved document IDs và redacted inputs để replay offline.

</details>

<details markdown="1">
<summary><strong>15. Tool calling cần guardrail gì?</strong></summary>

**Trả lời mẫu:**

Tool cần schema validation, allowlist, authorization tại mỗi call, timeout, retry policy,
idempotency cho mutation, rate/cost budget và audit. Model không được tự quyết định quyền;
server phải bind user/tenant context và kiểm tra resource.

Read tool có thể retry có giới hạn. Write tool cần confirmation hoặc policy theo risk,
dry-run/preview khi phù hợp, operation key và compensation/reconciliation. Tool output là
untrusted input; không đưa secret hoặc raw internal error vào prompt.

**Ưu / nhược:** allowlist + schema validation giảm tool abuse nhưng giảm flexibility;
confirmation an toàn cho mutation nhưng tăng friction; idempotency/compensation tăng code
nhưng cần thiết khi retry.

```php
$input = ToolInput::from($request->validated());
$actor = $request->user();
Gate::forUser($actor)->authorize('execute-tool', $tool);
$result = $tool->run($input, operationKey: $idempotencyKey);
```

> **Lưu ý API:** đây là skeleton; policy ability, tool allowlist và tenant scope phải được định
> nghĩa riêng. Không truyền actor do model/request body tự khai báo vào authorization.

**Follow-up — câu hỏi:** tool timeout sau mutation, output có prompt injection, cost budget
vượt hoặc user đổi tenant giữa hai call xử lý thế nào?

**Câu trả lời:** mutation dùng operation key và lookup/reconcile sau timeout; tool output là
untrusted, không thực thi instruction từ output. Budget/capability được enforce server-side;
mỗi call re-resolve actor/tenant, không tin context cũ của model.

</details>

<details markdown="1">
<summary><strong>16. Rollback release thế nào?</strong></summary>

**Trả lời mẫu:**

Tôi phân biệt rollback code, config, schema và data. Code/config có thể canary rồi rollback
nhanh; schema dùng expand/contract để code cũ vẫn chạy; data migration thường cần forward
repair hoặc compensating action chứ không `down` mù.

Trước release phải có health metric, error budget, feature flag và runbook owner. Khi rollback,
tôi ghi thời điểm, version, scope, data risk và verify sau rollback; không gọi deploy lại là
rollback nếu migration đã thay đổi contract không tương thích.

```mermaid
flowchart LR
    R[Release] --> M{Metrics healthy?}
    M -->|yes| C[Increase canary]
    M -->|no| P[Pause/rollback code]
    P --> D{Data/schema changed?}
    D -->|no| B[Restore previous version]
    D -->|yes| F[Forward fix/compensate]
```

**Ưu / nhược:** canary/feature flag giảm blast radius; giữ compatibility code lâu hơn và
tăng cleanup debt. Forward fix an toàn hơn `down` mù khi data đã được transform.

**Follow-up — câu hỏi:** rollback khi queue đã có job version mới, migration không reversible
và external event đã phát ra xử lý thế nào?

**Câu trả lời:** job có version/compatibility handler hoặc pause queue rồi replay an toàn;
migration dùng forward repair/compensating action, không `down` mù. External event đã phát
thì không thể “xóa”; phát correction event hoặc reconciliation và thông báo consumer.

</details>

<details markdown="1">
<summary><strong>17. Log production cần context gì?</strong></summary>

**Trả lời mẫu:**

Tối thiểu có timestamp UTC, level, service/version, environment, request/correlation ID,
trace ID, route/status/latency, actor/tenant đã hash hoặc ID policy cho phép, dependency,
operation/idempotency reference và error class. Với queue thêm job ID, attempt, queue, age.

Không log password, token, PAN/CVV, raw webhook secret hoặc full PII. Structured JSON giúp
query/alert; retention và access control là một phần security. Log phải hỗ trợ reproduce flow
nhưng không trở thành bản sao dữ liệu nhạy cảm.

```json
{
  "level": "error",
  "service": "order-api",
  "request_id": "req_123",
  "trace_id": "trace_456",
  "tenant_id": "tenant_hash",
  "operation_id": "op_789",
  "route": "POST /orders",
  "status": 409,
  "error_code": "idempotency_conflict"
}
```

**Ưu / nhược:** structured log query/alert tốt; payload lớn tăng cost và PII risk. Correlation
ID giúp trace nhưng không nên là secret hoặc raw authorization token.

**Follow-up — câu hỏi:** log sampling khi incident storm, retention compliance và correlate
request → job → webhook thế nào?

**Câu trả lời:** giữ 100% error/security signal, sample low-severity theo fingerprint; áp
retention/classification và access control theo PII policy. Propagate correlation/trace ID,
operation ID và provider event ID qua request, job và webhook.

</details>

<details markdown="1">
<summary><strong>18. Mock và integration test khác nhau thế nào?</strong></summary>

**Trả lời mẫu:**

Mock/fake kiểm tra boundary và decision logic nhanh: có dispatch job không, request provider
đúng không, policy route đúng không. Integration test kiểm tra database constraint, transaction,
serialization, queue driver, Redis lock, storage và provider contract thật.

Tôi dùng cả hai: unit cho state/branch, feature test cho HTTP/auth, integration cho race/
transaction/driver, contract test cho external provider, load test cho throughput. `Queue::fake()`
không chứng minh worker retry; `Http::fake()` không chứng minh network latency.

**Ưu / nhược:** mock/fake nhanh và deterministic nhưng dễ fake quá mức; integration chậm hơn
nhưng phát hiện constraint/driver mismatch. Contract test cân bằng hai phía.

```php
Queue::fake();
$this->postJson('/orders', $payload)->assertCreated();
Queue::assertPushed(CreatePaymentIntent::class);
```

**Follow-up — câu hỏi:** test race bằng hai process, deadlock/retry DB thật và provider
contract khi response schema đổi thế nào?

**Câu trả lời:** dùng integration test với database/Redis/queue thật hoặc container; chạy hai
worker đồng thời và assert unique/state invariant. Provider contract pin fixture/schema version,
test backward compatibility và alert khi field bắt buộc biến mất.

</details>

<details markdown="1">
<summary><strong>19. Payment webhook trùng xử lý ra sao?</strong></summary>

**Trả lời mẫu:**

Verify signature/timestamp trước, lưu inbox với unique `(provider,event_id)`, ACK nhanh và
dispatch processor. Processor lock/version-check payment intent, áp dụng state transition
hợp lệ, ghi ledger/outbox idempotently. Event duplicate trả success/ignored theo contract,
không tạo ledger entry lần hai.

Webhook out-of-order không được lùi state chỉ vì timestamp đến muộn. Nếu provider có sequence
hoặc API lookup, dùng nó; nếu không, state machine phải chặn transition bất hợp lệ và
reconciliation xử lý các case ambiguous.

**Ưu / nhược:** inbox unique + async ACK chống duplicate và làm webhook response nhanh;
provider sequence/API lookup tăng dependency nhưng cần cho out-of-order. ACK sau xử lý đầy đủ
có thể tạo retry storm khi DB/queue chậm.

```php
$event = ProviderEvent::firstOrCreate(
    ['provider' => $provider, 'event_id' => $payload['id']],
    ['payload' => $payload, 'received_at' => now()],
);
ProcessProviderEvent::dispatch($event->id)->afterCommit();
```

```mermaid
sequenceDiagram
    participant P as Provider
    participant W as Laravel webhook
    participant Q as Queue
    participant DB as Payment DB
    P->>W: signed event_id
    W->>DB: verify + unique inbox
    W-->>P: fast ACK
    W->>Q: dispatch processor
    Q->>DB: lock/version transition + ledger
    Q-->>DB: duplicate event becomes no-op
```

**Follow-up — câu hỏi:** signature replay, webhook đến trước intent local, provider thiếu
field hoặc ledger ghi một phần thì reconciliation ra sao?

**Câu trả lời:** verify timestamp/nonce và lưu event ID để chống replay; nếu intent chưa có,
giữ inbox pending rồi reconcile/link bằng provider reference. Thiếu field là validation
failure/DLQ, không đoán amount. Ledger append-only; repair bằng compensating entry và alert,
không update lịch sử mù.

</details>

<details markdown="1">
<summary><strong>20. CSV import một triệu dòng thiết kế thế nào?</strong></summary>

**Trả lời mẫu:**

Upload vào object storage bằng signed URL; HTTP request chỉ tạo import record. Worker stream
file, parse/validate theo batch, ghi business rows + row errors + checkpoint trong transaction
ngắn. Retry bắt đầu từ checkpoint và unique `(import_id,row_number)`/natural key bảo vệ duplicate.

Tôi tách syntax error, row validation error, business conflict và infrastructure failure.
Partial success là policy phải nói rõ. Giới hạn file/field/row, tenant quota, parser CPU,
memory và object access; theo dõi rows/s, checkpoint age, memory high-water mark và DLQ.

**Ưu / nhược:** streaming + batch giữ memory bounded và resume được; partial success khiến
user phải xử lý row lỗi. All-or-nothing dễ hiểu nhưng transaction dài, lock lớn và khó retry.

```php
foreach ($reader->batches($objectKey, 1000) as $batch) {
    DB::transaction(fn () => $this->persistBatch($importId, $batch));
}
```

> **Lưu ý vận hành:** vòng lặp trên là pseudocode trong worker, không chạy đồng bộ trong HTTP
> request. Checkpoint chỉ được tăng sau commit; với file rất lớn, enqueue các batch/chunk có
> giới hạn concurrency và dùng unique key để retry không nhân bản row.

```mermaid
flowchart LR
    A[Private object] --> B[Stream batch]
    B --> C[Validate/normalize]
    C --> D[(Commit rows + errors + checkpoint)]
    D --> B
    D -. crash .-> E[Retry from checkpoint]
```

**Follow-up — câu hỏi:** quoted newline/BOM, duplicate natural key, worker chết sau commit,
cancel giữa batch và tenant upload 10GB cùng lúc xử lý thế nào?

**Câu trả lời:** dùng parser CSV đúng chuẩn và normalize BOM/encoding; natural key có unique
upsert; checkpoint tăng sau commit nên worker chết có thể retry an toàn. Cancel chỉ dừng batch
mới; admission quota/queue per tenant bảo vệ memory, DB và object storage.

</details>



# 🏛️ System architecture interview

System architecture interview không kiểm tra bạn nhớ bao nhiêu sản phẩm hạ tầng. Nó kiểm tra
bạn có thể biến requirement thành một hệ thống đúng, chịu tải, quan sát được và tiến hóa an toàn
hay không.

## Chuẩn mở đầu trong 30 phút

```text
0–3m   requirement, actor, scope, invariant
3–7m   traffic, storage, latency, consistency, retention
7–15m  API, data model, main flow, authority
15–22m failure, concurrency, security, recovery
22–27m scaling, deployment, monitoring, testing
27–30m trade-off, limitation, next evolution
```

Không vẽ microservice trước khi biết tải, consistency và ownership. Một thiết kế đơn giản đúng
cho 100 RPS thường tốt hơn một cluster phức tạp chưa có lý do; cùng thiết kế đó có thể sai khi
workload thành 100.000 RPS.

## Bước 1 — Clarify requirement và invariant

Hỏi trước khi thiết kế:

1. Actor là ai? Anonymous, user, admin hay nhiều tenant?
2. Use case nào nằm trong scope, use case nào out-of-scope?
3. Điều gì tuyệt đối không được sai?
4. Dữ liệu nào cần strong consistency, dữ liệu nào chấp nhận trễ?
5. Peak traffic kéo dài bao lâu, burst bao nhiêu lần?
6. Retry/duplicate/client timeout mong muốn behavior gì?
7. PII, audit, retention, regional residency và compliance có yêu cầu gì?
8. SLO nào quan trọng nhất: latency, availability, correctness hay cost?

Ví dụ order: `một idempotency key không tạo quá một business effect`, `inventory không âm`,
`payment unknown không được tự động charge lại`. Invariant là điểm neo; service/data store chỉ
là phương tiện bảo vệ nó.

## Bước 2 — Estimate có đơn vị và assumption

```text
requests/day = average_rps × 86,400
peak_rps = average_rps × peak_factor
storage/year = records/day × record_bytes × 365 × index_replica_factor
queue_drain_time ≈ backlog / net_successful_throughput
required_capacity = peak_load / safe_utilization
```

Luôn ghi đơn vị và phân biệt average/peak. RPS không đủ để capacity-plan nếu chưa biết read/write
mix, payload, fan-out, query count, consistency và percentile latency. Với DB cần tính connection
pool, write amplification, lock wait; với queue cần tính retry amplification và downstream quota.

## Bước 3 — Chọn authority và consistency boundary

```mermaid
flowchart LR
    A[Command] --> B[Authority / constraint]
    B --> C[Commit state]
    C --> D[Outbox/event]
    D --> E[Async projection/cache/notification]
    E --> F[Reconciliation / repair]
```

Phải nói rõ:

- **Authority:** nơi quyết định dữ liệu đúng cuối cùng.
- **Atomic boundary:** nhóm thay đổi phải commit cùng nhau.
- **Eventual boundary:** phần có thể cập nhật sau commit.
- **Recovery:** cách phát hiện và sửa khi async path không tự hội tụ.

Không dùng cache/queue/eventual read làm authority cho permission, inventory hoặc payment nếu
độ trễ có thể tạo business violation.

## Bước 4 — Data model và state machine

Mỗi bảng/aggregate cần giải thích nó đại diện cho gì, authority ở đâu và constraint nào bảo vệ.
Tối thiểu kiểm tra:

- Natural/business key và unique constraint.
- Foreign key hoặc chiến lược consistency khi không dùng FK.
- State transition hợp lệ và actor được phép transition.
- Idempotency/operation record.
- Created/updated/processed/expired timestamps có timezone rõ.
- Audit/ledger nếu cần lịch sử bất biến.
- Index theo access pattern, không theo cảm giác.

State machine nên được nói thành transition, không chỉ liệt kê enum:

```text
pending → processing → succeeded
pending → failed → retrying → succeeded
processing → unknown → reconciled
```

`unknown` là trạng thái thật khi external outcome không biết; không nên ép nó thành failed rồi
retry mù.

## Bước 5 — API và main flow

Một API tốt phải có:

- Authentication/tenant context.
- Request validation và idempotency semantics.
- Success response/state user nhìn thấy.
- Error code có thể xử lý.
- Pagination/filter/order ổn định nếu list.
- Version/compatibility và deprecation plan.

Main flow phải chỉ ra transaction mở/đóng ở đâu, external call nằm ngoài hay trong boundary nào,
job dispatch sau commit ra sao và response trả state gì nếu việc xử lý chưa hoàn tất.

## Bước 6 — Failure và concurrency

Luôn kiểm tra các cửa sổ:

| Failure window | Câu hỏi cần trả lời |
|---|---|
| Client retry | Key nào bảo vệ duplicate? |
| Timeout trước response | Commit đã xảy ra chưa, lookup bằng gì? |
| Crash sau side effect | Replay-safe hay reconciliation? |
| Worker chạy hai lần | Claim/state guard ở đâu? |
| DB failover | Outcome có thể ambiguous không? |
| Queue backlog | Backpressure/load shedding ở đâu? |
| Deploy giữa flow | Payload/schema cũ còn đọc được không? |
| Permission revoke | Re-authorize lúc execute chưa? |

Lock, optimistic version, unique index và atomic update phải gắn với invariant cụ thể. “Dùng
Redis lock” không đủ nếu database vẫn có thể bị ghi sai khi lock hết TTL.

## Bước 7 — Security và abuse

Threat model tối thiểu:

- IDOR/cross-tenant access ở query, cache, export, job và object storage.
- Replay webhook/request và thiếu idempotency.
- Secret/PII trong log, queue payload hoặc exception.
- File upload, SSRF, injection và untrusted provider output.
- Rate limit, quota, abuse và cost explosion.
- Least privilege cho service account/admin/tool.

Signed URL là capability có thời hạn, không tự thay authorization. Feature flag là rollout
control, không phải security boundary. Test negative case và audit trail phải nằm trong design.

## Bước 8 — Scaling và evolution

Nêu bottleneck đầu tiên và trigger scale tiếp theo:

```text
stateless API → cache/read model → queue/backpressure
             → DB index/partition/read replica
             → isolate hot key/tenant
             → split ownership/service khi boundary đã rõ
```

Đừng split service chỉ vì codebase lớn. Chỉ tách khi cần deploy isolation, ownership rõ,
scaling độc lập hoặc failure boundary; nếu không, modular monolith thường dễ reasoning hơn.

Schema evolution nên theo expand → compatible readers/writers → backfill → observe → contract.
Queue payload cũng là persisted contract; job release cũ phải được deserialize và xử lý trong
compatibility window.

## Bước 9 — Testing và monitoring

Test oracle phải gắn với invariant:

- Unit: state transition, policy, normalization, retry classification.
- Integration: transaction, unique constraint, queue/outbox, provider contract.
- Concurrency: hai worker/request cùng resource.
- Failure injection: timeout sau side effect, crash sau commit, replica lag.
- Load: peak/burst/cold cache/large dataset.
- Security: cross-tenant, replay, expired capability, secret redaction.

Monitoring nên có cả technical và business SLI:

- p95/p99 latency, error rate, saturation, DB lock wait, cache hit.
- queue age, retry ratio, DLQ age, drain time.
- payment unknown, duplicate order, oversell, import row error.
- reconciliation gap, stale read, permission denial bất thường.

Mỗi alert phải có owner, threshold, runbook và hành động. Dashboard không có response path chỉ
là báo cáo, chưa phải operability.

## Mini worked example: chống tạo đơn trùng

**Requirement:** client có thể retry `POST /orders`, nhưng cùng operation không được tạo hai
order hoặc charge hai lần.

**Invariant:** `(tenant_id, idempotency_key)` unique; cùng key phải có cùng request hash; inventory
không âm; payment timeout chuyển `unknown`, không tự charge lại bằng key mới.

**Main flow:**

```mermaid
sequenceDiagram
    participant C as Client
    participant A as Laravel API
    participant DB as Primary DB
    participant Q as Outbox/Queue
    participant P as Payment provider
    C->>A: POST order + Idempotency-Key
    A->>DB: create/claim idempotency record
    A->>DB: transaction order + reservation
    DB-->>A: committed order
    A-->>C: order processing/created
    DB->>Q: durable payment operation
    Q->>P: capture with provider operation key
    P-->>Q: success/timeout/unknown
    Q->>DB: state transition + ledger
```

**Failure reasoning:**

- API crash trước commit: retry tạo record mới hoặc claim lại an toàn.
- Commit xong nhưng response mất: retry đọc response snapshot, không tạo order mới.
- Provider đã charge nhưng app timeout: operation vẫn `unknown`, lookup/webhook/reconciliation.
- Worker chạy hai lần: unique operation key + state transition/ledger constraint.
- Deploy giữa queue: payload chỉ chứa IDs/version và handler đọc compatibility window.

Đây là cách nối requirement → invariant → DB constraint → Laravel boundary → recovery. Nếu
chỉ vẽ API, DB, queue mà không nói các cửa sổ trên, câu trả lời chưa chứng minh correctness.

## Các anti-pattern thường bị đánh giá thấp

- Chọn microservice trước khi có ownership, scaling hoặc failure boundary.
- Dùng cache làm source of truth cho payment, permission hoặc inventory.
- Nói “retry” mà không phân loại lỗi và không có idempotency key.
- Đặt external HTTP call bên trong DB transaction dài.
- Dùng `firstOrCreate()` nhưng không có unique index.
- Dùng `Queue::fake()` rồi kết luận queue production an toàn.
- Dùng `lockForUpdate()` mà không nói lock order, timeout và hot-row behavior.
- Nói eventual consistency nhưng không mô tả user-facing state và reconciliation.
- Có dashboard nhưng không có alert owner, threshold hoặc runbook.

## Format câu trả lời để người nghe dễ theo dõi

Mỗi sơ đồ nên có chú thích ngắn cho từng node: node làm gì, dữ liệu nào đi qua, authority ở
đâu và failure path nào. Khi chuyển sang code Laravel, nói rõ class nào orchestration, constraint
nào là authority, job nào at-least-once và test nào là oracle. Một diagram nhỏ nhưng có semantics
tốt có giá trị hơn một diagram lớn chỉ liệt kê công nghệ.

## 5 hard questions architecture interviewer thường dùng

| Câu hỏi | Câu trả lời chuyên gia phải chạm đến |
|---|---|
| Nếu primary DB failover giữa commit và response? | ambiguous outcome, idempotency, read-after-write, reconciliation |
| Nếu traffic tăng 10 lần trong 30 giây? | admission, backpressure, priority, load shedding, queue age |
| Nếu region chính mất hoàn toàn? | RTO/RPO, data authority, failover mode, split-brain, runbook |
| Nếu migration chạy giữa lúc worker cũ còn sống? | expand/contract, payload/schema compatibility, drain, rollback limits |
| Nếu chi phí tăng gấp 3 nhưng traffic không tăng? | cardinality, retry amplification, storage/egress, query/cost attribution |

### Disaster recovery không chỉ là “có backup”

Phải phân biệt:

- **RTO (Recovery Time Objective):** mất bao lâu để phục hồi dịch vụ.
- **RPO (Recovery Point Objective):** chấp nhận mất bao nhiêu dữ liệu.
- **Failover:** chuyển sang authority/region khác.
- **Restore:** khôi phục dữ liệu từ bản sao.
- **Reconciliation:** đối soát phần đã commit ở một phía nhưng chưa phản ánh ở phía kia.

Backup chưa được restore-test không phải recovery plan. Multi-region active-active cũng không
tự giải quyết conflict, clock, duplicate side effect hay data residency; phải chỉ ra authority
và fencing để tránh split-brain.

### Cost và operability là constraint kiến trúc

Khi chi phí bất ngờ tăng, phân rã theo request, storage, index/replica, egress, queue retry,
observability cardinality và idle capacity. Không tối ưu bằng cách tắt log/backup mù. Một lựa
chọn rẻ hơn nhưng làm mất audit hoặc tăng reconciliation cost có thể đắt hơn khi xảy ra incident.

## Bước 10 — Laravel implementation boundary

Khi chuyển architecture thành code Laravel:

| Boundary | Laravel mapping | Điều phải bảo vệ |
|---|---|---|
| HTTP input | Form Request/API Resource | validation, contract, auth |
| Use case | application service/action | orchestration, transaction boundary |
| Authority | DB constraint/Eloquent query | invariant, tenant scope, state |
| Async | Job/Event/Listener | at-least-once, retry, idempotency |
| External | adapter/HTTP client | timeout, provider key, reconciliation |
| Cache/lock | Cache repository/lock | freshness, stampede, fail policy |
| Operations | Horizon/Scheduler/log/alert | queue age, runbook, recovery |

Laravel giúp diễn đạt flow nhanh; nó không tự quyết định semantics. `DB::transaction()` không
rollback được payment/file; `firstOrCreate()` không thay unique index; `Cache::lock()` không thay
database authority; `Queue::fake()` không chứng minh broker/visibility behavior.

## Architecture review checklist

| Trục | Câu hỏi đạt chuẩn |
|---|---|
| Requirement | Actor, scope, NFR và invariant đã rõ? |
| Authority | Nguồn nào quyết định đúng cuối cùng? |
| Data | Constraint, state, index và retention có lý do? |
| Flow | Commit, outbox, async và response state ở đâu? |
| Failure | Retry, duplicate, crash, timeout, replay xử lý thế nào? |
| Security | Tenant, permission, secret, abuse và audit đủ chưa? |
| Scale | Bottleneck đầu tiên, headroom và trigger là gì? |
| Evolution | Deploy/schema/job cũ có compatibility không? |
| Test | Oracle nào chứng minh correctness? |
| Operability | SLO, alert, runbook, owner và reconciliation ở đâu? |
| Trade-off | Cái gì đã hy sinh và vì sao chấp nhận được? |

Một câu trả lời architecture thuyết phục không phải câu trả lời có nhiều box nhất. Đó là câu
trả lời mà người nghe biết **dữ liệu nào phải đúng, khi nào hệ thống có thể sai, ai phát hiện,
ai sửa, và chi phí của mỗi lựa chọn**.

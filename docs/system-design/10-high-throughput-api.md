# System design: API chịu tải cao

## 1. Functional requirements, scope và NFR

### Functional scope

Public read-heavy API có tenant/auth/rate limit, graceful degradation và predictable cost. Endpoint mix/read-write/payload/region phải được chốt trước khi chọn topology.

### NFR và estimation

| Thông số | Giả định | Ý nghĩa |
|---|---:|---|
| Peak traffic | 100k RPS | Tải cao nhất, không giả định kéo dài cả ngày |
| Latency | p99 < 200ms | 99% response dưới 200ms; cần latency budget từng dependency |
| Availability | 99.9% | Error budget khoảng 43.2 phút/tháng |
| Traffic shape | read-heavy | CDN/cache/read model có giá trị hơn write sharding sớm |
| Degradation | có policy | Khi dependency down phải biết trả stale/partial/429 hay 503 |

## 2. Estimation chi tiết

```text
peak_RPS × seconds_per_day = upper_bound_requests/day
response_bytes × peak_RPS = peak_egress_bytes/second
cache_miss_rate × read_RPS + write_RPS = approximate_DB_QPS
```

Ví dụ với giả định hiện tại:

- `100,000 × 86,400 = 8.64B requests/day`: upper bound nếu peak kéo dài cả ngày.
- `2KB × 100,000 = 200MB/s`: egress peak trước compression/protocol overhead.
- `cache_miss_rate × read_RPS + write_RPS`: số query DB gần đúng sau cache.

Phải đo duty cycle/peak factor, cache hit target, connection pool và downstream quota. Baseline CDN/LB/stateless app/cache/read model; không shard ngày đầu nếu chưa có hotspot.

## 3. API/data/flow

Use cursor pagination, field/include allowlist, idempotency for commands, ETags/conditional GET for cacheable reads. Read path: edge cache → app auth/policy → cache/read model → DB; write path primary + outbox.

### Vai trò các lớp dữ liệu

| Lớp | Dùng để làm gì | Không được nhầm với |
|---|---|---|
| CDN/edge cache | Hấp thụ public read burst gần user | source of truth |
| Redis/application cache | Giảm read DB, chống thundering herd | authorization boundary |
| Primary DB | Commit command và invariant | nơi phục vụ toàn bộ 100k RPS |
| Read replica/read model | Scale read hoặc query projection | dữ liệu luôn fresh |
| Outbox/queue | Tách side effect chậm khỏi request | durable response nếu thiếu consumer/replay |

```mermaid
flowchart LR
    C[Client] --> CDN[CDN / edge cache]
    CDN -->|hit| R[Response]
    CDN -->|miss| LB[Load balancer]
    LB --> A[Stateless Laravel API]
    A --> RC[Redis/read cache]
    RC -->|miss| DB[(Primary / replica / read model)]
    A --> Q[Queue/outbox]
    Q --> W[Async workers]
    A -. overload .-> L[Rate limit / load shed]
```

## 4. Failure/concurrency/security

Timeout budget per dependency; circuit/bulkhead; rate limit by tenant/API key; load shed low priority; stale cache only where policy allows. Avoid thundering herd with single-flight/lock. Concurrency writes use version/constraint.

## 5. Scaling/deploy

Stateless horizontal app, CDN, Redis/cache, read replicas/read models, queue for slow work, partition by tenant only after hotspots. Canary/rolling, schema expand/contract, autoscale on saturation/queue age not CPU alone.

## 6. Code skeleton

```php
return response()->json($resource)
    ->setEtag($version)
    ->setPublic();
```

## 7. Testing

Load/p99/error test với dataset thật, cache miss storm, DB pool exhaustion, downstream 429, hot tenant, deploy và failover.

## 8. Monitoring

Theo dõi p50/p95/p99 theo route/tenant, saturation, cache hit, DB pool/lock, error budget, rate-limit rejects và cost/request.

## 9. Trade-offs

More cache/replicas reduce latency but increase stale/invalidations; active-active improves regional availability but complicates writes/idempotency. State the trigger for each evolution.

## 10. Interview walkthrough và latency budget

Đừng đặt timeout mọi downstream bằng 2 giây khi endpoint SLA là 200ms. Chia budget, ví dụ edge 20ms, auth 20ms, cache 30ms, DB 80ms, serialization 20ms và safety margin 30ms. Khi vượt budget, fail fast hoặc trả degraded response theo policy.

```php
$key = "product:v{$product->version}:{$product->id}";
$value = Cache::flexible($key, [30, 120], fn () => $this->products->readModel($product->id));
return response()->json($value)->setEtag((string) $value->version);
```

Rate limit nên có scope user/API key/tenant/IP và phân biệt read/write. Cache key phải chứa tenant, locale, permission-relevant dimensions; không cache response nhạy cảm bằng key chỉ có resource ID.

## 11. Test oracle và vận hành

### Test oracle

Load test phải có dataset thật, hot key, cold cache, connection-pool exhaustion, downstream 429, slow query, deploy schema và failover. Kiểm tra p99, error budget, rate-limit behavior và stale-data policy chứ không chỉ average throughput.

### Vận hành

Monitor p50/p95/p99 theo route/tenant, saturation, DB pool/lock, cache hit/stampede, queue age, 429/5xx, error budget và cost/request. Scale-out app không giải quyết được DB hotspot nếu không thay read path hoặc access pattern.

## 12. Laravel implementation

Lưu ý Laravel:

- Middleware xử lý timeout, correlation ID và rate limit.
- Controller chỉ orchestration.
- Eager loading có chọn field để tránh N+1.
- Cursor pagination cho dataset lớn.
- `Cache::remember` cho read model.
- ETag/conditional request cho resource versioned.

```php
RateLimiter::for('api', fn (Request $request) =>
    Limit::perMinute(600)->by($request->user()?->id ?: $request->ip())
);
```

Không tăng worker mù quáng khi DB connection pool đã cạn.

- Load test phải đi qua middleware, auth, serialization và dataset thật.
- `Http::fake()` không đo latency downstream.
- Profile query bằng `DB::listen`/slow query log trong môi trường an toàn.
- Không bật verbose SQL production lâu dài.

## 13. Hardcore production cases

| Tình huống | Cách xử lý |
|---|---|
| Traffic tăng 10x trong 30 giây | CDN/cache, admission rate limit, load shed low priority, autoscale có warm capacity |
| Cache miss storm | Single-flight/lock, jitter TTL, stale-while-revalidate |
| Hot tenant | Per-tenant quota, shard/read model hoặc isolate worker; không chiếm hết pool |
| DB connection pool cạn | Giảm concurrency downstream, timeout/fail-fast, kiểm tra pool trước scale app |
| Deploy schema lúc traffic cao | Expand/contract migration, backward-compatible reader/writer, canary |
| Region/downstream outage | Circuit/bulkhead, stale/partial/503 policy rõ, retry budget |

Laravel không thể biến PHP-FPM thành hệ thống 100k RPS chỉ bằng tăng worker. Phải tính process memory, DB connections, cache hit, serialization và upstream load balancer.

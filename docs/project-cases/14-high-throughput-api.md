# ⚡ Project case: High-throughput API và rate limiting

Case này luyện capacity planning, overload control, cache, backpressure và graceful
degradation. Mục tiêu không phải tối đa RPS, mà là giữ correctness và latency khi
traffic vượt capacity.

## 1. Scope và NFR

API đọc catalog hoặc search có 20.000 RPS peak, 90% read, p95 dưới 200 ms, p99
dưới 500 ms, availability 99.9%. Các con số là assumption phải hỏi lại; cần biết
burst kéo dài bao lâu, payload bao nhiêu, freshness bao nhiêu giây và tenant nào
được ưu tiên.

## 2. Flow và boundary

```text
edge/WAF → authentication → rate limit/admission
         → cache → application → DB/read model
                         └→ async analytics
```

Rate limit không chỉ là chống abuse: admission control bảo vệ DB, queue và connection
pool. Tách limit theo IP, actor, tenant, endpoint và cost; endpoint search tốn hơn
health check. Khi vượt quota, trả `429` kèm `Retry-After`; khi dependency quá tải,
fail fast hoặc trả stale response theo policy.

## 3. Data model, API và Laravel

```text
GET  /api/v1/catalog?cursor=&limit=
POST /api/v1/search
GET  /api/v1/usage
```

Cache key phải gồm version, tenant/visibility, query normalized và locale. Cursor
được ký, limit allow-list; không cho client biến `limit=100000` thành memory attack.
Laravel middleware chỉ là một lớp: Policy/auth, `RateLimiter::for`, query scope,
resource projection và DB index vẫn phải bảo vệ riêng. Cache miss có single-flight
hoặc jitter để tránh thundering herd.

## 4. Overload và failure

| Tình huống | Behavior |
|---|---|
| Burst 10x | queue/admission, ưu tiên tenant/endpoint, không mở vô hạn worker |
| Redis down | limit fail-open hay fail-closed theo risk; có circuit breaker |
| DB slow | timeout budget, stale cache/read replica, không retry storm |
| Hot key | request coalescing, TTL jitter, prewarm |
| Client retry | idempotency cho write, `Retry-After`, exponential backoff |
| Region mất | route theo health, consistency contract và degraded feature |

## 5. Test, monitoring và trade-off

Load test phải có steady, burst, hot key, slow DB, packet loss và mixed tenants;
oracle là p99/error/429 đúng policy và DB không vượt connection budget. Theo dõi
RPS, saturation, cache hit, queue age, DB lock/connection, rate-limit reject và
cost/request. CDN giảm origin load nhưng khó revoke; read replica tăng throughput
nhưng stale; autoscaling không chữa được lock contention.

## Câu hỏi interview

- Vì sao tăng worker có thể làm hệ thống chậm hơn?
- Rate limit theo IP có vấn đề gì sau NAT/proxy?
- Khi nào trả stale data tốt hơn trả 500?
- Làm sao test một API chịu burst mà không chỉ đo average latency?

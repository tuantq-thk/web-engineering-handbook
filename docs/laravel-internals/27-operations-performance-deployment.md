# Observability, performance và release

## Đo trước khi tối ưu

Ghi runtime, PHP/Laravel version, seed, warm/cold state, concurrency và driver.
Theo dõi p50/p95/p99, error rate, DB query/lock/pool, queue age/runtime/retry,
memory RSS, cache hit/miss và downstream latency/quota.

```text
worker concurrency → DB pool/lock → queue backlog → downstream budget
                   → memory/restart → p99/error/SLO
```

Tăng worker không luôn tăng throughput; có thể cạn DB pool hoặc quota provider.

## Release protocol

```text
build artifact → expand schema → deploy compatible reader/writer
→ warm/cache → restart/drain workers → smoke/health
→ observe → contract/cleanup sau compatibility window
```

Health endpoint phân biệt process sống với dependency ready. Rollback code không
đảo ngược destructive migration, old serialized jobs hoặc data cache tự động.

## Config/secrets

Config cache là release artifact; worker/Octane cần reload. Secret rotation cần
overlap: phát hành key mới → code đọc được → drain old worker → revoke key cũ.
Không log secret; readiness chỉ báo presence/version.

## Case: N+1 sau deploy

Average latency vẫn ổn nhưng p99 tăng do API Resource lazy-load trên dataset lớn.
Query listener/Telescope/Pulse chứng minh query count; fix eager load/select/contract,
benchmark lại và thêm regression query budget.

## Hooks, ưu nhược và best practice

Hook vận hành gồm structured logging/context, query listener, cumulative query threshold, queue metrics, health/readiness, cache warm, worker reload và deploy smoke test. Mỗi metric phải gắn SLO hoặc quyết định vận hành.

Observability đầy đủ giúp điều tra nhưng có cost, noise và PII risk. Đo p50/p95/p99, queue age, DB pool/lock, RSS, downstream budget; redaction/sampling/retention; rollout expand/compatible reader rồi mới cleanup.

## Deep dive: metric phải dẫn tới quyết định

Logs trả lời chuyện gì xảy ra, metrics trả lời tần suất/mức độ, traces trả lời request đi qua boundary nào. Correlation ID, tenant pseudonym, operation ID và provider request ID nên nhất quán; không đẩy payload nhạy cảm vào cả ba.

| Signal | Dùng để quyết định | Không chứng minh một mình |
|---|---|---|
| p95/p99 | latency/capacity budget | query root cause |
| queue age | scale/incident | business success |
| query count/time | N+1/DB budget | provider latency |
| RSS/restart | worker sizing/leak | correctness |

Capacity phải tính worker concurrency × DB connections × downstream quota. Tăng worker có thể làm p99 xấu hơn do pool/lock contention. Load test ghi warm/cold state, payload, concurrency, driver và p50/p95/p99.

Release cần compatible reader/writer, cache artifact đúng config, drain/restart worker, smoke route/queue/health và quan sát sau deploy. Rollback code không tự rollback migration, cache, index hay serialized payload.

## Deep dive: capacity và release evidence

Capacity phải nối request concurrency, PHP workers, DB pool, lock contention, queue workers, downstream quota và memory. Tăng concurrency chỉ có ích khi bottleneck còn capacity; nếu không p99/deadlock/429 tăng.

Runbook cần alert threshold, owner, first query/log, safe mitigation, rollback decision, data repair và post-incident evidence. Release verification gồm artifact checksum, config/cache compile, migration compatibility, old job payload, worker drain/restart, smoke request và observation window.

## API card và case production

`DB::whenQueryingForLongerThan(500, fn ($connection, $event) => logger()->warning('query_budget_exceeded', ['connection' => $connection->getName(), 'sql_hash' => hash('sha256', $event->sql), 'time_ms' => $event->time]));` là diagnostic signal, không phải correctness proof.

Kết hợp query budget với route name, dataset size và release SHA để phân biệt regression code với data growth; không log raw bindings nếu có PII.

Case deploy queue: build artifact → migrate expand → warm cache → drain/restart workers → smoke HTTP/queue → observe p95/error/queue age → cleanup sau compatibility window.

Runbook phải có threshold, owner, mitigation an toàn, rollback command, data/index repair và evidence sau incident. Metric không có action/owner chỉ tạo noise.

## Tham khảo chuẩn

- [Laravel deployment](https://laravel.com/docs/13.x/deployment)
- [Laravel logging](https://laravel.com/docs/13.x/logging)
- [Laravel Telescope](https://laravel.com/docs/13.x/telescope)
- [Laravel Pulse](https://laravel.com/docs/13.x/pulse)

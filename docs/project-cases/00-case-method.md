# 🧩 Cách phân tích project case

Mọi project phải được phân tích theo thứ tự:

```text
Actor → Use case → Business invariant → State machine → Data model
→ Write/read path → Failure → Concurrency → Permission → Test → Observe → Scale
```

Không bắt đầu bằng controller hoặc framework. Hãy bắt đầu bằng điều hệ thống tuyệt đối không được làm sai.

## Phiếu phân tích một case

| Trường | Câu hỏi |
| --- | --- |
| Actor/asset | Ai thao tác, tài sản nào cần bảo vệ? |
| Invariant | Điều gì tuyệt đối không được sai? |
| Source of truth | Trạng thái cuối cùng nằm ở đâu? |
| Failure | Timeout, duplicate, retry và partial failure ra sao? |
| Permission | Boundary nào kiểm tra quyền và tenant? |
| Verification | Test oracle, metric và alert là gì? |

Nếu không điền được source of truth, failure hoặc test oracle, thiết kế vẫn đang
là ý tưởng chứ chưa phải production design.

## Chuẩn đầu ra của một project case

Mỗi case hoàn chỉnh nên có cùng các phần sau để có thể so sánh và luyện phỏng vấn:

| Phần | Output tối thiểu |
|---|---|
| Problem/scope | Actor, use case, non-goal, assumption |
| Invariant/state | Điều không được sai và transition hợp lệ |
| Data/API | Model, constraint, endpoint, error contract |
| Main flow | Commit boundary, outbox/queue, user-facing state |
| Failure/concurrency | Duplicate, timeout, retry, crash, stale read, deploy |
| Security | Auth, tenant, abuse, secret/PII, audit |
| Scaling | Bottleneck, backpressure, quota, headroom, trigger |
| Testing | Unit, integration, concurrency, load, security oracle |
| Operations | SLI/SLO, dashboard, alert, runbook, reconciliation |
| Trade-off | Cái gì hy sinh, vì sao chấp nhận, khi nào đổi thiết kế |

## Cách luyện một case trong 45 phút

```text
5m   scope + invariant
8m   estimate + NFR
10m  data/API/state
8m   main flow + Laravel boundary
7m   failure/concurrency/security
5m   test/monitoring/trade-off
2m   hard mode: burst 10x hoặc dependency down
```

Không cần viết mọi code. Hãy viết một vertical slice nhỏ đủ chứng minh authority, transaction/
queue boundary, constraint và test oracle. Sau đó tự hỏi: “Nếu request retry sau khi response
mất, hệ thống trả state gì và ai reconcile?”

## Thang đánh giá chất lượng câu trả lời

Đừng tự đánh giá bằng số lượng component đã vẽ. Một câu trả lời trưởng thành phải
đi qua đủ bốn tầng:

| Tầng | Dấu hiệu đạt |
|---|---|
| Correctness | Có invariant, state transition và database constraint bảo vệ dữ liệu |
| Resilience | Có timeout, retry, idempotency, backpressure và recovery path |
| Operability | Có SLI/SLO, dashboard, alert, runbook và cách reconcile |
| Evolvability | Có versioning, migration, backward compatibility và trigger đổi thiết kế |

### Những câu hỏi bắt buộc phải hỏi ngược

- “Đúng” nghĩa là không duplicate, không mất dữ liệu hay chỉ eventual consistency?
- Khi response mất sau commit, client được phép retry bằng cách nào?
- Dependency trả `timeout` là failed hay unknown; ai có quyền kết luận cuối cùng?
- Dữ liệu nào là source of truth, dữ liệu nào chỉ là projection/cache?
- Khi traffic tăng 10 lần, bottleneck đầu tiên là CPU, DB lock, queue hay provider quota?
- Nếu deploy nửa chừng hoặc rollback, hai version code có đọc được cùng schema không?

Nếu không trả lời được các câu này, việc thêm Redis, Kafka hay microservice thường
chỉ làm tăng failure surface chứ chưa làm hệ thống tốt hơn.

## Estimation, rollout và review gate

Mọi con số phải ghi rõ đơn vị và ý nghĩa, không nói “traffic lớn” một cách mơ hồ:

| Nhóm | Cần ước lượng |
|---|---|
| Traffic | request/s trung bình, peak, burst duration, read/write ratio |
| Data | record/day, payload size, retention, index/storage growth |
| Performance | p50/p95/p99 latency, timeout budget, freshness SLA |
| Reliability | availability target, acceptable loss/duplication, RTO/RPO |
| Capacity | DB connections, queue workers, provider quota, headroom |
| Cost | compute, storage, egress, third-party request/token cost |

Một thiết kế production phải có rollout: migration expand/contract, feature flag,
canary percentage, kill switch, rollback condition và owner. “Rollback code” không
đủ nếu migration đã ghi dữ liệu không tương thích; cần nói rõ cách forward-fix,
replay hoặc restore.

### Review gate trước khi gọi là done

- Có một invariant được chứng minh bằng constraint hoặc test concurrency.
- Có một request/job retry sau khi process crash và oracle của nó.
- Có dashboard phân biệt latency, error, queue lag và data correctness.
- Có runbook dependency down, poison message, reconciliation mismatch và rollback.
- Có giới hạn blast radius: tenant, actor, queue, provider hoặc release.
- Có trigger định lượng cho lần nâng cấp tiếp theo; không scale theo cảm giác.

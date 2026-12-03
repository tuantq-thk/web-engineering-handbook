# 📐 System design & phỏng vấn

Đây là curriculum luyện system design theo hướng **trình bày được trong 30 phút và triển khai được thành code**. Mỗi bài buộc người học đi từ requirement, invariant và data model đến API, transaction boundary, failure recovery, test và vận hành.

## Mục tiêu của một câu trả lời tốt

- **Boundary:** đâu là trách nhiệm của hệ thống, external dependency và out of scope.
- **Invariant:** điều gì tuyệt đối không được sai, ví dụ một payment không được capture hai lần.
- **State:** resource có trạng thái nào, transition nào hợp lệ và ai được phép đổi trạng thái.
- **Durability:** dữ liệu nào phải commit trước response; dữ liệu nào có thể eventual.
- **Recovery:** timeout, retry, duplicate, crash và replay được xử lý ra sao.
- **Evolution:** baseline đủ cho tải nào, metric nào kích hoạt bước scale tiếp theo.

## Template 30 phút

| Thời gian | Việc phải làm | Output cần nói ra |
|---|---|---|
| 0–3 phút | Requirement và scope | actor, use case, out of scope, invariant |
| 3–7 phút | Ước lượng tải | average/peak RPS, read-write, storage, latency, retention |
| 7–10 phút | Chọn consistency | source of truth, strong/eventual, stale-data policy |
| 10–15 phút | Data model + API | bảng, constraint, state machine, error contract |
| 15–19 phút | Main flow | transaction, queue, outbox, external call boundary |
| 19–22 phút | Failure + concurrency | timeout, retry, idempotency, lock/version, DLQ |
| 22–25 phút | Security + scaling | authorization, abuse, cache, partition, backpressure |
| 25–28 phút | Test + monitoring | correctness tests, load tests, SLO, alert |
| 28–30 phút | Trade-off | baseline, giới hạn, trigger để tiến hóa |

## Bộ câu hỏi phải hỏi trước khi vẽ

1. Ai sử dụng? Một user, nhiều tenant hay anonymous?
2. Quy mô hiện tại và mục tiêu 12 tháng là gì? Peak kéo dài bao lâu?
3. Dữ liệu nào cần chính xác tuyệt đối và dữ liệu nào chấp nhận trễ?
4. Khi client retry hoặc worker chạy hai lần, kết quả mong muốn là gì?
5. Nếu external provider timeout sau khi đã xử lý, hệ thống biết bằng cách nào?
6. Có yêu cầu retention, audit, PII, regional residency hay không?
7. SLA nào quan trọng hơn: latency, availability, correctness hay cost?

## Ước lượng nhanh

```text
requests/day = average_rps × 86,400
peak_rps     = average_rps × peak_factor
storage/year = records/day × average_record_bytes × 365 × index_replica_factor
egress       = requests × average_response_bytes
```

Luôn tách **average** và **peak**. Với queue, ước lượng thêm backlog age, worker throughput và thời gian drain sau burst; với DB, quan tâm connection pool, lock wait và write amplification chứ không chỉ QPS.

## Checklist kiến trúc tối thiểu

```text
Client → CDN/LB → stateless API → primary DB
                                  ├→ cache/read model
                                  ├→ outbox → queue → workers
                                  └→ object storage / external provider
```

Mũi tên chỉ có giá trị khi giải thích được dữ liệu đi qua, commit ở đâu, retry bằng key nào và khi downstream down user nhìn thấy state gì.

Trong 12 bài bên dưới, flow được viết bằng Mermaid: đọc theo hướng trái → phải; nhánh nét đứt là failure/degraded path. Khi luyện interview, hãy tự thay các node bằng service/bảng thật và nói rõ boundary transaction tại node nào.

## Cách chấm một bài

| Trục | Câu hỏi kiểm tra |
|---|---|
| Correctness | Có invariant, constraint và state transition rõ không? |
| Reliability | Có duplicate, timeout, crash, replay và DLQ không? |
| Security | Có IDOR, tenant leak, secret/PII, abuse và webhook replay không? |
| Scalability | Bottleneck đầu tiên là gì; scale bằng metric nào? |
| Operability | Có SLO, dashboard, alert, runbook và reconciliation không? |
| Communication | Có nêu assumption, trade-off và biết dừng đúng scope không? |

## Quality gate rà soát 12 bài

Sau khi trình bày một bài, không chấm theo số lượng service đã vẽ. Hãy kiểm tra bài có trả lời
được **authority, invariant, failure window, recovery, oracle và owner vận hành** hay chưa.

| Bài | Invariant/authority cần bảo vệ | Failure hoặc edge case bắt buộc | Oracle cần có |
|---|---|---|---|
| Ordering | inventory/order state không oversell | duplicate submit, payment unknown | unique key, state test, reconciliation |
| Payment | một operation không capture hai lần | timeout sau charge, webhook out-of-order | provider key, ledger, webhook replay |
| URL shortener | code ánh xạ đúng và không bị abuse | hot key, collision, redirect abuse | redirect p95, collision test, rate limit |
| Video | file chỉ được serve sau scan/process | multipart orphan, worker retry | checksum/status, pipeline retry, storage quota |
| Notification | channel policy và dedupe đúng | provider quota, preference đổi | delivery state, provider metric, retry/DLQ |
| Task management | tenant/permission và version đúng | concurrent edit, stale update | optimistic-lock test, audit, read model lag |
| CSV import | row được xử lý tối đa theo policy | crash sau commit, partial success | checkpoint, row error, resume test |
| Bulk email | không vượt audience/consent/quota | unsubscribe race, bounce storm | suppression test, provider feedback, drain time |
| Monitoring Chatwork | alert không mất và không spam | duplicate alert, Chatwork down | dedupe/cooldown, delivery state, synthetic alert |
| High-throughput API | admission không làm core path sập | burst 10x, cache cold, downstream slow | p95/p99, 429, saturation/load test |
| Duplicate order | một idempotency key một business effect | same key khác payload, lost response | unique index, replay, concurrent test |
| Multi-tenant RBAC | không cross-tenant data/authority | cache/job/export leak | negative auth, tenant isolation, audit |

Nếu một bài chỉ có API và sơ đồ nhưng không chỉ ra cột **authority** và **oracle**, đó mới là
design sketch, chưa phải câu trả lời có thể chịu trách nhiệm production. Nếu nói “eventual
consistency”, phải ghi rõ user thấy state gì, tối đa trễ bao lâu và ai reconcile khi không tự hội tụ.

## Lộ trình 12 bài

### Commerce và money

- [Hệ thống đặt hàng](system-design/01-ordering-system.md) — inventory, order state machine, outbox.
- [Hệ thống thanh toán](system-design/02-payment-system.md) — provider idempotency, webhook, ledger, reconciliation.
- [Chống tạo đơn trùng](system-design/11-duplicate-order-prevention.md) — idempotency record và failure window.

### Content và communication

- [URL shortener](system-design/03-url-shortener.md) — read-heavy redirect, cache và abuse.
- [Upload và xử lý video](system-design/04-video-upload-processing.md) — object storage, resumable upload, pipeline async.
- [Notification system](system-design/05-notification-system.md) — channel policy, provider quota, dedupe.
- [Gửi email hàng loạt](system-design/08-bulk-email.md) — audience snapshot, deliverability và backpressure.

### Productivity và data processing

- [Task management](system-design/06-task-management.md) — collaboration, optimistic concurrency, search projection.
- [Import CSV lớn](system-design/07-large-csv-import.md) — streaming, checkpoint, partial success và resume.
- [API chịu tải cao](system-design/10-high-throughput-api.md) — cache, rate limit, load shedding và deploy.

### Operations và isolation

- [Monitoring log và Chatwork](system-design/09-monitoring-chatwork.md) — alert state, dedupe, cooldown, delivery recovery.
- [Multi-tenant RBAC](system-design/12-multi-tenant-rbac.md) — tenant boundary, policy, cache/job/export isolation.

## Cách luyện để code được

Với mỗi bài, triển khai tối thiểu một vertical slice: migration/constraint, use case, API request/response, worker hoặc webhook, rồi viết test cho invariant và failure window quan trọng nhất. Không cần dựng production-scale cluster trong interview; cần chứng minh boundary bằng code nhỏ nhưng đúng.

Đọc thêm [Laravel implementation reference](system-design/laravel-official-references.md) để map các boundary này vào transaction, queue, lock, policy, signed URL, scheduler và test fake của Laravel.

Đối chiếu với các case implementation trong handbook: [order/payment](project-cases/01-order-payment.md), [CSV import](project-cases/02-csv-import.md), [task management](project-cases/05-task-management.md), [notification](project-cases/06-notification-platform.md), [URL shortener](project-cases/07-url-shortener.md), [multi-tenant API](project-cases/08-multi-tenant-api.md).

## Nguyên tắc kết thúc

Đừng nói “dùng microservice để scale” nếu chưa chỉ ra bottleneck. Đừng nói “retry” nếu chưa chỉ ra idempotency. Đừng nói “eventual consistency” nếu chưa nói user thấy gì trong khoảng trễ. Một thiết kế đáng tin là thiết kế mà failure đã được coi như một trạng thái bình thường.


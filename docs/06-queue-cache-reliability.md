# ⚙️ Queue, cache và reliability

Queue và cache là cơ chế phân phối/đọc nhanh, không phải source of truth. Mọi thiết kế
phải ghi rõ durability, delivery semantics, retry deadline và behavior khi dependency
down.

## 1. Queue contract

- Timeout.
- Retry có backoff.
- At-least-once và job chạy trùng.
- Idempotent handler.
- Failed jobs.
- Dispatch sau commit.

Job contract tối thiểu:

```text
payload version + identity
timeout < visibility/lease timeout
max attempts + backoff/jitter
idempotency key + dedupe scope
failure class + DLQ/replay policy
tenant/priority/concurrency budget
```

Visibility timeout phải lớn hơn thời gian xử lý kỳ vọng nhưng không quá lớn khiến
poison job chiếm worker. Job dài cần heartbeat/lease extension và fencing để worker
cũ không commit sau khi lease hết.

## 2. Cache contract

```text
Read cache → miss → read database → set cache → return
```

Luôn xác định TTL, invalidation và behavior khi cache down. Cache không phải source of truth.

Cache key là một phần của authorization contract:

```text
namespace:version:tenant:actor-scope:resource:locale:query
```

Quyết định rõ cache null/negative result, stale-while-revalidate, stampede lock,
serialization limit và dữ liệu không được cache. Critical revoke cần fail-closed tại
origin hoặc version token, không chỉ hy vọng TTL.

## 3. Retry không đồng nghĩa với an toàn

Retry tạo at-least-once delivery trong nhiều hệ thống, nên handler phải chịu được
chạy lại. Lưu `processed_message_id` hoặc dùng unique business key; đặt timeout
nhỏ hơn visibility timeout để tránh hai worker cùng xử lý. Backoff cần jitter,
giới hạn số lần thử và dead-letter queue cho message không thể tự phục hồi.

`dispatch after commit` tránh worker đọc dữ liệu chưa commit. Nếu publish và DB
write cần cùng độ tin cậy, dùng outbox: ghi event trong transaction rồi dispatcher
publish lại cho đến khi broker xác nhận.

Phân loại lỗi:

| Loại | Retry |
|---|---|
| transient network/5xx/rate limit | bounded backoff + jitter |
| validation/permission | không retry |
| poison payload/schema | DLQ + operator/release fix |
| timeout sau side effect | `unknown`, reconcile trước retry |
| overload | admission/backpressure, không retry storm |

## 4. Cache failure modes

| Mode | Quyết định cần có |
|---|---|
| stale data | TTL, version hoặc explicit invalidation |
| cache down | fail-open hay fail-closed? |
| stampede | request coalescing, lock ngắn, early refresh |
| hot key | sharding, local cache hoặc precompute |

Không cache response theo tenant nếu key không bao gồm tenant/user. Metric cần có
hit ratio, miss latency, eviction, error và số lần fallback DB.

## 5. Queue topology và vận hành

Tách queue theo latency/cost/reliability: critical command, default work, bulk/report
và retry/DLQ. Bulk import không được chiếm hết worker của payment hoặc password
reset. Dùng per-tenant quota/weighted fairness khi shared queue có noisy neighbor.

Theo dõi queue age (không chỉ length), oldest message, processing time, retry rate,
visibility timeout, worker saturation, DLQ age và success theo tenant/queue.

## 6. Cache topology và stampede

```text
request → one loader/lock → refresh → many readers
                    └→ stale fallback nếu policy cho phép
```

Lock cache chỉ ngăn stampede, không bảo vệ business uniqueness. Dùng TTL jitter,
early refresh và giới hạn payload. Catalog có thể stale; permission/payment không
được stale mù.

## 7. Job contract

Mỗi job nên có payload version, timeout, retry policy, idempotency key, dead-letter
behavior và metric thành công/thất bại. “Có queue” chưa phải reliability nếu không
biết message được xử lý lại thế nào.

## 8. Test oracle và checklist

- worker chết trước/sau commit không tạo duplicate side effect;
- visibility timeout không cho hai worker cùng commit;
- retry rate limit có jitter và dừng đúng deadline;
- poison message vào DLQ, replay được từng message;
- cache miss đồng thời không tạo DB thundering herd;
- stale permission/revoke không mở access;
- queue bulk không phá latency critical queue;
- cache key không leak tenant/role/locale.

Metric oracle gồm oldest job age, side-effect count, cache fallback/error, DB load và
business state; không dùng queue length/cache hit làm health score duy nhất.


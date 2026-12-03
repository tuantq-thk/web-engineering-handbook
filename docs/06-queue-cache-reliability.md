# ⚙️ Queue, cache và reliability

## Queue

- Timeout.
- Retry có backoff.
- At-least-once và job chạy trùng.
- Idempotent handler.
- Failed jobs.
- Dispatch sau commit.

## Cache

```text
Read cache → miss → read database → set cache → return
```

Luôn xác định TTL, invalidation và behavior khi cache down. Cache không phải source of truth.

## Retry không đồng nghĩa với an toàn

Retry tạo at-least-once delivery trong nhiều hệ thống, nên handler phải chịu được
chạy lại. Lưu `processed_message_id` hoặc dùng unique business key; đặt timeout
nhỏ hơn visibility timeout để tránh hai worker cùng xử lý. Backoff cần jitter,
giới hạn số lần thử và dead-letter queue cho message không thể tự phục hồi.

`dispatch after commit` tránh worker đọc dữ liệu chưa commit. Nếu publish và DB
write cần cùng độ tin cậy, dùng outbox: ghi event trong transaction rồi dispatcher
publish lại cho đến khi broker xác nhận.

## Cache failure modes

| Mode | Quyết định cần có |
|---|---|
| stale data | TTL, version hoặc explicit invalidation |
| cache down | fail-open hay fail-closed? |
| stampede | request coalescing, lock ngắn, early refresh |
| hot key | sharding, local cache hoặc precompute |

Không cache response theo tenant nếu key không bao gồm tenant/user. Metric cần có
hit ratio, miss latency, eviction, error và số lần fallback DB.

## Job contract

Mỗi job nên có payload version, timeout, retry policy, idempotency key, dead-letter
behavior và metric thành công/thất bại. “Có queue” chưa phải reliability nếu không
biết message được xử lý lại thế nào.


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


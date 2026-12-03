# 🧪 Testing và debugging

## Quy trình debug production

```text
Reproduce → Observe → Isolate → Fix → Regression test → Deploy → Monitor
```

## Nên test gì?

- Unit test cho business rule thuần.
- Feature test cho HTTP và authorization.
- Integration test cho database, queue và Redis.
- E2E test cho các flow doanh thu hoặc bảo mật quan trọng.

Không mock mọi thứ. Database thật cần được dùng khi kiểm tra query, constraint, transaction hoặc locking.


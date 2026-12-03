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

## Chọn test theo rủi ro

| Rủi ro | Test phù hợp | Oracle |
|---|---|---|
| business rule thuần | unit | input → decision/state |
| HTTP/permission | feature | status, body, side effect |
| schema/transaction | integration | constraint, rollback, rows |
| concurrency | parallel integration | invariant không bị phá |
| browser journey | E2E | user-visible outcome |

Một test tốt không chỉ assert `200`; nó assert state, event, queue, audit và không
có side effect ngoài ý muốn.

## Debug production có kiểm soát

1. Ghi thời điểm, request/job id, version và phạm vi ảnh hưởng.
2. So sánh với baseline: error rate, p95, throughput và saturation.
3. Khoanh vùng bằng log/trace/query plan; không sửa dựa trên một request.
4. Mitigate trước nếu cần: rollback, feature flag hoặc rate limit.
5. Tạo regression test từ failure rồi mới permanent fix.

Không log token, password, raw payment data hoặc toàn bộ payload nhạy cảm. Nếu
chưa có runtime evidence, phải gọi đó là hypothesis chứ không phải root cause.


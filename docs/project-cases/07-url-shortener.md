# 🔗 Project case: URL shortener

Case này luyện key generation, redirect latency, abuse control, cache và analytics.
Kết hợp [System design](../11-system-design.md), [Security](../07-security.md) và
[Database & concurrency](../04-database-concurrency.md).

## Requirements và invariant

- short code unique và map ổn định tới target URL;
- redirect nhanh, read-heavy và có thể cache;
- owner có thể expire/disable link theo policy;
- click analytics không được làm redirect chậm;
- chống phishing, malware, open redirect abuse và enumeration;
- custom alias conflict trả lỗi xác định, không overwrite.

## Data model và flow

```text
links(id, code UNIQUE, owner_id, target_url, status, expires_at, version)
click_events(id, link_id, occurred_at, coarse_metadata)
```

Create validate scheme/host policy, generate random/base62 code với collision
retry bounded, rồi insert unique. Redirect lookup theo code, kiểm tra status/expiry,
trả 301/302 theo contract. Click event ghi async hoặc edge log; không block redirect
để chờ analytics.

## Cache và consistency

Cache key phải chứa code và chỉ cache active mapping trong TTL. Disable link phải
invalidate hoặc fail-closed ở origin; nếu security yêu cầu revoke tức thì, không
dựa duy nhất vào TTL. Negative cache phải ngắn để tránh che link vừa tạo.

## Failure và test

- hai request custom alias: một thành công, một conflict;
- collision random code: retry bounded, không loop vô hạn;
- link expired/disabled: không redirect;
- target URL không hợp lệ/blocked: từ chối create;
- cache stale sau revoke: behavior đúng theo SLA;
- analytics provider/queue down: redirect vẫn hoạt động, event retryable;
- code enumeration/rate abuse: throttling và alert.

## Trade-off

302 cho phép thay đổi target và đo redirect; 301 cache mạnh hơn nhưng khó revoke.
ID tuần tự dễ encode nhưng lộ cardinality; random code khó đoán nhưng cần collision
handling. Analytics chính xác tuyệt đối đắt hơn event sampling.

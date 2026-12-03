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

## API contract và Laravel boundary

```text
POST /links                 {target_url, custom_alias?, expires_at?}
GET  /links/{code}          301/302 redirect hoặc 404/410
PATCH /links/{code}         disable/expire/rotate target
GET  /links/{code}/stats    owner-scoped analytics
```

Form Request validate scheme/host/length; Policy scope owner/admin; database unique index là
authority cho code. Redirect path chỉ đọc link + status/expiry, không gọi analytics provider;
click event dispatch sau response hoặc ghi vào durable edge/event pipeline. Signed/admin actions
phải audit, còn public redirect không được leak owner metadata.

## Security và abuse sâu hơn

- Chặn `javascript:`, `data:`, private-network SSRF và redirect chain theo policy.
- Rate limit create/resolve theo IP, actor và code; phát hiện enumeration bằng entropy/scan pattern.
- Không cache disabled link quá SLA revoke; negative cache ngắn để code vừa tạo không bị 404 lâu.
- Analytics metadata phải coarse/retention-limited; không biến click log thành kho PII vô hạn.
- Custom alias phải normalize/case policy rõ, tránh hai representation cùng một code.

## Monitoring và definition of done

Theo dõi redirect p50/p95/p99, cache hit, origin lookup, 4xx/5xx, disabled/expired hit, collision,
abuse rejection, click-event lag và storage growth. Case đạt khi có collision/concurrency test,
revoke-cache test, URL security fixtures, rate-limit test, analytics degradation test và runbook
purge/cache abuse.

## Hard mode và rollout

Nếu public redirect tăng 100 lần, origin không được phụ thuộc vào analytics hoặc
database write đồng bộ; cache hit và edge event phải có budget riêng. Khi revoke
khẩn cấp, purge cache theo code và fail-closed tại origin; đừng chỉ giảm TTL sau
khi sự cố đã xảy ra. Canary redirect policy theo tenant/alias group và theo dõi
phishing rejection, false positive, p99 cùng revoke latency.

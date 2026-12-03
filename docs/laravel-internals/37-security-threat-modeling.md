# Security threat modeling và abuse control

## Bản chất

Security là control system: auth, policy, validation, CSRF/CORS, rate limit, secret,
storage, outbound HTTP, logging và dependency update phải phủ mọi entry point.
Middleware đúng ở một route không bảo vệ export, job, console, webhook hoặc download
có query path riêng.

## Threat model tối thiểu

Với mỗi asset ghi rõ actor, trust boundary, abuse budget, impact, control, observable
outcome và recovery owner. Các fixture tối thiểu: IDOR/cross-tenant, replay, SSRF,
upload abuse, resource exhaustion, credential stuffing và log leakage.

| Threat | Control | Negative proof |
|---|---|---|
| IDOR | scoped query + policy | đổi identifier bị deny, không leak row count |
| Replay | signature + timestamp + inbox | payload lặp không lặp side effect |
| SSRF | URL allowlist + egress policy | private/link-local address bị chặn |
| Exhaustion | size/time/rate/concurrency cap | abuse budget dừng đúng giới hạn |
| Credential abuse | throttle, MFA, revoke | retry không bypass lockout |
| Log leakage | redaction/allowlist | token/PII không xuất hiện |

## Hook và boundary trong Laravel

- Auth middleware xác định principal; policy/Gate quyết định action.
- Form Request giới hạn shape/input nhưng không thay domain invariant.
- Rate limiter bảo vệ boundary được gắn vào; job/console cần budget riêng.
- Signed URL xác thực integrity/expiry, không tự đảm bảo authorization hiện tại.
- HTTP client cần validate destination trước redirect và mỗi hop nếu SSRF risk.
- Filesystem cần quarantine, server-generated path và private visibility.

## Ưu nhược và best practice

Defense-in-depth tăng khả năng phát hiện và giảm blast radius nhưng có thể tạo
false positive, latency và rule drift. Mỗi control phải có owner, metric và negative
test. Không tuyên bố “secure” chỉ từ static scan hoặc middleware.

Incident recovery là một phần thiết kế: revoke credential, rotate secret, quarantine
file, invalidate cache, preserve audit evidence và xác định người redrive workflow.

## Verification

Lập inventory route/export/job/download/webhook cho cùng resource. Với mỗi path,
chạy actor hợp lệ, actor khác tenant, replay, payload quá lớn và failure downstream;
assert status, side effect, log redaction và alert. Ghi rõ static evidence và runtime
proof tách biệt.

## Deep dive: control matrix và recovery

Threat model nối asset → actor → entry point → control → observable outcome → recovery owner. Rate limit route không bảo vệ job; policy detail không bảo vệ export; MIME validation không chứng minh bytes an toàn.

SSRF cần destination allowlist + egress policy; replay cần raw signature/timestamp/inbox; exhaustion cần CPU/memory/concurrency caps; IDOR cần scoped query + policy; log security cần redaction test. Recovery gồm revoke credential, rotate key, quarantine object, invalidate cache và preserve evidence.

## Control implementation và verification

Rate limit route không thay policy/export/job scope. Key limiter nên theo actor/tenant/IP phù hợp abuse model và có behavior khi limiter store unavailable.

Negative matrix: actor đổi ID, tenant đổi host, webhook replay, redirect SSRF, upload quá lớn/zip bomb, password brute force, log token và queue retry sau revoke.

Oracle gồm deny status, không side effect, không leak metadata, audit redacted và alert có thể điều tra. Security change cần regression fixture, dependency/version record, rollout, rollback và post-deploy observation.

## Tài liệu gốc

- [Laravel authentication](https://laravel.com/docs/13.x/authentication)
- [Laravel authorization](https://laravel.com/docs/13.x/authorization)
- [Laravel validation](https://laravel.com/docs/13.x/validation)
- [Laravel rate limiting](https://laravel.com/docs/13.x/routing#rate-limiting)
- [Laravel HTTP client](https://laravel.com/docs/13.x/http-client)

# 🚨 Senior production & reliability mock interview

> Track này tập trung vào production incident, resilience, queue, failover, data corruption, compatibility, security và vận hành thực tế.
>
> Đọc [Interview standards](00-interview-standards.md) trước để dùng chung rubric và cách trả lời.

## 20 câu hỏi thực chiến để phân biệt Senior

Các câu dưới đây không hỏi “biết công nghệ nào”, mà hỏi bạn có từng chịu trách nhiệm với
production hay chưa. Câu trả lời tốt phải có thứ tự hành động, phạm vi ảnh hưởng, cách giảm
blast radius, bằng chứng và bước prevention.

<details markdown="1">
<summary><strong>1. Trong 10 phút đầu của một incident nghiêm trọng, bạn làm gì?</strong></summary>

**Trả lời mẫu:**

Tôi ưu tiên bảo vệ user và khôi phục dịch vụ trước khi tìm root cause hoàn hảo:

1. Xác nhận alert bằng dashboard/log và xác định start time, affected route/tenant/region.
2. Mở incident channel, chỉ định incident commander và người cập nhật stakeholder.
3. So sánh deploy/config/data change gần nhất.
4. Contain: rollback canary, tắt feature flag, rate limit hoặc disable workload không quan trọng.
5. Ghi timeline, hypothesis và command đã chạy; không sửa production tùy tiện.

Sau khi service ổn định, tôi mới điều tra root cause, impact data và follow-up. Trong Laravel,
feature flag, queue pause, Horizon metrics, request correlation ID và health check giúp containment
nhanh; runbook phải ghi rõ ai được rollback và cách verify sau rollback.

**Điểm chứng minh kinh nghiệm:** không restart mọi thứ mù, không đổ lỗi cho một dependency
trước khi có evidence, và biết phân biệt mitigation với root-cause fix.

**Laravel mapping:** dùng health check cho signal, structured log có `trace_id`, Horizon cho
queue age và feature flag cho canary. Rollback chỉ là mitigation; migration, event và dữ liệu
đã ghi vẫn cần forward-fix hoặc reconciliation riêng.

**Ưu / nhược:** rollback nhanh và giảm blast radius nhưng không luôn đảo được schema/data;
feature flag giữ deploy nhưng tạo thêm state combination và phải có owner/expiry.

**Edge case và oracle:** nếu metrics cũng hỏng, dùng synthetic check và read-only probe. Test
runbook trong staging/game day; đo time-to-detect, time-to-contain và số user/tenant ảnh hưởng.

**Follow-up — câu hỏi:** nếu rollback làm lỗi migration hoặc queue tiếp tục lan?

**Câu trả lời:** dừng consumer/producer liên quan, kiểm tra schema compatibility, chuyển sang
forward-fix an toàn nếu rollback code không còn tương thích, rồi replay job từ checkpoint/
idempotency key sau khi invariant và backlog đã được kiểm tra.
</details>

<details markdown="1">
<summary><strong>2. Nếu một dependency chậm nhưng chưa chết hoàn toàn, bạn xử lý thế nào?</strong></summary>

**Trả lời mẫu:**

Dependency “chậm” nguy hiểm vì giữ connection, PHP-FPM worker và queue lâu hơn dependency
“chết” rõ ràng. Tôi đặt timeout theo latency budget, giới hạn concurrency, circuit breaker
và bulkhead; retry chỉ cho lỗi transient và có retry budget/jitter.

Ví dụ payment chậm không được giữ transaction DB mở. Persist `processing/unknown`, gọi provider
ngoài transaction, rồi reconcile bằng operation key. Laravel HTTP client cần timeout/connect
timeout riêng, queue timeout nhỏ hơn visibility timeout và metric theo dependency.

**So sánh:** timeout quá ngắn làm false failure; timeout quá dài làm thread/worker starvation.
Chọn theo SLA và downstream contract, không chọn một giá trị chung cho mọi API.

**Laravel mapping:** tách `connectTimeout()` và `timeout()`, giới hạn concurrency bằng pool/
bulkhead, ghi operation state trước khi gọi ngoài. `Http::retry()` chỉ dùng khi lỗi replay-safe;
đừng đặt retry đồng thời ở HTTP client, job và gateway mà không có tổng retry budget.

**Ưu / nhược:** circuit breaker bảo vệ hệ thống nhưng có thể trả lỗi khi dependency đã hồi phục;
fallback cache tăng availability nhưng có thể stale. Payment và permission không được đoán bằng
fallback.

**Edge case và oracle:** timeout sau khi provider đã charge là `unknown`; test response bị mất,
metric tách timeout/open-circuit/fallback/provider p99.

**Follow-up — câu hỏi:** timeout của worker liên hệ visibility timeout thế nào?

**Câu trả lời:** worker timeout phải nhỏ hơn thời gian message bị ẩn đủ để tránh hai worker xử
lý đồng thời; job dài phải chia nhỏ hoặc gia hạn lease có kiểm soát và luôn idempotent.
</details>

<details markdown="1">
<summary><strong>3. Queue backlog tăng nhanh hơn throughput, bạn chẩn đoán và xử lý ra sao?</strong></summary>

**Trả lời mẫu:**

Tôi nhìn `queue age`, arrival rate, completion rate, retry rate, job duration, worker saturation,
DB pool và downstream quota. Nếu retry rate cao, tăng worker chỉ làm retry storm nặng hơn.

Mitigation gồm pause producer/campaign, ưu tiên queue critical, giảm batch size, isolate tenant,
scale worker theo backlog age và tách poison job vào DLQ. Job phải có bounded retry, backoff có
jitter và idempotency. Horizon giúp quan sát nhưng không thay thế capacity model.

```text
backlog_growth = arrival_rate - successful_completion_rate
drain_time ≈ backlog_size / net_drain_rate
```

**Follow-up:** nếu backlog chứa payment và email chung queue? Tách queue/worker pool vì payment
correctness và email throughput có SLA khác nhau.

**Laravel mapping:** đặt queue theo criticality (`payments`, `default`, `notifications`), theo
dõi queue age bằng Horizon và giới hạn concurrency theo DB/downstream quota. `dispatch()` thành
công không có nghĩa job đã hoàn tất.

**Ưu / nhược:** scale worker nhanh nhưng không chữa bottleneck DB/provider; tách queue cô lập
blast radius nhưng tăng chi phí vận hành.

**Edge case và oracle:** poison job đầu queue gây starvation; test worker chết sau claim,
duplicate delivery và DLQ replay. Alert theo oldest-job age, retry ratio và projected drain time;
throughput phải tính **successful** completion, không tính attempts.

**Follow-up — câu hỏi:** nếu backlog là campaign hợp lệ chứ không phải lỗi, có drop job không?

**Câu trả lời:** phân loại criticality và expiry; email marketing có thể coalesce/delay, payment
và audit không drop. Ghi rõ load-shedding policy và phần việc bị trì hoãn.
</details>

<details markdown="1">
<summary><strong>4. Retry storm xảy ra thế nào và ngăn bằng cách nào?</strong></summary>

**Trả lời mẫu:**

Retry storm xảy ra khi một dependency lỗi, hàng nghìn request/job cùng retry tại một thời điểm,
làm dependency càng quá tải và hệ thống tự khuếch đại lỗi. Tôi dùng exponential backoff + jitter,
giới hạn attempts/deadline, circuit breaker, bulkhead và load shedding.

Retry phải phân loại lỗi: validation/4xx thường không retry; timeout/429/5xx có thể retry theo
policy. Laravel job cần `backoff()`, `retryUntil()`, `$tries`, provider idempotency key và DLQ.
Metric quan trọng là retry amplification ratio, không chỉ job success rate.

**Laravel mapping:** dùng `backoff()` có jitter, `retryUntil()` làm deadline và `$tries` làm
giới hạn; không `release(0)` trong vòng lặp. HTTP retry policy nên ở một boundary chính, có
request ID/idempotency key xuyên suốt log.

**Ưu / nhược:** retry vượt lỗi transient nhưng tăng latency/load; circuit breaker giảm blast
radius nhưng cần half-open probe. DLQ giữ evidence nhưng phải có runbook replay.

**Edge case và oracle:** 429 có thể kèm `Retry-After`, validation 4xx không retry, timeout có
thể đã tạo side effect. Test burst, dependency recovery và attempt exhaustion; đo attempts/request,
retry amplification và DLQ age.

**Follow-up — câu hỏi:** exponential backoff đã đủ chống storm chưa?

**Câu trả lời:** chưa. Cần jitter, retry budget, concurrency cap và load shedding; dependency
không idempotent thì reconcile thay vì retry mù.
</details>

<details markdown="1">
<summary><strong>5. Database primary failover giữa lúc ghi dữ liệu, bạn đảm bảo gì?</strong></summary>

**Trả lời mẫu:**

Tôi phân biệt request chưa commit, đã commit nhưng mất response và commit có thể đã được gửi
nhưng client không biết. Client retry phải dùng idempotency key; không tự chạy lại transaction
chứa external side effect bằng key mới.

Sau failover, kiểm tra connection retry policy, read-after-write consistency, replication lag,
duplicate constraint và transaction error. Laravel connection retry chỉ là availability aid;
correctness vẫn đến từ unique index, outbox và reconciliation.

**Không được nói:** “DB failover nên transaction tự rollback nên an toàn”. Client không biết
commit outcome chỉ từ exception.

**Laravel mapping:** đặt idempotency record/operation state ở primary DB, unique index ở database
và outbox cho event sau commit. Connection retry chỉ bao phủ connectivity boundary đã biết;
không bọc cả use case có external side effect.

**Ưu / nhược:** client retry tăng availability nhưng có thể duplicate nếu thiếu key; outbox giảm
mất event nhưng thêm poller/cleanup. Primary read rõ correctness nhưng tăng tải sau failover.

**Edge case và oracle:** response mất sau commit hoặc failover giữa prepare/commit. Fault-injection
test phải assert “một operation key → tối đa một business effect”; monitor duplicate constraint,
unknown operation và reconciliation gap.

**Follow-up — câu hỏi:** làm sao biết retry hay trả `unknown`?

**Câu trả lời:** chỉ retry khi command chứng minh idempotent và provider cho phép; nếu outcome
không biết và side effect không query an toàn, trả `processing/unknown` rồi reconcile.
</details>

<details markdown="1">
<summary><strong>6. Read replica lag gây bug thực tế như thế nào?</strong></summary>

**Trả lời mẫu:**

Sau khi user tạo order ở primary, request GET đọc replica có thể chưa thấy order; đó là
read-after-write violation. Tôi route command và immediate confirmation về primary, hoặc gửi
read token/version để yêu cầu replica đã catch up. Không dùng replica cho permission/payment
decision nếu lag ảnh hưởng correctness.

Theo dõi replica lag theo thời gian và theo replica, không chỉ “replica up”. Laravel nên tách
read/write connection rõ và không retry mù sang replica khi operation cần strong read.

**Trade-off:** primary read tăng load nhưng UX nhất quán; eventual read rẻ hơn nhưng phải hiển
thị `processing`/polling rõ cho user.

**Laravel mapping:** cấu hình read/write connection có chủ đích; command response đọc primary
hoặc trả snapshot đã commit. Không mặc định tin rằng Eloquent đã chọn đúng consistency level.

**Ưu / nhược:** sticky-primary đơn giản nhưng mất lợi ích replica; version/read token chính xác
hơn nhưng cần truyền state và xử lý token hết hạn.

**Edge case và oracle:** một replica tụt riêng lẻ hoặc lag tăng sau failover. Test lag nhân tạo,
theo dõi lag p95/p99 theo replica và assert permission/financial decision không đọc nguồn stale.

**Follow-up — câu hỏi:** nếu immediate read làm primary quá tải?

**Câu trả lời:** trả snapshot trong write response, dùng eventual read cho màn hình không critical,
hoặc dùng read model có version; không hy sinh authorization để giảm vài query primary.
</details>

<details markdown="1">
<summary><strong>7. Một row inventory hoặc counter trở thành hot row thì làm gì?</strong></summary>

**Trả lời mẫu:**

`lockForUpdate()` trên một row cực hot sẽ serialize toàn bộ checkout. Trước hết tôi đo lock
wait và contention; sau đó chọn bucket inventory, atomic decrement, reservation queue hoặc
partition theo SKU/warehouse. Không tăng lock timeout để che bottleneck.

Với counter analytics không cần exact tức thì, ghi event rồi aggregate async; với inventory
không được oversell, constraint/atomic update vẫn là authority. Đây là ví dụ correctness và
throughput cần hai thiết kế khác nhau.

**Laravel mapping:** inventory có thể dùng conditional `UPDATE ... WHERE available >= ?` và
kiểm tra affected rows; reservation cần state/expiry/reaper. Counter analytics không nên dùng
chung transaction với order nếu không cần cùng atomic boundary.

**Ưu / nhược:** atomic update đơn giản nhưng khó chia hot key; bucket/partition tăng throughput
nhưng làm total/reconciliation phức tạp; queue bảo vệ correctness nhưng tăng latency.

**Edge case và oracle:** reservation hết hạn, worker chết sau claim, hai warehouse cùng bán SKU.
Test nhiều worker và assert `available >= 0`, tổng reservation không vượt supply; monitor lock
wait, rejected update và reservation age.

**Follow-up — câu hỏi:** Redis atomic counter có thay database inventory được không?

**Câu trả lời:** chỉ khi Redis là authority có persistence/failover và reconciliation rõ; thường
Redis là admission/cache, còn DB constraint hoặc ledger là authority.
</details>

<details markdown="1">
<summary><strong>8. Deploy code mới trong khi queue còn job version cũ thế nào?</strong></summary>

**Trả lời mẫu:**

Job là dữ liệu persisted, nên deploy mới phải đọc được payload cũ. Tôi dùng versioned job
payload/handler, giữ compatibility window, drain hoặc pause queue khi migration không tương
thích, và chỉ xóa code cũ sau khi `pending + reserved + failed` jobs đã được xử lý.

Laravel job nên chứa primitive ID/version, không serialize object graph hoặc class structure
dễ đổi. Với job nguy hiểm, thêm `retryUntil`, `failed()` và operation record; deploy check phải
đếm job cũ trước khi contract.

**Laravel mapping:** payload dùng `tenant_id`, `resource_id`, `schema_version`, không nhét
Eloquent model đầy đủ. Handler đọc được version cũ/mới trong compatibility window; dùng
`afterCommit()` khi job tham chiếu dữ liệu vừa commit.

**Ưu / nhược:** versioned handler kéo dài code cũ nhưng rollback an toàn hơn; drain/pause queue
đơn giản về reasoning nhưng tăng latency và backlog.

**Edge case và oracle:** job cũ retry sau khi class bị xóa, payload thiếu field, migration chạy
trước worker mới. Test deserialize fixture release trước, deploy expand → readers → backfill →
contract, và alert failed jobs theo version.

**Follow-up — câu hỏi:** resource đã xóa hoặc payload chứa PII thì sao?

**Câu trả lời:** tránh PII, lưu ID và re-resolve; resource không còn thì `skipped/cancelled` có
audit hoặc compensation, không retry vô hạn.
</details>

<details markdown="1">
<summary><strong>9. Secret hoặc API key bị lộ trong log, bạn xử lý thế nào?</strong></summary>

**Trả lời mẫu:**

Tôi coi đó là security incident: revoke/rotate credential trước, xác định window và scope truy
cập, preserve evidence, kiểm tra abuse, sau đó redact và deploy fix. Không chỉ xóa dòng log vì
log có thể đã được ship sang nhiều nơi.

Postmortem phải trả lời vì sao secret vào log, ai có quyền đọc, retention bao lâu và test nào
ngăn tái diễn. Laravel HTTP logging cần redact Authorization/signature/body fields; secret rotation
phải không làm toàn bộ worker giữ config cũ vô thời hạn.

**Laravel mapping:** redact trước khi ghi log, không chỉ search sau đó; tách quyền đọc log khỏi
quyền deploy. Worker dài hạn cần reload secret theo cơ chế đã thiết kế hoặc restart có kiểm soát.

**Ưu / nhược:** redact rộng giảm khả năng debug; redact hẹp bỏ sót biến thể. Rotate nhanh giảm
abuse nhưng cần overlap ngắn giữa credential cũ/mới để tránh outage.

**Edge case và oracle:** secret có thể nằm trong exception, URL, queue payload hoặc telemetry.
Test với secret canary ở mọi sink; audit access và retention/index/backup, không coi xóa ở app là
đã xóa khỏi hệ thống log.

**Follow-up — câu hỏi:** nếu chưa biết secret đã bị đọc chưa?

**Câu trả lời:** giả định compromise, revoke trước rồi điều tra access window; định lượng blast
radius và thông báo theo policy, không trì hoãn rotation để thu thập đủ bằng chứng.
</details>

<details markdown="1">
<summary><strong>10. Phát hiện data corruption sau một release, bạn làm gì?</strong></summary>

**Trả lời mẫu:**

Tôi dừng propagation trước: disable writer/feature, xác định affected rows bằng version/time
window, tạo snapshot/evidence và thông báo owner. Sau đó phân biệt restore từ backup với forward
repair; backup có thể mất dữ liệu hợp lệ sau thời điểm backup.

Repair phải idempotent, có dry-run/count trước-sau, audit và batch checkpoint. Không chạy một
script update lớn không có rollback/verification. Laravel command repair nên có `--dry-run`,
`--chunk`, `--tenant`, lock policy và ghi repair operation ID.

**Laravel mapping:** tách detector, planner và applier; xuất candidate IDs read-only trước rồi
repair theo chunk nhỏ trong transaction. Chỉ bỏ model events khi đã chứng minh event không phải
invariant; nếu bỏ, phải phát compensating event rõ ràng.

**Ưu / nhược:** forward repair giữ write mới nhưng cần hiểu domain; restore backup đơn giản hơn
nhưng mất write hợp lệ. Tự động nhanh nhưng cần approval và kill switch.

**Edge case và oracle:** repair chạy cùng writer, timezone boundary, tenant đã xóa, chạy lần hai.
Test trên snapshot production-like, assert invariant before/after, checkpoint resume và lưu
evidence từng batch.

**Follow-up — câu hỏi:** rollback code có luôn là bước đầu tiên không?

**Câu trả lời:** không. Chặn writer trước; chọn rollback hoặc forward-fix dựa trên schema/data
compatibility, vì rollback code không sửa dữ liệu đã sai.
</details>

<details markdown="1">
<summary><strong>11. API change thế nào để client cũ không bị vỡ?</strong></summary>

**Trả lời mẫu:**

Tôi ưu tiên additive change: thêm field optional, giữ semantics cũ, deploy server đọc cả hai
shape, rồi mới deprecate field. Breaking change cần version/feature negotiation, migration plan,
consumer inventory và thời hạn hỗ trợ.

Không chỉ kiểm tra HTTP status; phải kiểm tra nullability, enum, pagination, error code và
webhook payload. Laravel API Resource nên serialize contract rõ, contract test bảo vệ consumer
quan trọng và log deprecated usage trước khi remove.

**Laravel mapping:** validation phải phân biệt field omitted với field `null`; Resource không
nên vô tình expose attribute mới. Enum/error envelope/pagination cần contract test riêng.

**Ưu / nhược:** additive evolution giảm coordination nhưng schema phình; versioning rõ contract
nhưng nhân đôi maintenance. “Optional” vẫn breaking nếu client deserialize strict hoặc đổi default.

**Edge case và oracle:** enum thêm value, timezone/precision đổi, webhook consumer cũ và pagination
order không ổn định. Chạy consumer contract test, log deprecated usage và đặt sunset date có owner.

**Follow-up — câu hỏi:** thêm một enum value có chắc backward-compatible không?

**Câu trả lời:** chỉ với client tolerant; client exhaustive switch có thể crash. Kiểm tra consumer
thực tế, có `unknown` fallback hoặc negotiation/version trước khi phát value mới.
</details>

<details markdown="1">
<summary><strong>12. Rate limit thế nào để không phạt nhầm user tốt?</strong></summary>

**Trả lời mẫu:**

Rate limit theo threat và resource: anonymous có thể theo IP, authenticated theo user/API key,
business quota theo tenant, và mutation/read có limit khác nhau. IP duy nhất dễ phạt NAT; user
duy nhất dễ bị attacker đổi account.

Response cần `429`, `Retry-After`, limit/remaining metric và policy rõ. Laravel named limiter
cho route; Redis/token bucket phù hợp distributed app. Ngoài rate limit admission, phải có
downstream quota và queue backpressure.

**Laravel mapping:** `RateLimiter::for()` tạo key theo identity đã authenticate và resource;
response có `Retry-After`. Rate limit request không thay quota business và không cứu được dependency
nếu worker pool đã bão hòa.

**Ưu / nhược:** fixed window dễ làm nhưng burst ở boundary; token bucket mượt hơn nhưng tốn state.
IP rẻ nhưng sai với NAT; tenant đúng business nhưng tenant lớn có thể lấn át tenant nhỏ.

**Edge case và oracle:** lệch clock giữa region, proxy truyền IP sai, user đổi token để né limit.
Test burst boundary, 429 header, fairness giữa tenant và Redis failover; monitor rejected request,
top keys và false-positive support rate.

**Follow-up — câu hỏi:** Redis rate limiter down thì fail-open hay fail-closed?

**Câu trả lời:** payment/admin/security nên fail-closed hoặc quota local bảo thủ; UI read có thể
fallback có giới hạn. Policy phải explicit vì fallback vô hạn biến outage thành bypass.
</details>

<details markdown="1">
<summary><strong>13. Feature flag bị cấu hình sai và mở nhầm tính năng nguy hiểm thì sao?</strong></summary>

**Trả lời mẫu:**

Flag không phải security boundary. Quyền vẫn phải kiểm tra server-side. Tôi dùng default-off
cho risk cao, allowlist tenant, audit change, expiry/owner của flag, kill switch và canary.

Flag evaluation phải có behavior khi config service down; với payment/security nên fail closed,
với UI-only có thể fallback. Sau rollout phải xóa flag cũ để tránh combinatorial state và test
matrix không kiểm soát được.

**Laravel mapping:** flag chỉ quyết định rollout, còn Policy, validation và DB constraint quyết
định quyền. Cache flag có TTL/version, audit actor/reason và kill switch không phụ thuộc code path
đang lỗi.

**Ưu / nhược:** flag cho canary/rollback nhanh nhưng tăng state space và dễ quên dọn; config
service central dễ quản lý nhưng là dependency mới. Default-off cần synthetic check để không che lỗi.

**Edge case và oracle:** flag stale giữa region, bật nhầm toàn tenant, config service down. Test
default behavior, allowlist, audit trail và expiry; monitor exposure theo tenant/release.

**Follow-up — câu hỏi:** flag có thay migration rollback được không?

**Câu trả lời:** không. Flag giảm traffic vào code path; schema/data/event đã phát vẫn cần
compatibility và repair plan.
</details>

<details markdown="1">
<summary><strong>14. Cache poisoning hoặc cache leak cross-tenant xử lý thế nào?</strong></summary>

**Trả lời mẫu:**

Cache key phải bao gồm mọi dimension ảnh hưởng response: tenant, actor/permission, locale,
version và filter. Không cache response private bằng key chỉ có resource ID. Khi phát hiện leak,
tắt cache path, purge namespace, rotate signed URL nếu cần, xác định người đã đọc dữ liệu và
khắc phục root cause.

Laravel test cần assert key có tenant/permission dimension; integration test với hai tenant dùng
cùng resource ID. Cache invalidation sau auth/role change phải có SLA rõ.

**Laravel mapping:** tập trung cache-key builder; cache chỉ sau authorization và không cache
exception/partial response. Namespace/version hỗ trợ purge có kiểm soát.

**Ưu / nhược:** cache private theo actor an toàn nhưng hit rate thấp; cache public hit cao nhưng
không chứa tenant/permission data. Key purge chính xác dễ bỏ sót; version namespace dễ gây cold burst.

**Edge case và oracle:** đổi role trong lúc response đang cached, locale/filter bị bỏ khỏi key,
key quá dài. Test cross-tenant/cross-role, permission-revocation latency, hit/miss và response
hash theo tenant.

**Follow-up — câu hỏi:** nghi ngờ cache đã leak thì làm gì trước?

**Câu trả lời:** bypass/purge path, xác định key/tenant/time window, kiểm tra audit rồi sửa key và
regression test. Không flush toàn Redis nếu còn cần evidence hoặc Redis chứa lock/session authority.
</details>

<details markdown="1">
<summary><strong>15. Một endpoint upload file bị abuse, bạn harden ra sao?</strong></summary>

**Trả lời mẫu:**

Tôi tách upload capability khỏi processing: signed URL ngắn, private quarantine, size/content
limit ở server và object metadata, MIME sniff, malware scan, filename/key do server tạo, tenant
quota và cleanup multipart orphan.

Không tin extension/MIME do client gửi; không cho worker parse file nguy hiểm trong web process.
Laravel `Storage::temporaryUrl()` chỉ cấp capability, không thay authorization; status chỉ thành
`ready` sau scan/probe thành công.

**Laravel mapping:** authorize trước khi cấp signed URL; file record giữ owner/tenant/checksum/
scan status/expiry. Worker đọc private disk, giới hạn CPU/memory, không dùng filename để chọn
command/codec.

**Ưu / nhược:** direct-to-object-storage giảm tải PHP nhưng khó progress; upload qua app dễ kiểm
soát nhưng chiếm worker/network. Quarantine tăng latency nhưng tách file untrusted khỏi download.

**Edge case và oracle:** polyglot file, decompression bomb, multipart orphan, scan worker chết.
Test MIME mismatch, size boundary, malicious fixture, URL expiry và orphan cleanup; monitor pending
scan age, reject rate, quota và egress.

**Follow-up — câu hỏi:** có được lấy Content-Type client gửi để trả file không?

**Câu trả lời:** chỉ sau server probe/allowlist; sanitize `Content-Disposition` và không serve
active content từ origin nhạy cảm.
</details>

<details markdown="1">
<summary><strong>16. User bị revoke quyền khi job đã nằm trong queue thì job làm gì?</strong></summary>

**Trả lời mẫu:**

Job không được tin authorization tại thời điểm dispatch. Payload chỉ chứa tenant/resource ID;
worker re-resolve membership/policy lúc thực thi. Nếu quyền bị revoke, job chuyển `cancelled`/
`skipped` có audit, không silently mutate.

Một số job đã commit side effect không thể “undo” bằng policy; cần compensation/reconciliation.
Test phải có race revoke giữa claim và mutation, và database constraint vẫn lọc tenant.

**Laravel mapping:** authorize ở controller **và** job/use-case boundary; Policy không thay tenant
scope. Claim phải atomic (`status/version/owner`) để hai worker không cùng chạy; external side
effect cần operation key và state reconcile được.

**Ưu / nhược:** re-authorize lúc chạy bảo mật hơn nhưng job có thể skip sau khi tốn công; cancel
trước queue giảm lãng phí nhưng không xử lý race đã claim. Compensation không phải rollback vật lý.

**Edge case và oracle:** revoke giữa authorization và commit, tenant suspend, email gửi trước khi
phát hiện revoke. Test hai worker + revoke race, assert không có mutation unauthorized và audit
reason cho `cancelled/skipped`.

**Follow-up — câu hỏi:** email đã gửi rồi thì revoke quyền làm gì được?

**Câu trả lời:** không thu hồi được; chặn batch tiếp theo, ghi scope/incident, compensation phù
hợp và sửa authorization trước replay. Phải nói rõ giới hạn không thể đảo ngược.
</details>

<details markdown="1">
<summary><strong>17. Scheduler chạy trùng hoặc lệch timezone thì xử lý thế nào?</strong></summary>

**Trả lời mẫu:**

Lưu thời gian dưới UTC, giữ timezone business riêng và xác định behavior DST/missing time.
Scheduler tick phải idempotent; dùng `withoutOverlapping()`/`onOneServer()` khi phù hợp nhưng
job vẫn phải chống duplicate vì mutex có thể hết TTL.

Laravel Scheduler nên dispatch job ngắn, không chạy công việc dài trong scheduler process.
Test boundary timezone, DST, missed tick, deploy nhiều scheduler node và job chạy lâu hơn chu kỳ.

**Laravel mapping:** `withoutOverlapping()`/`onOneServer()` là coordination aid; job vẫn cần
unique key/state guard. Scheduler enqueue job ngắn, worker xử lý timeout/retry/DLQ và metrics.

**Ưu / nhược:** UTC tránh ambiguity; business timezone dễ hiểu nhưng có DST. Mutex giảm duplicate
nhưng có TTL/stale lock; `onOneServer` cần shared cache và không thay DB invariant.

**Edge case và oracle:** DST chạy hai lần/không chạy, node chết giữ mutex, missed tick khi deploy.
Test timezone matrix + fake clock, assert mỗi period có đúng operation key; monitor last-success,
late-run và lock age.

**Follow-up — câu hỏi:** scheduler trễ 20 phút có chạy bù không?

**Câu trả lời:** policy explicit: financial có thể catch up từng period, notification có thể
expire. Dùng persisted window/operation key, không chạy lặp chỉ dựa vào `now()`.
</details>

<details markdown="1">
<summary><strong>18. Bạn capacity-plan một feature mới như thế nào?</strong></summary>

**Trả lời mẫu:**

Tôi bắt đầu từ workload: request/day, peak RPS, read/write, payload/row size, retention,
fan-out và downstream quota. Sau đó tính CPU/memory/process, DB QPS/connection, cache hit,
queue throughput, storage/egress và headroom.

Capacity plan phải có assumption và trigger, không phải một con số tuyệt đối. Tôi load test
dataset gần production, test burst/cold cache/failure và đặt alert trước khi chạm saturation.

```text
required_capacity = peak_load / safe_utilization
headroom = capacity - measured_peak
```

**Laravel mapping:** chuyển workload thành PHP-FPM workers, DB connections/locks, Horizon
throughput, cache memory, storage và external quota; không scale PHP vượt DB capacity và không
lấy average RPS che peak/burst.

**Ưu / nhược:** overprovision mua headroom nhưng tốn chi phí; autoscaling giảm chi phí nhưng
phản ứng chậm và có thể làm DB nóng; queue hấp thụ burst nhưng đổi latency thành backlog.

**Edge case và oracle:** cold cache, thundering herd, retry amplification, payload lớn, tenant
độc chiếm quota. Load test dataset gần production; theo dõi saturation, p95/p99, queue age,
lock wait và error-budget burn.

**Follow-up — câu hỏi:** “1000 RPS” có nghĩa gì nếu chưa biết read/write và latency?

**Câu trả lời:** gần như chưa đủ nghĩa. Cần workload mix, percentile latency, payload, fan-out,
consistency và failure assumption; cùng RPS có thể khác nhau hàng chục lần về cost.
</details>

<details markdown="1">
<summary><strong>19. Khi nào bạn nói “không nên triển khai” một yêu cầu?</strong></summary>

**Trả lời mẫu:**

Khi invariant/security/compliance chưa rõ, rollback không tồn tại, blast radius không giới
hạn được hoặc metric không đủ để phát hiện sai. Tôi không chỉ từ chối; tôi nêu risk, evidence,
phương án giảm scope và điều kiện để triển khai an toàn.

Ví dụ không đồng ý lưu PAN/CVV trong Laravel DB nếu payment provider/tokenization đã giải quyết
được; không đồng ý retry payment không có idempotency; không đồng ý export tenant mà chưa có
policy/signed URL/audit.

**Laravel mapping:** biến “không triển khai” thành acceptance gate: migration/forward-fix, Policy,
unique constraint, timeout/retry contract, audit và dashboard trước khi mở traffic. Nếu thiếu gate,
đề xuất canary/read-only/dry-run thay vì tranh luận cảm tính.

**Ưu / nhược:** trì hoãn bảo vệ correctness nhưng có opportunity cost; scope nhỏ hơn ra giá trị
nhanh nhưng phải ghi rõ phần chưa hỗ trợ. “Production-ready” phải là ngưỡng evidence.

**Edge case và oracle:** stakeholder muốn bypass auth để demo hoặc rollback không đảo được event.
Ghi decision log, owner/expiry, security/contract test và dry-run trước write path.

**Follow-up — câu hỏi:** business vẫn ép deploy thì sao?

**Câu trả lời:** trình bày risk bằng blast radius, đề xuất scope/canary/kill switch, ghi decision
và owner rõ; không âm thầm đưa shortcut nguy hiểm vào code.
</details>

<details markdown="1">
<summary><strong>20. Một implementation đã “production-ready” khi nào?</strong></summary>

**Trả lời mẫu:**

Không phải khi code chạy happy path. Tôi cần contract và invariant, migration/index, auth,
idempotency, timeout/retry, test các failure window, dashboard/SLO, alert, runbook, rollback/
forward-fix plan, capacity assumption và owner vận hành.

Tôi sẽ ghi rõ phần nào đã chứng minh bằng unit/integration/load test, phần nào mới là assumption,
và giới hạn chưa kiểm tra. Đây là điểm phân biệt “đã code xong” với “có thể chịu trách nhiệm
khi chạy thật”.

**Laravel mapping:** checklist gồm migration/index trên dataset lớn, Form Request/Policy,
transaction/state transition, queued serialization, idempotency, timeout/retry, redaction,
cache/queue failure, flag, rollback/forward-fix và Horizon/alert. Review phải chỉ authority nằm
ở DB, policy hay provider.

**Ưu / nhược:** checklist giảm bỏ sót nhưng không thay load/fault test; “green CI” chỉ chứng minh
oracle đã viết, không chứng minh assumption traffic/provider.

**Edge case và oracle:** deploy giữa queue cũ/mới, response mất sau commit, replica lag, revoke,
cache leak và dependency timeout. Readiness review cần owner, evidence, rollback trigger, SLO/
alert và known limitations; sau release có canary + post-deploy verification.

**Follow-up — câu hỏi:** chưa load test production-size nhưng deadline hôm nay?

**Câu trả lời:** không gọi là đã chứng minh production-ready; dùng canary, quota, flag, limit
bảo thủ và monitoring, ghi risk acceptance/owner, rồi lập load/fault test trước khi mở rộng.
</details>




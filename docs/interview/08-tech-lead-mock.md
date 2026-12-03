# 🧭 Tech Lead mock interview

> Track này đánh giá technical leadership: architecture judgement, legacy migration, technical debt, incident leadership, delegation, hiring, release và technical vision.
>
> Đọc [Interview standards](00-interview-standards.md) trước để dùng chung rubric và cách trả lời.

## 20 câu hỏi Tech Lead — đánh giá năng lực dẫn dắt kỹ thuật

Các câu 1–20 kiểm tra một lớp năng lực khác với Senior individual contributor. Người phỏng
vấn không chỉ muốn biết bạn có chọn được framework hay không; họ muốn biết bạn biến vấn đề
mơ hồ thành quyết định có người chịu trách nhiệm, có giới hạn rủi ro, có kế hoạch rollout và
có cách đo kết quả hay không.

<details markdown="1">
<summary><strong>1. Khi requirement còn mơ hồ, Tech Lead phải làm gì trước khi thiết kế?</strong></summary>

**Trả lời mẫu:**

Tôi không bắt đầu bằng sơ đồ kiến trúc. Tôi làm rõ outcome, actor, invariant, scope out, deadline,
traffic, compliance và tiêu chí thành công. Sau đó viết assumption thành các câu có thể xác nhận,
đưa ra một thin slice để product/business phản hồi sớm.

**Laravel mapping:** biến outcome thành use case, state transition, Policy, DB constraint và
acceptance test; không để controller/model tự “đoán” business rule. Với module mới, tôi ghi ADR
ngắn: context, decision, alternatives, consequences và owner.

**Ưu / nhược:** làm rõ trước giảm rework nhưng có thể tạo cảm giác chậm; prototype sớm giảm
uncertainty nhưng không được biến thành production shortcut.

**Edge case và oracle:** stakeholder không thống nhất hoặc deadline không đổi. Oracle là một
contract được ký, test cho happy/failure path và decision log có phần chưa biết; không dùng câu
“mọi người hiểu rồi” làm acceptance criterion.

**Follow-up — câu hỏi:** nếu product muốn code ngay và không có thời gian viết spec?

**Câu trả lời:** chốt một trang scope/invariant/assumption trong cuộc họp, làm spike hoặc thin
slice có kill switch, rồi xin xác nhận bằng example cụ thể. Tốc độ là giảm vòng lặp phản hồi,
không phải bỏ qua boundary.
</details>

<details markdown="1">
<summary><strong>2. Hai senior engineer bất đồng về kiến trúc, bạn quyết định thế nào?</strong></summary>

**Trả lời mẫu:**

Tôi chuyển tranh luận từ preference sang decision criteria: correctness, latency, operability,
team ownership, migration cost, reversibility và deadline. Mỗi bên viết proposal ngắn có evidence;
nếu rủi ro lớn, làm spike đo phần bất định. Sau đó tôi là decision maker cuối cùng, ghi ADR và
định nghĩa trigger để xem xét lại.

**Laravel mapping:** so sánh modular monolith, package boundary, queue hay service dựa trên
coupling/deploy boundary thật; không dùng “Laravel hỗ trợ” làm lý do đủ mạnh.

**Ưu / nhược:** consensus tăng buy-in nhưng có thể kéo dài; quyết định nhanh giữ tiến độ nhưng
cần giải thích và cho phép dissent có kiểm soát.

**Edge case và oracle:** team chỉ có benchmark synthetic hoặc tranh luận không thể đo. Dùng
assumption rõ, chọn phương án reversible hơn, đặt metric/expiry cho ADR và review sau canary.

**Follow-up — câu hỏi:** người có quan điểm thiểu số vẫn không đồng ý thì sao?

**Câu trả lời:** phân biệt disagree-and-commit với risk chưa được xử lý. Tôi ghi dissent nếu
có rủi ro thực, mời họ sở hữu guardrail/metric, rồi cả team commit vào quyết định đã chốt.
</details>

<details markdown="1">
<summary><strong>3. Bạn dẫn dắt migration một hệ thống legacy PHP/Laravel như thế nào?</strong></summary>

**Trả lời mẫu:**

Tôi lập bản đồ behavior và dependency trước, chọn một vertical slice có giá trị, đặt characterization
test rồi migrate từng bước. Không “rewrite toàn bộ” nếu chưa chứng minh boundary và chưa có rollback.
Mỗi bước phải có compatibility window, owner và cách so sánh output cũ/mới.

**Laravel mapping:** dùng strangler seam, service/module mới gọi qua interface, dual-read hoặc
shadow comparison khi phù hợp; migration DB theo expand/contract, không đổi schema và consumer
trong một deploy không kiểm soát được.

**Ưu / nhược:** incremental migration giảm blast radius nhưng kéo dài thời gian sống của hai
đường code; rewrite sạch hơn trên giấy nhưng rủi ro mất behavior ẩn rất cao.

**Edge case và oracle:** legacy có side effect không tài liệu hóa, dữ liệu bẩn, cron cũ và client
không biết. Oracle là parity report, error-rate/latency comparison, canary và kill switch; không
gọi “đã migrate” chỉ vì class mới tồn tại.

**Follow-up — câu hỏi:** khi nào chấp nhận bỏ parity với hệ thống cũ?

**Câu trả lời:** chỉ khi business owner xác nhận behavior cũ là bug/đã obsolete, có migration
plan dữ liệu và test contract mới. Mọi khác biệt chưa được quyết định là regression risk.
</details>

<details markdown="1">
<summary><strong>4. Làm sao cân bằng feature roadmap với technical debt?</strong></summary>

**Trả lời mẫu:**

Tôi không nói “nợ kỹ thuật” chung chung. Tôi gắn debt với cost cụ thể: incident, lead time,
onboarding, cloud cost, defect hoặc giới hạn scale. Sau đó xếp theo risk × frequency × blast
radius, đề xuất debt work như một phần outcome của roadmap, không phải việc làm lúc rảnh.

**Laravel mapping:** ví dụ N+1 ở checkout, job không idempotent hoặc migration không online phải
được mô tả bằng metric và risk; refactor phải đi kèm behavior test, không chỉ đổi style.

**Ưu / nhược:** dành capacity cố định cho debt tạo nền ổn định nhưng giảm feature throughput
ngắn hạn; chỉ xử lý debt khi incident xảy ra tạo tốc độ giả và lãi kép.

**Edge case và oracle:** product không chấp nhận task “refactor”. Đổi tên thành measurable
outcome: giảm p95, giảm deploy rollback, giảm lock wait, hoặc rút ngắn lead time; review trend
sau release.

**Follow-up — câu hỏi:** debt nào không nên trả ngay?

**Câu trả lời:** debt có blast radius thấp, không chặn roadmap và chi phí trả thấp hơn chi phí
duy trì. Nhưng phải ghi owner, trigger và expiry, không để nó biến mất khỏi visibility.
</details>

<details markdown="1">
<summary><strong>5. Bạn điều hành một incident lớn và postmortem như thế nào?</strong></summary>

**Trả lời mẫu:**

Trong incident tôi tách incident commander, technical lead, communicator và operator; ưu tiên
containment, user impact và timeline trước root cause. Sau đó postmortem tập trung vào system
condition, detection gap, decision và action owner, không truy người để đổ lỗi.

**Laravel mapping:** runbook phải chỉ rõ rollback/flag/Horizon/queue pause, correlation ID, data
repair và post-deploy verification. Action item phải là code, alert, limit hoặc process có owner
và deadline; “nhắc team cẩn thận hơn” không phải remediation.

**Ưu / nhược:** phân vai làm giảm hỗn loạn nhưng cần luyện trước; postmortem blameless mở thông
tin nhưng không có nghĩa bỏ qua accountability của hệ thống.

**Edge case và oracle:** incident chưa có root cause nhưng cần đóng. Đóng mitigation trước,
ghi known unknown, lập hypothesis test; oracle là time-to-detect, time-to-contain, recurrence
rate và completion của action items.

**Follow-up — câu hỏi:** nếu một cá nhân rõ ràng đã thao tác sai thì sao?

**Câu trả lời:** vẫn phân tích vì sao một thao tác nguy hiểm có thể xảy ra, thiếu guardrail hay
review nào; xử lý performance/accountability riêng, không dùng postmortem để che trách nhiệm.
</details>

<details markdown="1">
<summary><strong>6. Một engineer giỏi nhưng liên tục không đạt cam kết, bạn xử lý thế nào?</strong></summary>

**Trả lời mẫu:**

Tôi kiểm tra dữ kiện trước: scope có đổi không, dependency có block không, estimate có bias không,
hay execution/communication thực sự có vấn đề. Tôi trao đổi riêng bằng behavior cụ thể, thống nhất
expectation, hỗ trợ và mốc kiểm tra; nếu vẫn lặp lại thì có performance plan rõ ràng.

**Laravel mapping:** không đánh giá bằng số PR; xem defect escaped, review latency, incident behavior,
ownership của migration/job/runbook và khả năng làm rõ requirement.

**Ưu / nhược:** coaching giữ được năng lực và niềm tin nhưng cần thời gian; thay đổi ownership
nhanh bảo vệ delivery nhưng có thể làm mất cơ hội phát triển.

**Edge case và oracle:** người đó bị process hoặc manager khác cản trở. Oracle là cam kết observable,
weekly check-in, chất lượng output và feedback từ dependency; không dùng cảm nhận mơ hồ.

**Follow-up — câu hỏi:** khi nào chuyển từ coaching sang performance action?

**Câu trả lời:** khi expectation, support và feedback đã rõ nhưng pattern không cải thiện hoặc gây
rủi ro lặp lại. Tôi phối hợp manager/HR theo policy, giữ đánh giá công bằng và bảo vệ team.
</details>

<details markdown="1">
<summary><strong>7. Tech Lead phân quyền và delegate công việc thế nào?</strong></summary>

**Trả lời mẫu:**

Delegate cả outcome và decision boundary, không chỉ giao task. Tôi chọn owner theo context/skill,
ghi rõ quyền quyết định, dependency, deadline, quality bar và escalation path; tôi review theo
checkpoint thay vì giữ mọi quyết định ở mình.

**Laravel mapping:** một owner có thể chịu trách nhiệm cho migration, job contract, test oracle
và runbook của một vertical slice; không chia ownership theo file khiến không ai chịu trách nhiệm
cho behavior end-to-end.

**Ưu / nhược:** delegation tăng throughput và tạo người kế thừa nhưng cần guardrail; làm hộ giúp
nhanh một lần nhưng tạo bottleneck và làm team không trưởng thành.

**Edge case và oracle:** engineer mới nhận phần rủi ro cao. Chia decision thành reversible steps,
pairing tại boundary, review design trước code và đo mức phụ thuộc giảm dần.

**Follow-up — câu hỏi:** bạn làm gì khi delegate thất bại sát deadline?

**Câu trả lời:** nhận trách nhiệm về hệ thống hỗ trợ, giảm scope/risks, cùng unblock phần critical;
không âm thầm giật lại mọi thứ. Sau release phân tích task decomposition và checkpoint.
</details>

<details markdown="1">
<summary><strong>8. Bạn xây dựng code review chuẩn mà không biến thành bottleneck ra sao?</strong></summary>

**Trả lời mẫu:**

Tôi tự động hóa style/static check, review con người tập trung vào behavior, boundary, security,
operability và maintainability. PR nhỏ, context rõ, test/rollout plan đi kèm; comment phân loại
blocking, suggestion và question để tránh tranh luận vô hạn.

**Laravel mapping:** review transaction boundary, N+1/query plan, Policy/Form Request, job retry,
migration safety và logging/redaction; không chỉ review naming/controller formatting.

**Ưu / nhược:** checklist tăng consistency nhưng dễ biến thành nghi thức; reviewer ownership
giảm lỗi nhưng nếu chỉ một người approve sẽ tạo queue và bus factor.

**Edge case và oracle:** emergency fix hoặc PR rất lớn. Dùng pair review/canary sau deploy,
retroactive review và ghi exception có expiry; theo dõi review lead time, escaped defect và
rollback rate, không tối ưu số comment.

**Follow-up — câu hỏi:** reviewer và author bất đồng lâu thì ai quyết định?

**Câu trả lời:** dùng rule/ADR/owner của module; nếu rủi ro production cao, tôi quyết định với
evidence và ghi follow-up. Review không được trở thành quyền phủ quyết vô thời hạn.
</details>

<details markdown="1">
<summary><strong>9. Estimate một dự án có nhiều unknown như thế nào?</strong></summary>

**Trả lời mẫu:**

Tôi tách estimate thành known work, unknown work, dependency và risk reserve. Dùng range và
confidence thay vì một ngày chính xác giả tạo; spike các unknown có thể làm thay đổi kiến trúc,
định nghĩa milestone giảm rủi ro và cập nhật estimate theo evidence mới.

**Laravel mapping:** tách migration/backfill, API contract, queue throughput, provider integration,
load test và rollout khỏi “coding time”; prototype với dataset thật trước khi cam kết throughput.

**Ưu / nhược:** range trung thực hơn nhưng khó truyền đạt; detail plan tạo cảm giác chắc chắn
nhưng dễ sai khi requirement/dependency đổi.

**Edge case và oracle:** deadline cố định nhưng scope cố định luôn. Tôi đưa trade-off rõ: giảm
scope, tăng người có context, tăng rủi ro hoặc đổi deadline; track forecast accuracy và blocked time.

**Follow-up — câu hỏi:** stakeholder ép một con số duy nhất?

**Câu trả lời:** đưa con số planning cùng confidence/assumption và range nội bộ; nói điều kiện
khi estimate thay đổi, không biến uncertainty thành lời hứa tuyệt đối.
</details>

<details markdown="1">
<summary><strong>10. Khi business muốn ship nhanh còn engineering cảnh báo rủi ro, bạn làm gì?</strong></summary>

**Trả lời mẫu:**

Tôi biến tranh luận thành lựa chọn có giá: scope, latency, reliability, security, blast radius,
rollback và chi phí trì hoãn. Nếu phải ship, tôi tìm đường giảm risk: read-only, canary, tenant
allowlist, quota, kill switch và risk acceptance có owner.

**Laravel mapping:** feature flag không thay Policy/constraint; migration expand/contract, dry-run
và audit phải đi trước write path. Tôi đưa product vào demo failure mode thay vì chỉ nói “không an toàn”.

**Ưu / nhược:** ship nhỏ giữ momentum nhưng có thể tạo temporary complexity; chờ đầy đủ giảm
rủi ro nhưng có opportunity cost.

**Edge case và oracle:** business chấp nhận rủi ro nhưng không có người owner. Không triển khai
write path nếu không có explicit risk owner; oracle là metric/trigger rollback đã được thống nhất.

**Follow-up — câu hỏi:** Tech Lead có quyền veto không?

**Câu trả lời:** tôi veto khi vi phạm security/compliance hoặc invariant không thể kiểm soát;
với trade-off business thông thường, tôi trình bày option và để decision owner chịu trách nhiệm
được ghi nhận.
</details>

<details markdown="1">
<summary><strong>11. Làm sao xử lý dependency giữa nhiều team?</strong></summary>

**Trả lời mẫu:**

Tôi làm dependency visible: owner, contract, date, risk, fallback và escalation path. Hai team
chốt interface trước implementation, dùng contract test hoặc stub ổn định, và có milestone không
phụ thuộc để không biến cả roadmap thành một hàng đợi.

**Laravel mapping:** API/event schema version, webhook contract, queue payload version và ownership
cho retry/DLQ phải thuộc về một team rõ; không để “platform sẽ xử lý” mà không có SLO.

**Ưu / nhược:** contract sớm giảm surprise nhưng cần coordination; adapter/fallback giữ tiến độ
nhưng tăng code tạm và phải có removal date.

**Edge case và oracle:** dependency trễ hoặc đổi schema sát release. Dùng consumer-driven contract,
feature flag, fixture version và dependency dashboard; đo blocked days, contract failure và time
to-resolve.

**Follow-up — câu hỏi:** nếu team kia không phản hồi thì sao?

**Câu trả lời:** gửi decision/assumption có deadline, dùng adapter/mock để tiếp tục phần độc lập,
escalate theo agreement, và không âm thầm phụ thuộc vào một API chưa có owner.
</details>

<details markdown="1">
<summary><strong>12. Bạn quyết định build hay buy một capability như payment, search hoặc observability?</strong></summary>

**Trả lời mẫu:**

Tôi so sánh total cost of ownership: engineering time, vận hành, compliance, lock-in, data
portability, SLA, exit plan và mức differentiator của capability. “Build vì control” và “buy vì
nhanh” đều chưa đủ; phải đánh giá failure mode và khả năng thay thế.

**Laravel mapping:** provider adapter/interface, operation key, webhook/reconciliation, timeout,
contract test và data export phải tồn tại trước khi business logic phụ thuộc trực tiếp vào SDK.

**Ưu / nhược:** buy giảm time-to-market nhưng có vendor outage/lock-in; build kiểm soát hơn nhưng
gánh vận hành và security/compliance.

**Edge case và oracle:** vendor thay pricing/API hoặc bị outage. Contract test, sandbox, quota,
fallback policy, monthly cost/SLA review và exit drill là oracle; không chỉ test happy path SDK.

**Follow-up — câu hỏi:** khi nào không nên có fallback vendor thứ hai?

**Câu trả lời:** khi semantics/data model không tương đương và fallback tạo rủi ro duplicate hoặc
financial inconsistency lớn hơn outage; có thể chọn degraded mode + reconciliation thay vì dual-write.
</details>

<details markdown="1">
<summary><strong>13. Tech Lead đưa security và compliance vào delivery thế nào?</strong></summary>

**Trả lời mẫu:**

Security phải xuất hiện ở threat model, data classification, trust boundary và acceptance criteria,
không đợi security review cuối sprint. Tôi ưu tiên risk theo exploitability × impact, thêm owner,
control, evidence và expiry cho exception.

**Laravel mapping:** Policy/Gate, tenant scope, Form Request, mass-assignment, secret management,
signed URL, audit log, rate limit, dependency scanning và migration của PII đều là code boundary.

**Ưu / nhược:** control sớm giảm rework nhưng làm discovery chậm hơn; exception có thời hạn giữ
delivery nhưng không được biến thành bypass vĩnh viễn.

**Edge case và oracle:** PII lọt vào log/queue, signed URL bị forward, hoặc admin bypass tenant.
Test negative authorization, secret scan, audit evidence, retention/deletion drill và incident
runbook; compliance checkbox không thay threat model.

**Follow-up — câu hỏi:** business xin tạm bỏ một security control để kịp launch?

**Câu trả lời:** tìm compensating control và giới hạn blast radius; nếu vẫn exception, ghi risk
owner, expiry, monitoring và approval. Không tự nhận quyền chấp thuận thay security/data owner.
</details>

<details markdown="1">
<summary><strong>14. Bạn tuyển và đánh giá senior engineer như thế nào?</strong></summary>

**Trả lời mẫu:**

Tôi định nghĩa capability theo outcome: thiết kế, debugging, delivery, communication, ownership
và judgement; dùng rubric cố định, câu hỏi follow-up và evidence từ hành vi, không tuyển theo
buzzword hay “giống tôi”.

**Laravel mapping:** hỏi candidate giải thích transaction/queue/Policy/migration trong một case,
nhưng chấm cách họ nêu invariant, failure và test chứ không chấm nhớ facade.

**Ưu / nhược:** rubric tăng fairness nhưng không loại bỏ bias; interview thực tế dự đoán tốt hơn
quiz trivia nhưng tốn interviewer time.

**Edge case và oracle:** ứng viên nói hay nhưng không có execution detail, hoặc ít kinh nghiệm
Laravel nhưng nền tảng tốt. Dùng probing về một incident/project thật, reference của evidence và
separate “must have” với “learnable”; theo dõi quality of hire sau 3–6 tháng.

**Follow-up — câu hỏi:** làm sao tránh tuyển người chỉ giỏi phỏng vấn?

**Câu trả lời:** yêu cầu deep dive có trade-off, review một design/code artifact, hỏi failure
window và kiểm tra consistency giữa các vòng; không quyết định từ một câu trả lời bóng bẩy.
</details>

<details markdown="1">
<summary><strong>15. Làm sao xử lý team quá tải và nhiều context switching?</strong></summary>

**Trả lời mẫu:**

Tôi đo WIP, blocked time, interrupt rate, on-call load và lead time; giảm số việc đang làm,
đặt intake/priority rõ, bảo vệ focus time và chuyển việc không critical sang queue hoặc bỏ.
Không giải quyết overload bằng cách yêu cầu mọi người “cố hơn”.

**Laravel mapping:** tách queue critical/non-critical, ownership của incident/maintenance,
release window và runbook để giảm dependency vào một người hiểu hệ thống.

**Ưu / nhược:** giảm WIP có thể làm ít thứ “đang chạy” hơn nhưng tăng completion; thêm người
không giúp nếu bottleneck là decision/DB/provider hoặc onboarding chưa đủ.

**Edge case và oracle:** incident liên tục làm roadmap trễ. Phân bổ capacity reliability,
đặt error budget và tìm recurring source; theo dõi lead time, after-hours work, escaped defects
và bus factor.

**Follow-up — câu hỏi:** một engineer duy nhất đang giữ knowledge quan trọng thì sao?

**Câu trả lời:** pairing, runbook, ownership rotation và game day có kiểm soát; không ép họ viết
mọi thứ trong lúc vẫn giữ toàn bộ workload.
</details>

<details markdown="1">
<summary><strong>16. Bạn thiết kế release process để vừa nhanh vừa an toàn thế nào?</strong></summary>

**Trả lời mẫu:**

Tôi tách deploy code khỏi release traffic, dùng small batch/canary, backward-compatible migration,
automated checks, explicit rollback/forward-fix trigger và post-deploy verification. Release
process phải làm failure rẻ và quan sát được, không dựa vào heroics của Tech Lead.

**Laravel mapping:** CI chạy unit/feature/integration/contract; migration expand/contract; queue
worker compatibility; feature flag, Horizon health, smoke test và audit release.

**Ưu / nhược:** canary/flag tăng an toàn nhưng tăng state và operational work; continuous delivery
giảm batch size nhưng cần observability tốt.

**Edge case và oracle:** migration đã chạy nhưng code rollback không đọc được schema, queue cũ
đang chạy, cache chứa format cũ. Test deploy sequence trên production-like environment và đo
change failure rate, rollback time, lead time.

**Follow-up — câu hỏi:** rollback hay forward-fix khi code lỗi sau migration?

**Câu trả lời:** nếu schema/data đã được consumer mới sử dụng, ưu tiên forward-fix tương thích;
rollback chỉ khi proven safe. Flag không đảo dữ liệu đã ghi.
</details>

<details markdown="1">
<summary><strong>17. Tech Lead quyết định observability cần đến mức nào?</strong></summary>

**Trả lời mẫu:**

Tôi bắt đầu từ user journey và failure modes, định nghĩa SLI/SLO trước rồi chọn metric, log,
trace phù hợp. Mọi alert phải có action/runbook; thêm dashboard không có response owner chỉ
tạo noise.

**Laravel mapping:** request/queue/provider metrics, correlation ID, structured log, Horizon,
DB query/lock wait, cache hit, business metric như duplicate order hoặc payment unknown; redact
PII/secret trước telemetry.

**Ưu / nhược:** trace sâu giúp điều tra nhưng tốn cost/cardinality; log nhiều không đồng nghĩa
debug tốt. Alert quá nhạy tạo fatigue, quá trễ bỏ lỡ user impact.

**Edge case và oracle:** metric pipeline down hoặc sampling bỏ đúng request lỗi. Dùng synthetic
check, error budget burn, exemplars và fallback health signal; review alert actionability sau incident.

**Follow-up — câu hỏi:** metric kỹ thuật xanh nhưng user vẫn phàn nàn thì sao?

**Câu trả lời:** kiểm tra business/user SLI, partial failure, tenant-specific impact và sampled
errors; không kết luận hệ thống khỏe từ CPU/HTTP 200 tổng thể.
</details>

<details markdown="1">
<summary><strong>18. Làm sao xây dựng technical vision mà team vẫn thực thi được?</strong></summary>

**Trả lời mẫu:**

Vision phải nối mục tiêu business với capability kỹ thuật, current state, target state, sequence
và trade-off. Tôi chia thành principles và bets có thể kiểm chứng, không viết một “future
architecture” không có đường đi hay owner.

**Laravel mapping:** xác định module ownership, domain boundary, data authority, integration
pattern và migration milestones; mỗi ADR phải liên kết với một outcome như giảm deploy coupling
hoặc tăng reliability.

**Ưu / nhược:** vision dài hạn giúp tránh tối ưu cục bộ nhưng dễ thành ivory tower; roadmap
ngắn hạn tạo kết quả nhưng có thể lệch hướng nếu thiếu principles.

**Edge case và oracle:** công nghệ mới hấp dẫn nhưng chưa có problem rõ. Dùng spike/time-box,
success metric và kill criteria; review vision theo evidence, không bảo vệ quyết định vì ego.

**Follow-up — câu hỏi:** khi nào vision cần thay đổi?

**Câu trả lời:** khi assumption về workload, business, provider, team hoặc cost bị disproven.
Giữ invariant/outcome, thay implementation và ghi ADR superseded thay vì xóa lịch sử.
</details>

<details markdown="1">
<summary><strong>19. Làm sao giao tiếp với engineering manager, product và executive?</strong></summary>

**Trả lời mẫu:**

Tôi điều chỉnh theo quyết định mà người nghe cần: product cần scope/trade-off/date, manager cần
capacity/health/ownership, executive cần risk/outcome/cost. Tôi dùng một bản sự thật có assumption,
confidence, decision owner và next checkpoint; không dùng jargon để che uncertainty.

**Laravel mapping:** nói “payment unknown tăng do provider timeout và chưa có reconciliation” có
giá trị hơn “queue đang không ổn”; chuyển metric kỹ thuật thành impact user/revenue/compliance.

**Ưu / nhược:** communication ngắn giúp quyết định nhanh nhưng có thể bỏ context; report dài
đầy đủ nhưng dễ không ai đọc. Chọn format theo urgency và reversibility.

**Edge case và oracle:** stakeholder muốn một status màu xanh dù evidence xấu. Tôi báo đúng risk,
đề xuất option và owner; oracle là decision được ghi nhận, follow-up hoàn tất và không có surprise
ở cuối milestone.

**Follow-up — câu hỏi:** nếu các bên có mục tiêu mâu thuẫn?

**Câu trả lời:** đưa conflict lên decision owner với cost/risk của từng option; Tech Lead không
tự giải quyết trade-off business bằng cách âm thầm đổi scope.
</details>

<details markdown="1">
<summary><strong>20. Trong 90 ngày đầu làm Tech Lead, bạn sẽ tạo giá trị thế nào?</strong></summary>

**Trả lời mẫu:**

30 ngày đầu tôi lắng nghe và lập bản đồ system, team, product risk, ownership, delivery flow và
incident history; không vội áp framework mới. 30 ngày tiếp theo chọn một hoặc hai bottleneck có
impact rõ để cải thiện. 30 ngày cuối thể chế hóa: ADR/runbook, ownership, roadmap risk và metrics.

**Laravel mapping:** kiểm tra route/use case → DB/queue/provider, migration safety, test pyramid,
Horizon/observability, deploy flow và các authority boundary; chọn một vertical slice để đo trước/
sau thay vì refactor cả codebase.

**Ưu / nhược:** quick win tạo niềm tin nhưng không được tối ưu local; thay đổi nền tảng sớm có
thể đúng kỹ thuật nhưng sai context/team maturity.

**Edge case và oracle:** team đã mệt vì nhiều initiative hoặc leadership kỳ vọng “fix hết”. Chốt
scope, non-goals, success metric, owner và review date; đo lead time, escaped defect, incident
recovery, bus factor và team feedback.

**Follow-up — câu hỏi:** làm sao biết bạn thực sự tạo giá trị chứ không chỉ tạo thêm process?

**Câu trả lời:** so sánh baseline trước/sau bằng outcome: ít incident/rework hơn, quyết định nhanh
hơn, ownership rõ hơn, delivery predictable hơn và team tự xử lý được nhiều hơn khi tôi không có mặt.
</details>

## Câu hỏi follow-up interviewer có thể hỏi

Sau mỗi câu, tự hỏi thêm một câu “hard mode”:

- Nếu burst tăng 10 lần trong 30 giây thì admission/backpressure ở đâu?
- Nếu timeout xảy ra sau external side effect thì replay bằng key nào?
- Nếu quyền bị revoke khi job đang chờ thì job có chạy tiếp không?
- Nếu cache/Redis/queue down thì dữ liệu nào vẫn phải đúng?
- Nếu deploy giữa lúc backfill/migration thì code cũ còn chạy không?

## Rubric tự chấm

| Tiêu chí | 0 điểm | 1 điểm | 2 điểm |
|---|---|---|---|
| Correctness | chỉ happy path | nêu một failure | bảo vệ invariant và race |
| Depth | gọi tên công nghệ | giải thích flow | nói boundary, state và trade-off |
| Laravel | API rời rạc | có code mẫu | đặt đúng transaction/queue/policy/test boundary |
| Evidence | ý kiến chung | có test đề xuất | có metric/oracle/runbook |
| Communication | lan man | có cấu trúc | assumption, giới hạn và kết luận rõ |

Một câu đạt tối thiểu 8/10 khi interviewer có thể implement test hoặc đặt follow-up mà
không phải đoán contract. Câu trả lời điểm cao không nhất thiết dài nhất; nó rõ invariant,
failure và cách verify nhất.

## Bản đồ review 20 câu Tech Lead

| Câu | Tech Lead signal chính | Evidence cần nghe |
|---:|---|---|
| 1 | Làm rõ ambiguity | assumption, invariant, scope, acceptance |
| 2 | Ra quyết định khi bất đồng | criteria, evidence, ADR, dissent |
| 3 | Dẫn dắt legacy migration | characterization, seam, parity, rollback |
| 4 | Quản trị technical debt | cost cụ thể, priority, trigger, outcome |
| 5 | Điều hành incident và học sau incident | role, containment, owner, recurrence |
| 6 | Coaching performance | behavior, expectation, support, fairness |
| 7 | Delegation và succession | outcome owner, boundary, checkpoint |
| 8 | Chất lượng code review | automation, blocking rule, throughput, defects |
| 9 | Estimate dưới uncertainty | range, confidence, risk reserve, forecast |
| 10 | Trade-off business–engineering | options, blast radius, risk owner |
| 11 | Quản trị dependency liên team | contract, owner, fallback, escalation |
| 12 | Build vs buy | TCO, lock-in, SLA, exit plan |
| 13 | Security/compliance trong delivery | threat model, control, exception expiry |
| 14 | Hiring và calibration | rubric, evidence, bias control, quality of hire |
| 15 | Team health và WIP | load, focus, bus factor, sustainability |
| 16 | Release engineering | canary, compatibility, rollback trigger |
| 17 | Observability có actionability | SLI/SLO, alert owner, business impact |
| 18 | Technical vision thực thi được | principles, sequence, bets, kill criteria |
| 19 | Giao tiếp theo audience | decision, impact, confidence, owner |
| 20 | Tạo giá trị trong 90 ngày | baseline, outcome, adoption, sustainability |

Tech Lead không được chấm cao chỉ vì trả lời dài. Câu trả lời mạnh phải cho thấy người đó
biết **khi nào tự quyết, khi nào hỏi thêm, khi nào delegate, khi nào escalate và khi nào
thay đổi quyết định**. Đó là khác biệt giữa người giỏi giải bài kỹ thuật và người có thể
chịu trách nhiệm cho một hệ thống cùng một đội ngũ.

## Answer upgrade — 20 câu Tech Lead phải nói được đến đâu?

| Câu | Chi tiết nên thêm | Dấu hiệu đã từng làm thật |
|---:|---|---|
| 1 | Assumption, non-goal, thin slice và người xác nhận | Không vẽ kiến trúc khi chưa rõ problem |
| 2 | Criteria, spike, ADR, dissent và trigger review | Quyết định không dựa trên seniority |
| 3 | Characterization test, seam, parity và cutover | Không rewrite mù hệ thống legacy |
| 4 | Debt cost, risk frequency, capacity và outcome | Debt có priority, owner và metric |
| 5 | Role trong incident, containment, timeline, recurrence | Không nhầm mitigation với root cause |
| 6 | Behavior pattern, support, expectation và fairness | Coaching có boundary, không micromanage |
| 7 | Outcome owner, decision rights, checkpoint, succession | Delegate quyền chứ không chỉ task |
| 8 | Blocking rule, automation, reviewer pool, escaped defect | Review không thành bottleneck |
| 9 | Range, confidence, unknown, risk reserve và update rule | Estimate không phải lời hứa giả chính xác |
| 10 | Invariant không cắt, scope cắt, risk acceptance, kill switch | Trade-off được nói bằng blast radius |
| 11 | Contract, dependency owner, fallback, escalation deadline | Team không chờ một API mơ hồ |
| 12 | TCO, SLA, lock-in, data portability, exit drill | Buy không có nghĩa là bỏ ownership |
| 13 | Threat model, data class, control, exception expiry | Security nằm trong delivery từ đầu |
| 14 | Capability rubric, deep dive, bias control, hiring outcome | Tuyển theo evidence, không theo buzzword |
| 15 | WIP, interrupt, on-call, bus factor, after-hours | Không dùng heroics làm capacity plan |
| 16 | Deploy sequence, compatibility, canary, rollback/forward-fix | Release an toàn dù migration đã chạy |
| 17 | User SLI, technical metric, alert action và owner | Dashboard gắn với response thật |
| 18 | Principles, target state, sequence, kill criteria | Vision có đường đi và có thể đổi bằng evidence |
| 19 | Audience, decision needed, confidence, cost of delay | Giao tiếp để ra quyết định, không để báo cáo |
| 20 | Baseline, 30/60/90 outcome, adoption, sustainability | Giá trị đo bằng team/system outcome |

Khi nâng cấp answer Tech Lead, hãy thêm một failure window cụ thể: “điều gì xảy ra nếu deploy
giữa backfill?”, “nếu owner nghỉ?”, “nếu dependency không phản hồi?”, hoặc “nếu metric sai?”.
Người nghe thường nhận ra kinh nghiệm thật từ cách bạn nói về **giới hạn, recovery và ownership**,
không phải từ số lượng thuật ngữ kiến trúc.




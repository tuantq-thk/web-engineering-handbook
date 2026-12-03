# 🎤 Behavioral interview — nền tảng

Behavioral interview không phải phần “kể chuyện cho hay”. Người phỏng vấn đang kiểm tra
khả năng nhận ownership, ra quyết định dưới constraint, giao tiếp khi bất đồng và học từ
failure. Một câu trả lời tốt phải để lại bằng chứng rằng bạn có thể được giao một vấn đề
mơ hồ rồi biến nó thành kết quả đo được.

## Mục tiêu của câu trả lời senior

Mỗi câu trả lời nên làm rõ năm điều:

1. Bối cảnh thực tế và mức độ ảnh hưởng.
2. Trách nhiệm cá nhân, không núp sau “team đã làm”.
3. Quyết định và lý do chọn quyết định đó.
4. Kết quả có metric hoặc proxy đáng tin.
5. Bài học đã thay đổi cách làm sau đó.

Đừng cố biến mọi câu chuyện thành thành công hoàn hảo. Một incident có root cause,
rollback, communication và prevention thường thuyết phục hơn một câu chuyện “mọi thứ
đều đúng ngay từ đầu”.

## STAR-L / CARE framework

```text
Context → Responsibility → Actions → Results → Learning
```

| Phần | Câu hỏi phải trả lời | Ví dụ bằng chứng |
|---|---|---|
| Context | Hệ thống/user nào, vấn đề gì, mức độ nào? | endpoint, traffic, error rate, deadline |
| Responsibility | Bạn sở hữu phần nào? | điều tra, design, fix, rollout |
| Actions | Bạn đã làm gì và vì sao? | log/SQL evidence, rollback plan, trade-off |
| Results | Điều gì thay đổi? | p95, failure rate, deploy time, support ticket |
| Learning | Quy trình/design nào được cải thiện? | alert, test, runbook, guardrail |

### Công thức trả lời trong 90 giây

```text
10s context + 15s responsibility + 40s actions
+ 15s result + 10s learning
```

Nếu interviewer muốn đào sâu, hãy dừng ở từng decision để họ hỏi tiếp; đừng đọc một
bài độc thoại dài không có điểm bám.

## Story bank nên chuẩn bị

| Story | Nên chứng minh |
|---|---|
| Production bug | debugging, evidence, containment, prevention |
| Performance improvement | measurement trước/sau, bottleneck thật, không tối ưu cảm tính |
| Code review disagreement | technical reasoning, listening, compromise |
| Ambiguous requirement | hỏi đúng câu, assumption, incremental delivery |
| Release incident | ownership, communication, rollback, postmortem |
| Data/security issue | risk prioritization, least privilege, audit |
| Failed project/decision | honesty, recovery, learning |
| Mentoring/process improvement | leverage qua team, không chỉ code cá nhân |

Mỗi story nên có một “evidence card”:

```text
System:
Problem:
My responsibility:
Constraint:
Decision options:
Chosen action:
Evidence/metric:
Risk and rollback:
Result:
Learning:
```

## Câu trả lời mẫu theo nhóm câu hỏi

### “Hãy kể về một production incident bạn xử lý”

**Cách trả lời thuyết phục:**

> Trong một lần release, tỷ lệ timeout của endpoint export tăng đột biến. Tôi chịu trách
> nhiệm xác định liệu nguyên nhân nằm ở query, memory hay downstream storage. Tôi trước
> hết kiểm tra dashboard theo route và deployment version, sau đó đối chiếu slow query và
> memory của worker; không rollback mù vì cần giữ các thay đổi security vừa phát hành.
>
> Tôi phát hiện export đang materialize toàn bộ dataset vào memory. Tôi tạm thời tắt
> export nặng bằng feature flag, thông báo cho support, rồi thay flow bằng chunk/stream
> và giới hạn concurrency. Sau khi canary ổn định, tôi bật lại theo tenant nhỏ trước.
> Kết quả là timeout trở về baseline và worker memory không còn tăng tuyến tính theo số
> row. Bài học là mọi export lớn phải có bounded-memory test, queue isolation và alert
> theo queue age; hiện đó là acceptance criteria của feature.

**Điểm cộng:** nói rõ containment trước permanent fix, evidence trước conclusion và có
thay đổi process sau incident.

### “Bạn từng bất đồng với đồng nghiệp chưa?”

> Có. Bất đồng của tôi thường xoay quanh risk và evidence, không phải ai senior hơn. Trong
> một lần review, tôi không đồng ý với việc thêm cache dài cho dữ liệu permission vì stale
> authorization có thể tạo cross-tenant risk. Tôi đưa ra hai option: cache ngắn kèm
> invalidation rõ, hoặc giữ DB lookup ở write path và chỉ cache read model không nhạy cảm.
> Tôi mời đồng nghiệp cùng kiểm tra access pattern và failure case. Chúng tôi chọn option
> nhỏ hơn cho release hiện tại, ghi lại trigger để mở rộng sau. Tôi cũng chấp nhận phần
> cache của họ cho dữ liệu không có security impact.

**Tránh:** “Tôi đúng, họ sai”, hoặc biến câu chuyện thành đánh giá tính cách.

### “Một quyết định của bạn đã sai như thế nào?”

> Tôi từng đặt retry khá rộng cho một job gọi external API và chỉ nhìn vào tỷ lệ job thành
> công. Điều tôi bỏ sót là provider timeout có thể xảy ra sau khi side effect đã commit,
> nên retry tạo duplicate. Khi phát hiện, tôi dừng queue, kiểm tra operation logs và
> reconcile theo provider reference trước khi chạy lại. Sau đó tôi thêm provider
> idempotency key, local operation record, retry classification và test timeout-after-commit.
> Bài học không phải “đừng retry”, mà là retry phải đi kèm semantics idempotent và trạng
> thái `unknown`.

### “Requirement mơ hồ, bạn làm gì?”

Trả lời theo thứ tự:

1. Nêu actor và outcome cần đạt.
2. Hỏi invariant và failure policy.
3. Hỏi traffic, latency, retention và compliance.
4. Chốt assumption bằng văn bản.
5. Đề xuất baseline nhỏ nhất có thể đo.
6. Nêu trigger để mở rộng, thay vì thiết kế mọi thứ ngay từ đầu.

Ví dụ: “gửi email hàng loạt” chưa đủ. Cần hỏi audience snapshot hay live, unsubscribe
ở thời điểm nào, provider quota, bounce/complaint, pause semantics và transactional email
có được dùng chung queue hay không.

### “Bạn đã cải thiện hiệu năng thế nào?”

Đừng bắt đầu bằng “thêm Redis”. Hãy nói:

- Baseline: route, dataset, p95/p99, query count, cache hit, CPU/memory.
- Bottleneck: query plan, N+1, lock wait, serialization hay downstream.
- Change: index/query shape/cache/read model/async job.
- Safety: correctness, invalidation, stale-data policy.
- Result: metric trước/sau và cách đo.

Nếu không có production metric, nói rõ đó là benchmark/proxy và giới hạn của nó.

## Câu hỏi đào sâu thường gặp

- Vì sao chọn giải pháp đó thay vì giải pháp đơn giản hơn?
- Nếu traffic tăng 10 lần, bottleneck đầu tiên ở đâu?
- Failure window nào nguy hiểm nhất?
- Bạn biết fix đúng bằng test/metric nào?
- Rollback thế nào nếu migration đã chạy?
- Nếu external call timeout sau khi đã commit thì sao?
- Quyền user bị revoke trong lúc job chạy thì xử lý thế nào?
- Bạn sẽ làm gì khác nếu deadline chỉ còn một ngày?

Khi chưa biết, nói: “Tôi chưa có đủ dữ kiện để khẳng định; tôi sẽ kiểm tra X, giả định
Y tạm thời, và chọn phương án có rollback.” Đây là câu trả lời senior hơn việc đoán chắc.

## 20 câu behavioral nâng cao — kiểm tra leadership bằng bằng chứng

Các câu dưới đây là 20 **interview unit** riêng. Một câu trả lời có giá trị không cần kể
chuyện hào nhoáng; nó cần phân biệt rõ **bạn đã làm gì**, **vì sao làm vậy**, **kết quả nào
đã được kiểm chứng**, và **cách bạn thay đổi hệ thống sau đó**.

<details markdown="1">
<summary><strong>1. Kể về lần bạn phải chịu trách nhiệm cho một production incident.</strong></summary>

**Câu trả lời mẫu:** Tôi xác nhận impact bằng dashboard/log, mở incident channel, phân vai và
contain trước khi truy root cause. Tôi ghi timeline, quyết định rollback/flag/rate-limit và
thông báo theo mức ảnh hưởng. Sau khi ổn định, tôi xử lý data impact, postmortem và action có
owner. Bằng chứng không chỉ là “service đã lên”, mà còn là time-to-contain, recurrence và alert
đã cải thiện.

**Follow-up:** Nếu chưa biết root cause mà phải hành động? **Trả lời:** chọn mitigation reversible,
ghi hypothesis/unknown, dùng metric để kiểm chứng; không chờ đủ chắc chắn rồi mới bảo vệ user.
</details>

<details markdown="1">
<summary><strong>2. Kể về một bất đồng kỹ thuật quan trọng.</strong></summary>

**Câu trả lời mẫu:** Tôi đưa tranh luận về criteria: correctness, cost, latency, operability và
reversibility. Hai bên viết option/evidence, nếu cần làm spike; tôi lắng nghe risk của đồng đội,
chốt decision owner/ADR và commit sau khi quyết định được ghi rõ. Tôi không kể câu chuyện theo
hướng “tôi thắng”, mà cho thấy team vẫn hợp tác và quyết định có trigger xem xét lại.

**Follow-up:** Nếu người kia vẫn không đồng ý? **Trả lời:** ghi dissent nếu có risk thật, mời họ
sở hữu guardrail/metric, rồi disagree-and-commit; nếu là safety/compliance risk thì escalate.
</details>

<details markdown="1">
<summary><strong>3. Kể về một quyết định của bạn đã sai.</strong></summary>

**Câu trả lời mẫu:** Tôi từng retry rộng một external job mà chưa định nghĩa idempotency; timeout
sau side effect tạo duplicate. Tôi dừng replay, reconcile theo provider reference, thêm operation
record/idempotency key và test crash-after-effect. Tôi nói rõ assumption đã sai, impact, cách phát
hiện và control mới; không biến câu chuyện thành “lỗi do người khác”.

**Follow-up:** Bạn biết bài học đã được áp dụng chưa? **Trả lời:** kiểm tra retry classification,
duplicate metric, fault test và runbook trong release sau; lesson phải biến thành behavior kiểm chứng được.
</details>

<details markdown="1">
<summary><strong>4. Requirement mơ hồ nhưng deadline rất ngắn, bạn xử lý ra sao?</strong></summary>

**Câu trả lời mẫu:** Tôi chốt actor, outcome, invariant, out-of-scope, data sensitivity và
acceptance bằng ví dụ. Sau đó làm thin slice/read-only/dry-run có kill switch; phần unknown lớn
được spike riêng. Tôi ghi assumption và ai xác nhận, thay vì để developer tự diễn giải.

**Follow-up:** Nếu stakeholder không trả lời? **Trả lời:** nêu assumption bảo thủ bằng văn bản,
tiếp tục phần không phụ thuộc và đặt deadline/escalation; không biến im lặng thành approval.
</details>

<details markdown="1">
<summary><strong>5. Kể về một lần bạn cải thiện hiệu năng.</strong></summary>

**Câu trả lời mẫu:** Tôi ghi baseline route/dataset/p95/query count/CPU trước, dùng EXPLAIN hoặc
trace để tìm bottleneck thật, rồi chọn query/index/chunk/cache/async đúng boundary. Tôi kiểm tra
không đổi correctness và đo trước/sau trên workload tương đương. Nếu chỉ có benchmark, tôi nói rõ
nó là proxy và không tuyên bố production impact quá mức.

**Follow-up:** Nếu tối ưu làm dữ liệu stale? **Trả lời:** định nghĩa freshness SLA, authority và
invalidation; dữ liệu permission/payment không được hy sinh correctness để đổi latency.
</details>

<details markdown="1">
<summary><strong>6. Kể về lần bạn trễ cam kết.</strong></summary>

**Câu trả lời mẫu:** Tôi báo sớm khi evidence cho thấy forecast lệch, nêu nguyên nhân là scope,
dependency hay estimate, và đưa option giảm scope/tăng capacity/đổi deadline. Tôi không giấu đến
ngày cuối. Sau đó cập nhật planning bằng range/confidence, dependency owner hoặc milestone nhỏ hơn.

**Follow-up:** Nếu trễ do bạn estimate sai? **Trả lời:** nhận phần sai, đưa recovery plan và thay
đổi cách estimate; không đổ cho uncertainty nếu chính tôi chưa làm rõ assumption.
</details>

<details markdown="1">
<summary><strong>7. Bạn từng phải nói “không” với stakeholder chưa?</strong></summary>

**Câu trả lời mẫu:** Tôi không chỉ từ chối; tôi nói risk cụ thể, blast radius, evidence và option
an toàn hơn. Ví dụ không mở payment retry khi chưa có provider idempotency, nhưng đề xuất trạng thái
`unknown` + reconcile hoặc canary nhỏ. Nếu business chấp nhận trade-off, risk owner và expiry được
ghi nhận.

**Follow-up:** Nếu họ vẫn ép? **Trả lời:** escalate decision đúng owner, giữ audit trail và không
âm thầm bỏ control; phần code tôi chịu trách nhiệm vẫn phải có giới hạn blast radius.
</details>

<details markdown="1">
<summary><strong>8. Kể về lần bạn nhận feedback khó nghe.</strong></summary>

**Câu trả lời mẫu:** Tôi tách intent khỏi sự khó chịu, hỏi ví dụ cụ thể và kiểm tra pattern bằng
evidence. Nếu đúng, tôi chọn một hành vi observable để thay đổi, xin feedback lại sau một khoảng
thời gian và ghi kết quả. Nếu chưa đồng ý, tôi vẫn xác nhận phần dữ kiện có thể kiểm chứng thay vì
phản bác ngay.

**Follow-up:** Nếu feedback thiếu công bằng? **Trả lời:** hỏi context/impact, đưa evidence và nhờ
manager calibration; không trả đũa hoặc biến khác biệt quan điểm thành vấn đề nhân cách.
</details>

<details markdown="1">
<summary><strong>9. Bạn đã mentor một người tiến bộ rõ rệt như thế nào?</strong></summary>

**Câu trả lời mẫu:** Tôi xác định gap cụ thể, giao outcome vừa sức nhưng có ownership, pair tại
boundary rủi ro và tăng dần quyền quyết định. Tôi không làm hộ; tôi review reasoning, test và cách
communicate. Kết quả tốt là người đó tự xử lý được một vertical slice/incident sau đó, không phải
chỉ hoàn thành task khi tôi đứng cạnh.

**Follow-up:** Nếu mentee tiến bộ chậm? **Trả lời:** kiểm tra scope/support/context, đổi cách coach
và milestone; nếu vẫn không đạt, feedback/performance process phải rõ và công bằng.
</details>

<details markdown="1">
<summary><strong>10. Kể về lần bạn delegate một việc quan trọng.</strong></summary>

**Câu trả lời mẫu:** Tôi giao outcome, decision boundary, quality bar, dependency và checkpoint,
không chỉ giao một danh sách task. Tôi giữ escalation path và review tại các điểm irreversible;
người nhận được quyền quyết định trong phạm vi đã thống nhất. Tôi đo việc delegation thành công
bằng ownership và khả năng team tiếp tục khi tôi vắng mặt.

**Follow-up:** Nếu thất bại sát deadline? **Trả lời:** cùng contain phần critical, giảm scope và
nhận trách nhiệm về guardrail; sau đó sửa decomposition/checkpoint, không giật lại mọi việc vĩnh viễn.
</details>

<details markdown="1">
<summary><strong>11. Khi không có quyền quản lý trực tiếp, bạn tạo ảnh hưởng thế nào?</strong></summary>

**Câu trả lời mẫu:** Tôi tạo ảnh hưởng bằng context, evidence, proposal nhỏ và làm cho việc đúng
trở nên dễ hơn. Tôi tìm stakeholder/owner, nêu trade-off và xin commitment cụ thể thay vì ra lệnh.
Khi cần, tôi dùng ADR, contract test, runbook hoặc metric làm shared language.

**Follow-up:** Team khác không hợp tác? **Trả lời:** làm dependency visible, đưa option/fallback,
deadline/escalation rõ và nhờ decision owner; không dùng quan hệ cá nhân để bypass governance.
</details>

<details markdown="1">
<summary><strong>12. Bạn ưu tiên thế nào khi mọi việc đều được gắn nhãn urgent?</strong></summary>

**Câu trả lời mẫu:** Tôi xếp theo user/business impact, security/compliance, reversibility, deadline
thật và dependency. Tôi giới hạn WIP, nói rõ cái nào bị hoãn và vì sao, rồi kiểm tra lại khi evidence
đổi. Incident/reliability không tự động thắng mọi feature; nhưng risk không thể đảo ngược phải
được xử lý trước.

**Follow-up:** Ai quyết định cuối? **Trả lời:** tôi đưa recommendation và cost của từng option; trade-
off business thuộc decision owner, không giấu bằng cách tự đổi scope.
</details>

<details markdown="1">
<summary><strong>13. Kể về lần bạn phát hiện security hoặc data risk.</strong></summary>

**Câu trả lời mẫu:** Tôi xác định data/actor/trust boundary, contain access hoặc rotate secret,
bảo toàn evidence rồi mới sửa root cause. Tôi thêm negative test, audit/retention control và owner
cho exception. Tôi không gọi “đã fix” nếu chưa biết exposure window và ai cần được thông báo.

**Follow-up:** Nếu risk chưa chắc đã bị exploit? **Trả lời:** xử lý theo giả định compromise ở mức
credential/data nhạy cảm, sau đó điều tra access log; không trì hoãn containment để chờ bằng chứng hoàn hảo.
</details>

<details markdown="1">
<summary><strong>14. Khách hàng hoặc internal user escalates vì lỗi lặp lại, bạn làm gì?</strong></summary>

**Câu trả lời mẫu:** Tôi acknowledge impact, xác định scope/priority và đưa workaround có giới hạn;
không tranh luận với người báo lỗi. Song song, truy evidence theo tenant/route/version, tìm recurring
condition và tạo owner cho fix lâu dài. Tôi đóng vòng bằng status, expectation và proof sau khi fix.

**Follow-up:** Nếu workaround tạo debt? **Trả lời:** ghi expiry/owner và metric dùng workaround,
đưa permanent fix vào roadmap; workaround không được trở thành trạng thái vô hạn.
</details>

<details markdown="1">
<summary><strong>15. Kể về lần bạn loại bỏ hoặc đơn giản hóa một phần hệ thống.</strong></summary>

**Câu trả lời mẫu:** Tôi kiểm tra usage/caller/data retention trước, xác định contract cần giữ và
chọn deprecate → observe → migrate → remove. Tôi ưu tiên giảm state/owner/operational cost, không
đồng nhất “nhiều service” với maturity.

**Follow-up:** Nếu chưa chắc còn consumer? **Trả lời:** instrument usage, thông báo deprecation,
giữ compatibility window và chỉ xóa khi evidence đủ; code chết không được xóa dựa trên cảm giác.
</details>

<details markdown="1">
<summary><strong>16. Kể về một quy trình bạn cải thiện.</strong></summary>

**Câu trả lời mẫu:** Tôi bắt đầu từ failure/lead time cụ thể, không thêm process vì thích checklist.
Ví dụ chuẩn hóa migration review, release canary và post-deploy verification để giảm rollback.
Process phải có owner, automation càng nhiều càng tốt, và metric trước/sau.

**Follow-up:** Làm sao tránh process trở thành bureaucracy? **Trả lời:** xóa bước không giảm risk,
đặt expiry/review date và để tool enforce phần lặp lại; con người tập trung vào judgement.
</details>

<details markdown="1">
<summary><strong>17. Bạn xử lý một thành viên có hành vi gây ảnh hưởng team thế nào?</strong></summary>

**Câu trả lời mẫu:** Tôi nói riêng bằng behavior, impact và expectation cụ thể; kiểm tra context,
đưa support và mốc follow-up. Tôi bảo vệ psychological safety nhưng không né accountability. Nếu
pattern tiếp diễn, tôi phối hợp manager/HR theo policy, giữ evidence và đảm bảo công bằng.

**Follow-up:** Nếu người đó là top performer? **Trả lời:** output cao không miễn trừ hành vi làm
team mất an toàn hoặc cản delivery; tiêu chuẩn áp dụng nhất quán.
</details>

<details markdown="1">
<summary><strong>18. Kể về lần bạn phải thay đổi quyết định vì evidence mới.</strong></summary>

**Câu trả lời mẫu:** Tôi nêu assumption ban đầu và tín hiệu nào đã bác bỏ nó, sau đó cập nhật ADR,
thông báo impact và chọn phương án mới có migration/rollback rõ. Thay đổi quyết định không phải
thiếu nhất quán nếu criteria đã thay đổi; cố bảo vệ ego mới là rủi ro.

**Follow-up:** Nếu đã đầu tư nhiều vào hướng cũ? **Trả lời:** sunk cost không phải lý do tiếp tục;
đánh giá cost-to-switch và blast radius hiện tại, rồi quyết định bằng evidence.
</details>

<details markdown="1">
<summary><strong>19. Bạn làm gì khi thấy một shortcut có thể đạt KPI nhưng làm hệ thống nguy hiểm?</strong></summary>

**Câu trả lời mẫu:** Tôi định lượng risk và đề xuất shortcut có giới hạn: canary, quota, read-only,
dry-run, flag hoặc compensation. Nếu KPI vẫn yêu cầu bypass security/invariant, tôi escalate và
ghi risk owner/expiry; không giấu shortcut dưới một tên kỹ thuật đẹp.

**Follow-up:** Nếu leadership chấp nhận risk? **Trả lời:** kiểm tra approval đúng thẩm quyền, đặt
monitoring/kill switch và kế hoạch trả debt; acceptance không biến risk thành “đã an toàn”.
</details>

<details markdown="1">
<summary><strong>20. Bạn đo mình là một leader tốt bằng gì?</strong></summary>

**Câu trả lời mẫu:** Tôi không chỉ đo số task hoặc số giờ làm. Tôi nhìn delivery predictability,
escaped defect/incident, recovery time, decision latency, ownership distribution, bus factor,
onboarding và feedback của team. Nếu hệ thống chỉ chạy tốt khi tôi có mặt, đó là dấu hiệu tôi chưa
tạo leverage.

**Follow-up:** Metric nào dễ bị game? **Trả lời:** story points, số PR, số comment và velocity có
thể bị tối ưu giả. Kết hợp outcome, quality, reliability và qualitative feedback; review xu hướng,
không dùng một con số để phán xét con người.
</details>

## Review matrix — câu trả lời có thật hay chỉ là khẩu hiệu?

| Câu | Evidence nên nêu | Dấu hiệu câu trả lời yếu |
|---:|---|---|
| 1 | Impact, timeline, containment, recurrence | Chỉ nói “đã fix bug” |
| 2 | Criteria, dissent, decision và collaboration | Kể người kia sai |
| 3 | Assumption sai, impact, recovery, control mới | Chọn một lỗi vô hại để kể |
| 4 | Actor, invariant, assumption, thin slice | Nói “hỏi thêm requirement” chung chung |
| 5 | Baseline, bottleneck, change, before/after | Bắt đầu bằng “thêm Redis” |
| 6 | Forecast change, options, recovery | Báo trễ ở phút cuối |
| 7 | Risk, evidence, safer option, owner | Từ chối bằng authority cá nhân |
| 8 | Feedback cụ thể, hành vi đổi, kiểm tra lại | Nói mình luôn đúng |
| 9 | Capability gap, coaching, ownership transfer | Mentor bằng cách làm hộ |
| 10 | Outcome, decision boundary, checkpoint | Delegate task nhưng giữ quyền quyết định |
| 11 | Influence mechanism, shared evidence, escalation | Dùng chức danh/quan hệ để ép |
| 12 | Impact, urgency thật, WIP và trade-off | Việc gì cũng P0 |
| 13 | Trust boundary, exposure, containment, control | Chỉ nói “báo security” |
| 14 | User impact, workaround, recurrence, closure | Tranh luận với người báo lỗi |
| 15 | Usage evidence, deprecation, migration, removal | Xóa code vì “chắc không dùng” |
| 16 | Baseline, process change, adoption, outcome | Thêm checklist không đo kết quả |
| 17 | Behavior, impact, expectation, fairness | Né xử lý vì người đó giỏi |
| 18 | Assumption bị bác bỏ, switch cost, decision mới | Bảo vệ sunk cost |
| 19 | KPI trade-off, guardrail, risk owner, expiry | Bypass control để đạt số |
| 20 | Team/system outcome, quality, sustainability | Đo leadership bằng số task cá nhân |

Người phỏng vấn thường nghe ra kinh nghiệm thật qua các chi tiết như **thời điểm nhận ra
vấn đề, điều gì chưa biết, quyết định nào có giá phải trả, ai chịu trách nhiệm và cách biết
đã tốt hơn**. Không cần bịa metric; hãy nêu rõ proxy và giới hạn của nó.

## Answer upgrade — thêm một lớp thực tế cho 20 câu

| Câu | Chi tiết nên thêm vào câu trả lời | Câu chốt thuyết phục |
|---:|---|---|
| 1 | Start time, affected scope, mitigation đầu tiên, data impact | “Tôi khôi phục dịch vụ trước, rồi mới chứng minh root cause.” |
| 2 | Criteria, người quyết định, dissent và cách team commit | “Bất đồng kết thúc bằng decision có owner, không bằng người nói to hơn.” |
| 3 | Assumption sai, side effect, recovery và guardrail mới | “Bài học được chuyển thành test/control, không chỉ là kinh nghiệm cá nhân.” |
| 4 | Actor, invariant, non-goal, assumption được xác nhận | “Tôi giảm uncertainty bằng thin slice trước khi tăng kiến trúc.” |
| 5 | Baseline, dataset, bottleneck, p95/p99 và regression check | “Tôi đo trước/sau trên workload tương đương.” |
| 6 | Thời điểm báo trễ, option scope/date/capacity, recovery | “Tin xấu phải đến đủ sớm để stakeholder còn quyền lựa chọn.” |
| 7 | Risk không thể đảo ngược, safer option, risk owner | “Tôi không chỉ nói không; tôi đưa một đường đi an toàn hơn.” |
| 8 | Feedback cụ thể, hành vi thay đổi, kết quả kiểm tra lại | “Tôi biến feedback thành một behavior có thể quan sát.” |
| 9 | Capability gap, milestone, quyền quyết định được chuyển giao | “Mục tiêu là người đó tự vận hành được khi tôi vắng mặt.” |
| 10 | Outcome, decision boundary, checkpoint và escalation | “Delegate là chuyển quyền sở hữu, không phải chuyển danh sách task.” |
| 11 | Shared artifact, dependency owner, escalation deadline | “Ảnh hưởng bền vững đến từ evidence và clarity, không từ title.” |
| 12 | Priority criteria, WIP giảm, việc nào bị hoãn | “Mỗi việc urgent phải có cost và decision owner.” |
| 13 | Trust boundary, exposure window, containment, notification | “Không gọi là fixed nếu chưa biết ai có thể đã bị ảnh hưởng.” |
| 14 | User impact, workaround expiry, recurrence prevention | “Tôi đóng vòng với user và sửa điều kiện gây lặp lại.” |
| 15 | Usage evidence, compatibility window, removal proof | “Xóa được code chỉ sau khi chứng minh không còn consumer.” |
| 16 | Baseline process, adoption, metric trước/sau, owner | “Process chỉ có giá trị nếu giảm failure hoặc lead time.” |
| 17 | Behavior–impact–expectation, support, policy escalation | “Psychological safety không loại bỏ accountability.” |
| 18 | Evidence mới, cost-to-switch, ADR cập nhật | “Thay đổi quyết định đúng lúc tốt hơn bảo vệ sunk cost.” |
| 19 | KPI conflict, guardrail, approval và expiry | “Risk acceptance phải có người sở hữu, không phải câu nói miệng.” |
| 20 | Team outcome, sustainability, bus factor, feedback | “Nếu mọi thứ chỉ chạy khi tôi có mặt, tôi chưa tạo leverage.” |

Khi trả lời thật, chọn **một** chi tiết cụ thể trong cột giữa và nói sâu hơn thay vì đọc cả
table. Một câu trả lời thuyết phục thường có một con số hoặc proxy, một quyết định khó và một
thay đổi còn tồn tại sau khi câu chuyện kết thúc.

# 📦 Product Manager interview

Đây là track đánh giá khả năng biến nhu cầu chưa chắc chắn thành outcome: xác định problem, ưu tiên, đo value, quản trị risk và phối hợp product–design–engineering–operations.

## 20 câu hỏi PM

Nhóm này đánh giá Product Manager có biến nhu cầu không chắc chắn thành outcome, ưu tiên có lý
do, quyết định dựa trên evidence và phối hợp được với engineering/design/operations hay không.
PM giỏi không chỉ quản lý backlog; họ quản lý **problem, value, risk, learning và expectation**.

<details markdown="1">
<summary><strong>PM-01. Bạn xác định problem đáng giải quyết như thế nào?</strong></summary>

**Câu trả lời mẫu:** Tôi tách symptom khỏi problem, xác định user/job-to-be-done, frequency, impact
và current workaround. Tôi kiểm tra bằng interview, data funnel/support ticket và quan sát hành vi;
không bắt đầu bằng feature request. Problem statement phải có segment, context và outcome đo được.

**Follow-up:** Nếu stakeholder nói “khách hàng đều muốn”? **Trả lời:** hỏi evidence, sample bias và
độ lớn segment; giả định chưa kiểm chứng phải được ghi như hypothesis.
</details>

<details markdown="1">
<summary><strong>PM-02. Bạn ưu tiên roadmap khi mọi stakeholder đều nói việc của họ khẩn cấp?</strong></summary>

**Câu trả lời mẫu:** Tôi dùng framework phù hợp nhưng không máy móc: impact, reach, confidence,
effort, strategic fit, risk và cost of delay. Tôi công khai option bị hoãn và lý do, gắn mỗi item
với outcome/metric; roadmap là tập lựa chọn, không phải danh sách hứa hẹn.

**Follow-up:** Sales yêu cầu bypass priority? **Trả lời:** đưa deal vào cùng decision criteria,
định lượng revenue/risk/commitment và để decision owner chấp nhận trade-off, không xếp hàng bằng
âm lượng người nói.
</details>

<details markdown="1">
<summary><strong>PM-03. Bạn viết PRD/spec thế nào để engineering có thể triển khai?</strong></summary>

**Câu trả lời mẫu:** Tôi viết context, problem, goals/non-goals, actors, scenarios, acceptance,
edge case, analytics, rollout và open questions. Tôi không áp implementation nếu đó không phải
constraint; nhưng mọi business rule, state, permission và failure expectation phải rõ.

**Follow-up:** Nếu spec thay đổi giữa sprint? **Trả lời:** đánh giá impact scope/date/quality,
chốt change owner và cập nhật acceptance; không âm thầm đổi requirement qua chat.
</details>

<details markdown="1">
<summary><strong>PM-04. Bạn đo một feature thành công thế nào?</strong></summary>

**Câu trả lời mẫu:** Tôi xác định leading metric (adoption, activation, task success) và lagging
metric (retention, revenue, cost, support, quality), baseline, target, window và guardrail. Tôi
phân biệt shipped với outcome; nếu metric không đổi, phải học tại sao và quyết định tiếp.

**Follow-up:** Metric tăng nhưng complaints cũng tăng? **Trả lời:** kiểm tra guardrail/segment,
cohort và quality; không tối ưu một KPI làm hại user hoặc vận hành.
</details>

<details markdown="1">
<summary><strong>PM-05. Bạn xử lý request từ một khách hàng lớn nhưng không đại diện thị trường thế nào?</strong></summary>

**Câu trả lời mẫu:** Tôi hiểu revenue/relationship và urgency, nhưng kiểm tra strategic fit,
reusability, opportunity cost và precedent. Nếu làm, tôi giới hạn bằng configuration/tenant flag,
ghi commitment/expiry; nếu không, đưa workaround hoặc giải thích trade-off minh bạch.

**Follow-up:** Khách hàng đe dọa rời đi? **Trả lời:** định lượng risk và escalation, không biến một
anecdote thành roadmap chung nếu chưa có evidence.
</details>

<details markdown="1">
<summary><strong>PM-06. Bạn xử lý sự bất đồng với Engineering Lead thế nào?</strong></summary>

**Câu trả lời mẫu:** Tôi tìm điểm bất đồng thật: problem, scope, risk, date hay implementation.
Tôi yêu cầu option có cost/risk, engineering nêu constraint, rồi chốt trade-off theo decision
rights. Product không ép bỏ invariant; engineering không tự thay business outcome.

**Follow-up:** Nếu không đạt đồng thuận? **Trả lời:** ghi options/evidence, mời decision owner,
chốt một experiment hoặc scope nhỏ và đặt review trigger.
</details>

<details markdown="1">
<summary><strong>PM-07. Bạn quản lý roadmap có dependency kỹ thuật không chắc chắn ra sao?</strong></summary>

**Câu trả lời mẫu:** Tôi đưa discovery/spike/risk reduction thành work item, không coi dependency
là “engineering sẽ xử lý”. Roadmap dùng confidence và milestone, có fallback/kill criteria; status
nêu assumption và điều gì phải đúng để giữ date.

**Follow-up:** Leadership muốn date chắc chắn? **Trả lời:** đưa forecast range và điều kiện; date
chắc nhưng scope linh hoạt thường trung thực hơn scope/date đều cố định dưới uncertainty.
</details>

<details markdown="1">
<summary><strong>PM-08. Khi nào bạn bỏ hoặc dừng một feature?</strong></summary>

**Câu trả lời mẫu:** Khi evidence cho thấy value thấp, adoption không tăng, cost/risk vượt benefit,
hoặc opportunity tốt hơn. Tôi xem sunk cost, nhưng không để sunk cost quyết định; thông báo user,
deprecate/migrate dữ liệu và ghi learning.

**Follow-up:** Team đã đầu tư nhiều thì sao? **Trả lời:** công nhận effort nhưng đánh giá remaining
cost-to-value; dừng sớm thường bảo vệ capacity và credibility.
</details>

<details markdown="1">
<summary><strong>PM-09. Bạn quyết định build MVP đến đâu?</strong></summary>

**Câu trả lời mẫu:** MVP phải đủ kiểm tra hypothesis và không vi phạm security, data integrity,
compliance hay khả năng support. Tôi cắt breadth trước khi cắt invariant, dùng manual operation
hoặc feature flag có chủ đích và đặt learning goal/stop criteria.

**Follow-up:** MVP thành production lâu hơn dự kiến? **Trả lời:** nếu usage chứng minh value, lập
hardening plan trước khi scale; không để “temporary” trở thành system authority không kiểm soát.
</details>

<details markdown="1">
<summary><strong>PM-10. Bạn xử lý một launch thất bại thế nào?</strong></summary>

**Câu trả lời mẫu:** Tôi ưu tiên user communication, rollback/disable nếu cần, xác định impact và
giữ timeline facts. Sau đó phân biệt product hypothesis sai với execution/release failure, lập
remediation có owner và cập nhật launch checklist/metric.

**Follow-up:** Có nên đổ lỗi cho team triển khai? **Trả lời:** không; accountability thuộc hệ thống
quyết định và guardrail, còn performance issue cụ thể xử lý riêng bằng evidence.
</details>

<details markdown="1">
<summary><strong>PM-11. Bạn xử lý feedback trái chiều từ user thế nào?</strong></summary>

**Câu trả lời mẫu:** Tôi phân segment, context, severity và behavior thay vì đếm phiếu đơn giản.
Tôi kết hợp qualitative với funnel/retention/support data, tìm pattern và test hypothesis bằng
prototype/experiment.

**Follow-up:** Feedback từ VIP khác số đông? **Trả lời:** ghi rõ segment/value, không dismiss cũng
không generalize; quyết định theo strategy và evidence phù hợp.
</details>

<details markdown="1">
<summary><strong>PM-12. Bạn thiết kế experiment/A-B test ra sao?</strong></summary>

**Câu trả lời mẫu:** Tôi nêu hypothesis, primary metric, guardrail, population, randomization,
duration, sample/seasonality và stopping rule trước khi chạy. Tôi kiểm tra instrumentation và
đảm bảo treatment không gây harm; kết quả âm cũng là learning nếu test hợp lệ.

**Follow-up:** Test tăng conversion nhưng giảm retention? **Trả lời:** guardrail làm kết quả không
đạt; phân tích cohort/long-term và không ship chỉ vì primary metric ngắn hạn tăng.
</details>

<details markdown="1">
<summary><strong>PM-13. Bạn xử lý privacy, security hoặc compliance requirement thế nào?</strong></summary>

**Câu trả lời mẫu:** Tôi đưa data classification, purpose, retention, consent/access và audit vào
discovery; mời security/legal sớm với câu hỏi cụ thể. Requirement “phải compliant” được chuyển thành
control và evidence, không để đến ngày launch mới tìm approval.

**Follow-up:** Security nói không launch nhưng business có deadline? **Trả lời:** tìm scope/flow
giảm risk hoặc compensating control; nếu exception, đúng owner phê duyệt và có expiry/monitoring.
</details>

<details markdown="1">
<summary><strong>PM-14. Bạn quản lý communication khi roadmap bị trễ thế nào?</strong></summary>

**Câu trả lời mẫu:** Tôi báo khi forecast thay đổi, nêu nguyên nhân evidence-based, phần đã hoàn
thành, impact và options. Tôi không giữ tin xấu để tránh khó chịu; stakeholder cần quyết định
scope/date/quality với thông tin đủ sớm.

**Follow-up:** Nếu chưa có root cause? **Trả lời:** báo known/unknown, confidence và next checkpoint;
không chờ câu chuyện hoàn hảo mới communicate.
</details>

<details markdown="1">
<summary><strong>PM-15. Bạn điều phối nhiều team cùng giao một sản phẩm thế nào?</strong></summary>

**Câu trả lời mẫu:** Tôi thống nhất outcome, interface, dependency owner, milestone, decision log
và escalation path. Tôi quản lý dependency bằng contract/acceptance chứ không chỉ họp status; mỗi
team có phần độc lập để giảm critical path.

**Follow-up:** Một team không phản hồi? **Trả lời:** làm rõ owner/deadline, dùng stub/fallback cho
phần độc lập, escalate theo governance và ghi risk; không che dependency bằng màu xanh.
</details>

<details markdown="1">
<summary><strong>PM-16. Bạn quản lý scope creep trong sprint/release thế nào?</strong></summary>

**Câu trả lời mẫu:** Tôi đánh giá change theo value, risk, effort và effect lên commitment. Nếu nhận
việc mới, nói rõ item nào ra hoặc date/quality đổi; urgent thật có path riêng, không dùng “nhờ thêm
một chút” để làm vỡ planning.

**Follow-up:** Founder yêu cầu trực tiếp? **Trả lời:** tôn trọng urgency nhưng đưa qua cùng decision
framework và thông báo impact đến team/stakeholder; không bypass transparency.
</details>

<details markdown="1">
<summary><strong>PM-17. Bạn xây dựng và quản lý product risk register thế nào?</strong></summary>

**Câu trả lời mẫu:** Mỗi risk có probability, impact, signal, owner, mitigation, contingency và
review date. Tôi ưu tiên risks irreversible/critical path, biến mitigation thành work item và
theo dõi trigger; risk register không phải tài liệu để quên sau kick-off.

**Follow-up:** Risk không thể giảm hoàn toàn? **Trả lời:** chọn acceptance owner, giới hạn blast
radius, chuẩn bị response và minh bạch residual risk.
</details>

<details markdown="1">
<summary><strong>PM-18. Bạn làm gì khi metric sản phẩm không đáng tin?</strong></summary>

**Câu trả lời mẫu:** Tôi audit event definition, identity, missing data, timezone, duplicate và
change history trước khi ra quyết định. Tôi đánh dấu metric confidence, sửa instrumentation hoặc
dùng proxy có giới hạn; không dùng dashboard đẹp làm sự thật tuyệt đối.

**Follow-up:** Deadline cần quyết định ngay? **Trả lời:** đưa decision với confidence thấp, kiểm
tra một mẫu thủ công/qualitative signal và đặt follow-up để validate; nói rõ risk của dữ liệu.
</details>

<details markdown="1">
<summary><strong>PM-19. Bạn cân bằng nhu cầu ngắn hạn và product vision dài hạn thế nào?</strong></summary>

**Câu trả lời mẫu:** Tôi phân biệt reversible experiment với commitment tạo architecture/data
debt. Short-term work vẫn phải giữ invariant và không khóa đường dài; nếu chấp nhận debt, ghi cost,
owner và trigger trả. Vision là nguyên tắc định hướng, không phải lý do từ chối mọi cơ hội.

**Follow-up:** Khi nào chiến lược cần đổi? **Trả lời:** khi evidence về market, customer, economics
hoặc capability thay đổi; cập nhật narrative và roadmap, không bảo vệ vision vì sunk cost.
</details>

<details markdown="1">
<summary><strong>PM-20. Bạn chứng minh mình tạo giá trị chứ không chỉ quản lý backlog thế nào?</strong></summary>

**Câu trả lời mẫu:** Tôi đo outcome: user problem được giải quyết, adoption/retention/revenue/cost,
quality, predictability và learning speed. Tôi giảm decision latency, làm rõ scope, loại bỏ work
không có value và giúp team ship an toàn hơn. Backlog gọn không phải success nếu behavior user không đổi.

**Follow-up:** Metric nào dễ bị game? **Trả lời:** story points, số feature, velocity, số task đóng.
Kết hợp outcome, guardrail, cohort và feedback; review xu hướng và causal evidence khi có thể.
</details>

## 5 hard questions bổ sung cho Product Manager

<details markdown="1">
<summary><strong>PM-21. Bạn quyết định go/no-go một launch rủi ro thế nào?</strong></summary>

**Câu trả lời mẫu:** Tôi dùng readiness checklist: problem/value, acceptance, support, analytics,
security/compliance, capacity, rollback/disable, SLO và known limitation. Nếu còn risk, tôi không
chỉ nói “chưa sẵn sàng”; tôi đưa canary/allowlist/read-only hoặc đổi scope và nêu risk owner.

**Follow-up:** Ai có quyền quyết định cuối? **Trả lời:** tùy risk domain; PM recommendation, nhưng
security/compliance/engineering owner phải chấp thuận phần thuộc authority của họ.
</details>

<details markdown="1">
<summary><strong>PM-22. Một vendor quan trọng thay đổi API/pricing sát launch, bạn làm gì?</strong></summary>

**Câu trả lời mẫu:** Xác định affected user/revenue/date, contract/version và exit options; tách
vendor risk khỏi product value. Tôi freeze assumption, yêu cầu vendor commitment, chuẩn bị adapter/
degraded mode hoặc delay có thông báo, rồi cập nhật forecast và risk owner.

**Follow-up:** Có nên chuyển vendor ngay? **Trả lời:** chỉ khi switching cost và reliability benefit
đủ lớn; tránh dual-write/dual-provider làm tăng duplicate và inconsistency nếu semantics khác nhau.
</details>

<details markdown="1">
<summary><strong>PM-23. Bạn cân bằng discovery và delivery capacity ra sao?</strong></summary>

**Câu trả lời mẫu:** Tôi dành capacity có chủ đích cho discovery, risk spike và delivery; discovery
phải tạo decision hoặc learning, không phải research vô hạn. Khi hypothesis chưa đủ evidence, tôi
không đẩy một feature lớn vào roadmap chỉ để làm team bận.

**Follow-up:** Discovery không tạo output hữu hình? **Trả lời:** đặt timebox, artifact và decision
date; nếu không giảm uncertainty, dừng hoặc đổi phương pháp.
</details>

<details markdown="1">
<summary><strong>PM-24. Bạn xử lý product incident ảnh hưởng khách hàng thế nào?</strong></summary>

**Câu trả lời mẫu:** Tôi phối hợp incident owner để xác định scope/impact, thống nhất user communication,
workaround và expectation; không tự đoán root cause. Sau đó phân biệt lỗi product hypothesis, release,
support hay operation, rồi cập nhật guardrail, roadmap và postmortem action.

**Follow-up:** Có nên hứa thời gian fix với khách hàng? **Trả lời:** chỉ hứa mốc communication/next
update nếu technical outcome chưa chắc; minh bạch unknown tốt hơn hứa chắc rồi mất trust.
</details>

<details markdown="1">
<summary><strong>PM-25. Bạn quyết định sunset một sản phẩm/tính năng thế nào?</strong></summary>

**Câu trả lời mẫu:** Tôi xem usage/cohort, revenue/cost, strategic fit, support burden, migration
cost và contractual obligation. Nếu dừng, có deprecation notice, alternative, export/retention,
timeline, owner và success criterion; nếu giữ, phải nói rõ investment cần thiết.

**Follow-up:** Khách hàng phản đối? **Trả lời:** phân loại contractual/strategic/user impact, đưa
option migration hoặc paid support có owner; không giữ mọi feature chỉ vì sợ phản ứng ngắn hạn.
</details>

## Review matrix — bằng chứng phải có trong câu trả lời

| Câu | Evidence thực tế nên nêu | Red flag cần tránh |
|---|---|---|
| PM-01 | Segment, job-to-be-done, frequency, impact và workaround | Chuyển feature request thành problem ngay lập tức |
| PM-02 | Criteria, opportunity cost, confidence và item bị hoãn | Ưu tiên theo chức danh/người nói to nhất |
| PM-03 | Scenario, acceptance, state, permission, analytics và non-goal | PRD dài nhưng engineering vẫn phải đoán |
| PM-04 | Baseline, target, guardrail, cohort và decision sau metric | Đồng nhất shipped với success |
| PM-05 | Revenue/risk, segment fit, reusability, expiry của commitment | Một khách hàng quyết định toàn roadmap |
| PM-06 | Boundary product–engineering, options, decision owner | Ép technical shortcut hoặc engineering tự đổi outcome |
| PM-07 | Dependency owner, confidence, spike, fallback và kill criteria | Gắn date chắc với dependency chưa kiểm chứng |
| PM-08 | Adoption/value/cost evidence và deprecation/migration plan | Tiếp tục vì sunk cost |
| PM-09 | Learning hypothesis, invariant, manual operation, stop criteria | Gọi mọi bản cắt giảm là MVP |
| PM-10 | Impact, communication, root-cause category, remediation owner | Đổ lỗi cho team delivery |
| PM-11 | Segment/cohort, qualitative + quantitative evidence | Đếm vote hoặc dismiss VIP |
| PM-12 | Hypothesis, randomization, sample, guardrail, stopping rule | Chọn metric sau khi thấy kết quả |
| PM-13 | Data classification, purpose, retention, consent, control evidence | Đợi security/legal ở ngày launch |
| PM-14 | Forecast confidence, options, impact và checkpoint mới | Giấu tin xấu đến khi trễ hẳn |
| PM-15 | Interface, dependency owner, milestone, acceptance, escalation | Dùng status meeting thay cho contract |
| PM-16 | Cost of change, item bị loại, decision log, urgent path | Nhận thêm việc mà không đổi commitment |
| PM-17 | Probability, impact, signal, owner, mitigation, contingency | Risk register chỉ là tài liệu kickoff |
| PM-18 | Event definition, identity, missing data, confidence và proxy | Tin dashboard vì nó có vẻ chính xác |
| PM-19 | Reversible experiment, debt cost, trigger và strategic principle | Vision thành lý do từ chối mọi cơ hội |
| PM-20 | Outcome, guardrail, learning speed và causal evidence | Dùng velocity/số feature làm product value |

Một câu PM đạt mức chuyên gia khi người nghe biết bạn đang tối ưu **outcome trong điều kiện
không chắc chắn**, chứ không chỉ quản lý backlog hoặc làm trung gian truyền đạt yêu cầu.

## Answer upgrade — cách nói như PM đã chịu trách nhiệm về outcome

| Câu | Chi tiết nên thêm | Người nghe cần nhận ra |
|---|---|---|
| PM-01 | Segment, job, workaround, frequency và evidence source | Bạn giải quyết problem, không nhận order feature |
| PM-02 | Criteria, opportunity cost, confidence và displaced work | Roadmap là lựa chọn có trách nhiệm |
| PM-03 | State, permission, edge case, analytics và non-goal | Spec đủ rõ để build/test mà không áp implementation |
| PM-04 | Baseline, target, guardrail, cohort và decision rule | Bạn đo outcome, không khoe số shipped |
| PM-05 | Revenue/risk, segment fit, configuration và expiry | Bạn phục vụ khách lớn mà không phá product strategy |
| PM-06 | Boundary product–engineering, options, decision owner | Bạn hợp tác mà không bỏ invariant |
| PM-07 | Dependency owner, confidence, spike, fallback | Bạn quản trị uncertainty trong roadmap |
| PM-08 | Adoption, remaining cost, user migration và learning | Bạn biết dừng đúng lúc |
| PM-09 | Hypothesis, invariant, manual path, stop criteria | MVP là công cụ học, không phải excuse cho chất lượng thấp |
| PM-10 | Impact, communication, failure category, remediation | Launch failure được biến thành learning/system change |
| PM-11 | Segment/cohort, qualitative + quantitative evidence | Bạn không đếm vote một cách cơ học |
| PM-12 | Randomization, sample, duration, guardrail, stopping rule | Experiment có thể tin cậy và không gây harm |
| PM-13 | Data classification, purpose, retention, control evidence | Compliance nằm trong discovery, không phải gate cuối |
| PM-14 | Forecast confidence, options, impact và checkpoint | Bạn quản trị expectation trước khi thành surprise |
| PM-15 | Interface, owner, acceptance, critical path, escalation | Multi-team delivery có contract, không chỉ status meeting |
| PM-16 | Cost of change, item bị loại, urgent path | Scope control bảo vệ commitment |
| PM-17 | Probability, impact, signal, owner, contingency | Risk register dẫn đến hành động thật |
| PM-18 | Instrumentation audit, confidence, proxy và limitation | Bạn biết khi nào dữ liệu không đủ đáng tin |
| PM-19 | Reversible experiment, debt cost, strategic principle | Short-term không khóa product tương lai |
| PM-20 | Outcome, guardrail, learning speed, causal evidence | Bạn chứng minh value thay vì activity |

**Cách nâng cấp câu trả lời:** luôn kết thúc bằng “điều gì khiến tôi tiếp tục, đổi hướng hoặc
dừng feature”. PM có judgement không chỉ nói feature nên làm; họ nói rõ **ngưỡng quyết định
và bằng chứng nào sẽ làm họ thay đổi ý kiến**.



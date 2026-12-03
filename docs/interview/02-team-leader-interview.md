# 👥 Team Leader interview

Đây là track đánh giá khả năng dẫn dắt team kỹ thuật: tạo clarity, phân phối ownership, nâng chất lượng quyết định, xử lý conflict và chịu trách nhiệm cho sức khỏe dài hạn của đội ngũ.

## 20 câu hỏi Team Leader

Nhóm này kiểm tra khả năng dẫn dắt một đội kỹ thuật trong thực tế: tạo clarity, phân phối
ownership, nâng chất lượng quyết định, xử lý conflict và chịu trách nhiệm về sức khỏe dài hạn
của team. Câu trả lời tốt phải có **tình huống cụ thể, hành động cá nhân, kết quả và hệ thống
được cải thiện sau đó**.

<details markdown="1">
<summary><strong>TL-01. Bạn phân biệt Tech Lead và Team Leader như thế nào?</strong></summary>

**Câu trả lời mẫu:** Tech Lead chịu trách nhiệm chính về technical direction và engineering
quality; Team Leader chịu trách nhiệm rộng hơn về people, execution, communication và team health.
Hai vai trò giao nhau nhưng không đồng nhất: Team Leader không nhất thiết là người quyết định mọi
chi tiết kỹ thuật, mà phải tạo điều kiện để quyết định đúng được đưa ra và được thực thi.

**Điểm đánh giá:** biết ranh giới quyền hạn, không dùng title để ôm việc; có thể nói rõ decision
owner và cách phối hợp với Engineering Manager/Product.

**Follow-up:** Nếu bạn giỏi kỹ thuật nhất team thì có nên review mọi PR? **Trả lời:** không; review
boundary rủi ro cao, xây reviewer khác và phân quyền dần để tránh bottleneck/bus factor.
</details>

<details markdown="1">
<summary><strong>TL-02. Bạn tạo alignment khi team chưa hiểu rõ mục tiêu thế nào?</strong></summary>

**Câu trả lời mẫu:** Tôi chuyển mục tiêu business thành outcome, non-goal, constraint, owner và
milestone. Tôi yêu cầu mỗi người nói lại risk/assumption của mình, ghi decision trong tài liệu
chung và kiểm tra bằng output chứ không chỉ họp đủ. Khi scope đổi, tôi cập nhật impact lên timeline,
quality và capacity để team không chạy theo mục tiêu cũ.

**Follow-up:** Nếu mọi người gật đầu nhưng sau đó hiểu khác nhau? **Trả lời:** dùng example/acceptance
test, decision record và review đầu ra sớm; “đã thông báo” không đồng nghĩa “đã alignment”.
</details>

<details markdown="1">
<summary><strong>TL-03. Bạn xử lý conflict giữa hai thành viên trong team ra sao?</strong></summary>

**Câu trả lời mẫu:** Tôi nói riêng để tách facts khỏi interpretation, sau đó đưa hai bên về impact
đến mục tiêu/team. Nếu là tranh luận kỹ thuật, dùng criteria/evidence; nếu là hành vi, nêu behavior-
impact-expectation. Tôi chốt cách làm, owner và thời điểm kiểm tra lại; không để conflict âm ỉ chỉ
vì hai người vẫn hoàn thành task.

**Follow-up:** Nếu một người có ảnh hưởng lớn hơn? **Trả lời:** tiêu chuẩn và quy trình phải áp dụng
như nhau; seniority không phải quyền áp đặt hay miễn trừ hành vi gây hại.
</details>

<details markdown="1">
<summary><strong>TL-04. Làm sao bạn biết team đang quá tải?</strong></summary>

**Câu trả lời mẫu:** Tôi không chỉ nhìn overtime. Tôi nhìn WIP, blocked time, interrupt rate,
on-call load, lead time, defect/rework và tín hiệu định tính từ 1:1. Nếu overload là do dependency,
decision bottleneck hoặc scope churn, tuyển thêm người chưa chắc giải quyết được.

**Follow-up:** Bạn làm gì đầu tiên? **Trả lời:** giảm WIP/interrupt, chốt priority và ownership,
đưa risk lên stakeholder; sau đó mới tính capacity hoặc thay đổi team topology.
</details>

<details markdown="1">
<summary><strong>TL-05. Bạn phát triển một engineer từ mid lên senior thế nào?</strong></summary>

**Câu trả lời mẫu:** Tôi định nghĩa capability observable: tự làm rõ requirement, thiết kế boundary,
xử lý failure, review người khác và chịu trách nhiệm vận hành. Tôi giao một vertical slice có
checkpoint, pair ở phần irreversible, rồi tăng quyền quyết định khi evidence cho thấy họ sẵn sàng.

**Follow-up:** Làm sao tránh biến mentorship thành micromanagement? **Trả lời:** thống nhất outcome
và quality bar từ đầu, để họ tự chọn implementation, tôi review reasoning/risks ở checkpoint.
</details>

<details markdown="1">
<summary><strong>TL-06. Một engineer giỏi nhưng không chia sẻ kiến thức, bạn làm gì?</strong></summary>

**Câu trả lời mẫu:** Tôi công nhận expertise nhưng làm rõ rủi ro bus factor và yêu cầu ownership
được phân tán. Tôi dùng pairing, runbook, design walkthrough và rotation; đặt mục tiêu team có
thể vận hành hệ thống khi người đó nghỉ, không bắt họ trở thành support duy nhất.

**Follow-up:** Nếu người đó từ chối? **Trả lời:** trao đổi behavior/impact, đưa expectation vào
role, hỗ trợ cụ thể; nếu tiếp tục là performance/ownership issue thì xử lý theo policy.
</details>

<details markdown="1">
<summary><strong>TL-07. Bạn quản lý chất lượng khi deadline không đổi thế nào?</strong></summary>

**Câu trả lời mẫu:** Tôi không cắt ngẫu nhiên; phân biệt quality bar không thể giảm (security,
data integrity, rollback, test invariant) với scope có thể giảm (UI polish, non-critical report).
Tôi đề xuất thin slice/canary/read-only và ghi risk acceptance nếu còn exposure.

**Follow-up:** Nếu stakeholder chỉ quan tâm deadline? **Trả lời:** quy đổi risk thành blast radius,
cost và trigger; họ có thể chọn scope nhỏ hơn nhưng không nên vô tình chọn lỗi không thể đảo ngược.
</details>

<details markdown="1">
<summary><strong>TL-08. Bạn tạo culture code review tốt thế nào?</strong></summary>

**Câu trả lời mẫu:** Tôi tự động hóa format/static checks, dùng checklist ngắn cho correctness,
security, operability và test, đồng thời phân biệt blocking với suggestion. Tôi khuyến khích PR nhỏ,
review sớm và nhiều reviewer; đo escaped defect/review lead time thay vì số comment.

**Follow-up:** Nếu review trở thành bottleneck? **Trả lời:** giảm PR size, mở reviewer pool, pair
ở thay đổi rủi ro cao và có exception path; không hạ quality bằng cách bỏ review mù.
</details>

<details markdown="1">
<summary><strong>TL-09. Làm sao bạn tạo ownership thay vì chỉ giao task?</strong></summary>

**Câu trả lời mẫu:** Tôi giao outcome, boundary, decision rights, dependency, quality bar và cách
đo. Owner phải biết khi nào tự quyết và khi nào escalate; tôi kiểm tra ở milestone, không theo dõi
từng dòng code. Ownership kết thúc khi feature vận hành ổn định, không phải khi PR merge.

**Follow-up:** Nếu owner né quyết định? **Trả lời:** làm rõ context/authority, pair lần đầu và đặt
decision deadline; nếu vẫn không phù hợp, điều chỉnh ownership thay vì để hệ thống chờ.
</details>

<details markdown="1">
<summary><strong>TL-10. Bạn xử lý một thành viên liên tục không đạt cam kết ra sao?</strong></summary>

**Câu trả lời mẫu:** Tôi kiểm tra scope, dependency, estimate và context trước khi kết luận về năng
lực. Sau đó feedback bằng behavior cụ thể, thống nhất expectation/support/mốc review. Nếu pattern
không đổi, tôi phối hợp manager theo performance process, giữ evidence và bảo vệ sự công bằng.

**Follow-up:** Nếu người đó đang có vấn đề cá nhân? **Trả lời:** hỗ trợ trong phạm vi phù hợp và
điều chỉnh tạm thời nếu có thể, nhưng expectation dài hạn và accountability vẫn phải rõ.
</details>

<details markdown="1">
<summary><strong>TL-11. Khi nào bạn escalate một vấn đề lên manager hoặc executive?</strong></summary>

**Câu trả lời mẫu:** Khi decision vượt authority của team, có risk compliance/security, dependency
liên tổ chức hoặc trade-off cần business owner. Tôi escalate kèm context, options, recommendation,
cost of delay và decision cần được đưa ra; không chuyển một vấn đề chưa suy nghĩ thành “manager xử lý”.

**Follow-up:** Escalate nhiều có làm mất credibility? **Trả lời:** escalate sớm ở risk irreversible,
nhưng tự xử lý phần trong authority và quay lại với evidence, không chỉ báo động.
</details>

<details markdown="1">
<summary><strong>TL-12. Bạn xây dựng succession plan như thế nào?</strong></summary>

**Câu trả lời mẫu:** Tôi lập bản đồ critical system/decision/operation, owner hiện tại, backup và
gap. Sau đó dùng rotation, pair, runbook và incident simulation để chuyển knowledge; đo bằng việc
backup có thể thực sự xử lý, không phải tài liệu tồn tại.

**Follow-up:** Người kế nhiệm chưa đủ sẵn sàng? **Trả lời:** giảm blast radius khi giao, giữ review
checkpoint và tạo lộ trình capability; không đợi đến lúc người hiện tại nghỉ mới bắt đầu.
</details>

<details markdown="1">
<summary><strong>TL-13. Bạn dẫn dắt team sau một incident làm mất niềm tin thế nào?</strong></summary>

**Câu trả lời mẫu:** Tôi nói rõ facts/impact/unknown, bảo vệ người báo lỗi và tập trung vào guardrail
thay vì săn lỗi cá nhân. Tôi chia action thành containment, prevention và process; cập nhật tiến độ
định kỳ và chứng minh bằng metric. Niềm tin quay lại khi team thấy vấn đề được xử lý đến cùng.

**Follow-up:** Nếu incident do vi phạm quy trình cố ý? **Trả lời:** vẫn phân tích hệ thống, nhưng
accountability/performance xử lý riêng; blameless không có nghĩa là không có trách nhiệm.
</details>

<details markdown="1">
<summary><strong>TL-14. Bạn quyết định tech debt nào được ưu tiên?</strong></summary>

**Câu trả lời mẫu:** Tôi gắn debt với cost: incident, lead time, security, cloud, defect, onboarding
hoặc giới hạn scale. Xếp theo impact × frequency × irreversibility, đưa vào roadmap với outcome và
metric; không yêu cầu “refactor vì code xấu”.

**Follow-up:** Nếu product không đồng ý? **Trả lời:** đề xuất scope nhỏ tạo measurable result hoặc
đưa debt thành risk acceptance có trigger; không để debt vô danh.
</details>

<details markdown="1">
<summary><strong>TL-15. Bạn điều hành một technical decision review ra sao?</strong></summary>

**Câu trả lời mẫu:** Người đề xuất gửi context/options/criteria trước, reviewer chuẩn bị câu hỏi,
cuộc họp tập trung vào trade-off và decision. Tôi chốt owner, ADR, dissent, trigger review và
implementation guardrail; review không phải cuộc thi ai nói lâu hơn.

**Follow-up:** Nếu chưa đủ dữ kiện? **Trả lời:** quyết định reversible hoặc làm spike time-boxed,
không ép consensus giả tạo cũng không trì hoãn vô hạn.
</details>

<details markdown="1">
<summary><strong>TL-16. Làm sao bạn bảo vệ team khỏi context switching?</strong></summary>

**Câu trả lời mẫu:** Tôi tạo intake duy nhất, phân loại urgent thật, bảo vệ focus block và tách
on-call/interrupt khỏi feature work khi cần. Mọi interrupt có owner và cost; nếu việc mới vào,
việc nào đó phải ra hoặc được stakeholder chấp nhận hoãn.

**Follow-up:** Incident liên tục thì sao? **Trả lời:** lập reliability capacity, tìm recurring
cause và cải thiện automation/runbook; không coi overtime là capacity plan.
</details>

<details markdown="1">
<summary><strong>TL-17. Bạn tuyển người senior hơn mình thế nào?</strong></summary>

**Câu trả lời mẫu:** Tôi tuyển theo capability và outcome cần bổ sung, không theo cảm giác bị đe dọa.
Tôi dùng rubric, deep dive project, failure case và reference evidence; một người giỏi hơn ở
một lĩnh vực giúp team tăng quality nếu decision rights và collaboration rõ.

**Follow-up:** Nếu ứng viên mạnh kỹ thuật nhưng phá team? **Trả lời:** technical output không bù
được hành vi gây hại; đánh giá cả communication, ownership và cách xử lý bất đồng.
</details>

<details markdown="1">
<summary><strong>TL-18. Bạn đo sức khỏe team bằng gì?</strong></summary>

**Câu trả lời mẫu:** Kết hợp delivery predictability, lead time, escaped defect, incident load,
after-hours, WIP, bus factor, onboarding và 1:1 feedback. Không dùng velocity/story point để kết
luận team khỏe; metric phải mở ra cuộc trò chuyện chứ không dùng phạt cá nhân.

**Follow-up:** Survey tốt nhưng delivery xấu thì sao? **Trả lời:** xem cả hai như tín hiệu khác
nhau, tìm bottleneck/dependency/quality gap và kiểm tra xu hướng thay vì chọn một phía.
</details>

<details markdown="1">
<summary><strong>TL-19. Bạn làm gì khi một quyết định đúng kỹ thuật nhưng team không chấp nhận?</strong></summary>

**Câu trả lời mẫu:** Tôi kiểm tra họ phản đối vì thiếu context, cost chuyển đổi, risk chưa xử lý hay
không tin decision process. Tôi mở evidence/criteria, cho dissent hợp lệ, điều chỉnh proposal nếu
có dữ kiện mới; nếu quyết định vẫn giữ, tôi giải thích và chia nhỏ adoption với checkpoint.

**Follow-up:** Nếu không thể đạt đồng thuận? **Trả lời:** decision owner chốt, dissent được ghi,
guardrail/metric bảo vệ team; sau đó review bằng kết quả chứ không nhắc lại tranh luận cá nhân.
</details>

<details markdown="1">
<summary><strong>TL-20. 90 ngày đầu của Team Leader, bạn ưu tiên gì?</strong></summary>

**Câu trả lời mẫu:** Tôi lắng nghe team/stakeholder, lập bản đồ ownership, system risk, delivery
flow và pain point; không vội áp process mới. Sau đó chọn một quick win có baseline/metric, đồng
thời sửa một bottleneck structural như dependency, release hoặc bus factor. Cuối kỳ phải có outcome,
decision log và kế hoạch tiếp theo.

**Follow-up:** Làm sao chứng minh tạo giá trị? **Trả lời:** so sánh baseline với lead time, incident,
quality, decision latency, ownership và feedback; process mới không phải outcome nếu team không tốt hơn.
</details>

## 5 hard questions bổ sung cho Team Leader

<details markdown="1">
<summary><strong>TL-21. Bạn dẫn dắt team phân tán nhiều timezone thế nào?</strong></summary>

**Câu trả lời mẫu:** Tôi thiết kế async-first: decision log, written context, overlap hour cho
việc cần tương tác, ownership rõ và handoff có format. Tôi không dùng số giờ online để đo commitment;
tôi đo outcome, blocked time, response expectation và incident coverage.

**Follow-up:** Nếu communication bị chậm? **Trả lời:** phân loại việc cần sync/async, đặt SLA phản
hồi, rotation timezone và escalation; không bắt một region gánh mãi giờ xấu.
</details>

<details markdown="1">
<summary><strong>TL-22. Bạn nhận ra burnout trong team và can thiệp thế nào?</strong></summary>

**Câu trả lời mẫu:** Tôi nhìn after-hours, incident load, WIP, chất lượng giảm và tín hiệu 1:1;
không chờ người đó tự nói. Tôi giảm interrupt/scope, chia on-call, sửa nguồn gây tải và phối hợp
manager cho hỗ trợ phù hợp. Nghỉ phép không thể là mitigation duy nhất nếu hệ thống vẫn tạo overload.

**Follow-up:** Nếu deadline vẫn cố định? **Trả lời:** đưa trade-off scope/date/risk lên decision owner;
không biến sức khỏe team thành buffer vô hạn.
</details>

<details markdown="1">
<summary><strong>TL-23. Team bị reorg và ownership hệ thống bị mơ hồ, bạn làm gì?</strong></summary>

**Câu trả lời mẫu:** Tôi lập inventory system/domain/on-call/dependency, xác định temporary owner,
decision rights và handover date. Tôi ghi service contract, runbook và escalation trước khi chuyển
người; không để “team mới sẽ tự hiểu”.

**Follow-up:** Không team nào muốn nhận hệ thống cũ? **Trả lời:** nêu operational risk/cost, đưa
phương án ownership tạm thời và quyết định ở cấp tổ chức; Tech Lead không thể tự che gap bằng heroics.
</details>

<details markdown="1">
<summary><strong>TL-24. Team muốn tăng tốc bằng cách giảm test và review, bạn phản hồi thế nào?</strong></summary>

**Câu trả lời mẫu:** Tôi hỏi bottleneck thật là test duration, reviewer capacity hay scope pressure.
Tôi giữ test invariant/security/data integrity, tối ưu pipeline, chia PR/canary và cắt scope trước
khi cắt control không thể đảo ngược.

**Follow-up:** Khi nào chấp nhận exception? **Trả lời:** emergency có blast radius giới hạn, owner,
expiry, verification sau release và risk acceptance; exception không thành default process.
</details>

<details markdown="1">
<summary><strong>TL-25. Khi nào nên tách team hoặc gộp team?</strong></summary>

**Câu trả lời mẫu:** Tôi xem coupling, ownership, cognitive load, dependency wait, deploy boundary
và product/domain alignment. Tách khi team không còn reasoning được toàn bộ scope hoặc cần scale/
ownership độc lập; gộp khi boundary nhân tạo tạo handoff và coordination cost lớn hơn.

**Follow-up:** Làm sao đo quyết định đúng? **Trả lời:** theo dõi lead time, dependency wait, incident
ownership, decision latency và team health sau một chu kỳ; không đánh giá bằng sơ đồ tổ chức đẹp.
</details>

## Review matrix — bằng chứng phải có trong câu trả lời

| Câu | Evidence thực tế nên nêu | Red flag cần tránh |
|---|---|---|
| TL-01 | Ranh giới decision giữa TL, Tech Lead, EM và PM | Đồng nhất leadership với người review code nhiều nhất |
| TL-02 | One-page alignment, acceptance, decision log, scope change | Họp nhiều nhưng không có output/owner |
| TL-03 | Behavior–impact–expectation và decision sau conflict | Kể ai thắng, gán nhãn tính cách |
| TL-04 | WIP, blocked time, interrupt, on-call và after-hours | Dùng overtime/velocity để đo sức khỏe |
| TL-05 | Capability gap, milestone, quyền quyết định tăng dần | Mentoring = làm hộ hoặc dạy framework |
| TL-06 | Bus factor, runbook, pairing, rotation và backup thực sự | Giữ expert làm gatekeeper |
| TL-07 | Invariant không cắt, scope có thể cắt, risk owner | Hy sinh security/data integrity để giữ date |
| TL-08 | Review lead time, escaped defect, automation và reviewer pool | Đếm số comment/PR như chất lượng |
| TL-09 | Outcome owner, decision rights, checkpoint, escalation | Giao task rồi vẫn giữ mọi quyết định |
| TL-10 | Expectation, support, pattern, evidence và performance process | Kết luận năng lực từ một deadline trễ |
| TL-11 | Decision cần escalate, options, recommendation, cost of delay | Đẩy mọi vấn đề lên manager |
| TL-12 | Critical system, backup, rotation, game day và recovery test | Có tài liệu nhưng không ai vận hành được |
| TL-13 | Timeline, containment, action owner, recurrence metric | Blameless bị hiểu là không accountability |
| TL-14 | Debt gắn với incident/lead time/cost/scale | “Refactor vì code xấu” |
| TL-15 | Criteria, ADR, dissent, trigger review và decision owner | Review thành cuộc họp consensus vô hạn |
| TL-16 | Interrupt rate, intake, WIP limit, reliability capacity | Dùng heroics để hấp thụ công việc |
| TL-17 | Capability rubric, collaboration, reference evidence | Tuyển người giống mình hoặc sợ người giỏi hơn |
| TL-18 | Delivery, quality, reliability, bus factor và feedback | Dùng một metric để phán xét cá nhân |
| TL-19 | Context phản đối, evidence mới, adoption checkpoint | Ép team phục tùng vì mình có title |
| TL-20 | Baseline 30/60/90 ngày và outcome thay đổi | Áp process/framework trước khi hiểu context |

Một câu Team Leader đạt mức thuyết phục khi người nghe thấy được **team hoạt động tốt hơn
nhờ cách dẫn dắt của bạn**, không chỉ thấy bạn là người giải quyết được nhiều việc nhất.

## Answer upgrade — cách nói như một Team Leader đã làm thật

| Câu | Chi tiết nên thêm | Người nghe cần nhận ra |
|---|---|---|
| TL-01 | Một ví dụ ranh giới quyết định giữa TL/Tech Lead/EM/PM | Bạn không ôm quyền và không né trách nhiệm |
| TL-02 | Artifact alignment, assumption và cách phát hiện hiểu lệch | Bạn tạo clarity có thể kiểm tra |
| TL-03 | Facts riêng tư, behavior–impact, decision sau conflict | Bạn xử lý người và vấn đề công bằng |
| TL-04 | Dữ liệu WIP/interrupt/on-call và hành động giảm tải | Bạn bảo vệ sustainability bằng evidence |
| TL-05 | Capability rubric, assignment có ownership, milestone | Bạn phát triển người bằng quyền quyết định |
| TL-06 | Bus factor trước/sau, pairing/rotation và vận hành thật | Knowledge transfer không chỉ là viết wiki |
| TL-07 | Invariant không cắt, scope cắt, risk acceptance | Bạn bảo vệ quality bằng trade-off rõ |
| TL-08 | Rule blocking, automation, reviewer pool và defect trend | Review tăng quality mà không tạo bottleneck |
| TL-09 | Decision rights, outcome owner và lúc bạn can thiệp | Bạn delegate nhưng vẫn chịu trách nhiệm |
| TL-10 | Pattern theo thời gian, support đã cung cấp, next step | Bạn phân biệt coaching với performance action |
| TL-11 | Ngưỡng escalation, options và cost of delay | Bạn không escalation vì thiếu suy nghĩ |
| TL-12 | Criticality map, backup thực hành, recovery drill | Succession có khả năng vận hành thật |
| TL-13 | Facts/unknown, role trong incident, action closure | Blameless nhưng không vô trách nhiệm |
| TL-14 | Debt gắn với cost hoặc risk và metric trả debt | Bạn biến debt thành outcome có priority |
| TL-15 | Decision criteria, dissent, ADR và review trigger | Technical review không phải cuộc thi consensus |
| TL-16 | Intake, WIP limit, interrupt policy, reliability capacity | Bạn sửa hệ thống thay vì bắt team cố hơn |
| TL-17 | Capability gap của team, rubric tuyển, reference | Bạn tuyển để bổ sung năng lực, không tuyển bản sao |
| TL-18 | Mix metric định lượng và feedback định tính | Bạn không dùng velocity để phán xét con người |
| TL-19 | Lý do phản đối, evidence mới, adoption plan | Bạn tạo commitment thay vì ép tuân thủ |
| TL-20 | Baseline 30/60/90, quick win và bottleneck dài hạn | Bạn tạo thay đổi đo được và bền vững |

**Cách nâng cấp câu trả lời:** sau phần story, luôn thêm một câu “Nếu làm lại, tôi sẽ đổi
X vì Y” và một câu “Tôi biết cách làm mới hiệu quả vì Z”. Hai câu này thường phân biệt
người từng thực sự dẫn dắt team với người chỉ mô tả leadership theo sách.



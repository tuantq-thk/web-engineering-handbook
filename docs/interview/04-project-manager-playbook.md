# 📋 Project Manager playbook

Project Manager không chỉ là người theo dõi deadline hoặc tổ chức meeting. Vai trò này biến
mục tiêu thành kế hoạch có thể giao, làm cho dependency và risk nhìn thấy được, bảo vệ flow
delivery, và giúp stakeholder ra quyết định khi constraint thay đổi.

## Project Manager khác Product Manager và Team Leader thế nào?

| Vai trò | Câu hỏi chính | Trách nhiệm trung tâm |
|---|---|---|
| Product Manager | Có nên giải quyết problem này không? | Problem, value, user outcome, product strategy |
| Project Manager | Làm thế nào để giao đúng outcome trong constraint? | Scope, timeline, dependency, risk, delivery |
| Team Leader | Làm sao team hoạt động tốt và phát triển? | People, ownership, execution health, team capability |
| Tech Lead | Thiết kế và vận hành kỹ thuật ra sao? | Technical direction, correctness, architecture |

Trong startup có thể một người kiêm nhiều vai trò, nhưng decision boundary vẫn cần rõ. Project
Manager không tự quyết business priority thay Product Manager, cũng không áp implementation thay
Tech Lead; họ làm cho quyết định, dependency và consequence không bị thất lạc.

## Project framing trước khi lập kế hoạch

Trước khi tạo task, chốt một project brief ngắn:

```text
Outcome:
In scope:
Out of scope:
Success metrics:
Deadline / fixed constraint:
Assumptions:
Dependencies:
Risks:
Decision owner:
Release / rollback boundary:
```

Một project không có out-of-scope sẽ biến thành backlog vô hạn. Một project không có decision
owner sẽ biến thành chuỗi meeting chờ người khác quyết định.

## Từ scope đến delivery plan

Tách work theo vertical outcome thay vì chỉ chia theo layer:

```mermaid
flowchart LR
    A[Outcome] --> B[Milestone]
    B --> C[Vertical slice]
    C --> D[Acceptance + owner]
    D --> E[Dependency/risk check]
    E --> F[Release + verify]
    F --> G[Outcome review]
```

Ví dụ project thêm payment cho Laravel:

1. Milestone 1: tạo payment intent và lưu operation state.
2. Milestone 2: provider adapter + idempotency key.
3. Milestone 3: webhook/inbox/reconciliation.
4. Milestone 4: canary, dashboard, runbook và support training.

Không nên ghi “làm payment module” thành một task lớn. Mỗi slice phải có owner, acceptance,
dependency, test boundary và điều kiện hoàn thành.

## Estimation và forecast

Estimate không phải lời hứa chính xác; đó là mô hình hiện tại dựa trên assumption. Tách:

- **Known work:** đã hiểu, có thể estimate tương đối.
- **Unknown work:** cần spike, prototype hoặc discovery.
- **Dependency:** chờ team/provider/business decision.
- **Risk reserve:** thời gian cho failure hoặc rework có khả năng xảy ra.

Nên trình bày range:

```text
P50: hoàn thành nếu assumption chính đúng
P80: có thêm buffer cho dependency/risk đã biết
Confidence: thấp/vừa/cao
Forecast trigger: điều kiện khiến estimate phải cập nhật
```

Nếu deadline cố định, scope phải linh hoạt. Nếu scope cố định, phải nói rõ deadline/capacity
hoặc risk nào bị chấp nhận. Không dùng thêm người như công thức tuyến tính khi bottleneck là
decision, domain knowledge, DB migration hoặc provider quota.

## Quản lý risk và issue

Risk là điều chưa xảy ra nhưng có thể xảy ra; issue là điều đã xảy ra. Mỗi item nên có:

| Trường | Ý nghĩa |
|---|---|
| Probability | Khả năng xảy ra |
| Impact | Ảnh hưởng nếu xảy ra |
| Signal/trigger | Dấu hiệu sớm |
| Owner | Người có quyền xử lý |
| Mitigation | Giảm xác suất/ảnh hưởng |
| Contingency | Làm gì nếu đã xảy ra |
| Due/review date | Khi nào phải xem lại |

Ví dụ: provider payment chưa xác nhận timeout semantics. Mitigation là spike sandbox và hỏi
contract; contingency là trạng thái `unknown` + reconciliation; owner là Tech Lead/Payment
owner; trigger là sandbox không trả operation lookup trong thời hạn.

## Dependency và critical path

Không quản lý dependency bằng một cột “blocked” trong board. Ghi rõ:

```text
Team/owner → contract → needed-by date → current status
→ fallback → escalation owner → decision deadline
```

Dependency không có owner là risk. Dependency có owner nhưng không có contract vẫn là risk.
Project Manager nên tạo phần việc độc lập, stub hoặc fixture để team không đứng yên toàn bộ
chỉ vì một API chưa sẵn sàng.

## Quản lý thay đổi scope

Khi có yêu cầu mới, hỏi bốn câu:

1. Outcome hoặc user nào được cải thiện?
2. Impact lên deadline, capacity, quality và risk là gì?
3. Item nào sẽ bị bỏ/hoãn nếu nhận việc mới?
4. Ai là decision owner chấp nhận trade-off?

Không có “free change”. Nếu nhận thêm scope mà không đổi thứ gì, project đang âm thầm tăng
risk hoặc chất lượng.

## Status report có giá trị

Một status tốt không chỉ là phần trăm hoàn thành:

```text
Overall: xanh/vàng/đỏ + lý do
Done: outcome đã hoàn thành và evidence
Next: milestone tiếp theo + owner
Risk: top 3, trigger, mitigation
Dependency: ai cần quyết định gì trước ngày nào
Forecast: P50/P80 và assumption
Decision needed: câu hỏi cụ thể, options, recommendation
```

Không dùng màu xanh để che unknown. Vàng là lúc còn thời gian để stakeholder chọn phương án;
đợi đến đỏ mới báo thường là failure của communication.

## Governance thực tế: ai quyết định, ai thực thi, ai được tham vấn?

| Nhóm | Trách nhiệm |
|---|---|
| Decision owner | Có quyền chốt khi options và evidence đã đủ |
| Accountable owner | Chịu kết quả cuối cùng |
| Responsible owner | Thực hiện và cập nhật trạng thái |
| Consulted | Cung cấp context hoặc review chuyên môn |
| Informed | Cần biết kết quả, không phải gate |

Project Manager phải phân biệt **decision latency** với **execution latency**. Nếu task không
chạy vì chờ approval, thêm người code không giải quyết được bottleneck; cần đặt decision deadline,
default path và escalation.

## Nhịp vận hành project

Một cadence gọn nhưng đủ kiểm soát thường gồm:

- **Weekly outcome review:** milestone, forecast, top risks, decisions needed.
- **Dependency sync:** chỉ dành cho dependency/critical path, không đọc từng task.
- **Risk review:** trigger mới, risk age, mitigation progress và residual risk.
- **Release readiness:** acceptance, support, rollback, observability, migration.
- **Retrospective:** một hoặc hai thay đổi process có owner, không biến thành buổi than phiền.

Meeting phải tạo ra decision, owner hoặc next action. Nếu không, chuyển thành async update.

## Delivery metrics và anti-metric

Nên theo dõi xu hướng, không dùng một metric để phán xét team:

- Lead time từ ready đến production.
- Delivery predictability: forecast so với thực tế.
- Blocked days và dependency wait time.
- Scope churn sau khi commit.
- Escaped defect, rollback/change failure rate.
- Risk age và decision latency.
- Rework/reopen rate.

Tránh dùng story point, số task đóng hoặc số giờ online làm proxy duy nhất cho năng suất. Các
metric này dễ bị game và không nói được user outcome hay quality.

## Release và handover

Project chỉ hoàn thành khi có thể vận hành:

- Acceptance và known limitation đã được Product/Engineering xác nhận.
- Migration/backfill có kế hoạch và rollback/forward-fix.
- Feature flag/canary/rollback trigger đã thử.
- Dashboard, alert, runbook và owner đã sẵn sàng.
- Support biết user-facing behavior và escalation path.
- Có post-release verification và outcome review.

Với Laravel, handover nên nhắc rõ queue worker version, Horizon health, scheduler, cache/config
clear, database migration, webhook replay và job failed. “PR đã merge” không phải project closure.

## Khi project đang trễ nghiêm trọng

1. Xác nhận facts: remaining scope, critical path, blocked work, quality risk.
2. Dừng việc không critical và giảm WIP.
3. Đưa ra ba option: giảm scope, đổi date hoặc chấp nhận risk/capacity.
4. Escalate decision cần business owner; không tự hứa thay họ.
5. Cập nhật forecast, owner và checkpoint ngắn hơn.
6. Sau khi ổn định, tìm nguyên nhân hệ thống: discovery, dependency, estimate, decision hoặc
   execution.

## Change control và project closure

Mọi thay đổi lớn cần một change note:

```text
Requested change:
Why now:
User/business impact:
Scope/date/quality impact:
Risk introduced:
Options:
Recommendation:
Decision owner:
Expiry/review date:
```

Project không đóng khi toàn bộ ticket đã Done. Closure review cần xác nhận outcome, remaining
debt, operational owner, support handover, unresolved risk, metric baseline và follow-up date.
Nếu không đạt outcome, phải ghi rõ project kết thúc vì đã đủ evidence để dừng hay chỉ vì hết
budget/deadline.

## Case thực tế: project Laravel bị trễ vì dependency

Giả sử API payment provider trễ hai tuần trong khi deadline launch cố định. Câu trả lời yếu là
“đợi provider”. Cách làm của Project Manager:

1. Xác nhận critical path và phần nào có thể build bằng adapter/fixture.
2. Đặt provider contract, sandbox test và decision deadline.
3. Tách local order/payment state, admin reconciliation và UI trạng thái `processing`.
4. Đưa phương án: giảm scope, launch theo tenant allowlist, hoặc đổi date.
5. Nêu rõ phần chưa chứng minh: live provider quota, webhook semantics, failure recovery.
6. Chỉ mở traffic khi có owner, rollback/disable và support runbook.

Giá trị của PM là biến “dependency đang chậm” thành các lựa chọn có thể quyết định, không phải
chỉ cập nhật màu đỏ trên board.

## Review checklist cho Project Manager

| Câu hỏi | Đạt khi |
|---|---|
| Outcome có rõ không? | Có user/business result, không chỉ danh sách feature |
| Scope có kiểm soát không? | Có in/out và change decision |
| Forecast có trung thực không? | Có range, confidence, assumption |
| Risk có người xử lý không? | Có owner, trigger, mitigation, contingency |
| Dependency có contract không? | Có owner, needed-by date và fallback |
| Delivery có đo được không? | Có lead time, predictability, quality và rework |
| Release có vận hành được không? | Có verification, runbook, support và rollback |

| Câu hỏi thêm | Dấu hiệu đạt |
|---|---|
| Ai có quyền quyết định? | Có decision owner và deadline, không có approval mơ hồ |
| Meeting có tạo giá trị? | Có decision/action/owner hoặc được chuyển async |
| Scope change được kiểm soát? | Có change note và trade-off explicit |
| Project đã đóng đúng nghĩa? | Có outcome review, handover, debt và residual risk |

Project Manager tạo giá trị khi làm cho **quyết định đến sớm hơn, risk nhìn thấy sớm hơn và
team giao outcome predictable hơn** — không phải khi có nhiều meeting hoặc board nhiều cột.

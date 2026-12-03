# 📏 Interview standards

Đây là bộ tiêu chuẩn dùng chung cho mọi track interview trong handbook. Mục tiêu không phải
học thuộc câu trả lời, mà là chứng minh khả năng biến một vấn đề mơ hồ thành quyết định có
evidence, người chịu trách nhiệm và cách kiểm chứng.

## Các track

| Track | Trọng tâm | Tài liệu |
|---|---|---|
| Behavioral nền tảng | Ownership, failure, communication, learning | [Behavioral interview](01-behavioral-interview.md) |
| Team Leader | People leadership, delegation, conflict, team health | [Team Leader interview](02-team-leader-interview.md) |
| Product Manager | Problem, value, roadmap, risk, stakeholder | [Product Manager interview](03-product-manager-interview.md) |
| Project Manager | Scope, timeline, dependency, risk, delivery | [Project Manager playbook](04-project-manager-playbook.md) |
| Senior PHP/Laravel | Runtime, database, reliability, production judgement | [Mock interview hub](../13-mock-interview.md) |
| Team Leader technical | Architecture judgement, quality, reliability, technical risk | [Team Leader technical](09-team-leader-technical.md) |
| Project Manager technical | NFR, estimate, dependency, release, technical risk | [Project Manager technical](10-project-manager-technical.md) |
| System architecture | Requirement, model, flow, scale, failure, operation | [System architecture interview](05-system-architecture-interview.md) |
| System design cases | Luyện 12 domain cụ thể trong 30 phút | [System design playbook](../11-system-design.md) |

## Curriculum inventory

Đây là số lượng hiện tại. Các số trong từng file là **đánh số cục bộ theo track**, không dùng
đánh số toàn cục giữa các role.

| Track | File | Số lượng |
|---|---|---:|
| Behavioral nền tảng | `01-behavioral-interview.md` | 20 câu |
| Team Leader behavioral | `02-team-leader-interview.md` | 25 câu |
| Product Manager behavioral | `03-product-manager-interview.md` | 25 câu |
| Project Manager playbook | `04-project-manager-playbook.md` | 1 playbook |
| System architecture playbook | `05-system-architecture-interview.md` | 1 playbook |
| Senior technical core | `06-senior-technical-mock.md` | 20 câu |
| Senior production/reliability | `07-senior-production-mock.md` | 20 câu |
| Tech Lead technical | `08-tech-lead-mock.md` | 20 câu |
| Team Leader technical | `09-team-leader-technical.md` | 12 câu |
| Project Manager technical | `10-project-manager-technical.md` | 12 câu |

Tổng: **154 câu hỏi có thể luyện trực tiếp** và **2 playbook chuyên đề**. Review matrix và
answer-upgrade matrix không tính là câu hỏi mới; chúng là tiêu chí mở rộng câu trả lời.

## Chuẩn một câu trả lời có giá trị

Một câu trả lời chuyên gia phải làm rõ:

1. **Context** — hệ thống, user, quy mô và tình huống thực tế.
2. **Responsibility** — phần nào chính bạn sở hữu, không núp sau “team đã làm”.
3. **Decision** — các lựa chọn, tiêu chí và lý do chọn.
4. **Execution** — hành động, thứ tự, boundary và người tham gia.
5. **Evidence** — metric, log, test, feedback hoặc proxy chứng minh kết quả.
6. **Failure** — điều gì đã sai/có thể sai và cách containment/recovery.
7. **Learning** — process, design, guardrail hoặc hành vi thay đổi sau đó.

## Công thức trả lời theo thời lượng

### 90 giây — behavioral

```text
10s context → 15s responsibility → 40s actions
→ 15s result → 10s learning
```

### 3 phút — technical/leadership

```text
assumption → invariant/outcome → options → chosen flow
→ failure/trade-off → evidence/next step
```

### 30 phút — system design

```text
requirements → estimates → data/API → main flow
→ failure/concurrency/security → scaling/monitoring → trade-off
```

## Rubric tự chấm

| Tiêu chí | 0 điểm | 1 điểm | 2 điểm |
|---|---|---|---|
| Ownership | kể chuyện chung chung | có phần việc cá nhân | chịu trách nhiệm đến kết quả và follow-up |
| Reasoning | nêu ý kiến | có lý do | so sánh options, constraint và trade-off |
| Execution | nói mục tiêu | có vài hành động | có thứ tự, boundary, owner và escalation |
| Evidence | không có bằng chứng | có ví dụ | metric/test/log/feedback và giới hạn rõ |
| Failure | chỉ happy path | nêu một rủi ro | containment, recovery, prevention |
| Communication | lan man/đổ lỗi | có cấu trúc | rõ assumption, uncertainty và decision |
| Learning | “lần sau cẩn thận hơn” | rút kinh nghiệm | thay đổi hệ thống đo được |

Một câu đạt mức tốt khi interviewer có thể đặt follow-up mà không phải đoán contract. Một câu
đạt mức chuyên gia khi người nghe biết bạn **khi nào tự quyết, khi nào delegate, khi nào escalate,
khi nào nói chưa đủ dữ kiện và khi nào thay đổi quyết định**.

## Evidence card

Chuẩn bị mỗi câu chuyện theo mẫu sau:

```text
System/product/team:
Problem/outcome:
My responsibility:
Constraints:
Options considered:
Chosen decision:
Execution and collaborators:
Evidence/metric:
Failure and rollback:
Result:
Learning/guardrail:
```

## Những dấu hiệu làm câu trả lời mất điểm

- Bắt đầu bằng tên công nghệ nhưng không nói problem/invariant/outcome.
- Dùng “chúng tôi” cho mọi hành động và không chỉ ra contribution cá nhân.
- Nêu metric không biết nguồn hoặc biến benchmark thành production fact.
- Kể thành công không có constraint, failure window hoặc trade-off.
- Đổ lỗi cho user, đồng nghiệp, product hoặc provider thay vì mô tả system condition.
- Nói “dùng microservice”, “thêm Redis”, “retry” mà không có boundary và oracle.
- Nói “đã thống nhất” nhưng không có decision record, owner hoặc trigger review.

## Cách follow-up như người có kinh nghiệm

Khi thiếu dữ kiện, nói rõ:

> “Tôi chưa đủ dữ kiện để khẳng định. Tôi sẽ kiểm tra X, tạm giả định Y, và chọn phương án
> có rollback/giới hạn blast radius. Nếu assumption Y sai, phần Z sẽ thay đổi.”

Khi không biết, không đoán chắc. Hãy nói cách bạn sẽ kiểm tra, dữ liệu nào quyết định và thời
gian cần để giảm uncertainty. Đây là evidence boundary, không phải điểm yếu.

## Checklist trước phỏng vấn

- [ ] Có story thật cho incident, disagreement, failure, ambiguity, delivery và mentoring.
- [ ] Mỗi story kể được trong 90 giây và mở rộng được lên 3 phút.
- [ ] Có metric hoặc nói rõ proxy/giới hạn.
- [ ] Có decision options, trade-off và risk owner.
- [ ] Có rollback, prevention hoặc learning cụ thể.
- [ ] Phân biệt rõ “I did” và “we achieved”.
- [ ] Không tiết lộ secret, dữ liệu khách hàng hoặc thông tin bảo mật.

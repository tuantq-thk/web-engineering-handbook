# 🧩 Project Manager technical interview

Project Manager technical không cần thay Tech Lead thiết kế hệ thống. Họ cần đủ technical
fluency để hỏi đúng, phát hiện risk sớm, lập kế hoạch thực tế, hiểu consequence của quyết định
và không cam kết với stakeholder dựa trên một estimate thiếu dữ kiện.

## Năng lực cần chứng minh

- Đọc được flow/API/data model ở mức quản trị delivery.
- Hiểu NFR, dependency, critical path và technical uncertainty.
- Biết khi nào cần spike, review chuyên gia hoặc escalate.
- Quản lý migration/release/provider risk có evidence.
- Chuyển technical status thành impact, option và decision cần thiết.

## 12 câu technical cho Project Manager

<details markdown="1">
<summary><strong>1. Khi engineer nói “phần này mất hai tuần”, bạn hỏi gì?</strong></summary>

**Câu trả lời:** Tôi hỏi scope, assumption, unknown, dependency, acceptance, risk và confidence;
không ép chia đôi chỉ vì deadline. Tách known work khỏi spike/migration/test/release/support,
đưa range P50/P80 và điều kiện làm estimate thay đổi.

**Follow-up:** Stakeholder muốn một ngày chắc chắn? **Trả lời:** đưa date kèm scope/assumption và
options; date, scope, quality không thể cùng cố định khi uncertainty chưa giảm.
</details>

<details markdown="1">
<summary><strong>2. Bạn hỏi gì khi team đề xuất một kiến trúc phức tạp?</strong></summary>

**Câu trả lời:** Hỏi problem/bottleneck, load hiện tại/mục tiêu, authority, ownership, failure
boundary, operational cost, migration và phương án đơn giản hơn. Tôi yêu cầu design review/spike
đúng chỗ, không tự phán implementation khi thiếu chuyên môn.

**Follow-up:** Làm sao biết không over-engineer? **Trả lời:** so sánh constraint hiện tại, trigger
scale và cost-to-reverse; kiến trúc phức tạp phải mua được một capability cụ thể.
</details>

<details markdown="1">
<summary><strong>3. NFR nào Project Manager phải hỏi trước khi chốt scope?</strong></summary>

**Câu trả lời:** Peak/average traffic, latency percentile, availability, consistency/freshness,
retention, RTO/RPO, security/compliance, payload/volume và cost. NFR không rõ sẽ quay lại dưới dạng
rework, incident hoặc không thể launch.

**Follow-up:** Product không biết traffic? **Trả lời:** ghi assumption, dùng baseline/proxy, đặt
spike/load test và trigger capacity; không biến thiếu dữ liệu thành cam kết ngầm.
</details>

<details markdown="1">
<summary><strong>4. Database migration lớn ảnh hưởng kế hoạch thế nào?</strong></summary>

**Câu trả lời:** Hỏi table size, lock/index, backfill duration, old/new code compatibility,
rollback/forward-fix và verification. Tách expand/backfill/contract thành milestone; backfill cần
chunk/checkpoint, capacity window và monitoring.

**Follow-up:** Migration fail giữa chừng? **Trả lời:** dừng/tiếp tục theo runbook, giữ compatibility,
xác định checkpoint/data impact; không coi rollback code là rollback dữ liệu.
</details>

<details markdown="1">
<summary><strong>5. Làm sao lập kế hoạch cho external provider như payment/email?</strong></summary>

**Câu trả lời:** Xác nhận contract, quota, timeout, retry, idempotency, webhook, sandbox parity,
support SLA và reconciliation. Tách adapter/local state khỏi provider, có degraded mode, canary,
operation owner và runbook khi outcome `unknown`.

**Follow-up:** Provider chưa trả lời câu hỏi quan trọng? **Trả lời:** coi là risk/unknown, timebox
spike/sandbox, không đưa dependency chưa rõ vào critical path mà không có contingency.
</details>

<details markdown="1">
<summary><strong>6. Bạn đánh giá một estimate có bao gồm test và vận hành chưa thế nào?</strong></summary>

**Câu trả lời:** Check có migration, unit/feature/integration/contract/load test, observability,
runbook, rollout, support, backfill và cleanup chưa. “Code complete” khác “release ready” và khác
“outcome proven”.

**Follow-up:** Team báo xong nhưng chưa có dashboard? **Trả lời:** release readiness chưa đạt;
đưa monitoring/owner thành work bắt buộc hoặc ghi risk acceptance có thời hạn.
</details>

<details markdown="1">
<summary><strong>7. Queue/backlog tăng ảnh hưởng project plan ra sao?</strong></summary>

**Câu trả lời:** Hỏi arrival/completion/retry rate, oldest-job age, worker/DB/downstream saturation,
DLQ và projected drain time. Tách critical queue, pause producer hoặc load shed nếu cần; không đơn
giản cộng thêm worker khi bottleneck nằm ở provider/DB.

**Follow-up:** Business hỏi “bao giờ hết backlog”? **Trả lời:** đưa forecast dựa trên successful
throughput, confidence và assumption; cập nhật theo metric, không hứa từ số worker danh nghĩa.
</details>

<details markdown="1">
<summary><strong>8. Bạn kiểm tra security risk trong project plan như thế nào?</strong></summary>

**Câu trả lời:** Hỏi data classification, tenant boundary, authorization, secret/log, upload,
rate limit, audit, retention và compliance owner. Negative test/security review phải có milestone,
không để thành task “nice to have” cuối sprint.

**Follow-up:** Business xin bỏ một control? **Trả lời:** ghi compensating control/risk owner/expiry;
Project Manager không tự phê duyệt exception ngoài authority.
</details>

<details markdown="1">
<summary><strong>9. Release readiness cần check kỹ thuật gì?</strong></summary>

**Câu trả lời:** Acceptance, migration, queue/job compatibility, feature flag/canary, rollback/
forward-fix, dashboard/alert, capacity, support, communication và post-deploy verification. Với
Laravel cần hỏi worker version, Horizon, scheduler, cache/config và failed jobs.

**Follow-up:** CI xanh nhưng go-live vẫn rủi ro? **Trả lời:** CI chỉ chứng minh test đã viết; còn
load, provider, data volume, rollout và operational readiness phải có evidence riêng.
</details>

<details markdown="1">
<summary><strong>10. Làm sao quản lý dependency kỹ thuật giữa nhiều team?</strong></summary>

**Câu trả lời:** Mỗi dependency có owner, contract, needed-by date, status, fallback và escalation
deadline. Dùng fixture/stub/contract test để phần độc lập tiến trước; status phải nêu decision cần
ai đưa ra, không chỉ ghi “blocked”.

**Follow-up:** Team dependency không phản hồi? **Trả lời:** deadline/escalation rõ, đề xuất option/
fallback và đưa risk lên decision owner; không che bằng màu xanh.
</details>

<details markdown="1">
<summary><strong>11. Bạn theo dõi technical quality của project bằng metric nào?</strong></summary>

**Câu trả lời:** Lead time, blocked days, scope churn, escaped defect, change failure/rollback,
rework, incident load, decision latency và risk age. Không dùng story point hoặc số PR một mình;
metric phải nối với predictability, quality và user impact.

**Follow-up:** Metric bị game thì sao? **Trả lời:** kết hợp outcome/guardrail, trend và qualitative
feedback; đổi metric nếu behavior tối ưu metric làm hại mục tiêu.
</details>

<details markdown="1">
<summary><strong>12. Khi nào Project Manager phải dừng hoặc đổi kế hoạch kỹ thuật?</strong></summary>

**Câu trả lời:** Khi invariant/security/compliance không kiểm soát được, dependency không có owner,
NFR chưa biết nhưng đã commit, migration không an toàn, hoặc recovery không có. Tôi đưa option giảm
scope/canary/dry-run/đổi date và nêu risk owner, không tự quyết technical detail thay chuyên gia.

**Follow-up:** Leadership vẫn muốn triển khai? **Trả lời:** ghi decision/risk acceptance đúng
authority, giới hạn blast radius và đặt kill switch/verification; không biến áp lực thành im lặng.
</details>

## Technical review checklist

| Trục | Project Manager phải hỏi được |
|---|---|
| Scope | Use case, non-goal, acceptance và change rule là gì? |
| Estimate | Unknown, dependency, confidence và trigger update là gì? |
| NFR | Load, latency, consistency, retention, RTO/RPO và cost là gì? |
| Data | Authority, migration, backfill, rollback/forward-fix ở đâu? |
| External | Timeout, retry, idempotency, webhook và reconciliation thế nào? |
| Release | Canary, dashboard, alert, support và verification đã có chưa? |
| Governance | Decision owner, risk owner, escalation và expiry là ai? |

Project Manager technical giỏi không cần trả lời thay kiến trúc sư. Họ phải nhận ra một kế hoạch
đang thiếu invariant, thiếu recovery hoặc thiếu owner trước khi nó trở thành một deadline thất bại.

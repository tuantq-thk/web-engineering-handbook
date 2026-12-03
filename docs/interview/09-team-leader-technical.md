# 🛠️ Team Leader technical interview

Team Leader technical không cần là người viết mọi dòng code, nhưng phải đủ sâu để đánh giá
technical risk, đặt quality bar, challenge assumption và giúp team ra quyết định đúng. Track này
khác behavioral Team Leader: câu hỏi tập trung vào **technical judgement trong bối cảnh dẫn team**.

## Năng lực cần chứng minh

- Đọc được architecture/data flow và nhận ra failure boundary.
- Đặt câu hỏi đúng về NFR, security, test và operability.
- Cân bằng delivery với correctness, không cắt quality mù.
- Review technical decision mà không biến mình thành bottleneck.
- Chuyển rủi ro kỹ thuật thành ngôn ngữ business/roadmap.
- Tạo guardrail để team tự vận hành, không phụ thuộc heroics.

## 12 câu technical cho Team Leader

<details markdown="1">
<summary><strong>1. Team đề xuất microservice cho module mới, bạn review thế nào?</strong></summary>

**Câu trả lời:** Tôi hỏi boundary domain, ownership, deploy/scaling độc lập, data authority,
failure mode và lý do modular monolith không đủ. Nếu chưa có coupling hoặc operational need,
tôi ưu tiên module boundary trong monolith, ghi trigger tách sau này. Nếu tách, phải có contract,
observability, retry/idempotency và owner; “scale” không phải lý do tự đủ.

**Follow-up:** Team vẫn muốn tách vì “best practice”? **Trả lời:** yêu cầu spike/ADR có cost,
SLO và exit criteria; quyết định dựa trên constraint thật, không dựa vào xu hướng.
</details>

<details markdown="1">
<summary><strong>2. Bạn review một design proposal của team theo thứ tự nào?</strong></summary>

**Câu trả lời:** Tôi đọc requirement/invariant trước, sau đó NFR/estimate, authority/data model,
main flow, failure/concurrency, security, testing, monitoring và trade-off. Tôi phân biệt blocker
correctness/security với suggestion; không bắt team sửa style trước khi giải quyết data loss.

**Follow-up:** Design chưa đủ dữ kiện? **Trả lời:** ghi assumption, chọn spike hoặc decision
reversible, đặt owner/trigger review thay vì giả vờ design đã hoàn chỉnh.
</details>

<details markdown="1">
<summary><strong>3. Deadline ép team bỏ integration test, bạn xử lý kỹ thuật ra sao?</strong></summary>

**Câu trả lời:** Tôi xác định test nào bảo vệ invariant/security/provider contract và test nào có
thể chạy sau. Giữ test critical, giảm scope, canary/read-only hoặc tăng automation; nếu exception,
ghi risk owner, expiry và post-release verification. Không dùng unit test để tuyên bố queue/provider
an toàn.

**Follow-up:** Test suite chạy quá chậm thì sao? **Trả lời:** đo thời gian theo nhóm, parallelize,
giảm fixture/độ phụ thuộc và tách fast gate khỏi nightly; không xóa test dựa trên cảm giác.
</details>

<details markdown="1">
<summary><strong>4. Bạn đánh giá một PR có migration database lớn thế nào?</strong></summary>

**Câu trả lời:** Tôi kiểm tra lock duration, index strategy, table size, backfill, dual-read/write,
old code compatibility, rollback/forward-fix và observability. Dùng expand/contract: thêm schema
tương thích, deploy readers, backfill chunked/checkpointed, verify rồi mới contract.

**Follow-up:** Migration đã chạy nhưng release lỗi? **Trả lời:** không rollback mù; giữ schema
tương thích, disable path hoặc forward-fix, kiểm tra queue/job cũ và dữ liệu đã ghi.
</details>

<details markdown="1">
<summary><strong>5. Một endpoint Laravel chậm sau khi traffic tăng, bạn dẫn team điều tra ra sao?</strong></summary>

**Câu trả lời:** Chốt baseline route/p95/p99/dataset, trace query count, EXPLAIN, N+1, lock wait,
CPU/memory và downstream latency. Chia hypothesis owner, đo từng thay đổi và kiểm tra correctness;
không chỉ thêm cache/worker khi chưa biết bottleneck.

**Follow-up:** Metric tổng thể vẫn xanh nhưng tenant lớn bị chậm? **Trả lời:** phân slice theo
tenant/route/payload, tìm noisy neighbor và quota/hot key; aggregate average có thể che tail latency.
</details>

<details markdown="1">
<summary><strong>6. Bạn đặt quality bar cho job/queue thế nào?</strong></summary>

**Câu trả lời:** Job phải có payload primitive/version, idempotency, timeout nhỏ hơn visibility,
bounded retry/backoff, failed/DLQ policy, metric queue age và replay runbook. Side effect ngoài
phải có operation key; `Queue::fake()` chỉ chứng minh dispatch, không chứng minh broker semantics.

**Follow-up:** Backlog tăng thì scale worker ngay không? **Trả lời:** phân biệt arrival/completion/
retry rate, DB/downstream saturation và poison job trước khi scale.
</details>

<details markdown="1">
<summary><strong>7. Team muốn cache permission để giảm tải DB, bạn đặt guardrail gì?</strong></summary>

**Câu trả lời:** Xác định stale authorization SLA; cache key phải có tenant/actor/permission
version, invalidation sau role change và fail policy khi Redis down. Permission/payment authority
không nên phụ thuộc cache stale; có thể cache read model không nhạy cảm.

**Follow-up:** Cache leak cross-tenant thì làm gì? **Trả lời:** bypass/purge, xác định exposure,
rotate capability nếu cần, sửa key và thêm two-tenant regression test.
</details>

<details markdown="1">
<summary><strong>8. Bạn review security của một feature mới như thế nào?</strong></summary>

**Câu trả lời:** Vẽ trust boundary, actor/resource/tenant, input/output, secret/PII flow và abuse
case. Kiểm tra Form Request/Policy/query scope/cache/job/export/signed URL/log; security control phải
ở server/data boundary, không dựa vào UI hoặc feature flag.

**Follow-up:** Security review đến trễ? **Trả lời:** làm threat model tối thiểu và giới hạn scope
trước, ghi exception owner/expiry; không âm thầm bypass để giữ deadline.
</details>

<details markdown="1">
<summary><strong>9. Làm sao biến technical debt thành quyết định roadmap?</strong></summary>

**Câu trả lời:** Gắn debt với incident, lead time, query cost, onboarding, security hoặc scale;
định lượng frequency × impact × irreversibility. Đề xuất vertical slice có outcome/metric, không
đề xuất “refactor toàn bộ” không có boundary.

**Follow-up:** Product nói debt không tạo revenue? **Trả lời:** quy đổi thành cost of delay/risk
hoặc reliability capacity; nếu chưa đủ evidence, làm measurement/spike nhỏ trước.
</details>

<details markdown="1">
<summary><strong>10. Bạn thiết kế release guardrail cho team ra sao?</strong></summary>

**Câu trả lời:** Small batch, CI gate, migration compatibility, feature flag/canary, smoke test,
dashboard, rollback/forward-fix trigger và owner. Release checklist phải kiểm tra queue cũ, cache,
config, scheduler và support behavior, không chỉ CI xanh.

**Follow-up:** Rollback code có an toàn sau khi event đã phát? **Trả lời:** không chắc; đánh giá
data/event compatibility, stop propagation và dùng forward-fix/reconciliation nếu cần.
</details>

<details markdown="1">
<summary><strong>11. Một incident lặp lại dù đã có postmortem, bạn xử lý thế nào?</strong></summary>

**Câu trả lời:** Kiểm tra action đã hoàn thành thật chưa, guardrail có nằm đúng boundary không và
alert có actionable không. Tách action code/config/ownership/process, đo recurrence/time-to-detect;
đừng viết thêm document nếu failure nằm ở automation hoặc decision authority.

**Follow-up:** Team đã quá tải với action item? **Trả lời:** ưu tiên top recurrence risk, bỏ action
ít impact, đưa capacity/owner/deadline vào roadmap và báo risk minh bạch.
</details>

<details markdown="1">
<summary><strong>12. Khi nào Team Leader nên can thiệp vào technical decision?</strong></summary>

**Câu trả lời:** Khi có risk correctness/security/compliance, decision vượt authority, team bị block
hoặc boundary ownership chưa rõ. Tôi không thay Tech Lead ở mọi chi tiết; tôi yêu cầu evidence,
decision owner, escalation và guardrail để team tự quyết được phần còn lại.

**Follow-up:** Can thiệp nhiều có làm team mất autonomy? **Trả lời:** review theo risk/reversibility,
delegate implementation và giảm mức can thiệp khi team chứng minh năng lực.
</details>

## Technical review checklist

| Trục | Câu hỏi |
|---|---|
| Correctness | Invariant, authority, constraint và state transition là gì? |
| Delivery | Scope nào cắt được, control nào không được cắt? |
| Security | Tenant/permission/secret/abuse boundary ở đâu? |
| Reliability | Timeout, duplicate, retry, DLQ, replay xử lý thế nào? |
| Operability | Metric, alert, runbook và owner là gì? |
| Team | Quyết định nào delegate, decision nào cần escalate? |

Team Leader technical giỏi không phải người trả lời thay team mọi câu hỏi; đó là người đặt đúng
guardrail để team có thể ra quyết định tốt mà không tạo thêm bottleneck.

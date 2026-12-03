# 🚨 Project case: Monitoring & incident assistant

Case này luyện observability, incident workflow và AI có approval. Đọc
[Production engineering](../09-production-engineering.md), [Testing & debugging](../08-testing-debugging.md)
và [AI engineering](../10-ai-engineering.md) trước.

## 1. Mục tiêu và boundary

Hệ thống nhận log, metric, trace và alert từ nhiều nguồn; normalize, group thành
incident, notify đúng người, hỗ trợ điều tra và tạo draft postmortem.

AI được phép tóm tắt, tìm tương tự và đề xuất query. AI không tự restart service,
rollback release, sửa dữ liệu hoặc thay đổi alert policy.

## 2. Invariant

- Một incident không tạo notification vô hạn cho cùng một fingerprint.
- Hai lỗi khác bản chất không bị gộp chỉ vì cùng service.
- Secret/PII được redact trước storage, index, prompt và notification.
- Timeline giữ event id và timestamp gốc; không để model viết lại evidence.
- Mọi action nguy hiểm có actor, approval, reason, before/after và audit.
- Alert escalation có owner, cooldown, acknowledgement và timeout rõ.

## 3. Event flow

```text
event → normalize → redact → fingerprint → deduplicate
      → enrich → incident timeline → notify/escalate
      → investigate → mitigate/approve → resolve → postmortem
```

Fingerprint nên kết hợp service, error class, route/operation và stable dimensions;
không đưa timestamp hoặc request id vào fingerprint vì sẽ phá grouping. Ngược lại,
không được bỏ qua release version hoặc tenant nếu chúng phân biệt root cause.

## 4. Data model

```text
observability_events
incidents
incident_events
notification_deliveries
acknowledgements
action_proposals
action_approvals
postmortems
```

| Entity | Nội dung |
|---|---|
| event | source id, received/original time, severity, redacted payload |
| incident | fingerprint, status, owner, first/last seen, release |
| incident_event | event id, sequence, evidence pointer |
| notification | channel, recipient, attempt, cooldown state |
| action proposal | tool, arguments hash, impact, expires_at |
| approval | actor, policy decision, reason, timestamp |

Payload raw chỉ được giữ theo retention và access policy; bản dùng cho AI nên là
redacted projection có thể truy nguyên về evidence nhưng không chứa secret.

## 5. Incident state machine

```text
open → acknowledged → investigating → mitigated → resolved → reviewed
  └────────────── escalation/owner change ────────────────┘
```

Không đóng incident chỉ vì alert hết firing; cần resolution evidence hoặc owner
confirm. Reopen nếu event cùng fingerprint quay lại trong window đã định.

## 6. Notification reliability

Notification là side effect có thể retry và chạy trùng. Lưu delivery identity,
attempt và provider response; dùng cooldown theo incident/channel/recipient.
Nếu Chat/email down, incident vẫn tồn tại và escalation sang channel dự phòng
theo policy. Không retry vô hạn một notification poison.

## 7. AI assistant flow

1. Actor mở incident và được authorize theo service/team.
2. Assistant lấy evidence trong scope thời gian và quyền đã cho.
3. Tool query log/metric chỉ read-only, có limit và timeout.
4. Model tóm tắt với citation về event/timestamp.
5. Nếu đề xuất action, tạo proposal có arguments hash và impact.
6. Actor có policy phù hợp approve; executor validate lại server-side.
7. Ghi audit trước/sau action và cập nhật timeline.

Model không được nhận prompt kiểu “hãy quyết định có được restart hay không” rồi
tự làm policy. Policy nằm trong service; model chỉ tạo đề xuất.

## 8. Failure modes

| Failure | Behavior đúng |
|---|---|
| Alert storm | fingerprint/cooldown, giữ count và sample evidence |
| Event duplicate | idempotent ingest theo source event id |
| Notification provider down | retry bounded và fallback channel |
| Secret trong log | redact trước mọi downstream |
| Model hallucinate | citation bắt buộc, hiển thị là suggestion |
| Tool timeout | không retry mutation mù, proposal còn pending |
| Approval hết hạn | reject proposal, yêu cầu tạo lại |
| Event đến trễ | giữ original timestamp, không reorder evidence giả |

## 9. Test matrix

- cùng event gửi hai lần: một timeline event;
- alert storm: notification trong quota, incident count đúng;
- hai fingerprint gần nhau nhưng khác release: không gộp sai;
- secret ở header/body/stack trace: không xuất hiện ở log index/prompt;
- AI prompt injection trong log: không gọi tool vượt policy;
- user không thuộc team: không đọc incident restricted;
- approval của user không đủ quyền: action không chạy;
- executor retry sau timeout: mutation idempotent hoặc bị chặn;
- incident resolve rồi reopen khi event mới quay lại.

## 10. Observability của chính assistant

Đo ingest lag, grouping accuracy, notification delivery rate, acknowledgement time,
MTTA, MTTR, tool latency, proposal approval rate, false grouping và token cost.
Log assistant cần model/prompt/tool version, nhưng không log raw secret hoặc toàn
bộ prompt nếu chứa dữ liệu nhạy cảm.

## 11. Trade-off

Grouping quá mạnh giảm noise nhưng che mất incident; grouping quá yếu làm alert
fatigue. Human approval tăng latency nhưng giảm blast radius. AI có thể giảm thời
gian đọc timeline, nhưng correctness của mitigation vẫn thuộc code, policy và
operator.

## 12. API contract và Laravel boundary

```text
POST /ingest/alerts
GET  /incidents/{incident}
POST /incidents/{incident}/acknowledge
POST /incidents/{incident}/proposals
POST /proposals/{proposal}/approve
POST /proposals/{proposal}/execute
```

Ingest phải xác thực source, dedupe theo source event id và redaction trước khi
ghi/index. Trong Laravel, Controller chỉ làm transport; normalizer, fingerprint
policy, Incident aggregate và ActionPolicy nằm ở use case riêng. Approval và
execute là hai command khác nhau: executor phải re-check quyền, expiry, arguments
hash và current service state, không tin approval cũ một cách mù.

Action mutation cần idempotency key, timeout và audit trước/sau. Nếu process crash
sau khi provider đã nhận lệnh, trạng thái phải là `unknown` và có reconcile adapter;
không retry restart/rollback vô hạn chỉ vì HTTP request không nhận response.

## 13. Definition of done và hard mode

Phải có ingest contract test, redaction test trước mọi sink, grouping regression,
permission-negative test, approval expiry test, executor idempotency test, DLQ
replay runbook và MTTA/MTTR dashboard. Hard mode: alert storm 100 lần/phút,
Chat/email đồng thời down, event đến trễ sau khi incident đã resolved, hoặc log
chứa prompt injection yêu cầu xóa evidence. Hệ thống vẫn phải giữ evidence, giới
hạn notification và không biến AI thành policy engine.

## Câu hỏi interview

- Fingerprint nào ổn định qua deploy nhưng không gộp hai root cause?
- Làm sao bảo đảm redaction chạy trước embedding và prompt?
- Nếu notification provider down trong incident nghiêm trọng thì sao?
- Vì sao không cho model gọi thẳng restart tool?
- Chỉ số nào chứng minh assistant thật sự giảm MTTR?

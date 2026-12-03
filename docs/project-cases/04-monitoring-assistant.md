# 🚨 Monitoring & incident assistant

## Business rule

- Gom lỗi trùng.
- Không spam notification.
- Che secret và dữ liệu nhạy cảm.
- Mọi hành động nguy hiểm cần approval.

## AI opportunity

Tóm tắt timeline, nhóm log tương tự, gợi ý query và tạo draft postmortem. AI không
tự restart production hoặc sửa dữ liệu.

## Flow an toàn

event → normalize → fingerprint → deduplicate → enrich → notify → investigate

Fingerprint phải ổn định nhưng không được gộp hai incident khác nhau. Notification
có cooldown, escalation và acknowledgement; timeline giữ event id và timestamp để
audit. Secret redaction chạy trước storage, indexing và prompt.

## Tool policy

Tool đọc log/metric có scope và rate limit. Tool ghi hoặc restart chỉ tạo proposal,
hiển thị impact, yêu cầu approval của actor có quyền và ghi audit trước/sau hành
động. Test prompt injection, secret leakage, alert storm và duplicate event.


# 🔔 Project case: Notification platform

Case này luyện fan-out, preference, rate limit, provider failure và delivery
idempotency. Kết hợp [Queue & cache reliability](../06-queue-cache-reliability.md)
và [Production engineering](../09-production-engineering.md).

## Scope và invariant

Một domain event có thể gửi email, in-app, push hoặc chat tới nhiều recipient.
User có preference và quiet hours. Hệ thống phải:

- không gửi channel user đã opt out;
- không tạo duplicate delivery cho cùng event/channel/recipient;
- retry provider failure có backoff và dead-letter;
- không để một fan-out lớn giữ HTTP request;
- giữ delivery status và provider reference để audit;
- tôn trọng rate/quota và unsubscribe.

## Model

```text
notification_events
notification_preferences
notification_deliveries
notification_attempts
templates
provider_messages
```

Delivery identity có thể là `(event_id, recipient_id, channel)`. Template lưu
version để retry dùng đúng nội dung đã quyết định; không render lại theo template
mới một cách bất ngờ.

## Flow

```text
domain commit → outbox → fan-out job → preference/policy
→ delivery queue → provider adapter → attempt/status → metrics
```

Fan-out lớn nên chunk recipient và giới hạn concurrency. Provider adapter chuẩn
hóa response, timeout và retryability; 4xx permanent không retry như 5xx.

## Failure và test

- outbox publish trùng: một logical event;
- worker chạy trùng: một delivery identity;
- provider timeout sau khi gửi: reconcile bằng provider reference trước retry;
- unsubscribe ngay trước dispatch: policy được kiểm tra tại delivery boundary;
- template lỗi: dead-letter, không spam retry;
- provider rate limit: backoff/jitter và quota metric.

## Observability

Theo dõi queue lag, delivery latency, success rate theo channel/provider, retry,
permanent failure, unsubscribe, duplicate suppression và cost/message. Alert khi
delivery lag vượt SLA hoặc provider error tăng theo tenant/channel.

## Trade-off

At-least-once delivery đơn giản và bền hơn exactly-once; exactly-once side effect
được mô phỏng bằng idempotency key và provider reconciliation. In-app có thể lưu
local notification; SMS/email cần privacy, quota và compliance riêng.

## API contract và Laravel implementation

```text
POST /notification-preferences
GET  /notifications?cursor=&unread=
POST /notifications/{delivery}/read
POST /internal/notification-events
```

Domain transaction ghi event/outbox; worker fan-out tạo delivery bằng unique identity; channel
job gọi provider adapter với timeout/retry policy riêng. `Notification`/`ShouldQueue` chỉ là
mechanism; delivery table và provider reference mới là nơi kiểm tra duplicate/reconcile.
Preference phải được đọc lại ở delivery boundary để unsubscribe sát thời điểm gửi có hiệu lực.

## Product và operational edge cases

- User đổi email/phone sau khi event được tạo: policy quyết định snapshot recipient hay resolve
  live; không để mỗi worker tự chọn semantics.
- Quiet hours qua timezone/DST: lưu timezone và test boundary, không dùng timezone của worker.
- Một event fan-out triệu recipient: chunk, quota theo tenant/provider, priority queue và cancel
  semantics; không giữ HTTP request.
- Provider trả accepted nhưng chưa delivered: phân biệt provider acceptance với final delivery.
- Template version bị xóa khi retry: giữ immutable version hoặc render snapshot trong event.

## Definition of done

Cần có delivery state machine, unique constraint, inbox/outbox policy, provider contract test,
DLQ replay runbook, unsubscribe/quiet-hours test, per-channel SLO và chi phí/provider quota
dashboard. Success rate tổng không đủ; phải tách transient, permanent, suppressed, duplicate
và unknown.

## Hard mode và rollout

Khi một tenant phát hành event tới hàng triệu recipient, admission phải giới hạn
fan-out theo tenant/provider và giữ priority cho security/transactional message.
Khi đổi template/provider, immutable template version và canary provider giúp retry
không đổi nội dung giữa chừng. Rollout cần đo cost/message, lag theo percentile,
DLQ age và unsubscribe; rollback provider không được làm mất delivery state.

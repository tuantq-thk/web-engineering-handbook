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

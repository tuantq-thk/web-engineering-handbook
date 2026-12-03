# System design: notification system

## 1. Functional requirements, scope và NFR

### Functional scope

Send in-app, email, SMS, push and webhook notification; user preferences, templates, scheduling, retry, dedupe and delivery status.

### NFR và estimation

| Thông số | Giả định | Ý nghĩa |
|---|---:|---|
| Users | 1M | Quy mô preference/recipient |
| Burst | 100k notifications/min | Khoảng 1,667 delivery intents/s trong campaign burst |
| Durability | intent durable | Không mất yêu cầu thông báo sau transaction nghiệp vụ |
| Delivery consistency | per-channel eventual | Provider acceptance/delivery có thể đến sau |
| Isolation | transactional > campaign | Campaign không được làm trễ OTP/payment receipt |

Thiết kế queue theo channel/priority; không biến `100k/min` thành 100k request đồng bộ trong một HTTP request.

## 2. Model

```text
notification_intents(id, recipient_id, type, aggregate_id, dedupe_key UNIQUE, status)
notification_deliveries(id, intent_id, channel, provider_id, status, attempts, next_at)
notification_preferences(recipient_id, type, channel, enabled)
templates(type, channel, version, body)
```

### Vai trò từng model

| Model | Dùng để làm gì | Quyết định quan trọng |
|---|---|---|
| `notification_intents` | Fact cần gửi, độc lập với channel | dedupe theo business operation |
| `notification_deliveries` | Một delivery cụ thể qua channel | retry/status/provider reference |
| `notification_preferences` | Consent và policy của recipient | transactional/marketing tách category |
| `templates` | Nội dung versioned, locale/channel-specific | delivery pin template version |

## 3. API/flow

Domain transaction writes intent/outbox. Dispatcher resolves preference/template, creates channel delivery, queues per-channel job. Worker sends with provider idempotency when available, records accepted/failed; webhook updates delivery.

```mermaid
flowchart LR
    D[Domain transaction] --> O[(Intent + outbox)]
    O --> X[Dispatcher]
    X --> P[Preference + template policy]
    P --> Q{Channel queue}
    Q --> W[Laravel worker]
    W --> E[External provider]
    E --> H[Webhook/status poll]
    H --> S[(Delivery state)]
    W -. retryable .-> Q
    W -. permanent .-> F[Suppressed / failed]
```

```php
NotificationIntent::createOnce($dedupeKey, $recipientId, $type);
SendNotification::dispatch($intentId)->onQueue('notifications');
```

## 4. Failure/concurrency

Dedupe intent, not just job. Per-provider rate limit and backoff; permanent invalid address goes suppressed; retry provider timeout with same delivery key; channel failure không làm mất in-app record.

## 5. Security/scaling

Preferences/consent audited; redact PII; tenant partition; template HTML escape; separate high-priority transactional queue from campaign queue; batch fan-out with per-provider quota.

## 6. Testing

Test preference race, duplicate dispatch, provider 429/5xx, invalid recipient, template/locale version, unsubscribe during queue và webhook replay. Assert channel routing và delivery state riêng.

## 7. Monitoring

Theo dõi backlog age, attempts, provider acceptance, bounce/complaint, suppression, delivery latency và cost/channel. Alert transactional queue riêng với campaign queue.

## 8. Trade-offs

Central service thống nhất policy nhưng tăng coupling và blast radius. Per-service notification đơn giản lúc đầu nhưng dễ lệch consent, template và retry semantics.

## 9. State model và delivery contract

Intent là record nghiệp vụ cần thông báo; delivery là một lần gửi trên một channel. `intent sent` không có nghĩa email đã tới inbox: provider chỉ có thể trả accepted, sau đó webhook mới báo delivered/bounced/complaint.

```text
queued → sending → accepted → delivered
                 └→ retryable_failed → queued
                 └→ permanent_failed/suppressed
```

```php
final class SendDelivery
{
    public function handle(int $deliveryId): void
    {
        $delivery = Delivery::claim($deliveryId); // lease + attempt
        if (! $delivery || $delivery->final()) return;
        $result = $this->channels->for($delivery->channel)->send(
            key: $delivery->idempotency_key,
            payload: $this->renderer->render($delivery),
        );
        $delivery->record($result);
    }
}
```

## 10. Test oracle và vận hành

### Test oracle

| Case | Kết quả phải đúng |
|---|---|
| Domain rollback | Không có delivery orphan |
| Duplicate dispatch | Một intent/delivery logic, không gửi lặp ngoài policy |
| Provider 429/5xx | Retry bounded, giữ attempt/error code |
| Invalid recipient | Permanent failed/suppressed, không retry vô hạn |
| Unsubscribe trong queue | Không gửi channel marketing sau thời điểm unsubscribe |
| Webhook replay | Event unique, state không xử lý hai lần |

### Vận hành

Tách SLO transactional khỏi campaign. Dashboard gồm backlog age, delivery latency, retry/DLQ, provider quota, bounce/complaint, suppression và cost/channel. Alert khi backlog vượt SLA hoặc complaint/bounce tăng bất thường.

## 11. Laravel implementation

Laravel Notification là delivery abstraction, không phải workflow engine:

- Dùng notification cho channel formatting.
- Giữ `notification_intents`/`deliveries` riêng nếu cần dedupe, retry, provider status và audit.
- Queue notification sau commit.
- Tách queue transactional/campaign bằng `onQueue()`.

```php
SendNotification::dispatch($intent->id)
    ->onQueue('transactional-notifications')
    ->afterCommit();
```

Lưu ý triển khai:

- Override `via()` theo preference đã resolve server-side.
- Escape user input khi render HTML.
- `Notification::fake()` kiểm tra routing/channel.
- `Queue::assertPushed()` kiểm tra scheduling.
- Integration test adapter cho provider 429/webhook.
- Fake chứng minh dispatch, không chứng minh provider deliver.

## 12. Hardcore production cases

| Tình huống | Cách xử lý |
|---|---|
| Campaign burst lấn OTP/payment receipt | Queue/worker pool riêng, priority và quota theo channel |
| Provider 429 kéo dài | Token bucket + jitter, không retry tất cả cùng lúc |
| User unsubscribe khi job đang chờ | Re-check consent ngay trước send, không chỉ lúc fan-out |
| Template deploy giữa campaign | Pin template version trong delivery |
| Webhook delivered đến trước accepted local | State transition cho phép event hợp lệ, không lùi state |
| Notification storm do domain event loop | Dedupe key, recursion guard và metric fan-out count |

Khi burst vượt provider quota, giữ intent/delivery ở `queued` hoặc `retryable_failed`; không đánh dấu `delivered` để làm progress đẹp.

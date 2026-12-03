# Notification và channel failure

Notification có thể gửi nhiều channel; mỗi channel có quota, latency và failure
semantics khác. `via()` chọn channel, representation tạo payload, adapter xử lý
transport.

```php
final class InvoiceReady extends Notification implements ShouldQueue
{
    public function __construct(public int $invoiceId) {}

    public function via(object $notifiable): array
    {
        return $notifiable->prefersSms() ? ['mail', 'vonage'] : ['mail'];
    }
}
```

Dispatch không có nghĩa là đã gửi. Cần delivery status, provider reference,
attempt và retry classification. Preference/unsubscribe phải kiểm tra tại delivery
boundary vì user có thể đổi sau khi event tạo.

## Failure policy

| Failure | Behavior |
|---|---|
| provider 5xx/timeout | retry bounded với backoff |
| provider 4xx invalid recipient | permanent failure, không retry mù |
| duplicate worker | delivery idempotency key |
| channel down | fallback/escalation theo policy |
| template lỗi | failed/dead-letter, alert owner |

Template nên có version; retry không tự đổi nội dung. Sensitive payload không được
log raw hoặc cache tùy tiện. Test unsubscribe race, duplicate delivery, provider
failure, queue lag và privacy boundary.

## API gửi notification

\`\`\`php
$user->notify(new InvoiceReady($invoice->id));
Notification::send($users, new InvoiceReady($invoice->id));
Notification::route('mail', $email)->notify(new InvoiceReady($id));
\`\`\`

toMail, toDatabase, toArray tạo representation theo channel. databaseType giúp
ổn định type cho in-app notification; payload không nên chứa toàn bộ model.
viaQueues()/withDelay() hữu ích khi channel có queue hoặc delay khác nhau.

shouldSend() là check policy bổ sung, không thay authorization. Nếu notification
được queue, preference và recipient state nên được kiểm tra lại khi worker chạy.

## Sync vs queued

| Mode | Ưu điểm | Rủi ro |
|---|---|---|
| sync | response biết ngay lỗi | request chậm, provider làm fail API |
| queued | retry, latency thấp | eventual delivery, duplicate |
| after commit | không đọc state chưa commit | chưa phải exactly-once |

Delivery status nên phân biệt queued, sent, delivered, failed_permanent, retrying;
provider accepted không luôn đồng nghĩa user đã đọc.

## Bản chất delivery

Domain event “invoice ready” và provider delivery là hai state machine khác nhau.
Business transaction chỉ ghi event/outbox; delivery worker quyết định channel,
preference, template version và provider call. Không rollback invoice khi email
fail.

## Case: unsubscribe race

User unsubscribe sau khi event tạo nhưng trước khi worker chạy. Worker phải đọc
preference mới nhất tại delivery boundary, ghi suppression reason và không gửi.
Nếu compliance yêu cầu mạnh hơn, lưu consent version cùng delivery identity.

## Ưu/nhược điểm channel

| Channel | Mạnh | Yếu |
|---|---|---|
| mail | nội dung phong phú | provider bounce/delivery delay |
| database | in-app audit/read state | user phải mở app |
| push/SMS | nhanh | quota, privacy, cost |

Test provider adapter thật ở sandbox; fake chỉ kiểm tra application dispatch.

## Hooks, ưu nhược và best practice

Seam gồm via, toMail, toDatabase, toBroadcast, toSlack, toArray, shouldSend, withDelay, locale, routeNotificationFor* và on-demand notifications. Channel routing là transport decision; policy, consent và preference phải kiểm tra trước.

Notification hợp fan-out nhưng channel có semantics khác nhau: database có thể ghi, mail chỉ accepted, broadcast có thể mất khi reconnect. Queue sau commit, dedupe theo notification/event id, redact PII, channel-specific retry và delivery telemetry.

## Tài liệu gốc

- [Laravel notifications](https://laravel.com/docs/13.x/notifications)
- [Mail](https://laravel.com/docs/13.x/mail)
- [Notification on-demand](https://laravel.com/docs/13.x/notifications#on-demand-notifications)

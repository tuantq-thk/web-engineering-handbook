# System design: gửi email hàng loạt

## 1. Functional requirements, scope và NFR

### Functional scope

Campaign to 1M recipients with unsubscribe/preferences, template version, personalization, provider quota, retry, bounce handling and progress. Transactional mail must not starve behind campaign.

### NFR và estimation

| Thông số | Giả định | Ý nghĩa |
|---|---:|---|
| Audience | 1M recipients/campaign | Cần snapshot/batch, không loop trong request |
| Provider quota | theo provider | Worker phải throttle và backpressure |
| Delivery | eventual | Accepted, delivered, bounced là các trạng thái khác nhau |
| Consent | strong at send time | Unsubscribe mới nhất phải được kiểm tra trước send |
| Priority | transactional > campaign | OTP/receipt không bị campaign chiếm queue |

## 2. Model/API

```text
campaigns(id, owner_id, template_version, status, scheduled_at)
campaign_recipients(campaign_id, recipient_id, state, provider_id, attempts, UNIQUE(campaign_id,recipient_id))
unsubscribes(recipient_id, category, UNIQUE)
delivery_events(provider, event_id UNIQUE, recipient_id, type)
```

### Vai trò từng model

| Model | Dùng để làm gì | Invariant |
|---|---|---|
| `campaigns` | Lifecycle/pause/schedule và template snapshot | pause không mất state đã gửi |
| `campaign_recipients` | State machine từng recipient | unique campaign/recipient, lease/attempt |
| `unsubscribes` | Suppression source of truth | category-aware, check lại trước send |
| `delivery_events` | Inbox webhook provider | event ID unique, không lùi delivery state |

POST /campaigns → validate/schedule; POST /campaigns/{id}/pause; GET progress. Snapshot audience at campaign creation or define live audience explicitly.

## 3. Flow

Create campaign + snapshot recipients → partition batches → queue send jobs with provider quota → record accepted → provider webhook updates bounce/complaint/unsubscribe → reconcile progress.

```mermaid
flowchart LR
    A[Create campaign] --> S[Snapshot audience + consent]
    S --> B[Batch recipients]
    B --> Q[Campaign queue]
    Q --> W[Claim + recheck unsubscribe]
    W --> P[Provider quota/send]
    P --> H[Webhook: delivered/bounce/complaint]
    H --> R[(Recipient state)]
    W -. pause/cancel .-> Z[Stop new claims]
```

## 4. Failure/concurrency/security

Pause must stop new claims but in-flight sends may finish; claim recipient with lease; unique recipient prevents duplicate; retry same provider message key if supported. Encrypt/minimize PII, tenant isolation, unsubscribe race check immediately before send.

Separate queues/priorities, token bucket rate limit, backpressure, DLQ and campaign cancellation. Test duplicate, pause race, provider 429, bounce, unsubscribe during send and provider webhook replay.

## 5. Testing

Test duplicate recipient, pause race, provider 429, bounce/complaint, unsubscribe during send, webhook replay, invalid address và campaign resume.

## 6. Monitoring

Theo dõi accepted/delivered/bounce/complaint/unsubscribe, queue age, provider quota, claim lease expiry, suppression lag và cost per delivered mail.

## 7. Trade-offs

Provider-managed bulk rẻ và an toàn deliverability hơn nhưng ít control. Tự gửi cho nhiều quyền kiểm soát nhưng phải tự xây reputation, feedback loop, bounce handling và abuse prevention.

## 8. Interview walkthrough và send contract

Audience nên được snapshot tại thời điểm campaign được approve:

- Live query làm progress và consent thay đổi giữa các batch.
- Trước khi claim recipient, kiểm tra campaign chưa pause/cancel.
- Kiểm tra unsubscribe mới nhất ngay trước send.
- Gửi bằng message key ổn định.
- Provider timeout đưa recipient về `unknown`, không tự tạo key mới.

```php
$recipient = CampaignRecipient::claimNext($campaignId); // lease + status
if (! $recipient || $consent->suppressed($recipient->address, $category)) return;

$result = $provider->send(
    idempotencyKey: "campaign:$campaignId:recipient:{$recipient->id}",
    message: $renderer->render($recipient, $templateVersion),
);
$recipient->record($result);
```

## 9. Test oracle và vận hành

### Test oracle

- Pause race: stop claim mới; in-flight send được ghi state rõ.
- Unsubscribe ngay trước send: không gửi nếu category đã bị suppress.
- Duplicate worker: cùng recipient không tạo hai delivery ngoài provider policy.
- Provider webhook replay: event unique, progress không nhảy lùi.
- Resume: campaign tiếp tục từ recipient state, không gửi lại delivered.

### Vận hành

Tách queue transactional/campaign. Monitor queue age, claim lease expiry, accepted/delivered/bounce/complaint, quota utilization, suppression lag và cost per delivered mail.

## 10. Laravel implementation

Lưu ý Laravel:

- Không gọi `Mail::to(...)->send()` trong HTTP loop.
- Tạo campaign snapshot rồi dispatch batch/job.
- Mailable/Notification chỉ là transport.
- Recipient state, consent và provider event phải persist riêng.
- Dùng `RateLimiter`/provider-aware token bucket ở worker.
- Không `sleep()` trong web request.

```php
$mail = (new CampaignMail($campaign->template_version))
    ->onQueue('campaign-mail');
Mail::to($recipient->address)->queue($mail);
```

Đặt `tries/backoff/timeout` theo provider và thiết kế `failed()` để không đánh dấu delivered. Test `Mail::fake()` cho payload/queue, webhook signature bằng raw body, unsubscribe race bằng hai transaction và provider integration bằng contract fixture.

## 11. Hardcore production cases

| Tình huống | Cách xử lý |
|---|---|
| Campaign 1M recipient được schedule cùng giờ | Snapshot trước, partition batch, rate limit theo provider |
| Pause ngay khi worker claim | Lease/state transition: stop claim mới, in-flight ghi kết quả |
| Unsubscribe tăng đột biến | Suppression lookup nhanh/cache có invalidation; re-check trước send |
| Provider outage nhiều giờ | Circuit mở, giữ queued/unknown, không retry storm khi provider hồi phục |
| Bounce/complaint spike | Tạm dừng campaign/provider route và alert deliverability |
| Provider timeout sau send | Giữ unknown và reconcile bằng message key, không gửi message mới |

Laravel queue chỉ là scheduler side; deliverability state phải nằm ở `campaign_recipients`/delivery store để pause, resume và reconcile không phụ thuộc lịch sử job.

# System design: monitoring log và gửi Chatwork

## 1. Functional requirements, scope và NFR

### Functional scope

Collect application/system events, detect threshold/anomaly, dedupe/aggregate and send Chatwork notification. Alert path must not block request.

### NFR và estimation

| Thông số | Giả định | Ý nghĩa |
|---|---:|---|
| Ingestion | durable async | Request business không chờ Chatwork |
| Dedupe window | 5–15 phút | Cùng root cause không spam room |
| Delivery | eventual | Chatwork down vẫn giữ alert intent |
| Audit | mọi alert | Có thể truy vết vì sao gửi/không gửi |
| Backpressure | sample low severity | Ưu tiên error/security signal khi storm |

## 2. Model

```text
events(id, source, service, severity, fingerprint, occurred_at, payload_ref)
alert_rules(id, condition, window, cooldown, destination)
alert_states(fingerprint, status, count, first_seen, last_sent, version)
deliveries(alert_id, channel, status, attempts, provider_id)
```

### Vai trò từng model

| Model | Dùng để làm gì | Lưu ý |
|---|---|---|
| `events` | Input normalized từ log/agent | retention/sampling; payload không giữ secret |
| `alert_rules` | Điều kiện và destination của alert | version rule để giải thích alert |
| `alert_states` | Dedupe/cooldown/firing/resolved state | atomic version/claim chống evaluator race |
| `deliveries` | Lịch sử gửi và retry Chatwork/email | provider status/attempt/DLQ |

## 3. Flow

Agents/log pipeline → durable ingestion → normalize/redact → aggregate window → rule evaluation → alert state/cooldown → Chatwork adapter queue → delivery/retry.

```mermaid
flowchart LR
    L[App/system logs] --> I[Durable ingestion]
    I --> N[Normalize + redact]
    N --> A[Aggregate window]
    A --> E[Evaluate rule]
    E --> S[(Alert state + cooldown)]
    S --> Q[Ops queue]
    Q --> C[Chatwork adapter]
    C --> D[Delivered / retry / DLQ]
    C -. provider down .-> Q
```

```php
$fingerprint = hash('sha256', $service.'|'.$ruleId.'|'.$normalizedMessage);
if ($cooldown->allows($fingerprint)) {
    SendChatworkAlert::dispatch($alertId);
}
```

## 4. Failure/security/scaling

Chatwork down must not drop alert intent; retry with backoff/DLQ. Dedupe concurrent evaluator with atomic claim/version. Redact tokens/PII, limit payload, protect webhook/API secret, tenant/service access.

Partition ingestion by service/time, batch writes, retention/archive, backpressure and sampling low severity. Monitor ingestion lag, dropped events, evaluator lag, alert cardinality, Chatwork latency/failure and notification storm.

Test duplicate events, clock skew, Chatwork 429/5xx, evaluator crash, cooldown race, redaction and incident replay.

## 5. Testing

Test duplicate events, clock skew, Chatwork 429/5xx, evaluator crash, cooldown race, redaction leak, alert storm và incident replay.

## 6. Monitoring

Theo dõi ingestion lag, dropped/sampled events, fingerprint cardinality, evaluator lag, alert-to-delivery latency, Chatwork 429/5xx và notification storm.

## 7. Trade-offs

Threshold rule dễ giải thích và vận hành; anomaly detection phát hiện pattern mới nhưng khó tune và dễ tạo noise. Dedupe/cooldown giảm spam nhưng phải có resolve/reopen semantics để không nuốt incident thật.

## 8. Interview walkthrough và alert state

Fingerprint phải ổn định qua những log message khác nhau nhưng cùng root cause; tránh đưa raw stack trace/dynamic ID vào fingerprint. Alert có state riêng:

```text
candidate → firing → notified → cooling_down → resolved
```

Evaluator không gửi Chatwork trực tiếp. Nó chỉ atomically update `alert_states`, tạo delivery và commit; adapter gửi ở worker. Nhờ vậy Chatwork down không làm mất alert intent và có thể replay DLQ.

```php
$state = AlertState::claimWindow($fingerprint, $rule->cooldown);
if ($state->shouldNotify()) {
    $alert = Alert::createFrom($state, $event);
    SendChatworkAlert::dispatch($alert->id)->afterCommit();
}
```

## 9. Test oracle và monitoring

### Test oracle

Duplicate evaluator không tạo hai alert trong cooldown; event out-of-order không lùi state; clock skew không bỏ qua alert hợp lệ; Chatwork 429 tôn trọng retry-after; DLQ replay không spam lại ngoài policy; redaction không để lộ token/PII.

### Monitoring

Theo dõi ingestion lag, dropped/sampled events, unique fingerprint cardinality, evaluator lag, alert-to-delivery latency, Chatwork 429/5xx và notification storm. Alert pipeline phải có kênh out-of-band để tự báo khi chính nó hỏng.

## 10. Laravel implementation

Dùng `Log::channel()`/Monolog processor để enrich `request_id`, service, tenant và severity; redact secret trước khi serialize. Không gửi Chatwork trong logging request path. Ghi `alert_states` bằng atomic update/transaction rồi dispatch job.

```php
SendChatworkAlert::dispatch($alert->id)
    ->onQueue('ops-alerts')
    ->afterCommit();
```

Lưu ý Laravel:

- `Http::retry()` phải bounded và tôn trọng `Retry-After`.
- Không retry vô hạn.
- `Http::fakeSequence()` test 429/500/200.
- `Queue::fake()` test dispatch.
- Clock fake test fingerprint/cooldown.
- Circuit breaker/bulkhead ngăn alert storm chiếm business worker.

## 11. Hardcore production cases

| Tình huống | Cách xử lý |
|---|---|
| Log storm 100k event/s | Sampling low severity, aggregate counter, backpressure ingestion |
| Một lỗi tạo hàng nghìn fingerprint | Normalize dynamic ID/stack trace trước hash |
| Chatwork 429/outage | Durable delivery, `Retry-After`, DLQ và fallback channel |
| Clock skew giữa services | Dùng receive time/window tolerance, không tin một timestamp tuyệt đối |
| Evaluator chạy hai bản | Atomic claim/version/cooldown; không duplicate delivery |
| Alert pipeline bị hỏng | Out-of-band health alert và synthetic test message |

Không gửi trực tiếp trong Monolog request processor. Alert pipeline phải chịu được Chatwork hỏng mà không làm business request hỏng theo.

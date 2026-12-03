# System design: hệ thống thanh toán

## 0. Interview brief

Xây payment orchestration cho card/wallet/bank provider: authorize/capture/refund, webhook, retry, reconciliation và ledger/audit. Provider là external authority cho payment result nhưng application sở hữu order entitlement.

## 1. Functional requirements

- Tạo payment intent với idempotency key.
- Không charge hai lần khi client/worker retry.
- Hỗ trợ async 3DS/webhook và ambiguous timeout.
- Refund một phần/toàn phần theo policy.
- Reconcile provider vs local và audit immutable.

## 2. Non-functional requirements và estimation

| Thông số | Giả định | Ý nghĩa |
|---|---:|---|
| Payment volume | 10k/day | Số payment intent/operation cần lưu và reconcile |
| Peak throughput | 50 TPS | Số operation cao nhất mỗi giây, dùng để sizing app/provider quota |
| API latency | p95 < 400ms | Thời gian tạo/confirm local intent; không hứa provider async hoàn tất trong request |
| RPO | gần 0 | Không mất payment intent/ledger khi app hoặc worker chết |
| Audit retention | 7 năm | Không update/delete lịch sử ledger tùy tiện |
| Priority | correctness > availability > latency | Có thể trả `unknown/pending` thay vì trả sai `failed` |

### Tính nhanh

- `50 TPS`: số payment operation cao nhất mỗi giây, dùng để sizing worker/provider quota.
- `50 × 86,400 = 4.32M operations/day`: **upper bound**, chỉ đúng nếu peak kéo dài cả ngày.
- `average TPS × 86,400`: volume thực tế hơn để sizing storage và reconciliation.
- Audit 7 năm: cần retention/partition/archive, không giữ toàn bộ ledger ở hot table mãi.

Payment storage thường nhỏ hơn order storage nhưng yêu cầu backup, audit và reconciliation nghiêm ngặt hơn.

## 3. Data model

```text
payment_intents(id, order_id, operation_id UNIQUE, amount, currency, status, version, provider, provider_ref, expires_at)
payment_attempts(id, intent_id, attempt_no, request_id, status, error_code, created_at)
refunds(id, intent_id, operation_id UNIQUE, amount, status)
provider_events(provider, event_id UNIQUE, raw_hash, received_at, processed_at)
ledger_entries(id, payment_id, type, amount, currency, idempotency_key UNIQUE)
```

### Vai trò từng model

| Model | Dùng để làm gì | Invariant cần giữ |
|---|---|---|
| `payment_intents` | Ý định thanh toán và lifecycle | amount/currency bất biến; transition hợp lệ |
| `payment_attempts` | Mỗi lần gọi provider, kể cả timeout/unknown | attempt/request ID để trace và reconcile |
| `refunds` | Theo dõi refund partial/full riêng | tổng refund không vượt captured amount |
| `provider_events` | Inbox chống xử lý webhook trùng | `(provider,event_id)` unique; giữ raw hash |
| `ledger_entries` | Sổ append-only cho money movement | không update lịch sử; debit/credit cân bằng |

Ledger entries append-only; không sửa amount/status lịch sử bằng update mù.

## 4. API

```text
POST /payment-intents       Idempotency-Key
POST /payment-intents/{id}/confirm
POST /payments/{id}/refund
POST /webhooks/{provider}
GET  /payments/{id}
```

Client nhận `pending/requires_action/succeeded/failed/unknown`; không map mọi timeout thành failed.

## 5. Flow

Flow được chia thành các boundary rõ ràng:

1. Persist payment intent + order reference rồi commit.
2. Gọi provider bằng operation key ổn định.
3. Nếu cần, trả redirect/3DS action cho client.
4. Webhook verify raw body, ghi inbox event và transition state trong transaction.
5. Ghi ledger/outbox sau khi state hợp lệ.
6. Reconciliation quét `pending/unknown` và so với provider.

```mermaid
sequenceDiagram
    participant C as Client
    participant A as Laravel API
    participant P as Provider
    participant W as Webhook
    participant R as Reconcile job
    C->>A: create/confirm intent
    A->>A: persist processing + operation key
    A->>P: capture(idempotency key)
    P-->>A: success / timeout / requires_action
    P->>W: webhook(event_id)
    W->>W: verify + inbox unique
    W->>A: transition + ledger + outbox
    R->>P: lookup unknown
    P-->>R: authoritative status
    R->>A: apply idempotent result
```

## 6. Failure/concurrency

- Unique operation ID + provider idempotency key.
- Optimistic version/state machine chặn `refunded → paid`.
- Lock theo intent khi reconcile/refund; lock không thay unique ledger key.
- Timeout sau provider commit = lookup/reconcile.
- Webhook out-of-order dùng provider event timestamp/version nhưng không tin timestamp để lùi state.

## 7. Security

Không lưu PAN/CVV nếu không cần; tokenize/provider hosted fields; redact logs; verify signature/timestamp/replay; auth refund theo role/tenant; rate-limit confirm/refund; secret rotation.

## 8. Code skeleton

```php
$intent = $payments->claim($operationId, $amount);
if ($intent->isFinal()) return $intent;
$result = $provider->capture($intent->providerKey(), $intent->amount);
return $payments->applyProviderResult($intent->id, $result);
```

## 9. Testing

- Duplicate HTTP/webhook và webhook out-of-order.
- Timeout trước/sau provider commit, 3DS, partial refund.
- Provider 429/5xx, ledger uniqueness, reconciliation mismatch.
- Ledger không âm, không ghi hai lần cùng operation và không lùi state.

## 10. Monitoring

Theo dõi `unknown_age`, webhook lag, mismatch amount, duplicate conflict, provider latency, refund SLA và reconciliation success rate. Alert theo amount/count mismatch, không chỉ theo request failure.

## 11. Trade-offs

Một provider adapter đơn giản hơn multi-provider routing. Ledger/outbox tăng code và storage nhưng cần cho audit/correctness; active-active payment tăng availability nhưng làm reconciliation và idempotency phức tạp hơn.

## 12. State machine và boundary với provider

```text
created → requires_action → processing → succeeded
                         └→ failed
succeeded → refund_pending → partially_refunded → refunded
```

Application không được suy diễn `timeout = failed`:

- Timeout chỉ nói rằng **không biết** provider đã làm gì.
- `unknown` phải có reconciliation bằng provider reference, webhook hoặc API lookup.
- `authorize`, `capture`, `refund` có operation key riêng.
- Không dùng lại key của create intent cho operation khác.

```php
final class CapturePayment
{
    public function handle(string $intentId, string $operationId): PaymentIntent
    {
        $intent = $this->repo->lockForUpdate($intentId);
        $attempt = $this->attempts->claim($intent, $operationId);
        if ($attempt->hasFinalResult()) return $attempt->result();

        $result = $this->provider->capture(
            idempotencyKey: $operationId,
            amount: $intent->amount,
            currency: $intent->currency,
        );
        return $this->transition->apply($intent, $result); // transaction + ledger + outbox
    }
}
```

## 13. Reconciliation và test oracle

Reconciliation thực hiện theo các bước:

1. Lấy danh sách `processing/unknown` quá SLA.
2. Lookup provider theo reference/idempotency key.
3. Ghi kết quả như event mới và apply state transition hợp lệ.
4. Alert khi amount/status không khớp.
5. Không sửa thẳng lịch sử ledger hoặc event cũ.

Test timeout trước request, timeout sau provider commit, duplicate webhook, webhook out-of-order, partial refund vượt amount, signature replay và credential rotation.

## 14. Monitoring chi tiết

Theo dõi các nhóm metric:

- Correctness: `ledger_imbalance`, amount mismatch, reconciliation mismatch.
- Latency: provider latency, webhook-to-local latency, refund SLA.
- Reliability: `unknown_age`, provider 429/5xx, webhook lag.
- Isolation: queue age theo provider/method.

Một provider chậm không nên làm nghẽn queue của provider khác.

## 15. Áp dụng vào Laravel

Tách `PaymentGateway` interface khỏi use case:

- Adapter Stripe/VNPay/PayPal chỉ chuyển đổi request/response.
- Webhook dùng route riêng.
- Đọc raw body để verify signature trước khi parse JSON.
- Lưu inbox event với unique `(provider, event_id)`.
- Dispatch xử lý sau commit.

```php
public function webhook(Request $request, string $provider): Response
{
    $event = $this->gateways->for($provider)->verifyWebhook(
        $request->getContent(), $request->headers->all()
    );
    ProviderEvent::firstOrCreate(
        ['provider' => $provider, 'event_id' => $event->id],
        ['payload' => $event->payload]
    );
    ProcessProviderEvent::dispatch($provider, $event->id)->afterCommit();
    return response()->noContent();
}
```

Lưu ý Laravel:

- Không gọi provider trong `DB::transaction()` lâu hơn cần thiết.
- Persist `processing/unknown` trước nếu provider call nằm ngoài transaction.
- Dùng provider idempotency key cố định.
- Apply result bằng transaction/state guard.
- Dùng `Http::fake()` để kiểm tra key/timeout; không gọi sandbox trong unit test.

## 16. Hardcore production cases

| Tình huống | Quyết định | Laravel implementation |
|---|---|---|
| Provider timeout sau capture | `unknown`, lookup/webhook/reconcile; không tạo key mới | job reconcile có deadline, provider key bất biến |
| Webhook burst 10k/s | ACK nhanh sau verify/inbox, xử lý async | route verify + unique inbox, dispatch queue |
| Webhook đến trước API response | Event hợp lệ, transition idempotent | state machine + version/lock |
| Refund double-click | Một operation/refund record duy nhất | unique index + `lockForUpdate()` |
| Ledger mismatch | Freeze entitlement và mở incident | reconciliation command retry-safe + amount alert |
| Credential bị rotate | Fail closed, alert, không retry vô hạn | secret rotation runbook + adapter health check |

Tách queue theo provider hoặc payment method để một provider chậm không giữ toàn bộ pipeline. Job retry không được tạo side effect mới khi chưa có authoritative result.

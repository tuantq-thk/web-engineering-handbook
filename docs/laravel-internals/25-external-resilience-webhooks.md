# External resilience và webhook protocol

## Downstream luôn có trạng thái mơ hồ

HTTP client/payment/mail/storage có timeout, 429, 5xx, partial success và rate
limit. Retry request không đồng nghĩa retry side effect an toàn.

```text
deadline → classify → retry transient/idempotent
         → backoff+jitter → record attempt
         → reconcile ambiguous result
```

Timeout connect/total, payload cap, correlation id, authentication rotation và
provider budget phải là một contract, không phải default ngầm.

## Retry decision

| Result | Retry | Điều kiện |
|---|---|---|
| timeout trước provider commit | có thể | deadline + idempotency |
| 429 | theo Retry-After | quota/budget còn |
| 5xx | bounded | không retry storm |
| timeout sau side effect | reconcile trước | provider key/reference |
| signature/auth sai | không | quarantine/alert |

Circuit breaker bảo vệ capacity; không tự quyết định business state. Fallback phải
nói rõ pending/unknown/stale nào được phép hiển thị.

## API tối giản và budget retry

```php
$response = Http::connectTimeout(2)
    ->timeout(8)
    ->retry([100, 250, 500], throw: false)
    ->withHeaders(['Idempotency-Key' => $operationId])
    ->post($url, $payload);
```

`retry` của HTTP client chỉ là cơ chế gọi lại; nó không biết request có idempotent
hay response đã commit side effect chưa. Tổng ngân sách phải bao gồm connect time,
read time, backoff và số lần gọi. Nếu còn nhiều downstream trong một request, mỗi
client không được tự dùng toàn bộ timeout của request cha.

## Webhook

1. Verify signature trên raw bytes.
2. Kiểm tra timestamp/replay window.
3. Insert inbox/provider event id unique.
4. ACK nhanh sau khi intent durable.
5. Process state transition async.
6. Reconcile khi event mất, trễ hoặc sai thứ tự.

Không gọi webhook body đã parse lại để verify nếu provider ký raw payload. Inbox
dedupe không thay state machine; event `paid` không được tự lùi từ `refunded`.

## Case: payment timeout

Provider capture thành công nhưng app timeout. State local là `unknown/pending`,
reconciliation query theo idempotency key/reference; tuyệt đối không tạo charge mới
chỉ vì client retry.

## Verification và tips

- Fake timeout trước response, `429` có `Retry-After`, `500`, malformed JSON và
  timeout sau commit; assert số lần gọi và trạng thái cuối.
- Webhook test phải ký đúng raw body, gửi duplicate/out-of-order event và replay
  ngoài cửa sổ thời gian.
- Đưa `provider_request_id`, idempotency key, attempt và latency vào structured log;
  không log secret/header nhạy cảm.

## Hooks, ưu nhược và best practice

HTTP client có timeout, retry, backoff, pool, fake và response hooks; webhook có raw-body signature, timestamp, inbox, ACK và reconciliation. Retry chỉ an toàn khi side effect có idempotency key hoặc provider query được trạng thái.

Resilience tăng availability nhưng có thể kéo dài latency và tạo retry storm. Phân bổ deadline tổng, retry budget, circuit/bulkhead, provider request id và trạng thái pending/unknown; test timeout trước/sau commit, 429, duplicate và out-of-order.

## Tham khảo chuẩn

- [Laravel HTTP client](https://laravel.com/docs/13.x/http-client)
- [Laravel queues](https://laravel.com/docs/13.x/queues)
- [Laravel events](https://laravel.com/docs/13.x/events)

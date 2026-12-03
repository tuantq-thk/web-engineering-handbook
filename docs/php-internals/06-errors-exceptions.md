# PHP errors, Throwable và exception boundary

## Bản chất

`Throwable` gồm `Exception` và `Error`; không phải mọi lỗi đều recoverable. Type
error, parse error, out-of-memory và engine error cần policy riêng. `set_error_handler`
có thể chuyển một số PHP error thành ErrorException nhưng không nên nuốt lỗi.

```php
try {
    $result = $gateway->capture($payment);
} catch (TransientProviderException $e) {
    throw $e; // caller/queue retry policy
} catch (PaymentDeclined $e) {
    return Declined::from($e);
}
```

## Hooks và best practice

`set_exception_handler`, `register_shutdown_function`, error handler, `finally` và
PSR-3 logging là observability hooks. Handler cuối process không thể rollback side
effect; `finally` phải tránh throw che exception gốc. Phân loại expected/domain/
infrastructure, giữ previous exception, redact context và map response ở boundary.

Retry exception chỉ khi lỗi transient + operation idempotent + deadline còn đủ.
Validation/authorization không retry; permanent provider error nên fail fast/quarantine.

## Verification

Test HTTP JSON/HTML, CLI exit code, queue failed job, malformed input, timeout,
logging redaction và shutdown path. Đừng assert chỉ message text; dùng exception class,
error code và stable response contract.

## Phân loại và mapping

| Loại | Ví dụ | Hành động |
|---|---|---|
| Input/validation | malformed field | trả lỗi contract, không retry |
| Domain | state transition invalid | báo conflict/business error |
| Transient infrastructure | timeout/deadlock | retry bounded nếu idempotent |
| Permanent infrastructure | auth/schema mismatch | fail/quarantine/alert |
| Programmer/engine | TypeError/parse | fix code, không nuốt |

Không catch `Throwable` ở boundary thấp rồi trả `null`; điều đó biến bug thành dữ
liệu sai. Nếu wrap exception, giữ previous exception và stable error code; log context
được redact.

## Case

Payment timeout là ambiguous chứ không mặc định failed: giữ pending, query provider
bằng idempotency key, rồi transition state. HTTP 500 và queue retry phải dùng cùng
business classification, không retry theo status code mù.

## Sample: exception taxonomy

```php
final class InvalidOrderTransition extends DomainException
{
    public function __construct(
        public readonly string $from,
        public readonly string $to,
    ) {
        parent::__construct("Cannot move {$from} to {$to}");
    }
}

try {
    $order->transitionTo(OrderStatus::Paid);
} catch (InvalidOrderTransition $e) {
    // map thành 409 ở HTTP boundary; không retry
    throw $e;
}
```

Domain exception giữ business meaning; controller/handler map nó thành transport
contract. Không trả exception message raw nếu có PII/internal detail.

## Case business: payment ambiguous

Timeout sau khi provider nhận request không phải `PaymentFailed`. State local nên
`pending/unknown`; reconciliation bằng provider reference/idempotency key. Chỉ retry
khi biết provider chưa commit hoặc request idempotent.

## Tips/tricks

- `finally` không được throw che exception gốc; log previous chain đầy đủ nhưng redact.
- Catch exception ở nơi có thể quyết định recovery; không catch ở repository để trả null.
- `Error`/TypeError thường là programmer defect, không retry như network timeout.
- Stable error code + correlation ID tốt hơn assert message string.
- Liên quan: [serialization](09-serialization-security.md), [testing](12-testing-debugging.md).

## Tài liệu gốc

- [PHP errors](https://www.php.net/manual/en/language.errors.php)
- [PHP exceptions](https://www.php.net/manual/en/language.exceptions.php)
- [PHP Throwable](https://www.php.net/manual/en/class.throwable.php)

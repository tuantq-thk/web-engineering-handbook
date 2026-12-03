# Exception, error boundary và retry policy

## Bản chất

Exception là control flow của failure, không phải message cho user. Mỗi boundary
phải phân loại lỗi:

```text
input invalid → validation response
not authenticated → 401
not authorized → 403/404 policy
resource missing → 404
business conflict → 409
dependency transient → retry/503
programmer bug → report/500
```

## HTTP boundary

Application exception handler biến exception thành response phù hợp content type.
Không trả stack trace/secret cho client; log đủ context ở server.

```php
throw ValidationException::withMessages(['email' => 'Already used.']);
abort(404);
throw new DomainConflict('Order is already paid.');
```

Domain exception nên mang code/safe metadata; controller/resource map nó sang error
contract, không expose raw provider exception.

## Queue boundary

Queue cần phân biệt exception retryable và permanent:

| Exception | Behavior |
|---|---|
| timeout/network | retry bounded |
| provider 5xx | retry/backoff |
| invalid payload | fail, alert/repair |
| authorization revoked | policy-specific stop |
| unique conflict | dedupe hoặc mark handled |
| programmer bug | failed job + report |

Đừng retry mọi `Throwable`; retry bug code có thể tạo retry storm. `failed()` là
nơi audit/notify failure, không phải rollback external side effect.

## Report và render

Report error cần request/job id, actor/tenant scope, domain id, release version,
provider status và safe metadata. Render response cần ổn định `code`, `message`,
`details`, `request_id`; message người dùng không nên là exception text tùy ý.

## Case: payment timeout

HTTP request không nên trả “payment failed” nếu provider timeout chưa biết trạng
thái. Trả trạng thái pending/unknown, enqueue reconciliation, log provider request
id và cho client polling/webhook cập nhật. Đây là error classification chứ không chỉ
là catch exception.

## Tips

- `report()` khác `render()`: một cái ghi nhận, một cái tạo response.
- Không log token, password, raw payment payload hoặc full prompt.
- Gắn release/version để phân biệt regression sau deploy.
- Error response 500 không chứng minh transaction đã rollback nếu exception bị nuốt.
- Test cả JSON, HTML, CLI và queue failure path.

## Hooks, ưu nhược và best practice

Exception boundary gồm report, render, shouldReport, context, log level, throttling, dontReport, validation/authorization rendering và queue failed job. report là observability; render là response contract; không dùng một lớp thay lớp kia.

Centralized handler nhất quán nhưng dễ che lỗi nếu fallback quá rộng. Phân loại expected/domain/infrastructure failure, giữ request id, redact context, không retry authorization/validation, và test JSON/HTML/CLI/queue riêng.

## Tài liệu gốc

- [Laravel errors](https://laravel.com/docs/13.x/errors)
- [Laravel validation errors](https://laravel.com/docs/13.x/validation)
- [Laravel HTTP responses](https://laravel.com/docs/13.x/responses)
- [Laravel queues](https://laravel.com/docs/13.x/queues)

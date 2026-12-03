# Request lifecycle

## Flow

```text
public/index.php
 → bootstrap application
 → register/boot providers
 → HTTP middleware pipeline
 → router
 → route model binding
 → FormRequest authorize/validate
 → controller/use case
 → response middleware
```

Middleware dạng onion: phần trước `$next()` chạy khi request đi vào; phần sau
chạy khi response quay ra.

## Vì sao thứ tự quan trọng?

- `auth` phải chạy trước code cần current user.
- tenant context phải có trước query scope.
- throttle phải đặt ở boundary muốn giới hạn.
- binding/query không nên chạy trước khi biết actor có thể access resource.

```php
public function handle(Request $request, Closure $next): Response
{
    $started = hrtime(true);
    $response = $next($request);
    $response->headers->set('X-Request-Time', (string) (hrtime(true) - $started));
    return $response;
}
```

## Failure boundary

| Symptom | Nơi kiểm tra |
|---|---|
| 404 bất ngờ | route match/binding/soft delete |
| 403 | middleware, Form Request, policy |
| response đúng nhưng side effect mất | after-response/queue dispatch |
| request chậm | middleware query, binding, N+1, external call |

## Tips

- Middleware nên xử lý cross-cutting concern, không ôm business transition.
- Sau response không có nghĩa side effect durable; dùng queue/outbox nếu quan trọng.
- Gắn request id ngay đầu pipeline để trace mọi log/job con.
- Test cả thứ tự middleware và behavior khi dependency fail.

## API phổ biến trên request/response

```php
$user = $request->user();
$id = $request->header('X-Request-Id');
$value = $request->input('filter.status');
$response = response()->json(['data' => $data], 201);
abort_unless($user, 401);
return to_route('orders.show', ['order' => $order]);
```

`input()` đọc cả query/body theo input bag; dùng `query()` khi chỉ chấp nhận query
string và Form Request khi cần validation. `abort_if`/`abort_unless` phù hợp cho
boundary đơn giản, không thay thế policy cho rule phức tạp.

## Case: request timeout nhưng write đã commit

Client có thể nhận timeout dù controller đã commit. Retry phải dùng idempotency key;
không được suy ra “timeout = chưa tạo”. Nếu side effect cần chạy sau response,
`dispatchAfterResponse()` chỉ phù hợp việc không quan trọng; email/payment nên
dùng queue bền vững và audit.

## So sánh response path

| Cách | Khi dùng | Lưu ý |
|---|---|---|
| `response()->json()` | API payload nhỏ/rõ | tự định nghĩa error contract |
| API Resource | serialize model có kiểm soát | tránh lazy load trong resource |
| redirect/to_route | web form | flash/session và idempotency vẫn cần |
| streamed response | file lớn | không giữ toàn bộ output trong memory |

## Flow nội bộ cần nhớ

Bootstrapping và request execution không phải một transaction duy nhất. Provider
có thể load lúc application tạo; middleware có thể reject trước controller;
response có thể tạo thành công nhưng queue dispatch vẫn fail sau đó. Vì vậy HTTP
status 200 chỉ chứng minh response path, không chứng minh side effect path.

## Ưu và nhược điểm của middleware pipeline

| Ưu điểm | Nhược điểm |
|---|---|
| cross-cutting concern nhất quán | thứ tự sai tạo bug khó thấy |
| group theo route | query/logic nặng ảnh hưởng mọi request |
| short-circuit sớm | không áp dụng cho queue/CLI |

## Case: request tạo order

Auth xác định user, throttle chống abuse, binding resolve resource, Form Request
authorize, use case mở transaction, commit, rồi outbox/queue. Nếu đặt payment call
trước transaction, retry và rollback sẽ khó chứng minh.

## Evidence

Test unauthenticated → 401, tenant khác → 403/404 theo contract, input sai → 422,
business conflict → 409, success → state + side effect. Gắn request id để nối HTTP
request với job và provider call.

## Hooks, ưu nhược và best practice

Phân biệt bootstrapper trước request, middleware trước/sau next, terminate sau response, exception render/report và queue dispatch sau commit. terminate phù hợp telemetry nhẹ; không dùng cho payment, persistence hoặc việc cần retry.

Lifecycle trace mạnh cho diagnosis nhưng tracing toàn bộ request/payload làm tăng cost và PII risk. Gắn correlation id, route name, status, duration và exception class; redact body/token; kiểm chứng bằng feature test và log assertion.

## Tài liệu gốc

- [Laravel lifecycle](https://laravel.com/docs/13.x/lifecycle)
- [Laravel middleware](https://laravel.com/docs/13.x/middleware)
- [Laravel responses](https://laravel.com/docs/13.x/responses)
- [Laravel HTTP tests](https://laravel.com/docs/13.x/http-tests)

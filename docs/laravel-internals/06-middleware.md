# Middleware pipeline

Middleware bao quanh request như onion. Code trước `$next()` xử lý inbound; code
sau `$next()` xử lý response.

```php
public function handle(Request $request, Closure $next): Response
{
    $this->assertTenantIsActive($request);
    $response = $next($request);
    $response->headers->set('X-Tenant', $request->attributes->get('tenant')->id);
    return $response;
}
```

## Đặt boundary đúng

- Authentication xác định actor.
- Tenant middleware resolve scope từ server-side identity.
- Authorization policy quyết định actor được làm gì trên resource.
- Rate limit giới hạn abuse ở boundary phù hợp.
- Use case bảo vệ state transition, kể cả khi command chạy từ queue/CLI.

Middleware không nên là nơi duy nhất bảo vệ business rule vì queue/console có thể
không đi qua HTTP pipeline.

## Bẫy và test

- Middleware query trên mọi route làm latency tăng âm thầm.
- Header tenant từ client không phải authorization.
- Response mutation phải giữ status/body contract.
- Test thứ tự auth → tenant → policy và behavior khi dependency down.

## Middleware API hay dùng

```php
Route::middleware(['auth', 'throttle:api'])->group(function () {
    Route::get('/orders/{order}', ShowOrderController::class)
        ->middleware('can:view,order');
});
```

Middleware có parameter (`throttle:api`), alias, group và priority. Các middleware
thường gặp: `auth`, `guest`, `signed`, `verified`, `can`, `throttle`, `substituteBindings`.
`withoutMiddleware()` trong test chỉ bỏ middleware đã khai báo ở route/group; đừng
vô tình dùng nó để bỏ authorization rồi kết luận endpoint an toàn.

## `terminate()` và after-response

Middleware có `terminate()` phù hợp việc cleanup/telemetry không cần giữ response,
nhưng không phải durable queue. Nếu audit hoặc payment bắt buộc phải tồn tại,
ghi DB/outbox trước khi response thành công.

## So sánh middleware và policy

| Middleware | Policy/Gate |
|---|---|
| request-wide/cross-cutting | resource/action-specific |
| auth, rate limit, tenant context | `view`, `update`, `delete` |
| chạy trước route/action | gắn với domain authorization |
| không thay thế queue/CLI boundary | nên được gọi trong use case quan trọng |

## Flow parameter và short-circuit

throttle:api truyền parameter vào middleware; middleware có thể trả response ngay
hoặc gọi next. Nếu không gọi next, route/action không chạy. Đây là lý do condition
sai trong middleware có thể làm mất endpoint dù controller không lỗi.

## Case: tenant context

Middleware resolve tenant từ host/identity, kiểm tra membership rồi gắn context.
Query/use case vẫn phải nhận scope rõ hoặc dùng repository có tenant predicate;
đừng chỉ dựa vào một global variable. Queue payload chứa tenant id và worker
re-check membership khi chạy.

## Verification

Đo middleware latency, query count và rejection rate. Test route group, parameter,
preflight/CORS, unauthenticated request, inactive tenant và response header. Khi
test business use case, gọi trực tiếp use case để chứng minh rule không phụ thuộc
HTTP middleware.

## Registry và thứ tự

Phân biệt global middleware, route middleware, group middleware và alias. Global
middleware chạy rộng nhất; route/group middleware chỉ áp dụng theo route contract.
Middleware priority có thể cần khi binding/auth/tenant phụ thuộc thứ tự; nếu thứ tự
không rõ, log pipeline hoặc viết feature test thay vì đoán.

Rate limiter definition nên có key ổn định theo actor/tenant/IP và response
Retry-After. auth, can, throttle, signed, verified là boundary phổ biến nhưng
không thay validation/use case.

## HTTP-only boundary

Middleware không tự chạy khi job/command gọi use case trực tiếp. Nếu tenant scope
chỉ được set trong middleware, job sẽ mất scope. Truyền tenant id trong job payload,
re-check authorization/state tại worker và đặt predicate tenant trong repository/
database query.

## Hooks, ưu nhược và best practice

Middleware có seam global/group/alias/route, handle, terminate, priority, rate limiter và parameter. Trước next thường làm auth/normalization/budget; sau next làm header/metrics; luôn return response đúng nhánh.

Middleware hợp cross-cutting concern nhưng không phải domain policy duy nhất và không nên chứa transaction kéo dài. Đặt thứ tự explicit, test short circuit/unwind exception, kiểm tra duplicate registration và giới hạn context truyền qua request.

## Tài liệu gốc

- [Laravel middleware](https://laravel.com/docs/13.x/middleware)
- [Laravel authentication](https://laravel.com/docs/13.x/authentication)
- [Laravel rate limiting](https://laravel.com/docs/13.x/routing#rate-limiting)

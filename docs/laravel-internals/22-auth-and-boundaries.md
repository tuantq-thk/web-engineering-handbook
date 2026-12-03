# Authentication, authorization và trust boundary

## Authentication không phải authorization

```text
credentials → authenticate principal → resolve tenant/resource
             → authorize action → execute use case → serialize allowed fields
```

Guard/session/token trả lời principal là ai. Policy/Gate trả lời principal được
làm gì trên resource nào. `auth()->check()` không chứng minh user được sửa order.

## Chọn primitive

| Context | Primitive | Rủi ro cần kiểm soát |
|---|---|---|
| Web browser | session cookie | CSRF, rotation, logout |
| First-party SPA | Sanctum cookie | CORS, stateful domain, CSRF |
| Mobile/personal token | Sanctum PAT | ability, expiry, revoke |
| Third-party delegated access | Passport/OAuth | redirect state, scope, consent |

Không nhận `user_id`, `tenant_id` hoặc role từ body làm source of truth. Resolve
chúng từ credential/membership server-side.

## API và flow

```php
$this->middleware('auth:sanctum');
$this->authorize('update', $order);
Gate::authorize('view', $order);
```

Authorization cần test owner, non-owner, tenant khác, disabled principal, token
expired/revoked và resource không tồn tại. Scoped lookup trước policy giúp giảm
IDOR/enumeration; policy không nên chạy trên resource đã load sai tenant.

## Flow nội bộ và giới hạn abstraction

Guard/provider khôi phục principal từ request; middleware có thể chặn request sớm,
nhưng policy vẫn phải được gọi tại use-case boundary nếu use-case có nhiều caller.
`Gate::authorize()` ném authorization exception để exception handler chuyển thành
HTTP response; nó không tự thêm tenant scope vào query và cũng không khóa row.

```php
$order = $tenant->orders()->whereKey($id)->firstOrFail();
Gate::authorize('update', $order);
$updateOrder->handle($order, $input);
```

Đây là ba lớp khác nhau: membership/tenant scope chọn đúng aggregate, policy kiểm
tra actor-action, use case bảo vệ domain invariant. Gộp cả ba vào controller hoặc
chỉ dựa vào `auth()->check()` tạo ra khoảng trống dễ bị IDOR.

## Response boundary

Model có field không đồng nghĩa response được phép serialize field đó. Resource
allowlist theo actor/resource policy; không dựa riêng vào `$hidden` để bảo vệ PII.
Audit action nhạy cảm với actor, target, reason và correlation id.

## Case: PATCH order

User tenant A gửi `tenant_id=B` và order id của tenant B. Đúng: scoped lookup không
thấy resource hoặc trả contract 404/403 thống nhất, không mutation, không leak
metadata. Gọi use case trực tiếp để chứng minh middleware không phải lớp duy nhất.

## Verification và tips

- Test matrix phải tách `401` (chưa có principal), `403` (đã có nhưng không được
  phép), `404` (không tìm thấy trong scope) và validation `422`.
- Không đưa raw token, password, recovery code hoặc toàn bộ model vào audit log.
- Test policy bằng actor/resource thật; test middleware bằng HTTP feature test; test
  resource bằng JSON contract. Mỗi loại chứng minh một boundary khác nhau.

## Hooks, ưu nhược và best practice

Seam chính là guard/provider, auth middleware, Gate/Policy, scoped binding, Form Request authorize, Resource serialization và audit context. Middleware chặn sớm; policy kiểm tra actor-action; tenant scope chọn aggregate; không để một hook thay ba lớp.

Session/cookie, Sanctum và Passport giải quyết client khác nhau. Chọn đúng primitive giúp giảm complexity nhưng vẫn phải test rotation, expiry, revoke, CSRF, scope/ability, tenant mismatch và 401/403/404 contract.

## Deep dive: principal, guard và authorization flow

Guard/provider xác định principal từ session/token; middleware reject sớm; Gate/Policy nhận actor + model để quyết định action. Token ability không thay policy/resource scope. Logout/revoke/disable cần semantics rõ với token đã phát hành.

Session có CSRF/rotation; Sanctum SPA dùng cookie/stateful domain; PAT cần expiry/ability/revoke; Passport/OAuth cần redirect state, scope, consent và key rotation. Authorization phải phủ HTTP, job, command, export, broadcast và download; 401/403/404 là public contract.

## Tham khảo chuẩn

- [Laravel authentication](https://laravel.com/docs/13.x/authentication)
- [Laravel authorization](https://laravel.com/docs/13.x/authorization)
- [Laravel Sanctum](https://laravel.com/docs/13.x/sanctum)
- [Laravel Passport](https://laravel.com/docs/13.x/passport)

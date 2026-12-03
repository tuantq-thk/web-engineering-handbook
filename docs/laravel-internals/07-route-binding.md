# Route model binding

Implicit binding map route parameter vào type-hinted model:

```php
Route::get('/orders/{order}', ShowOrderController::class);

public function __invoke(Order $order): Response
{
    $this->authorize('view', $order);
    return response()->json($order);
}
```

Binding resolve model/404; nó không tự authorize. Model tồn tại không có nghĩa
actor được xem model đó.

## Custom và nested key

```php
Route::get('/users/{user:slug}', ShowUserController::class);
```

Scoped nested binding giúp child thuộc parent, nhưng vẫn phải test tenant scope.
Explicit binding phù hợp khi lookup cần rule riêng; resolver không nên có business
side effect hoặc network call.

## Checklist

- 404 hay 403 có đúng contract và không leak resource existence không?
- Lookup có index và tenant scope không?
- Soft-deleted model có cần opt-in không?
- ID tuần tự có làm enumeration dễ hơn không?
- Policy chạy trước khi load relationship/serialize không?

## API route thường dùng

```php
Route::get('/posts/{post}', ShowPost::class)
    ->scopeBindings()
    ->missing(fn () => to_route('posts.index'));

Route::get('/users/{user}/posts/{post}', ShowPost::class)
    ->scopeBindings();

Route::get('/orders/{order}', ShowOrder::class)
    ->withTrashed();
```

`whereUuid`, `whereUlid`, `whereNumber` giới hạn input ở route trước khi query.
`withTrashed` là quyết định domain, không chỉ là cách né 404. `missing` thay đổi
UX khi resource không resolve nhưng không nên leak thông tin nhạy cảm.

## Binding thủ công

```php
Route::bind('invoice', function (string $value) {
    return Invoice::query()
        ->where('public_id', $value)
        ->where('tenant_id', tenant()->id)
        ->firstOrFail();
});
```

Nếu binding thủ công chứa tenant scope, hãy test cả HTTP, job và command; job không
đi qua route binding nên vẫn phải enforce scope trong use case.

## Nhớ nhanh

`binding = resolve resource`; `policy = authorize action`; `Form Request = validate
input`; ba việc này liên quan nhưng không thay thế nhau.

## Flow và ưu/nhược điểm

Binding chuyển lookup lặp lại từ controller vào router, làm action gọn và thống
nhất 404. Đổi lại, query xảy ra trước action và có thể tốn chi phí dù policy sau
đó từ chối; với resource nhạy cảm, cân nhắc lookup theo tenant/opaque key và policy
đúng boundary.

## API thực tế

```php
Route::get('/posts/{post}', ShowPost::class)
    ->scopeBindings()
    ->missing(fn () => to_route('posts.index'));

Route::get('/orders/{order}', ShowOrder::class)->withTrashed();
Route::get('/users/{user}', ShowUser::class)->whereUuid('user');
```

`withTrashed` là quyết định domain, không phải cách né 404. `missing` thay UX khi
resource không resolve nhưng không nên leak existence. Explicit binding phù hợp
lookup cần custom tenant scope; test cả HTTP và entry point không dùng router.

## Case: nested tenant resource

`/workspaces/{workspace}/tasks/{task}` phải bảo đảm task thuộc workspace. Scoped
binding giúp route lookup đúng, nhưng command `UpdateTask` từ queue vẫn phải kiểm
tra workspace membership và task ownership trong use case.

`withoutScopedBindings()` dùng khi child không cần bị giới hạn bởi parent; đây là
quyết định security/domain, không phải shortcut cho query. `whereUuid()` và
`whereUlid()` giảm enumeration/input noise nhưng không thay authorization.

## Binding và policy không cùng một việc

```text
binding       → tìm resource
policy        → actor được làm gì trên resource
Form Request  → input có hợp lệ không
use case      → transition có hợp lệ không
DB constraint → invariant cuối cùng
```

Binding query trước policy có thể làm lộ timing/existence; chọn 404/403 theo
security contract và test cả unauthorized resource tồn tại lẫn không tồn tại.

## Hooks, ưu nhược và best practice

Có implicit/explicit binding, resolveRouteBinding, resolveChildRouteBinding, missing, scoped bindings, soft-deleted binding và withoutScopedBindings. Binding chọn resource; policy authorize; Form Request validate; không gộp ba nhiệm vụ.

Implicit binding giảm boilerplate nhưng dễ query ngoài tenant scope hoặc gây enumeration. Multi-tenant nên bind qua relation/explicit resolver, dùng 404 contract ổn định và test UUID/ULID, missing parent, soft delete, wrong tenant và authorization.

## Deep dive: binding không phải authorization

Route matching xảy ra trước binding; binding resolve parameter trước controller/action. Implicit binding dựa trên type-hint + parameter name; explicit binding cho custom resolver. Nested scoped binding giới hạn child qua parent relation nhưng chỉ đúng nếu relation/tenant scope đúng.

| Cơ chế | Nên dùng khi | Điểm phải kiểm tra |
|---|---|---|
| Implicit | resource đơn giản | parameter name/type, soft delete |
| Explicit | slug/tenant/custom lookup | 404 contract, query scope |
| Scoped child | child chỉ hợp lệ dưới parent | relation, composite key |
| missing/withTrashed | contract hoặc recovery riêng | không leak existence |

Binding không khóa row, không kiểm tra ownership và không thay validation. Flow an toàn là scoped lookup → policy → use case → transaction/constraint. Test wrong parent/child, UUID/ULID, soft delete, alternate key và use case từ job/CLI.

## Tài liệu gốc

- [Laravel routing](https://laravel.com/docs/13.x/routing)
- [Implicit route binding](https://laravel.com/docs/13.x/routing#implicit-binding)
- [Explicit route binding](https://laravel.com/docs/13.x/routing#explicit-binding)
- [Laravel authorization](https://laravel.com/docs/13.x/authorization)

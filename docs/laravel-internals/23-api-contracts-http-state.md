# API representation, session và HTTP state

## Representation là contract

Model, domain object và public JSON không nên có cùng shape. API Resource là
allowlist/representation boundary; nó không thay policy, query scope hoặc input
validation.

```php
return new OrderResource($order);
return OrderResource::collection($orders);
```

Relation chỉ serialize khi đã load có chủ ý. Include/filter/sort/page phải allowlist
và có cost cap; cursor phải có sort ổn định.

## Contract evolution

Phân biệt additive field, semantic change và breaking removal. Error contract nên
có stable `code`, `details`, `request_id`; client không parse message tự do.
Deprecation cần telemetry usage và compatibility window, không chỉ đổi URL thành v2.

## Session/cookie/redirect

```text
cookie → session lookup → auth/flash state → response
       → Set-Cookie / Location / cache headers
```

Login/logout/password confirmation là security transitions; session cần rotation.
Redirect sau POST có thể thay flash/session state. Private response phải kiểm soát
Cache-Control; CDN/browser cache không thay authorization.

## Streaming và frontend adapter

Streaming/download phải authorize trước khi gửi headers vì sau đó không đổi status
được. Kiểm soát range, filename, memory và private disk. Blade, Vite, Inertia và
Livewire có delivery seam riêng nhưng server vẫn giữ policy/validation/contract.

## Case: v1/v2 order

V1 vẫn parse error cũ; v2 thêm sparse fields/include có allowlist. Test actor khác,
cursor khi insert xen giữa, relation chưa load và client cũ. Field thêm mới vẫn có
thể breaking nếu client strict hoặc làm tăng query/cost ngoài budget.

## Hooks, ưu nhược và best practice

API Resource, pagination, session, cookie, redirect, stream/download và response macro là các representation seam. Resource allowlist field/relation; session transition cần rotation; streaming phải authorize trước khi gửi header.

Representation rõ giúp client evolve nhưng thêm versioning và query-budget discipline. Chốt error code, request id, cursor order, cache headers, ETag/range và backward compatibility; test client cũ, sparse field, include chưa load và private response.

## Deep dive: contract ở từng lớp

API Resource chỉ quyết định representation; query shape quyết định dữ liệu đã load; policy quyết định actor được thấy; response layer quyết định status/header/cache. Nếu một lớp làm thay lớp khác, refactor dễ tạo data leak hoặc N+1.

| Lớp | Contract | Failure thường gặp |
|---|---|---|
| Input | allowlist + validation | mass assignment, ambiguous default |
| Query | scope + column/relation budget | IDOR, N+1, over-fetch |
| Policy | actor/action/resource | auth đúng nhưng resource sai tenant |
| Representation | fields/includes/errors | PII, breaking field removal |
| Transport | status/header/cache/stream | CDN cache private data |

Cursor pagination cần order ổn định và unique tie-breaker; offset dễ duplicate/missing row khi insert/delete giữa page. ETag có thể giảm bytes nhưng không thay authorization; phải tính quyền trước khi trả 304.

Session/cookie là state transition: login rotate session, logout invalidate state, password confirmation có expiry, flash sống theo redirect. Streaming phải authorize và resolve filename/range trước khi gửi header.

## API card và case production

Resource collection nên select allowlist, eager-load explicit relation và dùng cursor với stable tie-breaker; không truyền thẳng `include/fields/sort` của client vào `with/select/orderBy`.

Ví dụ shape: `Order::query()->select(['id','tenant_id','status','created_at'])->withOnly('customer:id,name')->orderByDesc('created_at')->orderByDesc('id')->cursorPaginate(25)`.

`withOnly/with` quyết định relation được serialize có chủ ý; cursor cần ordering ổn định. Private response qua CDN cần `private/no-store` hoặc cache key theo actor/policy; ETag không thay authorization.

| Case | Quyết định đúng |
|---|---|
| Client cũ gọi v1 | giữ error code/field cũ, additive change |
| Stream download | authorize trước header, filename/path server-side |
| Insert giữa pagination | cursor + stable tie-breaker, không offset mù |

Test JSON shape, forbidden field, relation chưa load, cursor duplicate, 304 sau authorization, session rotation và redirect flash.

## Tham khảo chuẩn

- [Laravel API resources](https://laravel.com/docs/13.x/eloquent-resources)
- [Laravel responses](https://laravel.com/docs/13.x/responses)
- [Laravel session](https://laravel.com/docs/13.x/session)
- [Laravel pagination](https://laravel.com/docs/13.x/pagination)

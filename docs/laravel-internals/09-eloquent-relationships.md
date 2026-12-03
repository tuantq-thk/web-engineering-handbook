# Relationships và eager loading

Relationship method tạo query; property access có thể lazy load:

```php
$orders = Order::latest()->limit(100)->get();
foreach ($orders as $order) {
    echo $order->customer->name; // N+1 nếu customer chưa eager load
}

$orders = Order::with('customer:id,name')->latest()->limit(100)->get();
```

## Chọn loading strategy

```php
Order::query()
    ->select(['id', 'customer_id', 'status'])
    ->with('customer:id,name')
    ->withCount('items')
    ->where('status', 'paid')
    ->paginate();
```

`load()` dùng sau khi model đã có; `loadMissing()` tránh reload relation. `with()`
không sửa access path trong accessor, Resource hoặc Blade khác.

## Bẫy

- `whereHas()` lọc parent nhưng không tự giới hạn relation được serialize.
- Nested eager load quá sâu làm payload/query phình.
- Pivot attributes cần select/visibility rõ.
- Cache model có relation loaded dễ stale và nặng.

Development/test có thể bật `preventLazyLoading()` để bắt N+1, nhưng phải quyết
định behavior production có chủ đích. Verification là query count + latency trên
dataset gần production, không chỉ nhìn code có `with()`.

## API nâng cao hay dùng

```php
$posts = Post::withWhereHas('comments', fn ($q) => $q->where('approved', true))
    ->withExists('comments')
    ->get();

$activities->loadMorph('subject', [
    Post::class => ['author'],
    Video::class => ['channel'],
]);
```

`withWhereHas` vừa filter parent vừa eager load relation cùng điều kiện; tránh
filter một query rồi serialize một relation khác. `withCount`, `withExists` phù
hợp khi chỉ cần aggregate/boolean thay vì load toàn bộ children. Polymorphic
relation cần `loadMorph` để tránh nhiều query khó kiểm soát.

## Query lớn

`chunkById()` an toàn hơn `chunk()` khi rows có thể thay đổi trong lúc duyệt;
`cursor()` giảm memory nhưng giữ connection lâu và không phù hợp mọi driver.
`lazyById()` kết hợp iteration với chunking. Luôn có ordering/key ổn định và test
concurrent insert/update.

## Write API và trade-off

`upsert()` nhanh cho batch nhưng không chạy model events/observers như từng
`save()`. `createMany()` rõ domain hơn nhưng có chi phí query/event. Chọn theo
contract side effect, không chỉ theo benchmark một chiều.

## Bản chất query builder và model

Eloquent model vừa là active record vừa mang relationship metadata. Property access
có thể phát query; query builder chỉ thực thi khi terminal operation như get, first,
paginate hoặc count chạy. Đọc code phải phân biệt build query với chạm database.

## So sánh iteration

| API | Memory | Phù hợp | Rủi ro |
|---|---|---|---|
| get() | cao theo result | dataset nhỏ | load toàn bộ |
| chunkById() | bounded | batch mutable | cần key/order ổn định |
| cursor() | thấp | stream tuần tự | giữ connection lâu |
| lazyById() | bounded/iterable | batch lớn | semantics theo key |

## Case: API Resource gây N+1

Controller có with(customer) nhưng Resource gọi items->product và accessor gọi
customer->company; query vẫn nổ. Bật lazy-loading guard trong test, assert query
count, và để Resource chỉ serialize relation đã được load.

## Tips

- Select foreign key cần cho relation, nếu không eager load có thể sai.
- withCount thường rẻ hơn load children chỉ để đếm.
- upsert bỏ qua model event; nếu event là contract, dùng domain batch rõ ràng.

## Scope và relationship nâng cao

Local scope đóng gói filter tái sử dụng; global scope áp dụng ngầm cho mọi query
model. Global scope hữu ích cho soft delete/tenant nhưng có thể làm admin query
thiếu dữ liệu; dùng withoutGlobalScopes/withoutGlobalScope có audit và không expose
thành client-controlled flag.

```php
Order::paid()->whereBelongsTo($customer)->get();
Order::withoutGlobalScopes()->where('tenant_id', $tenantId)->get();
```

Polymorphic relation cần loadMorph; many-to-many cần hiểu pivot rows, pivot
attributes và uniqueness. Relation object (`$order->items()`) là query builder;
loaded collection (`$order->items`) là snapshot tại thời điểm load.

## Case: 3 query thành 203 query

Controller eager-load customer nhưng Resource gọi items, item product và accessor
company. with() ban đầu vẫn đúng cho customer; bug nằm ở access path khác. Dùng
whenLoaded, explicit resource contract, lazy-loading guard và query-count budget.

## Hooks, API và best practice

API cần nắm gồm with, withOnly, without, load, loadMissing, withCount, withExists, withWhereHas, whereHas, chaperone, preventLazyLoading, morphWith và loadMorph. Relation method trả builder; property có thể trả collection đã load.

Eager loading giảm N+1 nhưng có thể over-fetch và phình memory; lazy loading tiện nhưng không hợp collection lớn. Chọn column allowlist, assert query budget, paginate/chunk/cursor, bật strict loading ở test, và giữ tenant/policy filter trong query lẫn resource.

## Tài liệu gốc

- [Eloquent relationships](https://laravel.com/docs/13.x/eloquent-relationships)
- [Eloquent serialization/resources](https://laravel.com/docs/13.x/eloquent-resources)
- [Eloquent collections](https://laravel.com/docs/13.x/eloquent-collections)
- [Laravel database queries](https://laravel.com/docs/13.x/queries)

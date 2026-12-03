# Mental model: composition graph

Laravel application là một graph các object và boundary, không phải một chuỗi
facade rời rạc. Một feature hoàn chỉnh thường đi qua:

```text
entry point → bootstrap/container → provider
→ middleware → route binding → request validation
→ use case → persistence/external service
→ response → event/job/notification
```

## Năm câu hỏi khi đọc code

1. Dependency được tạo bằng constructor, container hay facade?
2. Boundary authorization nằm ở middleware, policy, Form Request hay use case?
3. State nào là source of truth: database, cache, model hay serialized job?
4. Transaction commit trước hay sau khi event/job chạy?
5. Nếu process chết tại từng dòng, request/job có retry an toàn không?

## Từ request đến side effect

```php
public function store(StoreOrderRequest $request, CreateOrder $useCase)
{
    $order = $useCase->handle($request->validated(), $request->user());

    return new OrderResource($order);
}
```

Ở đây Form Request không thay thế use case; Resource không nên tự quyết định
business rule; queued notification không nên là nguồn duy nhất của correctness.

## Mẹo debug

- `BindingResolutionException`: kiểm tra constructor và provider binding.
- 403: kiểm tra authn, policy và tenant scope theo đúng thứ tự.
- N+1: kiểm tra cả Resource/accessor, không chỉ controller.
- Job đọc dữ liệu cũ: kiểm tra dispatch trước commit.
- Production dùng config cũ: kiểm tra compiled cache và artifact deploy.

## Bài tập

Vẽ flow một `CreateOrder` command với hai nhánh: DB commit thành công và process
chết trước commit. Đánh dấu object nào có thể retry, object nào phải idempotent.

## So sánh nhanh các cách lấy dependency

| Cách | Ưu điểm | Rủi ro | Nên dùng |
|---|---|---|---|
| Constructor injection | dependency rõ, dễ unit test | constructor dài nếu class quá lớn | domain/use case |
| `app()->make()` | tiện ở composition boundary | dependency ẩn | factory, framework glue |
| Facade | API ngắn, có fake | che accessor/lifecycle | framework-facing code |
| Global helper | nhanh | khó thay thế và khó trace | helper thuần, không state |

## Một feature nên được đọc như thế nào?

Với “user upload CSV”, hãy trace: route/middleware xác định actor → Form Request
allow-list file → use case tạo import record → transaction ghi metadata → dispatch
job sau commit → worker đọc stream → event/notification báo progress. Mỗi mũi tên
phải có failure behavior; nếu không biết job có thể chạy lại thế nào, feature chưa
được thiết kế xong.

## API hay gặp khi trace

```php
app(PaymentGateway::class);
resolve(PaymentGateway::class);
request()->user();
route('orders.show', $order);
config('queue.default');
dispatch(new SyncOrder($order->id));
```

Đừng nhầm API tiện dụng với boundary bảo mật. `request()->user()` xác định actor,
nhưng policy mới quyết định actor được thao tác trên resource nào.

## Bản chất sâu hơn: composition khác execution

Container/provider quyết định object graph được tạo thế nào; lifecycle quyết định
graph đó được dùng lúc nào. Đây là các câu hỏi khác nhau:

| Câu hỏi | Cơ chế chính |
|---|---|
| Ai tạo PaymentGateway? | container/provider |
| Ai được gọi endpoint? | middleware/auth |
| Model nào được resolve? | route binding |
| Input có hợp lệ? | Form Request |
| State có được phép đổi? | use case/policy/database |
| Side effect chạy khi nào? | event/job/after commit |

Đừng dùng route binding để “bảo mật”, cache lock để bảo vệ inventory hoặc queued
listener để thay transaction. Mỗi cơ chế có một boundary khác nhau.

## Case: cùng use case từ HTTP và queue

HTTP controller và scheduled job cùng gọi CloseOrder. Nếu rule chỉ nằm trong
middleware, job sẽ bỏ qua rule. Nếu rule nằm trong use case + database transition,
cả hai entry point dùng chung correctness; middleware chỉ làm request fail sớm.

## Verification

Vẽ dependency graph và đánh dấu từng node là framework, domain, infrastructure hay
external service. Với mỗi edge ghi timeout, transaction boundary, retry policy và
authorization. Nếu không đánh dấu được, flow còn đang implicit.

## Hooks, ưu nhược và best practice

Các điểm can thiệp quan trọng là provider register/boot, container resolving/afterResolving, middleware handle, route binding, model event và queue dispatch sau commit. Mỗi hook nên có một owner.

Composition graph giúp dependency rõ và testable, nhưng graph quá sâu tạo indirection và boot order khó đoán. Facade/pipeline làm code dễ đọc hơn nhưng che dependency thật. Giữ use case ở giữa, framework adapter ở biên, và ghi transaction/queue boundary bằng test.

## Tài liệu gốc

- [Laravel request lifecycle](https://laravel.com/docs/13.x/lifecycle)
- [Laravel service container](https://laravel.com/docs/13.x/container)
- [Laravel architecture concepts](https://laravel.com/docs/13.x/lifecycle)

# Facade và dependency phía sau

Facade là static-looking proxy tới object trong container. `Cache::get()` resolve
accessor, lấy service và forward method call; nó không phải một function toàn cục
không có dependency.

```php
$value = Cache::remember('product:'.$id, 60, fn () => Product::findOrFail($id));
```

## Facade hay injection?

Facade thuận tiện ở framework boundary và có fake/mock support. Constructor
injection làm dependency hiển thị rõ trong domain service:

```php
final class ProductReader
{
    public function __construct(private ProductCache $cache) {}
}
```

Không phải mọi facade đều xấu; vấn đề là dependency ẩn quá sâu khiến lifecycle,
scope và failure khó kiểm soát.

## Tips

- Fake facade không chứng minh Redis/queue thật serialize và expire đúng.
- Tránh facade trong model accessor chạy trên hàng nghìn model.
- Package nên expose contract/binding; facade chỉ là ergonomic API.
- Khi test, phân biệt unit test với facade fake và integration test với adapter thật.

## API facade thường dùng trong test

```php
Cache::shouldReceive('get')->once()->with('key')->andReturn('value');
Event::fake();
Queue::fake();
Log::spy();
Storage::fake('s3');
```

`fake()` thay đổi behavior để assert interaction; `spy()` ghi nhận call nhưng vẫn
cho implementation chạy. Đừng dùng facade mock để chứng minh query, serialization
hoặc lock backend thật hoạt động.

## Facade, helper và injection

| Cách | Dễ đọc | Dễ test unit | Visibility dependency |
|---|---:|---:|---:|
| Facade | cao | cao nếu fake đúng | thấp |
| Helper | cao | thấp hơn | rất thấp |
| Constructor injection | cao | cao | cao |

Quy tắc thực dụng: facade ở application/framework boundary; injection trong
domain service; helper chỉ cho pure transformation không phụ thuộc state.

## Flow phía sau một facade call

Facade method → resolve accessor/name → container make/binding → forward call tới
root object → return hoặc throw exception. Nếu root là singleton, facade thấy cùng
instance; nếu binding transient, mỗi resolve có thể khác instance.

## Case: facade cache trong pricing

Facade tiện ở controller, nhưng pricing use case nên nhận PriceReader qua constructor
để test stale/miss rõ. Cache fake test hit/miss; integration test kiểm tra TTL,
serialization, tenant key và behavior khi Redis down.

## Mẹo nhớ

Facade là “cửa”, container là “nơi lấy object”, adapter là “implementation”. Mock cửa
không có nghĩa đã test implementation thật.

## Root, alias và real-time facade

Facade accessor trỏ tới abstract/name trong container; facade alias chỉ là tên ngắn
cho accessor đó. Real-time facade tạo facade từ class/interface tại runtime, tiện
cho migration code nhưng có thể làm dependency ẩn hơn constructor injection.

resolved callback hữu ích khi instrumentation cần biết root đã được resolve; không
dùng callback để query DB hoặc dispatch business job trong bootstrap.

## Test đúng lớp

shouldReceive/spy kiểm tra lời gọi facade. Integration test phải dùng adapter thật
để kiểm tra cache serialization, query, filesystem hoặc lock. Với long-running
worker, kiểm tra root object có giữ request state hay không; facade chỉ che lifecycle,
không thay đổi lifecycle đó.

## Hooks, ưu nhược và best practice

Facade dựa trên accessor/container resolution; có resolved callback, real-time facade và facade fake/mock. Hook resolved phù hợp setup adapter sau resolve, không phù hợp domain side effect.

Facade cho syntax ngắn và fake tiện nhưng static-looking call che dependency và dễ tạo service locator. Dùng facade ở application boundary; trong domain/use case ưu tiên constructor injection. Test facade contract và implementation thật ở integration boundary.

## Tài liệu gốc

- [Laravel facades](https://laravel.com/docs/13.x/facades)
- [Laravel mocking](https://laravel.com/docs/13.x/mocking)
- [Facade API 13.x](https://api.laravel.com/docs/13.x/Illuminate/Support/Facades/Facade.html)

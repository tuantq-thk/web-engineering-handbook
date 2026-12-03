# PHP reflection và attributes

## Bản chất

Reflection đọc class, constructor, parameter, method, property và attribute ở
runtime. Framework dùng nó cho dependency injection, command discovery, route/event
metadata và serialization mapping.

```php
$reflection = new ReflectionClass($className);
$constructor = $reflection->getConstructor();
$attributes = $reflection->getAttributes(AsCommand::class);
```

Attribute là metadata có cấu trúc hơn comment/string convention, nhưng không tự
thực thi behavior. Discovery layer phải validate target, visibility, duplicate name,
version và cache result nếu scan nhiều class.

## Hooks, ưu nhược và security

Reflection giúp extensibility và giảm manual registry; nhược điểm là boot cost,
error runtime và dependency ẩn. Không dùng reflection để instantiate arbitrary class
name từ user input; allowlist namespace/class và kiểm tra constructor. Cache metadata
theo release nhưng invalidate khi deploy/autoload thay đổi.

## Verification

Test missing attribute, malformed argument, duplicate registration, private constructor,
interface mismatch, classmap authoritative và cache invalidation. Source discovery
không chứng minh implementation behavior; cần integration test seam thật.

## Sample discovery an toàn

Scan class từ trusted classmap, lấy attribute, kiểm tra interface/constructor rồi
đăng ký command/handler. Reject duplicate name và class không đúng target trước khi
cache metadata. Không nhận class name từ request để `new $class`.

## So sánh metadata

| Cách | Ưu điểm | Nhược điểm |
|---|---|---|
| Convention | đơn giản, nhanh | lỗi tên chỉ thấy runtime |
| Config array | explicit, dễ trace | boilerplate |
| Attribute | gần code, typed metadata | reflection/cache/hidden discovery |

Framework discovery phải có cache invalidation theo release/autoload. Test clean
install và classmap authoritative; metadata cache cũ có thể làm route/command biến mất.

## Sample: attribute discovery

```php
#[Attribute(Attribute::TARGET_CLASS)]
final class Handler
{
    public function __construct(public string $topic) {}
}

#[Handler('order.created')]
final class SendReceipt
{
    public function __invoke(OrderCreated $event): void {}
}

$ref = new ReflectionClass(SendReceipt::class);
$meta = $ref->getAttributes(Handler::class)[0]->newInstance();
```

Discovery phải kiểm tra attribute count, target, topic collision, invokable signature
và authorization/tenant metadata trước khi register. Cache metadata theo release nhưng
invalid khi autoload map/source thay đổi.

## Case business

Event handler auto-discovery giảm registration boilerplate, nhưng một class rename có
thể làm handler biến mất mà app vẫn boot. Có inventory test: expected topics = discovered
topics, duplicate topic fail fast, smoke dispatch một event thật.

## Tips/tricks

- Attribute là metadata, không phải decorator tự chạy business logic.
- Không instantiate class name lấy từ user input; allowlist namespace và interface.
- Reflection lỗi runtime nên thêm compile/discovery check trong CI.

## Verification matrix

| Scenario | Expected oracle |
|---|---|
| attribute thiếu | class bị bỏ qua hoặc fail-fast theo policy |
| duplicate topic | bootstrap/CI fail rõ, không overwrite im lặng |
| wrong constructor | registration error có class/parameter |
| stale metadata cache | rebuild/invalidate theo release |
| untrusted class name | reject trước reflection/instantiate |

Trong production nên precompute discovery ở build/boot thay vì scan toàn bộ filesystem mỗi request. Nếu dynamic plugin là yêu cầu, cache kết quả nhưng giữ allowlist và versioned cache key.

## Tài liệu gốc

- [PHP Reflection](https://www.php.net/manual/en/book.reflection.php)
- [PHP attributes](https://www.php.net/manual/en/language.attributes.php)

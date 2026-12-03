# Service container & binding

Container là registry và object resolver. Concrete class thường được resolve bằng
reflection; interface cần binding rõ.

```php
interface PaymentGateway
{
    public function capture(Money $amount, string $reference): CaptureResult;
}

$this->app->bind(PaymentGateway::class, fn ($app) =>
    new StripeGateway($app['config']['payments.stripe.secret'])
);
```

## Lifetime

| Binding | Behavior | Dùng khi |
|---|---|---|
| `bind` | instance mới mỗi resolve | dependency stateless/transient |
| `singleton` | một instance trong container lifecycle | client/config immutable |
| `scoped` | một instance trong scope, flush giữa lifecycle dài | request/job scope |
| `instance` | cung cấp object cụ thể | test/bootstrap đặc biệt |

Singleton không phải global cho mọi request. Nhưng trong Octane/worker nó có thể
sống qua nhiều request/job; tuyệt đối không giữ current user/tenant mutable state.

## Contextual binding

```php
$this->app->when(RefundService::class)
    ->needs(PaymentGateway::class)
    ->give(AdyenGateway::class);
```

Contextual binding đưa lựa chọn implementation về composition root, tránh `if/else`
trong domain service.

## Tips và verification

- Ưu tiên constructor injection để dependency lộ rõ.
- Không resolve dependency trong provider `register()` nếu provider khác chưa sẵn sàng.
- Test contract bằng fake implementation; test integration riêng với SDK thật.
- Dùng `app()` ở boundary/framework code, không rải trong domain.
- Nếu binding sai, đọc target parameter cuối cùng trong exception chain.

## API thường dùng

```php
$app->bind(Clock::class, SystemClock::class);
$app->singleton(Client::class, fn ($app) => new Client(config('api')));
$app->scoped(RequestContext::class, fn () => new RequestContext);
$app->instance(FeatureFlags::class, $flags);
$app->make(PaymentGateway::class);
$app->bound(PaymentGateway::class);
$app->tag([FastExporter::class, SafeExporter::class], 'exporters');
```

`afterResolving()`/`resolving()` phù hợp instrumentation hoặc enrich object ở
composition boundary; không dùng để giấu business side effect trong container.
Primitive contextual binding dùng khi dependency là string/int configuration:

```php
$this->app->when(StripeGateway::class)
    ->needs('$secret')
    ->giveConfig('services.stripe.secret');
```

## So sánh lifetime

Transient phù hợp object có state ngắn; singleton phù hợp client immutable; scoped
phù hợp request/job context. Trong Octane, singleton chứa `Auth::user()` hoặc
tenant hiện tại là memory leak logic: request sau có thể đọc state request trước.

## Case: nhiều payment provider

Bind `PaymentGateway` theo contextual consumer hoặc config-driven factory. Test
contract bằng fake; integration test từng adapter với sandbox. Đừng bind một
provider global rồi để từng service tự kiểm tra `config('payment.driver')` bằng
`if/else`.

## Flow resolve

Khi gọi make(Foo), container kiểm tra contextual binding/alias, xem object đã cache
theo lifetime chưa, dùng reflection đọc constructor, resolve từng parameter, tạo
object và chạy resolving hooks. Failure ở bất kỳ parameter nào đều là resolution
error; đọc target parameter cuối cùng trước khi sửa.

## Ưu và nhược điểm

Container giảm coupling và giúp thay adapter, nhưng binding quá nhiều làm graph khó
đọc; service locator rải rác che dependency; singleton mutable state có thể leak
giữa request. Nguyên tắc: binding ở composition root, dependency ở constructor,
state lifecycle ngắn nhất có thể.

## Case: test provider failure

Production bind PaymentGateway vào SDK; unit test bind fake trả timeout/decline.
Feature test dùng adapter sandbox để kiểm tra serialization, signature và retry.
Không dùng một fake duy nhất để kết luận adapter production đúng.

## Advanced container hooks

```php
$this->app->alias(PaymentGateway::class, 'payments.gateway');
$this->app->tag([StripeGateway::class, AdyenGateway::class], 'payment.drivers');

$this->app->extend(Client::class, function (Client $client, $app) {
    return new TracedClient($client, $app->make(Tracer::class));
});

$this->app->rebinding(Config::class, function ($app, $config) {
    $app->make(BillingClient::class)->reload($config);
});
```

`alias` tạo tên truy cập khác; `tag` gom nhiều implementation; `extend` decorate
object khi resolve; `rebinding` phản ứng khi binding được thay. Đừng dùng hook để
giấu mutation nghiệp vụ: hook nên phục vụ composition, decoration hoặc telemetry.

## Method injection và `Container::call`

```php
public function handle(PaymentGateway $gateway): void {}

app()->call([new ReportCommand, 'handle'], [
    'reportId' => $id,
]);
```

Method injection tiện cho controller/command, nhưng constructor injection phù hợp
domain service vì dependency hiển thị ổn định. `Container::call` resolve parameter
không truyền; parameter truyền tay sẽ override container resolution.

## Circular dependency và graph quá lớn

Nếu A cần B và B cần A, container không phải nơi sửa thiết kế; tách port/use case,
đưa một chiều dependency hoặc dùng event. Constructor có quá nhiều dependency là
dấu hiệu class đang làm quá nhiều việc, không phải lý do để tạo thêm service locator.

## Hooks, trade-off và best practice

Các hook thường dùng gồm bind, singleton, scoped, instance, alias, tag, when/needs/give, extend, resolving, afterResolving và rebinding. extend phù hợp decorate implementation; resolving phù hợp instrumentation/configuration cuối; không dùng hook để đổi business state.

Container giúp thay implementation và test double, nhưng lạm dụng app(), tag hoặc contextual binding làm dependency graph ẩn. Giữ binding ở provider, type-hint contract ở use case, tránh bind primitive toàn cục, và test singleton/scoped/transient trong runtime thật.

## Tài liệu gốc

- [Laravel service container](https://laravel.com/docs/13.x/container)
- [Laravel contracts](https://laravel.com/docs/13.x/contracts)
- [Container API 13.x](https://api.laravel.com/docs/13.x/Illuminate/Container/Container.html)

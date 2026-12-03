# Service providers

## `register()`

Dùng để đăng ký binding, config extension và factory. Không query database, đọc
current user, dispatch job hoặc gọi API ngoài trong `register()`.

## `boot()`

Dùng khi các provider đã register, ví dụ observer, macro, relation hoặc hook cần
service khác.

```php
final class BillingServiceProvider extends ServiceProvider
{
    public function register(): void
    {
        $this->app->singleton(BillingClient::class, fn ($app) =>
            new BillingClient($app->make('config')->get('billing'))
        );
    }

    public function boot(): void
    {
        Invoice::observe(InvoiceObserver::class);
    }
}
```

## Bẫy production

- Provider được load trong console/test nơi DB chưa sẵn sàng.
- Logic nặng trong `boot()` làm mọi command khởi động chậm.
- Observer đăng ký hai lần có thể tạo duplicate side effect.
- Deferred provider chỉ trì hoãn load binding; không sửa được side effect sai.

## Checklist

1. Binding có được đăng ký lazy và stateless không?
2. `boot()` có phụ thuộc provider/config đã sẵn sàng không?
3. Test command, queue worker và HTTP bootstrap riêng.
4. Observer/event có idempotency nếu transaction retry không?

## API hữu ích cho package/app provider

```php
$this->mergeConfigFrom(__DIR__.'/../config/billing.php', 'billing');
$this->loadRoutesFrom(__DIR__.'/../routes/billing.php');
$this->loadMigrationsFrom(__DIR__.'/../database/migrations');
$this->loadViewsFrom(__DIR__.'/../resources/views', 'billing');

if ($this->app->runningInConsole()) {
    $this->publishes([
        __DIR__.'/../config/billing.php' => config_path('billing.php'),
    ], 'billing-config');
}
```

`mergeConfigFrom` thường dùng để package có default config nhưng không overwrite
config của application. `publishes` chỉ khai báo publishable asset; nó không tự
chạy migration hay thay đổi production.

## Case: provider làm boot chậm

Nếu mỗi request đều query feature flags trong `boot()`, latency của mọi route tăng
và `php artisan` cũng chậm. Chuyển data fetch vào cache/use case cụ thể; provider
chỉ register binding. Đo bằng startup time của HTTP, queue worker và CLI command.

## Flow load provider

Application đọc danh sách provider → tạo provider → gọi register() → sau khi
registration hoàn tất mới gọi boot(). Nếu dependency cần thứ tự, biểu diễn bằng
binding/config hoặc tách lifecycle; đừng dựa vào thứ tự ngầm.

## Ưu và nhược điểm

Provider tập trung composition và package integration, nhưng là global startup
surface: một query/API call ở đây làm mọi command chịu chi phí và side effect.
Observer/macro đăng ký trong provider tiện nhưng dễ bị register hai lần trong test
hoặc worker nếu bootstrap custom.

## Case: package billing

register() merge config + bind client; boot() load migration/view và publish asset
khi console. Business command ChargeInvoice không chạy trong provider. Test provider
bằng HTTP boot, artisan command, queue worker và package install path.

## Deferred provider và package discovery

Deferred provider chỉ load khi service mà provider cung cấp được resolve. Nó giảm
startup cost cho package ít dùng, nhưng binding/side effect phải thật sự lazy;
không dùng deferred provider để che query hoặc network call sai lifecycle.

Package Laravel thường được auto-discover qua package metadata. Sau khi discover,
provider vẫn phải an toàn trong HTTP, CLI, queue và test bootstrap. Nếu package cần
publish config/routes/views, dùng publish tag và test clean install.

## Provider lifecycle matrix

| Context | register | boot | Rủi ro |
|---|---|---|---|
| HTTP | bind/config | observer/route hook | ảnh hưởng mọi request |
| CLI | bind/config | command integration | DB chưa chắc sẵn sàng |
| queue worker | bind/config | worker boot | state sống qua nhiều job |
| test | bind/fake | observer/event | double registration |

## Hooks, ưu nhược và best practice

register() dành cho binding/config composition; boot() dành cho route, view, event, macro hoặc hook cần service đã đăng ký. Điểm hay bị bỏ sót là booted(), deferred provider, package auto-discovery và optimizes/reloads.

Provider là composition root mạnh nhưng boot() chạy ở HTTP, queue, Artisan và test. Không query tenant, gọi network hoặc tạo job trong provider. Test clean bootstrap, config:cache, worker bootstrap và thứ tự provider khi package có dependency.

## Tài liệu gốc

- [Laravel service providers](https://laravel.com/docs/13.x/providers)
- [Laravel package development](https://laravel.com/docs/13.x/packages)
- [ServiceProvider API 13.x](https://api.laravel.com/docs/13.x/Illuminate/Support/ServiceProvider.html)

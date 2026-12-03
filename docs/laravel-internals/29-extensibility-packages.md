# Extensibility, contracts và packages

## Khi nào cần seam?

Tạo contract khi có implementation thay đổi, boundary external hoặc test seam có
giá trị. Không tạo interface chỉ để bọc một method pass-through không có variation.

## Laravel seams

- container contract/contextual binding cho composition;
- service provider cho registration/bootstrap;
- facade cho ergonomic framework API;
- macro/mixin cho behavior dùng chung có ownership;
- package config/routes/views/migrations publishing;
- Testbench/contract test cho package trên skeleton app.

## Compatibility contract

Package public API gồm class/method signature, config key, migration shape, event
payload và publish tag. Upgrade phải test clean install, existing app upgrade,
config cache, route/view cache và old serialized job.

## Flow provider và package discovery

```text
composer install → package discovery → provider register
→ config/routes/views/migrations publish hoặc load → boot
```

`register()` chỉ nên bind/configure composition; `boot()` mới nối framework hooks
cần các service khác. Package không nên gọi network, query production hay tạo side
effect trong provider boot vì mọi Artisan command và worker bootstrap đều có thể đi
qua path đó.

```php
public function register(): void
{
    $this->mergeConfigFrom(__DIR__.'/../config/billing.php', 'billing');
    $this->app->bind(Gateway::class, StripeGateway::class);
}
```

## Anti-pattern

- package provider gọi network trong `boot()`;
- macro override behavior framework mà không version guard;
- package đọc app internals private thay vì contract;
- breaking config rename không có migration/fallback;
- test chỉ chạy package unit, không chạy Testbench integration.

## Verification và tips

- Chạy clean-install và upgrade-in-place; test `config:cache`, route/view cache,
  provider discovery và migration publish.
- Contract test adapter tại boundary; đừng mock toàn bộ container khiến missing
  binding hoặc sai lifetime bị che mất.
- Macro phải có ownership rõ, collision test và compatibility note.

## Case: billing package

Provider merge default config + bind gateway; application override adapter; package
publishes migration/config; domain event versioned; Testbench test provider, route,
migration, queue và failure. Release note ghi supported Laravel/PHP matrix.

## Hooks, ưu nhược và best practice

Package seam gồm contracts, provider register/boot, auto-discovery, config merge, publishable migrations/routes/views, macros, Testbench và compatibility matrix. register chỉ compose; boot nối hook sau khi binding sẵn sàng.

Package giảm thời gian xây capability nhưng thêm upgrade surface và hidden boot behavior. Không network/query trong boot, không override macro thiếu guard, test clean install/upgrade/config cache/old payload và ghi rõ public contract.

## Deep dive: public seam và compatibility

Contract package gồm config key, provider discovery, publish tag, migration/schema, route/name, event payload, queue payload, macro và dashboard permission. Mỗi mục cần version policy hoặc migration note.

Provider phải idempotent và side-effect free trong bootstrap. register khai báo binding/config; boot nối hook sau khi framework sẵn sàng. Không đọc request/tenant, gọi network hoặc query dữ liệu trong boot.

Package tăng reuse và contract test nhưng thêm hidden upgrade surface, transitive dependency và driver assumption. Test clean install, app upgrade, config/route/view cache, old payload, migration compatibility và Testbench integration.

## Tham khảo chuẩn

- [Laravel packages](https://laravel.com/docs/13.x/packages)
- [Laravel service providers](https://laravel.com/docs/13.x/providers)
- [Laravel contracts](https://laravel.com/docs/13.x/contracts)

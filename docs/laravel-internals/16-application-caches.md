# Config, route và view cache

## Config và `env()`

Chỉ gọi `env()` trong config file:

```php
// config/services.php
'billing' => ['endpoint' => env('BILLING_ENDPOINT')],

// application code
$endpoint = config('services.billing.endpoint');
```

Sau `config:cache`, application dùng compiled configuration. Gọi `env()` trong
business code có thể cho giá trị khác hoặc `null` tùy environment; `.env` không
còn là runtime API của domain.

## Route và view cache

- `route:cache` tăng tốc bootstrap; route closure không phù hợp cached route.
- `view:cache` compile Blade trước deploy; lỗi compile nên fail trong build.
- Artifact cache phải build cho đúng release và rebuild khi config thay đổi.
- Không sửa `.env` trên server rồi kỳ vọng app đổi mà không rebuild cache.

## Verification

CI nên build cache, chạy smoke test config/route/view, kiểm tra route list và
assert giá trị config quan trọng. Deploy rollback phải biết cache artifact thuộc
release nào; clear cache giữa hai release không phải rollback strategy hoàn chỉnh.

## Command vận hành

\`\`\`bash
php artisan config:clear
php artisan config:cache
php artisan route:clear
php artisan route:cache
php artisan view:clear
php artisan view:cache
php artisan optimize:clear
\`\`\`

Không chạy optimize:clear như chữa cháy vô điều kiện trong production: nó có thể
làm bootstrap chậm hoặc tạo behavior khác giữa node. Release pipeline nên build
cache theo version, kiểm tra artifact và rollout nhất quán.

## So sánh cache layers

| Cache | Chứa | Khi stale nguy hiểm |
|---|---|---|
| config | application settings | provider/credential sai |
| route | route graph | endpoint cũ/mới lệch |
| view | compiled Blade | template deploy lệch |
| data cache | query/domain result | permission/inventory stale |

Config/route/view cache là build artifact; data cache là runtime state. Rollback
code không tự rollback data cache, nên key versioning hoặc invalidation phải nằm
trong deploy design.

## Bản chất build-time và runtime

Config/route/view cache là artifact của một release; data cache là state runtime.
Build artifact phải immutable theo version, còn data cache cần TTL/invalidation.
Trộn hai loại khiến rollback code nhưng vẫn dùng config/route/data của release cũ.

## Case: deploy đổi endpoint billing

Build config mới → smoke test compiled config → rollout node mới → theo dõi error
rate → rollback artifact nếu cần. Không sửa `.env` thủ công trên một node vì tạo
configuration drift giữa các worker và HTTP node.

## Tips

- `config:cache` fail nếu config có closure/non-serializable value.
- Route cache cần route definition cacheable; kiểm tra route list trong CI.
- View cache lỗi compile nên fail deploy, không đợi user đầu tiên gặp lỗi.
- Cache clear không xóa database migration hoặc queue state.

## Hooks, ưu nhược và best practice

Artifact chính là config cache, route cache, view cache, event discovery/cache và optimized bootstrap. Chúng tăng tốc boot/read nhưng biến file cache thành release artifact; đọc env() ngoài config sau config cache là lỗi phổ biến.

Deploy nên build artifact immutable, cache sau khi environment đúng, smoke test route/queue/worker rồi reload process. Không cache route khi closure không serialize được; invalidate theo release version và rollback cùng artifact tương thích.

## Tài liệu gốc

- [Laravel configuration](https://laravel.com/docs/13.x/configuration)
- [Configuration caching](https://laravel.com/docs/13.x/configuration#configuration-caching)
- [Laravel deployment](https://laravel.com/docs/13.x/deployment)
- [Blade view caching](https://laravel.com/docs/13.x/views#optimizing-views)

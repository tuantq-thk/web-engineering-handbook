# Version baseline và quy ước đọc

## Vì sao cần baseline?

Laravel có nhiều API thay đổi theo major version. Handbook này là tài liệu học,
không phải source code của một application có `composer.lock`, nên người đọc phải
ghi rõ version trước khi copy sample.

```text
PHP:                 ghi version runtime
Laravel framework:   ghi major/minor
Queue driver:         sync/database/redis/SQS...
Cache driver:         array/file/redis/memcached...
Database:             MySQL/PostgreSQL + version
Runtime:              PHP-FPM/CLI/Octane
```

## API cần kiểm tra theo version

| API/cơ chế | Câu hỏi cần kiểm tra |
|---|---|
| `scoped()` binding | scope được flush ở worker/runtime hiện tại thế nào? |
| `Cache::flexible()` | driver/framework version có hỗ trợ stale-while-revalidate không? |
| after-commit events/jobs | event và queue connection đang bật behavior nào? |
| scheduler sub-minute | dùng `schedule:run` hay `schedule:work`? |
| `preventLazyLoading()` | environment nào bật exception/warning? |
| unique/overlap job | lock store và lifecycle có đúng driver không? |
| notification queue | channel nào queued, channel nào sync? |

## Quy ước sample

- Code minh họa giả định application đã có `AppServiceProvider`, database và queue.
- API version-sensitive phải được xác minh bằng docs/source của version đang chạy.
- Sample không chứng minh production behavior nếu chưa có integration test với
  database, cache, queue hoặc provider thật.
- Tên `Order`, `PaymentGateway`, `Tenant` là domain sample, không phải framework API.

## Ma trận runtime

| Runtime | Container lifecycle | Rủi ro cần đọc |
|---|---|---|
| PHP-FPM | thường theo request | startup cost, config cache |
| CLI command | theo process | memory, exit code |
| queue worker | nhiều job/process | stale singleton, memory growth |
| Octane | nhiều request/process | state leak, reset scope |

## Cách dùng

Đọc bài nền để hiểu mechanism, sau đó đọc [runtime](18-runtime.md),
[transactions](19-transactions.md), [exceptions](20-exceptions.md) và chạy
[labs](21-labs.md). Nếu không có evidence runtime, ghi kết luận là assumption,
không gọi là verified fact.

## Hooks, giới hạn và best practice

Version baseline quyết định method tồn tại, behavior mặc định, PHP engine, queue payload, driver và package contract. Ghi rõ composer.lock, PHP minor, database/queue/cache driver và ngày đối chiếu.

Baseline giúp sample có phạm vi đúng và upgrade diff có điểm bắt đầu; nhược điểm là link 13.x là rolling documentation, không phải bằng chứng project đang chạy đúng patch version.

Checklist: đọc upgrade guide; chạy deprecation scan; test config/route/view cache; deserialize payload cũ; ghi assumption cạnh mọi API mới.

## Tài liệu gốc

- [Laravel releases](https://laravel.com/docs/13.x/releases)
- [Laravel upgrade guide](https://laravel.com/docs/13.x/upgrade)
- [Laravel API documentation](https://api.laravel.com/docs/13.x/)
- [PHP supported versions](https://www.php.net/supported-versions.php)

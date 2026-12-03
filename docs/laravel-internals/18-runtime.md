# PHP-FPM, queue worker và Octane runtime

## Bản chất

Laravel code không luôn chạy trong cùng một lifecycle. PHP-FPM thường tạo
application/container theo request; queue worker giữ process để xử lý nhiều job;
Octane giữ application trong process và phục vụ nhiều request. Một singleton hoặc
static state an toàn ở FPM có thể trở thành data leak ở worker/Octane.

```text
FPM:    boot → request → response → process/request cleanup
Worker: boot → job 1 → job 2 → job 3 → restart
Octane: boot → request 1 → request 2 → request 3 → worker reload
```

## State nào nguy hiểm?

Không giữ các giá trị sau trong singleton/static/global mutable state:

- current user;
- current tenant;
- request headers/input;
- authorization decision;
- model instance đã mutate;
- collection hoặc error state của job trước.

Dùng scoped binding/request context, truyền explicit parameter, và reset state ở
boundary phù hợp. `config`/immutable client thường an toàn hơn current actor state.

## Queue worker lifecycle

Worker deserialize job → resolve handler/dependency → handle → ack/delete hoặc
release/fail. Khi worker chạy nhiều job, singleton client có thể giữ memory buffer,
connection state hoặc callback cũ. Theo dõi memory per job và restart worker theo
policy; restart không thay thế việc tìm memory leak.

```bash
php artisan queue:work --sleep=1 --tries=3 --timeout=60
php artisan queue:restart
```

`queue:restart` yêu cầu process manager khởi động worker mới; nó không kill ngay
job đang chạy. Timeout của worker phải tương thích với queue visibility/retry window.

## Octane/long-running pitfalls

| Pattern | Vì sao nguy hiểm |
|---|---|
| singleton chứa `Auth::user()` | request sau có thể thấy actor cũ |
| static cache không giới hạn | memory tăng theo request |
| closure capture request | giữ object lâu hơn lifecycle |
| model relation loaded | state/stale relation sống qua request |
| global tenant variable | cross-tenant data leak |

## Case: tenant leak

Request A set `TenantContext` vào singleton. Request B cùng worker không set lại vì
middleware branch khác; repository đọc tenant A và trả dữ liệu sai. Fix bằng scoped
binding/explicit tenant parameter, test hai request liên tiếp trong cùng process,
không chỉ test hai process độc lập.

## Ưu và nhược điểm runtime

Long-running runtime giảm boot latency và tăng throughput, nhưng đổi lại cần hiểu
memory, state reset, signal/restart và concurrency. PHP-FPM đơn giản hơn nhưng mỗi
request chịu bootstrap cost. Chọn runtime theo measured bottleneck, không theo xu hướng.

## Evidence

- chạy cùng test suite dưới FPM-like process và worker loop;
- xử lý hai tenant liên tiếp trong một process;
- đo memory trước/sau N jobs;
- kiểm tra graceful restart khi deploy;
- log worker id/request id để phát hiện state reuse.

## Hooks, ưu nhược và best practice

PHP-FPM reset state theo request; queue worker và Octane giữ process sống nên static, singleton, container instance, config và service client có thể leak state. Octane cần scoped binding, request-safe singleton, worker reload và memory observation; queue cần queue:restart và timeout/visibility alignment.

Long-lived runtime giảm boot cost và tăng throughput nhưng tăng stale state, memory leak và hidden global state. Không capture request/user trong singleton; reset mutable state; test hai request liên tiếp khác tenant và restart worker khi deploy.

## Deep dive: process model và state reset

PHP-FPM thường tạo lifecycle theo request; queue worker boot một lần rồi xử lý nhiều job; Octane giữ application trong process và tái sử dụng worker. Cùng một singleton vì vậy có scope khác nhau theo runtime.

| State | FPM | Queue worker | Octane |
|---|---|---|---|
| user/tenant | reset | reset mỗi job | reset mỗi request |
| container/config | boot mỗi request | giữ qua job | giữ qua request |
| static/mutable singleton | rủi ro thấp hơn | leak giữa job | leak giữa request |

Hooks gồm scoped binding, worker restart, Octane reload, queue timeout và health metrics. Không capture Request/Auth trong singleton; test hai request/job liên tiếp khác tenant, exception trước cleanup, memory growth và visibility timeout.

## Tài liệu gốc

- [Laravel Octane](https://laravel.com/docs/13.x/octane)
- [Laravel queues](https://laravel.com/docs/13.x/queues)
- [Queue workers](https://laravel.com/docs/13.x/queues#running-the-queue-worker)
- [PHP-FPM](https://www.php.net/manual/en/install.fpm.php)

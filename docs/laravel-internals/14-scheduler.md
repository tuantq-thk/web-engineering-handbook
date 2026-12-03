# Scheduler và overlap prevention

Scheduler là trigger, không phải business guarantee. Task phải idempotent vì cron
có thể chạy trùng, bị delay hoặc process chết giữa chừng.

```php
Schedule::command('reports:refresh')
    ->hourly()
    ->withoutOverlapping(30)
    ->onOneServer();
```

`withoutOverlapping` cần cache lock. TTL quá ngắn cho phép overlap; quá dài khiến
task bị skip sau crash. `onOneServer` cần shared cache và key ổn định khi nhiều
scheduler node cùng chạy.

## Checklist production

- task có checkpoint/resume không?
- lock key có đúng tenant/job scope không?
- timezone và daylight saving đã rõ chưa?
- output/notification có dedupe không?
- task chạy thủ công/replay được không?
- metric nào cảnh báo lock age, duration và missed run?

Không đặt một transaction khổng lồ cho cả scheduled batch. Chia work thành job có
retry/timeout và ghi checkpoint để failure không bắt đầu lại toàn bộ.

## Schedule API hay dùng

\`\`\`php
Schedule::job(new RefreshReport)->dailyAt('02:00');
Schedule::command('billing:close')->weekdays()->at('23:30');
Schedule::call(fn () => Cache::forget('dashboard'))->hourly();
Schedule::command('cleanup')->when(fn () => app()->environment('production'));
Schedule::command('cleanup')->skip(fn () => Maintenance::active());
Schedule::command('export')->runInBackground();
\`\`\`

dailyAt, cron, weekdays, between, when và skip tạo lịch; chúng không thay thế
lock/idempotency. runInBackground chỉ tách process cho command phù hợp, không làm
task thành distributed transaction.

## withoutOverlapping vs onOneServer

withoutOverlapping ngăn cùng task overlap; onOneServer chọn một scheduler node
trong cluster. Khi có nhiều node, thường cần cả hai. Cả hai phụ thuộc shared cache,
key và TTL đúng; local file cache trên mỗi node không đủ.

## Case: monthly billing

Tạo billing period unique trong DB, scheduler chỉ enqueue command/job. Worker xử lý
tenant theo checkpoint và idempotency theo (tenant, period). Nếu scheduler chạy
hai lần, unique constraint giữ correctness; scheduler lock chỉ giảm work thừa.

## Bản chất scheduler

Scheduler chỉ tạo trigger theo clock; nó không đảm bảo task bắt đầu đúng giờ,
chạy đúng một lần hay hoàn tất. Đảm bảo phải nằm ở command/job: checkpoint,
idempotency, unique constraint, retry và observability.

## Case: monthly billing failure

Tạo billing period unique trước khi enqueue. Worker claim tenant theo batch, ghi
checkpoint và phát invoice event sau commit. Nếu node scheduler chết, run kế tiếp
resume; nếu provider invoice timeout, job tra cứu idempotency key trước retry.

## Mẹo vận hành

- Dùng timezone rõ ràng, tránh “midnight” mơ hồ khi DST.
- Không để một scheduled command xử lý hàng triệu row trong một process.
- `onOneServer` không thay unique database identity.
- Alert missing run, long duration, lock age và queue lag.

## Hooks, ưu nhược và best practice

Scheduler có before, after, onSuccess, onFailure, when, skip, withoutOverlapping, onOneServer, timezone, background execution và sub-minute task. withoutOverlapping là lock policy, không phải distributed transaction; lock stale cần expiry/clear.

Scheduler dễ đọc và hợp periodic orchestration nhưng không thay queue cho việc dài và không đảm bảo exactly-once. Command phải idempotent, có timeout, batch/checkpoint, overlap metric, timezone rõ, và test success/failure/skip cùng deployment interrupt.

## Tài liệu gốc

- [Laravel task scheduling](https://laravel.com/docs/13.x/scheduling)
- [Scheduling sub-minute tasks](https://laravel.com/docs/13.x/scheduling#sub-minute-scheduled-tasks)
- [Laravel console commands](https://laravel.com/docs/13.x/artisan)

# Job lifecycle, retry và failed job

```text
dispatch → available → reserved/running → success
                              ├→ release/retry
                              ├→ failed/dead-letter
                              └→ timeout/worker crash
```

```php
final class SyncCustomer implements ShouldQueue
{
    public int $tries = 4;
    public int $timeout = 30;

    public function backoff(): array { return [10, 30, 120]; }
    public function handle(CrmClient $crm): void {}
    public function failed(Throwable $e): void { /* alert/audit */ }
}
```

Retry là at-least-once behavior trong thực tế; handler phải idempotent. Timeout,
worker visibility timeout và provider timeout phải tương thích, nếu không hai
worker có thể chạy cùng job.

## Job middleware

- `WithoutOverlapping`: giới hạn cùng key chạy đồng thời.
- `ThrottlesExceptions`: tránh retry storm khi dependency lỗi.
- rate limiting: bảo vệ provider quota.

Lock không thay idempotency: process có thể chết sau side effect trước khi release.
Chỉ retry lỗi transient; validation/permanent 4xx nên fail sớm. `failed()` là
failure boundary, không phải rollback cho side effect đã gửi.

## Tips

- Payload chứa id/version, không chứa object graph lớn.
- Re-dispatch job sau deploy phải tương thích payload cũ.
- `release()` và throw exception cần policy rõ, tránh retry vô hạn.
- Test timeout, retry count, failed job, duplicate và recovery thủ công.

## Dispatch API

```php
SyncCustomer::dispatch($customer->id)
    ->onQueue('crm')
    ->onConnection('redis')
    ->delay(now()->addMinutes(5));

SyncCustomer::dispatchSync($id);       // chạy ngay, dùng có chủ đích
SyncCustomer::dispatchAfterResponse($id); // không durable như queue bình thường
```

`dispatchSync` hữu ích cho command nhỏ nhưng đưa latency/failure vào request path.
`dispatchAfterResponse` phù hợp telemetry nhẹ; không dùng cho payment/email quan
trọng.

## Unique, chain và batch

`ShouldBeUnique` ngăn enqueue duplicate theo unique key; `WithoutOverlapping` tập
trung lúc chạy. Hai cơ chế khác nhau và có thể cần cả hai. Job chain phù hợp thứ
tự bắt buộc; batch phù hợp fan-out có progress/cancel. Cả chain/batch vẫn cần
idempotent vì worker crash giữa các bước.

## Vận hành và chẩn đoán

Các command thường dùng: `queue:work`, `queue:failed`, `queue:retry`, `queue:forget`,
`queue:restart`, `queue:monitor`. Theo dõi queue lag, attempts, runtime, timeout,
failed count và provider error; đừng chỉ nhìn worker process còn sống.

## Flow và retry classification

Job được enqueue → worker reserve → deserialize → handle → ack/delete. Crash trước
ack có thể làm job xuất hiện lại. Timeout, queue visibility và provider timeout
phải được tính cùng nhau; retry an toàn cần business key.

| Lỗi | Retry? | Lý do |
|---|---|---|
| network timeout | thường có | transient, cần idempotency |
| provider 5xx | có giới hạn | dependency đang lỗi |
| invalid payload | không | permanent, cần failed review |
| authorization revoked | tùy policy | retry không sửa được quyền |
| deadlock | hữu hạn | DB có thể thử lại transaction |

## Case: worker chết sau payment call

Provider capture thành công, process chết trước khi lưu local status. Retry không
được tạo capture mới; lookup provider reference hoặc idempotency key trước khi gọi
lại. Nếu provider không hỗ trợ idempotency, cần reconciliation/manual review.

## Evidence

Test queue fake cho dispatch, integration test cho serialization, worker test cho
retry/backoff, và sandbox test cho provider idempotency. Các lớp này không thay thế
nhau.

## Hooks, ưu nhược và best practice

Job lifecycle có handle, failed, backoff, retryUntil, tries, maxExceptions, timeout, failOnTimeout, release, delete, job middleware và unique/overlap/throttling middleware. failed chạy ở attempt cuối; đừng đặt cleanup bắt buộc duy nhất ở đó.

Queue đem durability và tách tải nhưng retry có thể duplicate side effect, payload cũ và poison message. Job nhận ID/version, tự idempotent, timeout nhỏ hơn visibility timeout, bounded backoff/jitter, queue-age metric và runbook failed job.

## Tài liệu gốc

- [Laravel queues](https://laravel.com/docs/13.x/queues)
- [Job middleware](https://laravel.com/docs/13.x/queues#job-middleware)
- [Job batching](https://laravel.com/docs/13.x/queues#job-batching)
- [Laravel Horizon](https://laravel.com/docs/13.x/horizon)

# Queue orchestration và model observers

## Job đơn lẻ không phải workflow

`Bus::chain` biểu diễn thứ tự; `Bus::batch` biểu diễn fan-out/progress/cancel.
Metadata orchestration không phải business state; order/import phải có state
machine riêng và idempotency.

```php
Bus::chain([
    new ExtractRows($importId),
    new ValidateRows($importId),
    new PublishReport($importId),
])->dispatch();

Bus::batch($jobs)
    ->name('import:'.$importId)
    ->allowFailures()
    ->dispatch();
```

Batch/chain vẫn có thể retry, cancel giữa chừng hoặc chạy lại sau crash. Persist
checkpoint/business state và test partial failure.

## Observer không phải invariant cuối

Observer lifecycle Eloquent tiện cho audit/index/cache phụ, nhưng bulk update/raw
SQL/quiet operation có thể bypass. Invariant quan trọng nằm ở use case/database
constraint; observer phải rebuildable hoặc có explicit compensating path.

```php
final class OrderObserver
{
    public function updated(Order $order): void
    {
        // side effect phụ, không phải nơi duy nhất bảo vệ payment invariant
    }
}
```

## Flow và lựa chọn seam

Chain dừng khi step fail; batch có aggregate progress/failure/cancel nhưng không tự
rollback các side effect đã hoàn thành. Observer chạy theo lifecycle của từng model
event, vì vậy bulk query hoặc `Model::withoutEvents()` có thể đi đường khác. Nếu
workflow cần resume, lưu state transition và checkpoint ở domain/application layer;
nếu chỉ cần audit/cache phụ, observer/listener là seam phù hợp hơn.

```php
Bus::batch($jobs)
    ->then(fn (Batch $batch) => $workflow->complete($batch->id))
    ->catch(fn (Batch $batch, Throwable $e) => $workflow->fail($batch->id, $e))
    ->finally(fn (Batch $batch) => $metrics->record($batch))
    ->dispatch();
```

Callback orchestration phải idempotent; `then`/`finally` là notification về trạng
thái queue, không phải bằng chứng mọi external side effect đã được commit.

## Failure matrix

| Failure | Đúng đắn cần có |
|---|---|
| chain step fail | trạng thái workflow + retry/repair |
| batch partial | progress/failure/cancel rõ |
| observer bypass | invariant vẫn đúng bằng DB/use case |
| listener retry | side effect dedupe |

## Verification và tips

- Test chain fail ở từng step, batch `allowFailures`, cancel giữa chừng và retry
  duplicate; assert workflow state riêng với batch metadata.
- Test observer bằng `created/updated/deleted`, bulk update và quiet operation để
  chứng minh đường nào có hoặc không phát event.
- Với side effect cần sau commit, dùng after-commit semantics; nếu cần rebuild,
  viết command/backfill độc lập thay vì replay mù toàn bộ model events.

## Hooks, ưu nhược và best practice

Chain/batch callbacks, progress/cancel, after-commit dispatch, observer model events, quiet operations và listener middleware là các seam. Batch metadata không phải business state; observer không phải database constraint.

Orchestration giúp fan-out và resume nhưng partial success là bình thường. Lưu workflow state/checkpoint, idempotent callback, explicit repair/backfill path; test chain failure, batch partial/cancel, bulk update và observer bypass.

## Tham khảo chuẩn

- [Laravel job chains/batches](https://laravel.com/docs/13.x/queues#job-chaining)
- [Laravel events](https://laravel.com/docs/13.x/events)
- [Eloquent events](https://laravel.com/docs/13.x/eloquent#events)

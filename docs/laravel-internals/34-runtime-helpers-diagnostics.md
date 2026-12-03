# Runtime helpers, context và diagnostics

## Helpers không phải magic thay cho policy

Laravel helpers làm flow ngắn hơn, nhưng callback vẫn có side effect, retry và
failure semantics. Chọn helper vì contract rõ hơn, không chỉ vì ít dòng code.

## `retry()` và `rescue()`

```php
$result = retry(3, fn () => $client->get(), 100);
$value = rescue(fn () => $repository->find($id), report: true);
```

`retry` có thể chạy callback nhiều lần; chỉ dùng cho transient/idempotent work.
`rescue` biến exception thành fallback; nếu không report/observe, nó có thể che
production failure. Không dùng `rescue` để nuốt authorization hoặc invariant error.

`retry()` nhận callback có thể được gọi lại; callback phải phân loại exception hoặc
để exception propagate khi failure không retryable. `rescue()` phù hợp cho optional
read/telemetry, còn business command nên trả failure rõ ràng để caller quyết định.

## `defer()` và `Concurrency`

Deferred work/parallel concurrency hữu ích cho telemetry hoặc các tác vụ độc lập,
nhưng không durable như queue và không tạo distributed transaction. Nếu process
crash, work có thể mất; nếu callback có side effect, phải tự idempotent.

## Pipeline

Pipeline phù hợp chuỗi transformation/policy có thứ tự:

```php
$result = app(Pipeline::class)
    ->send($payload)
    ->through([Normalize::class, Authorize::class, Persist::class])
    ->thenReturn();
```

Pipeline không tự tạo transaction, rollback hay retry. Nếu mọi stage phải atomic,
định nghĩa transaction boundary rõ hoặc dùng use case orchestration.

## `Benchmark`, `Sleep`, `Timebox`, `Lottery`

Dùng `Benchmark` để đo một hypothesis với workload/iteration rõ; `Sleep` giúp
test/backoff deterministic; `Timebox` giới hạn thao tác; `Lottery` hỗ trợ sampling
nhưng không được dùng cho authorization/security decision.

## Flow chọn helper

```text
deterministic transform → Pipeline
transient call → retry + deadline
optional read → rescue + report/fallback
parallel independent read → Concurrency
telemetry sampling → Lottery/Context
```

Nếu công việc cần durable delivery, chuyển sang queue; nếu cần atomicity, đặt
transaction boundary; nếu cần bảo vệ capacity, dùng lock/rate limit/circuit policy.
Helper làm rõ code nhưng không tự thêm các semantics đó.

## Context và diagnostics

Context propagation giúp đưa request/job/tenant/correlation id qua log và async
boundary; không đưa raw secret/PII tùy tiện. Query listener, DB cumulative query
threshold, queue monitor, Telescope/Pulse và structured logging trả lời các câu hỏi
khác nhau; telemetry phải có redaction, sampling và retention.

## Case: retry downstream có deadline

Đặt một deadline tổng cho request, truyền correlation id vào HTTP client và job,
retry chỉ trong phần budget còn lại. Log attempt/latency/status; khi deadline hết,
trả pending/unknown phù hợp thay vì retry vô hạn.

## Verification và tips

- Fake callback fail lần đầu rồi thành công để assert retry count/backoff; test
  `rescue` phải chứng minh exception được report hoặc fallback có metric.
- Test context không leak tenant/request id giữa job hoặc long-lived worker; redact
  secret trước khi đưa context vào log.
- Benchmark phải ghi workload, iteration, warm/cold state và driver; một con số
  microbenchmark không thay thế load test.

## Hooks, ưu nhược và best practice

Helpers retry/rescue/defer, Concurrency, Pipeline, Benchmark/Sleep/Timebox/Lottery, Context và query diagnostics là convenience/runtime seams. Chúng không tự tạo durability, transaction, authorization hay distributed lock.

Helper làm code ngắn và testable nhưng dễ che failure hoặc tạo callback side effect lặp lại. Chọn queue cho durable work, transaction cho atomicity, lock/rate limit cho capacity; gắn deadline, correlation id, redaction và evidence workload.

## Deep dive: helper không thay semantics

retry cần exception classification, deadline và idempotency; rescue cần fallback có chủ đích và report/metric. defer không durable; process crash là mất work. Concurrency chỉ cho task độc lập, không tạo distributed transaction.

Pipeline biểu diễn thứ tự transformation/policy nhưng không rollback. Benchmark đo hypothesis trong workload cụ thể; Sleep/time control giúp test deterministic; Lottery chỉ sampling, không dùng cho auth/money decision.

Context set ở boundary, truyền qua async payload khi cần, redact trước log và clear ở worker/request end. Query listener/cumulative threshold trả lời performance; Telescope/Pulse trả lời visibility; telemetry không phải correctness proof.

## Tham khảo chuẩn

- [Laravel helpers](https://laravel.com/docs/13.x/helpers)
- [Laravel concurrency](https://laravel.com/docs/13.x/concurrency)
- [Laravel context](https://laravel.com/docs/13.x/context)
- [Laravel logging](https://laravel.com/docs/13.x/logging)
- [Laravel database monitoring](https://laravel.com/docs/13.x/database#monitoring-cumulative-query-time)

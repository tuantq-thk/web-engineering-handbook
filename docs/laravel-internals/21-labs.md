# Runnable verification labs

Mỗi lab phải có setup, command/test, oracle, failure reproduction và fix. Mục tiêu
là biến kiến thức framework thành evidence; một mock xanh không đủ.

## Lab 01 — Container replacement

**Setup:** bind PaymentGateway thật và fake.

**Action:** resolve trong unit test, fake timeout/decline.

**Oracle:** use case nhận đúng implementation; retry policy không nằm trong facade.

## Lab 02 — Middleware tenant leak

**Setup:** hai tenant, một worker/process loop.

**Action:** request A rồi request B trong cùng lifecycle.

**Oracle:** B không thấy context/data của A; test fail nếu singleton giữ actor.

## Lab 03 — Form validation race

**Setup:** unique index và hai request cùng payload.

**Action:** chạy song song qua validation và insert.

**Oracle:** một thành công, một conflict; không có duplicate row.

## Lab 04 — Eloquent N+1

**Setup:** 100 orders, customer/items/product.

**Action:** render resource với và không với eager loading.

**Oracle:** query count nằm trong budget; lazy-loading guard bắt access không khai báo.

## Lab 05 — Event before commit

**Setup:** transaction tạo order và queued listener đọc order.

**Action:** worker chạy trước commit rồi chạy sau commit.

**Oracle:** listener không đọc state chưa commit; duplicate event không double side effect.

## Lab 06 — Job timeout sau external call

**Setup:** fake provider capture rồi sleep/timeout.

**Action:** worker retry cùng job.

**Oracle:** provider idempotency/reference lookup ngăn double capture.

## Lab 07 — Cache lock contention

**Setup:** hai worker cùng generate report.

**Action:** `get()` và `block()` với TTL ngắn/dài.

**Oracle:** chỉ một critical section; crash lock tự recover; operation vẫn idempotent.

## Lab 08 — Scheduler overlap

**Setup:** command chạy lâu hơn interval.

**Action:** chạy nhiều scheduler node với shared cache.

**Oracle:** `withoutOverlapping`/`onOneServer` đúng contract; unique DB identity vẫn bảo vệ business.

## Lab 09 — Notification provider failure

**Setup:** fake channel trả 5xx, 4xx và accepted.

**Action:** queue notification, retry worker.

**Oracle:** 5xx retry bounded, 4xx permanent, delivery state không gọi accepted là delivered.

## Lab 10 — Cache artifact mismatch

**Setup:** hai release khác config/route/view.

**Action:** build cache, rollout, rollback.

**Oracle:** mỗi node dùng artifact đúng release; smoke test phát hiện config drift.

## Evidence format

```text
Version/runtime:
Setup/fixture:
Command or test:
Expected oracle:
Observed result:
Failure reproduced:
Fix:
Trade-off:
Unverified limitation:
```

## Không được coi là evidence

- chỉ đọc source mà chưa chạy test;
- chỉ dùng `Queue::fake` để kết luận worker retry đúng;
- chỉ assert HTTP 200 mà không assert DB/side effect;
- chỉ test FPM trong khi bug nằm ở worker/Octane;
- benchmark trên dataset quá nhỏ;
- claim “exactly once” mà không có crash/retry test.

## Hooks, ưu nhược và best practice

Lab cần setup fixture, action, assertion, failure injection, teardown và output evidence. Ưu tiên boundary test trước, sau đó integration/topology cho lifetime, queue, lock, replica và long-lived worker.

Snippet runnable giúp học nhanh nhưng có thể false confidence nếu dùng SQLite thay production DB hoặc fake thay driver thật. Ghi assumption, version, driver, expected query/status/timing và giới hạn bằng chứng trong từng lab.

## Deep dive: lab phải chứng minh một claim

Mỗi lab cần claim, precondition, action, oracle, failure injection và giới hạn. Cache fake chỉ chứng minh code gọi cache; atomic lock cần concurrent process với driver thật. Queue fake chứng minh metadata dispatch, không chứng minh serialization/worker retry.

| Claim | Evidence phù hợp | Chưa đủ |
|---|---|---|
| auth | HTTP matrix + direct use case | một happy path |
| N+1 | query count + dataset | nhìn thấy with() |
| retry | worker/integration | Queue::fake() |
| lock | concurrent processes | một process |
| transaction | rollback trên DB thật | SQLite khác driver |

Fixture phải deterministic, cleanup trong finally, lưu query/status/timing và tách static/fake/integration/topology proof.

## Tài liệu gốc

- [Laravel testing](https://laravel.com/docs/13.x/testing)
- [Laravel HTTP tests](https://laravel.com/docs/13.x/http-tests)
- [Laravel database testing](https://laravel.com/docs/13.x/database-testing)
- [Laravel mocking](https://laravel.com/docs/13.x/mocking)

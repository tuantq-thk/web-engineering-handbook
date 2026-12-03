# Verification lab

Một mini-project Laravel nên chứng minh các claim bằng test hoặc observation,
không chỉ bằng việc code “đúng convention”.

## Labs

1. Bind interface qua provider, thay implementation bằng fake trong unit test.
2. Tạo Form Request owner/tenant authorization và test 403.
3. List 100 orders, bật query log hoặc lazy-loading guard để bắt N+1.
4. Dispatch listener trong transaction; chứng minh behavior trước/sau commit.
5. Cho job timeout/retry; kiểm tra failed job và duplicate side effect.
6. Tạo scheduler overlap với shared cache; đo lock expiry.
7. Simulate notification 5xx/4xx; kiểm tra retry classification.
8. Build config/route/view cache trong CI rồi chạy smoke test artifact.

## Evidence template

```text
Claim:
Fixture/data:
Command or test:
Expected oracle:
Observed result:
Limitations:
```

## Review checklist

- dependency có hiện trong constructor/binding không?
- policy/tenant boundary có được test ngoài UI không?
- query count và memory có measurement không?
- job/event có after-commit, timeout và idempotency không?
- cache/lock có scope, TTL và failure behavior không?
- scheduler/notification có overlap/provider failure plan không?
- config cache có được build và smoke-test trong deploy không?

## Test API matrix

\`\`\`php
app()->bind(Gateway::class, FakeGateway::class);
$this->getJson('/orders')->assertOk();
$this->assertDatabaseHas('orders', ['status' => 'paid']);
Queue::fake(); Queue::assertPushed(SyncOrder::class);
Event::fake(); Event::assertDispatched(OrderPaid::class);
Notification::fake(); Notification::assertSentTo($user, InvoiceReady::class);
Storage::fake('s3');
\`\`\`

Dùng RefreshDatabase cho schema/constraint/transaction test; dùng database thật
khi test query plan, locking và unique constraint. Queue::fake chứng minh dispatch,
không chứng minh serialization hoặc worker retry.

## Minimum evidence cho từng cơ chế

| Cơ chế | Evidence tối thiểu |
|---|---|
| container | binding resolution + fake replacement |
| middleware | status/headers + unauthorized path |
| binding/request | 404, 403, validation error |
| Eloquent | query count và constraint |
| event/job | dispatch, retry, duplicate oracle |
| cache/lock | hit/miss, contention, expiry |
| scheduler | overlap reproduction |
| notification | channel failure và delivery state |
| cache artifact | build + smoke test release |

## Anti-test

Không chỉ assert status 200, không mock mọi database query, không tắt middleware
để làm test xanh, và không coi Event::fake() là bằng chứng side effect đã thành
công. Test phải assert state cuối, side effect, authorization và failure behavior.

## Bố cục một bài test tốt

```text
Arrange: fixture, actor, tenant, dependency state
Act: một command/request/job rõ ràng
Assert: response + database + event/queue/notification
Failure: retry/duplicate/unauthorized/concurrency
Evidence: query count, timing, log hoặc metric nếu liên quan
```

## So sánh fake và integration

| Loại | Chứng minh | Không chứng minh |
|---|---|---|
| facade/queue fake | interaction được gọi | adapter/worker thật |
| unit với fake | business decision | DB constraint/locking |
| feature test | HTTP/auth/serialization | production latency |
| integration DB/Redis | query/lock/serialization | external provider SLA |
| sandbox/E2E | provider contract | mọi failure trong production |

## Case: feature hoàn chỉnh

Với CreateOrder, có unit test cho state rule, feature test cho auth/validation,
integration test cho inventory constraint, queue test cho outbox dispatch, sandbox
test cho payment idempotency và dashboard metric cho duplicate/unknown payment.
Một test xanh ở một lớp không thay thế bằng chứng ở lớp khác.

## Hooks, ưu nhược và best practice

Tách test framework contract, application policy và driver/runtime proof. Fake chứng minh code đã gọi boundary; integration test chứng minh wiring; topology test chứng minh Redis/queue/DB/Octane thật. Ghi rõ phần fake không thể chứng minh.

Mỗi lab cần input, oracle, failure injection, cleanup và evidence artifact. Lab nhỏ tái hiện nhanh nhưng dễ lệch production nếu thiếu driver, concurrency hoặc process lifecycle. Đưa query count, payload, status, log và timing vào output.

## Tài liệu gốc

- [Laravel testing](https://laravel.com/docs/13.x/testing)
- [HTTP tests](https://laravel.com/docs/13.x/http-tests)
- [Database testing](https://laravel.com/docs/13.x/database-testing)
- [Mocking/fakes](https://laravel.com/docs/13.x/mocking)

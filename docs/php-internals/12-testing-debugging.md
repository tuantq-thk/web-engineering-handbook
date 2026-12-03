# PHP testing, debugging và evidence

## Bản chất

Test PHP nên tách pure unit, object contract, integration với extension/DB, HTTP
feature và process/topology. Mock/fake chứng minh interaction; không chứng minh
driver, lock, serialization hay production config.

## Hooks và best practice

Dependency injection giúp test double rõ; `set_error_handler`, exception handler,
Xdebug/profiler và structured logging là diagnostic hooks, không nên cài logic
business vào debug path. Test time, random, filesystem, network và clock qua seam
thay vì sleep thật khi không cần.

Mỗi regression cần fixture, oracle, failure injection và cleanup. Ghi PHP version,
extension, INI, database driver, dataset và command chạy test. Test race/lock phải
dùng nhiều process; test memory phải đo peak/RSS; test signal phải chạy process thật.

## Verification matrix nâng cao

| Claim | Bằng chứng |
|---|---|
| type/exception | unit + edge input |
| autoload/config | clean install/artifact smoke |
| DB transaction | real driver rollback/concurrency |
| queue payload | serialize/worker integration |
| stream memory | large fixture + peak/RSS |
| security | negative actor/payload/replay test |

## Sample test design

Pure function test nhanh và deterministic; integration test với extension/DB thật
phát hiện behavior mà mock che mất; process test mới chứng minh signal, memory leak
và concurrent lock. Không gộp tất cả thành một test suite mơ hồ.

## Tip debug

Log structured theo request/job/operation ID, thêm class/code và timing; tránh raw
payload/secret. Khi debug memory, lấy heap/RSS theo batch; khi debug race, ghi process
ID/lock key/transaction outcome; khi debug autoload, kiểm tra lock và generated map.

Regression fixture phải giữ được sau khi fix: input, expected oracle, failure injection
và cleanup. Nếu chỉ sửa log hoặc tăng timeout mà không có oracle, chưa chứng minh bug đã

## Sample: test một invariant

```php
it('does not charge twice when the operation is retried', function () {
    $gateway = Mockery::mock(PaymentGateway::class);
    $gateway->expects('capture')->once()->andReturn(CaptureResult::success());

    $service = new CapturePayment($gateway, $payments);
    $first = $service->handle($operationId);
    $second = $service->handle($operationId);

    expect($first->id)->toBe($second->id);
});
```

Unit mock chứng minh idempotency branch trong service; integration test cần unique
constraint/transaction thật; provider sandbox mới chứng minh external idempotency.

## Case business: race và memory

Race test phải chạy hai process cùng operation/lock key; memory test phải lặp hàng
nghìn batch và ghi peak/RSS; browser test không thay queue/DB topology test.

## Tips/tricks

- Mỗi test ghi boundary nó chứng minh và boundary nó không chứng minh.
- Fake clock/random/network để deterministic, nhưng có ít nhất một test driver thật.
- Giữ regression fixture sau khi fix; assert class/code/state, không assert message mơ hồ.
- Cleanup process/temp file/database trong finally để test chạy lại độc lập.

## Verification matrix

| Scenario | Expected oracle |
|---|---|
| happy path | state/response đúng |
| retry/duplicate | idempotent, không double effect |
| failure injection | classification/recovery đúng |
| real driver | transaction/lock/serialization đúng |
| cleanup | test chạy độc lập và lặp lại |

Một test xanh chỉ là evidence trong boundary của nó. Report nên ghi rõ phần chưa được chứng minh để tránh false confidence.

## Tài liệu gốc

- [PHP error handling](https://www.php.net/manual/en/book.errorfunc.php)
- [PHP assertions](https://www.php.net/manual/en/function.assert.php)
- [PHP Xdebug](https://xdebug.org/docs/)

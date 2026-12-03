# PHP OPcache, profiling và performance evidence

## Bản chất

OPcache giữ compiled bytecode trong shared memory để giảm parse/compile. Performance
không chỉ là PHP CPU: request gồm bootstrap, autoload, DB, lock, network, serialization
và response. Tối ưu một layer mà không đo end-to-end dễ chuyển bottleneck.

## Hooks và best practice

Deploy immutable artifact, preload/opcache strategy có chủ ý, invalidate/restart theo
release và kiểm tra worker đang chạy code SHA nào. Không chỉnh `opcache.validate_timestamps`
mà thiếu deploy invalidation; code cũ trong worker vẫn tồn tại cho tới reload.

Đo wall time, CPU, peak/RSS, query count/time, lock wait, external latency và queue
age. Benchmark ghi workload, iteration, warm/cold, PHP version, extensions, DB/driver
và concurrency; microbenchmark không thay load test.

## Case và verification

N+1 có thể không làm average tăng nhưng phá p99 trên dataset lớn. Dùng profiler/query
listener để xác định; fix eager load/index/payload rồi benchmark lại cùng fixture.
Kiểm tra cache hit/miss, OPcache status, memory growth và deploy restart.

## Tách bottleneck trước khi tối ưu

OPcache chỉ giảm parse/compile. Nếu request chậm vì DB lock, external timeout, N+1
hoặc serialization, tăng OPcache không giải quyết. Profile theo wall/CPU/I/O và
trace boundary trước khi đổi config.

## So sánh chiến lược

| Cách | Lợi ích | Trade-off |
|---|---|---|
| OPcache | giảm compile | invalidation/deploy complexity |
| Preload | warm class/function | restart/version coupling |
| Microbenchmark | feedback nhanh | không phản ánh contention |
| Load test | capacity/p99 | tốn setup, cần fixture thật |

Release phải biết worker đang chạy code SHA nào; reload/invalidate sau artifact switch.
Đo p50/p95/p99, peak/RSS, query/lock và downstream quota cùng một workload.

## Sample: benchmark có evidence

```php
$start = hrtime(true);
$peakBefore = memory_get_peak_usage(true);

for ($i = 0; $i < 100; $i++) {
    runRepresentativeUseCase($fixture);
}

$elapsedMs = (hrtime(true) - $start) / 1e6;
printf("ms=%.2f peak_delta=%d\n",
    $elapsedMs,
    memory_get_peak_usage(true) - $peakBefore,
);
```

Đoạn này chỉ là microbenchmark trong một process; không suy ra p99/throughput production.
Load test cần concurrency, DB/provider topology, warm/cold state và fixture distribution.

## Case business: N+1 và OPcache

OPcache không cứu được API Resource phát sinh 200 query. Trace query count/time, eager
load/index/payload rồi benchmark lại; nếu p99 vẫn xấu, kiểm tra lock/pool/downstream.

## Tips/tricks

- Deploy immutable artifact và reload worker sau code switch.
- Không tắt timestamp validation nếu không có invalidation/restart discipline.
- Record PHP version, extensions, INI, dataset và release SHA.
- Tối ưu theo bottleneck đo được, không theo folklore.

## Verification matrix

| Scenario | Expected oracle |
|---|---|
| code deploy | worker chạy release SHA mới |
| cold/warm | benchmark ghi riêng hai trạng thái |
| p99 regression | trace được query/lock/I/O root cause |
| memory growth | slope/RSS có ngưỡng và restart policy |
| config change | invalidation/reload có evidence |

Performance report phải ghi workload và giới hạn; không dùng một con số benchmark để khẳng định production capacity.

## Tài liệu gốc

- [PHP OPcache](https://www.php.net/manual/en/book.opcache.php)
- [PHP performance](https://www.php.net/manual/en/features.gc.performance-considerations.php)
- [PHP memory](https://www.php.net/manual/en/ref.memory.php)

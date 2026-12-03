# PHP process, runtime và memory lifecycle

## Bản chất

PHP code chạy trong process model, không phải một “request machine” duy nhất. FPM
worker phục vụ nhiều request theo thời gian; CLI thường kết thúc sau command; queue
worker là process dài hạn. Cùng một static, global hoặc service singleton có
lifetime khác nhau tùy entry point.

| Runtime | Lifecycle | Rủi ro |
|---|---|---|
| FPM | worker xử lý nhiều request | static/request state leak |
| CLI | process theo command | memory/exit code |
| Queue worker | nhiều message/job | memory growth, stale state |
| Long-lived server | nhiều request/coroutine | shared mutable state |

## Flow memory

```text
request/job → allocate zval/object/array → references/closures giữ sống
→ work complete → reference count giảm → cycle collector → process reclaim
```

PHP reference counting thu hồi object khi không còn reference; circular reference
cần cycle collector. Process dài hạn phải đo RSS theo số job/request và restart
policy, không giả định GC sẽ trả toàn bộ memory cho OS ngay lập tức.

## Hooks và best practice

- `register_shutdown_function` phù hợp cleanup/diagnostic cuối process, không thay
  transaction hoặc durable queue.
- `gc_status`, `gc_collect_cycles` dùng cho diagnosis, không phải chiến lược chữa
  memory leak.
- Signal handler trong CLI/worker cần idempotent: đánh dấu draining rồi không nhận
  job mới, hoàn thành/terminate theo timeout.
- Giới hạn batch, đóng file/cursor, unset buffer lớn và restart worker theo RSS.

Long-lived process tăng throughput vì giảm bootstrap, nhưng tăng leak surface và
stale state. Test hai job/request liên tiếp khác tenant, exception path, signal và
memory plateau.

## Case: import worker tăng memory

Nếu parser stream nhưng code gom toàn bộ rows vào array hoặc giữ exception/log
context chứa payload, memory vẫn tăng. Trace parser → validator → batch buffer → DB
write → logger; mỗi boundary phải có cap và cleanup.

## So sánh runtime và business consequence

FPM phù hợp request stateless; CLI phù hợp migration/one-shot; worker phù hợp retryable async; long-lived server phù hợp latency/throughput nhưng cần state isolation. Không đưa payment commit vào shutdown hook vì process chết có thể làm mất intent.

Queue worker nên xử lý `SIGTERM` theo draining: ngừng nhận job mới, cho job hiện tại hoàn tất trong grace period, rồi exit để supervisor khởi động lại. `register_shutdown_function` chỉ nên ghi diagnostic cuối cùng.

## Sample đo memory

`$before = memory_get_usage(true);` → chạy một batch → `$peak = memory_get_peak_usage(true);` → ghi item count, duration và RSS. So sánh nhiều batch để tìm slope; một peak đơn lẻ không chứng minh leak.

## Case và checklist

Case invoice worker giữ static `$customers` khiến tenant/job sau đọc cache cũ. Xóa state theo job hoặc giới hạn cache bằng key/version; test job A rồi B trong cùng process, exception giữa chừng và worker restart.

## Sample: worker có lifecycle rõ

```php
final class ImportWorker
{
    private bool $draining = false;

    public function stopAccepting(): void
    {
        $this->draining = true;
    }

    public function run(iterable $jobs): void
    {
        foreach ($jobs as $job) {
            if ($this->draining) {
                break;
            }

            try {
                $this->handle($job);
            } finally {
                $this->resetPerJobState();
            }
        }
    }
}
```

Đây là pseudocode lifecycle, không phải queue implementation hoàn chỉnh. Điểm quan
trọng là state request/job không được sống qua iteration kế tiếp và signal chỉ chuyển
worker sang draining; supervisor mới chịu trách nhiệm restart.

## Case business: import theo batch

Import 1 triệu dòng cần cân bằng throughput, memory và retry. Batch 500–2.000 row
giảm transaction overhead nhưng nếu batch quá lớn sẽ tăng lock/memory và retry lại
quá nhiều dữ liệu. Ghi checkpoint `(import_id, last_source_row)` và unique key theo
source row để process crash có thể resume mà không duplicate.

## Tips/tricks

- Log memory trước/sau batch và peak/RSS, không chỉ `memory_get_usage()` một lần.
- `unset` biến lớn sau batch chỉ có tác dụng nếu không còn closure/collection giữ nó.
- Worker restart là safety valve; không dùng restart để che leak chưa tìm nguyên nhân.
- `SIGTERM` cần grace period nhỏ hơn orchestrator termination window.
- Đọc thêm [COW/GC](02-memory-cow-gc.md), [streams](10-streams-io-csv.md) và [OPcache](11-opcache-performance.md).

## Tài liệu gốc

- [PHP variables](https://www.php.net/manual/en/language.variables.php)
- [PHP garbage collection](https://www.php.net/manual/en/features.gc.php)
- [PHP memory limit](https://www.php.net/manual/en/ini.core.php#ini.memory-limit)

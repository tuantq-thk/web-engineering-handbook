# Cache, lock và atomic operation

Cache-aside:

```text
read cache → miss → read source of truth → set TTL → return
```

Cache không phải source of truth cho inventory, balance hay permission. Key phải
bao gồm tenant/actor khi response phụ thuộc scope.

## Lock

```php
$lock = Cache::lock('report:'.$reportId, 120);

if ($lock->get()) {
    try {
        $this->generateReport($reportId);
    } finally {
        $lock->release();
    }
}
```

TTL là recovery boundary nếu process chết. Owner token phải được giữ đúng khi
release; `forceRelease()` có thể phá lock của process khác.

## Điều lock không giải quyết

Lock giảm duplicate work nhưng không bảo vệ database invariant duy nhất. Crash sau
external side effect trước release vẫn có thể retry; operation quan trọng cần
idempotency key/unique constraint.

`add`, increment/decrement và lock có atomic semantics theo driver; compound
read-modify-write vẫn cần transaction/atomic command phù hợp.

## Test

Test cache miss/hit, stale data sau write, lock timeout, process crash, two workers
tranh lock, tenant cache-key isolation và behavior khi cache backend down.

## Cache API phổ biến

\`\`\`php
Cache::put('key', $value, now()->addMinutes(10));
Cache::add('key', $value, 60);       // chỉ set nếu chưa tồn tại
Cache::remember('key', 60, $loader);
Cache::rememberForever('key', $loader);
Cache::forget('key');
Cache::increment('attempts');
\`\`\`

'add()' hữu ích cho idempotency marker nhưng vẫn phải hiểu driver semantics.
'rememberForever' cần explicit invalidation. Cache tags tiện cho group invalidation
nhưng không được hỗ trợ đồng đều trên mọi driver; không đặt correctness lên tags.

## Lock get() và block()

get() không chờ: không lấy được lock thì caller tự quyết định skip/retry.
block(seconds) chờ có giới hạn, phù hợp critical section ngắn; luôn đặt lock TTL
đủ dài nhưng không vô hạn.

## So sánh các cơ chế đồng thời

| Cơ chế | Bảo vệ | Phạm vi |
|---|---|---|
| DB row lock | database invariant | transaction |
| cache lock | duplicate work | distributed process |
| unique job | duplicate enqueue | queue identity |
| idempotency key | duplicate command | business operation |

Một order payment có thể cần cả bốn; không cơ chế nào thay thế hoàn toàn cơ chế khác.

## Bản chất cache consistency

Cache-aside chấp nhận stale window giữa database write và invalidation. Write
path phải quyết định thứ tự: commit source trước, sau đó invalidate/update cache;
không commit cache trước database rồi coi cache là truth. Stampede xảy ra khi key
hết hạn và nhiều request cùng load source; lock/coalescing chỉ giảm tải, không sửa
data correctness.

## Case: dashboard theo tenant

Key phải gồm tenant, role/filter version và schema version. Khi user bị revoke
quyền, invalidation phải xảy ra hoặc endpoint fail closed. Test cache key collision,
stale permission, Redis down và fallback database; không chỉ test cache hit.

## Ưu và nhược điểm

Cache giảm latency/read load nhưng tăng invalidation complexity, memory cost và
staleness. Lock giảm duplicate work nhưng thêm contention và deadlock-like waiting.
Nếu source query đã đủ nhanh, không thêm cache chỉ vì “Redis nhanh hơn”.

## Hooks, ưu nhược và best practice

Nắm remember, flexible, add, put, increment, lock, block, owner, restoreLock, Cache::lock và rate limiter atomic operation. Cache trả freshness trade-off; lock trả mutual exclusion trong phạm vi store; không cái nào tự tạo transaction với DB.

Cache tăng tốc nhưng stale/poison/outage vẫn xảy ra. Lock chống double work nhưng cần TTL, owner release và fencing nếu work dài. Đặt key schema, version, TTL, stampede policy, negative cache và fallback; test nhiều process với driver thật.

## Tài liệu gốc

- [Laravel cache](https://laravel.com/docs/13.x/cache)
- [Atomic locks](https://laravel.com/docs/13.x/cache#atomic-locks)
- [Laravel rate limiting](https://laravel.com/docs/13.x/rate-limiting)
- [Redis](https://laravel.com/docs/13.x/redis)

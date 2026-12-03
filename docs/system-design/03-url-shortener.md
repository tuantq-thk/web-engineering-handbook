# System design: URL shortener

## 1. Functional requirements, scope và NFR

### Functional scope

Create/update link, redirect bằng code, expiry/disable, custom alias và click analytics. Out of scope: crawler toàn bộ Internet, chống phishing bằng ML và exact analytics cross-region.

### NFR và estimation

| Thông số | Giả định | Ý nghĩa |
|---|---:|---|
| Create rate | 1k/s | Write/code allocation cần unique constraint |
| Redirect rate | 100k/s | Read-heavy; origin DB không được nhận toàn bộ traffic |
| Redirect latency | p99 < 50ms | Mục tiêu tại edge/cache, không phải analytics write |
| Analytics consistency | eventual | Click có thể trễ vài giây/phút |
| Revoke SLA | theo policy | TTL/cache invalidation phải phù hợp mức khẩn cấp |

Tỷ lệ read/write xấp xỉ `100:1`; vì vậy cache hit ratio và hot-key behavior quan trọng hơn việc sớm shard bảng links.

## 2. Data model

```text
links(id, code UNIQUE, owner_id, target_url, status, expires_at, version, created_at)
click_events(id, code, occurred_at, coarse_country, user_agent_hash)
```

### Vai trò từng model

| Model/layer | Dùng để làm gì | Constraint |
|---|---|---|
| `links` | Mapping code → target URL và quyền quản lý | unique `code`, index status/expiry |
| `click_events` | Raw event cho analytics eventual | append-only, retention/partition theo thời gian |
| Cache mapping | Hấp thụ redirect hot path | TTL/invalidation, không phải source of truth |

`click_events` không nằm trong transaction redirect; analytics backend down không được làm redirect fail.

Code random/base62 tránh lộ cardinality; custom alias unique conflict. Target URL allowlist scheme/host policy để chống phishing/open redirect.

## 3. API/flow

```text
POST /links       validate target + generate/claim code
GET  /{code}      cache lookup → status/expiry check → 302
PATCH /links/{id} disable/expire
GET /links/{id}/stats async analytics read model
```

Redirect không chờ analytics: enqueue event hoặc edge log. 302 dễ revoke/change target; 301 cache mạnh nhưng khó revoke.

```mermaid
flowchart LR
    C[Browser] --> E[CDN/cache]
    E -->|hit| R[302 redirect]
    E -->|miss| A[Laravel redirect endpoint]
    A --> D[(Links DB)]
    A --> R
    R --> Q[Async click event]
    Q --> S[(Analytics store)]
    X[Disable link] --> I[Invalidate cache]
    I --> E
```

## 4. Concurrency/failure

Collision retry bounded + unique constraint; two custom alias requests: one success/one conflict. Negative cache ngắn; disable phải invalidate hoặc origin fail-closed nếu revoke tức thì.

## 5. Scaling và security

Redis/CDN cache active mapping, DB primary create/read replica if lag acceptable. Rate-limit create/redirect abuse, block private/unsafe targets, hash coarse analytics, avoid code enumeration.

## 6. Testing

Test collision, expiry boundary, stale cache sau revoke, target validation, analytics queue down, code enumeration và redirect p99. Dùng load test cho hot key; unit test không chứng minh cache eviction.

## 7. Monitoring

Theo dõi cache hit/miss, redirect latency, origin fallback, abuse rate, expired links, invalid target và analytics lag.

## 8. Trade-offs

Random code + cache là baseline; hashids dễ đoán nếu salt yếu. Analytics exact tốn storage/IO; sampling giảm cost nhưng thay đổi metric semantics.

## 9. Interview walkthrough và code path

Create phải validate scheme (`https`/`http`), normalize URL theo policy rồi claim code bằng unique index. Redirect chỉ đọc cache mapping, kiểm tra status/expiry và trả `302`; click event là side effect không nằm trên critical path.

```php
public function redirect(string $code): RedirectResponse
{
    $link = $this->cache->remember("link:$code", 30, fn () =>
        Link::query()->where('code', $code)->first()
    );
    abort_unless($link && $link->active() && ! $link->expired(), 404);
    ClickRecorded::dispatch($code, now())->onQueue('analytics');
    return redirect()->away($link->target_url, 302);
}
```

Negative-cache `404` thật ngắn để không che link vừa tạo. Khi revoke, xóa cache trước hoặc origin kiểm tra version; cache CDN không thể hứa revoke tức thì nếu TTL dài.

## 10. Test oracle và vận hành

### Test oracle

- Collision đồng thời: chỉ một code/alias thắng unique constraint.
- Revoke sau cache hit: không vượt quá revoke SLA.
- Target private/unsafe: bị reject trước khi redirect.
- Analytics queue down: redirect vẫn thành công, event được retry/DLQ.
- Code enumeration: rate limit và response không làm lộ cardinality.

### Vận hành

Theo dõi redirect p50/p99, cache hit/miss, origin fallback, invalid target rate, abuse/IP rate và analytics lag. Trigger sharding là write/analytics pressure hoặc hot-key, không phải chỉ số link tổng.

## Laravel implementation

Dùng route model binding chỉ khi lookup có policy phù hợp; redirect public nên query theo indexed `code` và tự kiểm tra `status/expired_at`. `Cache::remember()` phù hợp cho mapping nhỏ; invalidation phải nằm trong command disable, không trông chờ TTL.

```php
Route::get('/{code}', RedirectController::class)->whereAlphaNumeric('code');

$link = Cache::remember("short:$code", now()->addMinutes(5),
    fn () => Link::where('code', $code)->first());
```

Dùng `RateLimiter::for()` cho create và abuse redirect; dùng `Http::fake()` cho URL safety check nếu có remote metadata. Test `Cache::fake()`/real Redis integration riêng vì fake không chứng minh behavior eviction hoặc lock.

## 11. Hardcore production cases

| Tình huống | Cách xử lý |
|---|---|
| Một link viral tạo hot key | CDN/Redis cache và request coalescing; không query DB mỗi hit |
| Revoke khi CDN còn TTL | Purge/invalidate; nếu revoke tức thì phải origin-check version |
| Alias collision burst | Unique index + bounded retry, trả 409 rõ ràng |
| Open redirect/SSRF abuse | Allowlist scheme/host, không fetch target tùy tiện |
| Analytics provider down | Redirect vẫn 302; event durable queue/DLQ |
| Bot enumeration | Rate limit, code đủ entropy, response timing ổn định |

Laravel không nên dùng route model binding cho public redirect nếu binding tạo query/policy không cần thiết trên hot path; lookup theo indexed code và cache mapping predictable hơn.

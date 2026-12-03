# Laravel implementation reference cho 12 bài System Design

Tài liệu này là lớp **chuyển thiết kế thành Laravel application**. Mỗi API ở đây được đặt vào đúng boundary: database bảo vệ invariant dữ liệu, queue xử lý công việc bất đồng bộ, event phát tín hiệu cho consumer, cache lock điều phối cạnh tranh, policy bảo vệ resource và test fake chỉ chứng minh seam của ứng dụng.

> **Phiên bản và giới hạn nguồn:** baseline của handbook hiện là Laravel **13.x**, PHP 8.3+; các link versioned bên dưới trỏ tới tài liệu/source 13.x. Một số tên method/contract có thể thay đổi giữa major versions; hãy kiểm tra `composer.lock` và upgrade guide của project trước khi copy code. Trong phiên này môi trường không truy cập được web search (lỗi `error decoding response body`), vì vậy chưa thể live-fetch để xác nhận patch version hoặc thay đổi mới nhất. Các link được giữ ở nguồn chính thức; phần “source framework” trỏ tới repository `laravel/framework`.

## Cách đọc trong interview

Không bắt đầu bằng câu “Laravel có facade nào”. Hãy bắt đầu bằng invariant và failure boundary:

1. Dữ liệu nào phải atomic trên cùng database connection?
2. Side effect nào được phép eventual và retry?
3. Nếu request/worker chạy hai lần, key nào biến lần thứ hai thành replay an toàn?
4. Nếu external provider timeout sau khi đã xử lý, trạng thái local nào biểu diễn “unknown”?
5. API Laravel nào chỉ là orchestration, và constraint nào mới là authority?

Ví dụ: `DB::transaction()` không làm HTTP call trở nên rollbackable; `afterCommit` không phải outbox; `Queue::fake()` không chứng minh provider đã gửi email; `Cache::lock()` không thay thế unique index.

## 1. Database transaction, row lock và atomic write

**Nguồn chính thức:** [Database - Transactions](https://laravel.com/docs/13.x/database#database-transactions), [Pessimistic Locking](https://laravel.com/docs/13.x/queries#pessimistic-locking), [Upserts](https://laravel.com/docs/13.x/queries#upserts), [Laravel source: ManagesTransactions](https://github.com/laravel/framework/blob/13.x/src/Illuminate/Database/Concerns/ManagesTransactions.php), [source: Query Builder](https://github.com/laravel/framework/blob/13.x/src/Illuminate/Database/Query/Builder.php).

### Bản chất và lựa chọn

- `DB::transaction($callback)` commit khi callback hoàn tất; exception làm rollback rồi được ném lại. Có thể truyền `attempts` để Laravel retry transaction khi gặp deadlock/concurrency error.
- `lockForUpdate()` tạo pessimistic row lock. Nó chỉ có ý nghĩa khi query và mutation chạy **bên trong cùng transaction**, trên cùng connection. Đọc lock ngoài transaction rồi update sau đó vẫn có race.
- `sharedLock()` phù hợp khi muốn ngăn dữ liệu bị sửa trong lúc đọc, nhưng không tự bảo đảm snapshot business.
- `upsert()` là bulk write atomic theo unique key của database; nhanh cho ingestion/idempotency nhưng không tương đương với chạy từng model và có thể bỏ qua model event/observer.
- Unique index, foreign key, check constraint là lớp cuối cùng. Application check trước insert chỉ tối ưu UX, không phải proof chống race.

### Mẫu Laravel nhỏ: reserve inventory

```php
use Illuminate\Support\Facades\DB;

$reservation = DB::transaction(function () use ($sku, $quantity, $orderId) {
    $stock = DB::table('inventories')
        ->where('sku', $sku)
        ->lockForUpdate()
        ->first();

    if (! $stock || $stock->available < $quantity) {
        throw new RuntimeException('inventory_unavailable');
    }

    DB::table('inventories')->where('sku', $sku)->update([
        'available' => $stock->available - $quantity,
        'reserved' => $stock->reserved + $quantity,
        'updated_at' => now(),
    ]);

    DB::table('reservations')->insert([
        'order_id' => $orderId,
        'sku' => $sku,
        'quantity' => $quantity,
        'status' => 'reserved',
        'created_at' => now(),
        'updated_at' => now(),
    ]);

    return true;
}, attempts: 3);
```

**Lưu ý triển khai:** giữ transaction ngắn; không gọi payment, HTTP, mail, object storage hoặc queue broker trong transaction. Nếu cần ghi DB rồi phát message đáng tin cậy, ghi outbox trong transaction và có publisher/reconciliation riêng. `afterCommit` chỉ trì hoãn dispatch tới sau commit; nó không tự tạo durable outbox.

**Áp dụng:** bài 01 đặt hàng, 02 thanh toán, 07 CSV import, 10 high-throughput API khi ghi counter, 11 duplicate order và 12 multi-tenant RBAC khi tạo membership/audit.

## 2. Queue, retry, backoff, failed jobs và after-commit

**Nguồn chính thức:** [Queues](https://laravel.com/docs/13.x/queues), [Job Batching](https://laravel.com/docs/13.x/queues#job-batching), [Laravel source: Worker](https://github.com/laravel/framework/blob/13.x/src/Illuminate/Queue/Worker.php), [source: CallQueuedHandler](https://github.com/laravel/framework/blob/13.x/src/Illuminate/Queue/CallQueuedHandler.php).

### Bản chất

- Queue tách latency của user request khỏi công việc chậm; queue không làm side effect tự idempotent.
- `$tries` giới hạn attempts; `backoff()` định delay; `retryUntil()` đặt deadline; `failed(Throwable $e)` chạy khi job bị đánh dấu failed. `failed()` không được là nơi duy nhất chứa cleanup bắt buộc vì process có thể chết trước khi callback chạy.
- `release($delay)` trả job về queue; `delete()` bỏ job; throw exception để worker áp dụng retry policy.
- `ShouldQueue` biến listener/notification/job thành asynchronous work. Với dữ liệu cần thấy commit trước, dùng `afterCommit()`, `ShouldHandleEventsAfterCommit` hoặc cấu hình queue connection phù hợp.
- Một job có thể chạy lại sau timeout, visibility timeout hoặc worker crash. Handler phải nhận ID/version, kiểm tra state và ghi idempotency/operation record.

### Mẫu job có bounded retry

```php
final class TranscodeVideo implements ShouldQueue
{
    use Queueable;

    public int $tries = 5;
    public int $timeout = 120;

    public function __construct(public readonly int $videoId) {}

    public function backoff(): array
    {
        return [10, 30, 120, 300];
    }

    public function handle(VideoEncoder $encoder): void
    {
        $video = Video::query()->findOrFail($this->videoId);

        if ($video->processing_status === 'ready') {
            return; // replay-safe
        }

        $video->update(['processing_status' => 'processing']);
        $result = $encoder->transcode($video->source_path);
        $video->forceFill($result->toArray() + ['processing_status' => 'ready'])->save();
    }

    public function failed(Throwable $e): void
    {
        Video::whereKey($this->videoId)->update(['processing_status' => 'failed']);
    }
}
```

**Trick:** timeout của job phải nhỏ hơn visibility timeout của queue driver; nếu ngược lại, message có thể bị giao cho worker thứ hai khi worker đầu chưa dừng. Retry transient error, không retry validation/permission/poison payload. Với external side effect, dùng provider idempotency key hoặc local operation table trước khi retry.

**Áp dụng:** 01 order outbox, 02 payment reconciliation, 04 video pipeline, 05 notification, 07 CSV chunks, 08 bulk email, 09 Chatwork delivery, 10 load shedding/background read model.

## 3. Events, listeners và domain boundary

**Nguồn chính thức:** [Events](https://laravel.com/docs/13.x/events), [Events and Database Transactions](https://laravel.com/docs/13.x/events#handling-events-after-commit), [source: Dispatcher](https://github.com/laravel/framework/blob/13.x/src/Illuminate/Events/Dispatcher.php).

- Event mô tả fact đã xảy ra; listener thực hiện phản ứng. Đừng dùng listener order để thay thế business transaction.
- Listener sync phù hợp cho logic ngắn và cần lỗi quay về request; listener `ShouldQueue` phù hợp side effect chậm.
- `ShouldDispatchAfterCommit` trì hoãn việc dispatch event tới sau commit; `ShouldHandleEventsAfterCommit` trì hoãn queued listener xử lý event tới sau commit.
- Event discovery/manual registration là wiring, không phải durability. Nếu không được phát, broker lỗi hoặc process chết trước dispatch thì event mất; outbox giải quyết gap đó.
- Event class nên chứa ID/version cần thiết, tránh serialize toàn bộ graph model lớn hoặc payload chứa secret.

```php
final class OrderPaid implements ShouldDispatchAfterCommit
{
    public function __construct(
        public readonly int $orderId,
        public readonly int $version,
    ) {}
}

final class SendReceipt implements ShouldQueue, ShouldHandleEventsAfterCommit
{
    public function handle(OrderPaid $event): void
    {
        // Reload by ID; authorize current state; make operation idempotent.
    }
}
```

**Áp dụng:** event `OrderCreated/PaymentCaptured`, `VideoReady`, `ImportCompleted`, `TaskUpdated`, notification fan-out và audit trail. Event dùng để tách module; outbox dùng khi không được mất intent.

## 4. Cache lock và phối hợp cạnh tranh

**Nguồn chính thức:** [Atomic Locks](https://laravel.com/docs/13.x/cache#atomic-locks), [Cache](https://laravel.com/docs/13.x/cache), [source: Lock contract](https://github.com/laravel/framework/blob/13.x/src/Illuminate/Contracts/Cache/Lock.php).

- `Cache::lock($name, $seconds)` tạo mutual exclusion dựa trên cache backend hỗ trợ atomic lock.
- `get(Closure)` tự acquire/release; `block($wait, Closure)` chờ tối đa thời gian; `owner()` và `restoreLock()` dùng khi acquire ở request nhưng release ở job khác.
- Lock name phải bao gồm tenant/resource và version nếu cần; TTL phải lớn hơn critical section nhưng có giới hạn để tránh dead lock vĩnh viễn.
- Lock không thay transaction, unique index hoặc fencing token. Nếu process pause quá TTL, worker khác có thể vào; không dùng lock đơn độc cho money correctness.

```php
Cache::lock("tenant:{$tenantId}:report:{$reportId}", 120)->block(5, function () {
    // Re-check state inside the lock, then persist a durable result.
});
```

**Áp dụng:** 03 slug generation/cache fill, 04 một video không transcode trùng, 05 notification dedupe, 07 một import không chạy hai lần, 08 campaign batch, 09 alert cooldown và 11 chống duplicate request.

## 5. Rate limiting và backpressure

**Nguồn chính thức:** [Rate Limiting](https://laravel.com/docs/13.x/routing#rate-limiting), [Redis Rate Limiting](https://laravel.com/docs/13.x/queues#rate-limiting), [source: RateLimiter](https://github.com/laravel/framework/blob/13.x/src/Illuminate/Cache/RateLimiter.php).

- Named limiter gom policy theo route/use case; key nên phản ánh actor + tenant + operation, không chỉ IP.
- Rate limit bảo vệ admission, không đảm bảo downstream capacity. Cần queue depth, provider quota, circuit breaker hoặc load shedding cho bước sau.
- Giữ response `429`, `Retry-After` và metric theo limiter name. Cẩn thận NAT/shared IP, attacker đổi IP và tenant lớn lấn tenant nhỏ.

```php
RateLimiter::for('checkout', function (Request $request) {
    return Limit::perMinute(30)->by(
        ($request->user()?->getAuthIdentifier() ?? $request->ip())
        . ':tenant:' . $request->user()?->tenant_id
    );
});
```

**Áp dụng:** 01/02 checkout-payment, 03 redirect/create abuse, 04 upload initiate, 05/08 notification/email quota, 09 alert ingress và 10 high-throughput API.

## 6. Signed URLs và temporary storage URLs

**Nguồn chính thức:** [URL Generation](https://laravel.com/docs/13.x/urls#signed-urls), [Filesystem - Temporary URLs](https://laravel.com/docs/13.x/filesystem#temporary-urls), [source: UrlGenerator](https://github.com/laravel/framework/blob/13.x/src/Illuminate/Routing/UrlGenerator.php).

- `URL::signedRoute()` tạo URL có chữ ký; `temporarySignedRoute()` thêm expiration. Middleware `signed` xác thực signature/expiry.
- Signed URL chứng minh URL do app phát hành, không tự thay authorization resource. Khi route có user/tenant, vẫn kiểm tra ownership/permission và tránh để token mang dữ liệu nhạy cảm.
- `Storage::temporaryUrl()` tạo bearer URL cho object storage; TTL ngắn giảm rủi ro nhưng không revoke được URL đã phát. Tránh log query string.
- Direct upload/download giảm tải PHP; server vẫn tạo record, validate MIME/size/name và scan object sau upload. Không tin extension từ client.

```php
$uploadUrl = Storage::disk('s3')->temporaryUrl(
    "tenants/{$tenantId}/uploads/{$uuid}",
    now()->addMinutes(10)
);

$downloadUrl = URL::temporarySignedRoute(
    'video.download', now()->addMinutes(5), ['video' => $video->id]
);
```

**Áp dụng:** 04 video multipart/direct upload, 07 CSV upload, 08 campaign assets, 12 tenant-scoped exports và 03 short-link admin tools.

## 7. Notifications và Mail

**Nguồn chính thức:** [Notifications](https://laravel.com/docs/13.x/notifications), [Mail](https://laravel.com/docs/13.x/mail), [Mail - Queueing](https://laravel.com/docs/13.x/mail#queueing-mail), [source: Notification](https://github.com/laravel/framework/blob/13.x/src/Illuminate/Notifications/Notification.php).

- Notification tách message khỏi channel; `via($notifiable)` quyết định channel theo user preference/state.
- Implement `ShouldQueue` để gửi async; chọn queue/connection bằng `onQueue`/`onConnection` khi cần phân luồng. Notification queued vẫn cần idempotency ở delivery layer.
- Mail provider acceptance không đồng nghĩa inbox delivery. Lưu `delivery_id/status`, xử lý bounce/complaint/unsubscribe và retry theo lỗi transient.
- Không gửi notification trong transaction trước commit. Dispatch sau commit hoặc qua outbox; nếu user vừa bị disable, listener phải re-check policy.

```php
final class PaymentReceipt extends Notification implements ShouldQueue
{
    use Queueable;

    public function via(object $notifiable): array
    {
        return $notifiable->prefers_email ? ['mail'] : [];
    }

    public function toMail(object $notifiable): MailMessage
    {
        return (new MailMessage)->subject('Payment receipt')
            ->line('Your payment was recorded.');
    }
}
```

**Áp dụng:** 01 receipt, 02 payment status, 05 multi-channel notification, 08 bulk email và 09 alert Chatwork/email.

## 8. Authorization, policies và tenant boundary

**Nguồn chính thức:** [Authorization](https://laravel.com/docs/13.x/authorization), [Policies](https://laravel.com/docs/13.x/authorization#creating-policies), [Form Request Authorization](https://laravel.com/docs/13.x/validation#authorizing-form-requests), [source: Gate](https://github.com/laravel/framework/blob/13.x/src/Illuminate/Auth/Access/Gate.php).

- Authentication trả lời “ai là principal”; policy trả lời “principal này có được action trên resource không”. Hai lớp không thay thế query scope.
- `authorize()` trong Form Request nên chặn sớm; controller có thể dùng `$this->authorize()` hoặc `can` middleware. Policy vẫn phải kiểm tra tenant/resource ownership.
- Không lấy `tenant_id`, `owner_id`, `role` từ body để tin. Resolve tenant từ trusted host/session/token, query resource trong tenant scope, rồi policy action.
- `before`/super-admin cần được audit kỹ; bypass policy dễ tạo IDOR. Dữ liệu trả về cũng cần Resource/serialization tránh leak field.

```php
final class UpdateTaskRequest extends FormRequest
{
    public function authorize(): bool
    {
        return $this->user()->can('update', $this->route('task'));
    }
}
```

**Áp dụng:** tất cả 12 bài; đặc biệt 01/02 order-payment, 06 task, 09 monitoring console, 12 multi-tenant RBAC và 04/07 private files/imports.

## 9. Scheduler và overlap prevention

**Nguồn chính thức:** [Task Scheduling](https://laravel.com/docs/13.x/scheduling), [Preventing Task Overlaps](https://laravel.com/docs/13.x/scheduling#preventing-task-overlaps), [source: EventMutex](https://github.com/laravel/framework/blob/13.x/src/Illuminate/Console/Scheduling/EventMutex.php).

- Scheduler chỉ tick command/job theo lịch; công việc dài nên dispatch job và để worker xử lý.
- `withoutOverlapping()` ngăn cùng task chạy đồng thời bằng cache mutex; TTL/cleanup phải được vận hành khi deploy hoặc crash.
- `onOneServer()` tránh nhiều scheduler node cùng phát một lịch, yêu cầu shared cache. Nó không thay idempotency trong job.
- `runInBackground()` phù hợp command không cần block scheduler; vẫn phải có process supervision, timeout và output strategy.

```php
Schedule::job(new ReconcilePayments)
    ->everyFiveMinutes()
    ->withoutOverlapping(10)
    ->onOneServer();
```

**Áp dụng:** 02 reconcile payment, 04 retry processing, 07 stale import cleanup, 08 campaign batches, 09 alert digest, 10 cache warming và 11 idempotency record pruning.

## 10. HTTP, queue, event, notification và storage testing

**Nguồn chính thức:** [HTTP Tests](https://laravel.com/docs/13.x/http-tests), [HTTP Client Testing](https://laravel.com/docs/13.x/http-client#testing), [Queue Testing](https://laravel.com/docs/13.x/queues#testing), [Event Testing](https://laravel.com/docs/13.x/events#testing), [Notification Testing](https://laravel.com/docs/13.x/notifications#testing), [Mail Testing](https://laravel.com/docs/13.x/mail#testing), [Filesystem Testing](https://laravel.com/docs/13.x/filesystem#testing), [Database Testing](https://laravel.com/docs/13.x/database-testing).

### Fake chứng minh điều gì?

| Fake/assertion | Chứng minh được | Không chứng minh được |
|---|---|---|
| `Queue::fake()` | job được dispatch, payload/chain/queue | worker chạy, retry, provider side effect |
| `Event::fake()` | event được dispatch đúng lúc | listener thật đã xử lý |
| `Notification::fake()` | notification/channel/recipient | SMTP/provider delivery |
| `Mail::fake()` | Mailable được gửi/queued | inbox deliverability |
| `Http::fake()` | request/response mapping, retry path | nhà cung cấp thật và network |
| `Storage::fake()` | object path/content/visibility ở test disk | quyền IAM, S3 presigned behavior |

### Test tối thiểu cho vertical slice

```php
public function test_checkout_is_idempotent(): void
{
    Queue::fake();

    $payload = ['cart_id' => 10];
    $first = $this->withHeader('Idempotency-Key', 'k-1')
        ->postJson('/api/orders', $payload)->assertCreated();
    $second = $this->withHeader('Idempotency-Key', 'k-1')
        ->postJson('/api/orders', $payload)->assertOk();

    $this->assertSame($first->json('data.id'), $second->json('data.id'));
    Queue::assertPushed(CreatePaymentIntent::class, 1);
}
```

Phải bổ sung integration test với database thật cho unique constraint, deadlock/lock wait, transaction rollback, queue worker retry, signed URL expiry và webhook replay. Load test mới chứng minh throughput; fake không phải load test.

## 11. Mapping Laravel API vào 12 bài

| Bài | Laravel patterns chính | Invariant/test cần ưu tiên |
|---|---|---|
| 01. Ordering | transaction, `lockForUpdate`, outbox, policy, queue after commit | inventory không âm; retry không tạo order thứ hai |
| 02. Payment | transaction, provider idempotency, queued reconciliation, scheduler, webhook auth | không capture hai lần; timeout chuyển `unknown` |
| 03. URL shortener | unique index/upsert, cache, rate limiter, signed admin URL | slug không collision; redirect hot path không chạm DB mỗi lần |
| 04. Video | temporary URL, storage, queued pipeline, retry/backoff, lock | upload không cấp quyền ngoài tenant; transcode replay-safe |
| 05. Notification | Notification `ShouldQueue`, event after commit, preference policy, provider retry | dedupe theo operation/channel; unsubscribe có hiệu lực |
| 06. Task management | policies, Form Request, transaction/version, event/listener, broadcast queue | không sửa chéo tenant; stale update trả conflict |
| 07. Large CSV | temporary upload URL, streaming job, batches, upsert, rate limit | resume từ checkpoint; row lỗi không làm mất toàn file |
| 08. Bulk email | queued notifications/mail, batches, scheduler, locks, rate limit | snapshot audience; quota/bounce/unsubscribe được tôn trọng |
| 09. Monitoring + Chatwork | queue retry, cache lock, rate limit, Notification/mail, scheduler | fingerprint dedupe; cooldown không nuốt alert mới |
| 10. High-throughput API | rate limiter, cache, read replica, queue, HTTP tests | p95/429 rõ; cache stale policy và invalidation có test |
| 11. Duplicate order | unique idempotency record, transaction, lock, replay response | same key + same hash replay; khác hash = conflict |
| 12. Multi-tenant RBAC | policies, Form Request, scoped query, cache key tenant, queued job context | không leak cross-tenant qua API/cache/job/export |

## 12. Checklist triển khai Laravel

### Correctness

- [ ] Unique index và foreign key đã tồn tại; không chỉ kiểm tra trong PHP.
- [ ] Transaction boundary không bao gồm network I/O.
- [ ] Mọi retryable side effect có idempotency key hoặc operation table.
- [ ] Job nhận ID/version và reload state; payload không chứa model graph/secret.
- [ ] Event sau commit/outbox có reconciliation khi broker/worker down.

### Security

- [ ] Policy + tenant scope chạy trước khi serialize/download/export.
- [ ] Signed URL có expiry; temporary object URL không được coi là authorization vĩnh viễn.
- [ ] Webhook verify raw body/signature/timestamp và chống replay.
- [ ] Rate limit theo actor/tenant/operation; log không chứa token/payment secret/PII không cần thiết.

### Operations

- [ ] Queue có timeout nhỏ hơn visibility timeout, bounded backoff và failed-job runbook.
- [ ] Shared cache đã cấu hình cho locks/`onOneServer`; TTL stale có cleanup.
- [ ] Scheduler chỉ có một authoritative tick hoặc đã dùng `onOneServer`.
- [ ] Dashboard theo dõi queue age, retry/failure, lock wait, DB deadlock, 429, provider latency, outbox lag và state age.
- [ ] Có reconciliation command chạy an toàn nhiều lần.

### Nguồn đọc tiếp theo

- [Laravel Documentation](https://laravel.com/docs)
- [Laravel Framework source](https://github.com/laravel/framework)
- [Laravel release notes](https://laravel.com/docs/releases)
- [Laravel upgrade guide](https://laravel.com/docs/upgrade)

Khi chốt implementation cho một project cụ thể, pin major version trong `composer.json`, đối chiếu upgrade guide tương ứng và chạy test trên chính queue/cache/database driver đang deploy. Không coi URL tài liệu versionless là bằng chứng rằng mọi method tồn tại ở major cũ.

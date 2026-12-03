# PHP best practices: nguyên tắc, sample và decision guide

> Baseline: PHP 8.3+, Composer 2.x, web/CLI/queue worker. Đây là practice guide, không thay thế việc kiểm tra driver, extension, framework và runtime thật.

## Cách dùng bài này

Đừng áp dụng checklist như luật tuyệt đối. Mỗi quyết định cần trả lời: boundary nào, dữ liệu nào là untrusted, lifetime bao lâu, failure có retry không, invariant nằm ở code hay database, và bằng chứng nào chứng minh behavior.

```text
input → normalize/validate → domain invariant → persistence
      → external side effect → retry/reconcile → observable result
```

## 1. Coding boundary và type

### Nên làm

- Dùng `declare(strict_types=1)` trong file application/domain mới.
- Type-hint parameter/return/property; dùng interface ở boundary thật sự có nhiều implementation.
- Dùng `final` cho value object/service không chủ ý extension.
- Dùng `readonly` cho data immutable, nhưng nhớ nested object vẫn có thể mutable.
- Dùng enum cho vocabulary hữu hạn; dùng policy/state machine cho transition.
- Dùng `Money` integer minor unit/value object, không dùng float cho tiền.

```php
declare(strict_types=1);

final readonly class Money
{
    public function __construct(
        public int $minor,
        public string $currency,
    ) {
        if ($minor < 0 || ! preg_match('/^[A-Z]{3}$/', $currency)) {
            throw new InvalidArgumentException('Invalid money');
        }
    }
}
```

### Tránh

- `mixed`, array shape và nullable lan vào domain chỉ để né thiết kế type.
- Type coercion ngầm cho boolean/ID/money từ HTTP.
- Interface cho mọi class dù không có variation/test seam.
- `@return` docblock mâu thuẫn với runtime type.

**Vì sao:** type rõ làm lỗi xuất hiện gần boundary; nhưng type không thay validation, database constraint hay authorization.

## 2. Input, text và serialization

Normalize một lần ở boundary, sau đó domain nhận canonical value. Phân biệt byte length với Unicode length; dùng `mb_strlen` khi rule tính theo người dùng. JSON decode với `JSON_THROW_ON_ERROR`, rồi validate shape/type.

```php
$data = json_decode($body, true, 512, JSON_THROW_ON_ERROR);
$email = strtolower(trim((string) ($data['email'] ?? '')));
if (! filter_var($email, FILTER_VALIDATE_EMAIL)) {
    throw new InvalidArgumentException('Invalid email');
}
```

- Reject unknown fields khi contract cần allowlist.
- Giới hạn body size, JSON depth, array item count và string length.
- Không dùng regex để parse JSON/HTML.
- Không `unserialize()` input từ client, cookie, upload hoặc webhook.
- Queue payload nên là scalar ID/version/operation key; worker load state mới.
- Version payload khi job/event sống qua deploy.

**Case:** client gửi `"false"`, `"0"`, `"1abc"` hoặc JSON `null`. Parse explicit rồi mới validate; không để truthiness quyết định quyền, tiền hoặc trạng thái.

## 3. Function, object và business logic

Function nên có một contract rõ: input, output, exception, side effect và idempotency. Business rule nên ở use case/domain service; controller/command chỉ orchestration.

```php
final class CapturePayment
{
    public function __construct(private PaymentGateway $gateway) {}

    public function handle(string $operationId, Money $amount): CaptureResult
    {
        // unique operation + provider idempotency nằm ở boundary persistence
        return $this->gateway->capture($operationId, $amount);
    }
}
```

Ưu tiên composition hơn inheritance/trait khi rule thay đổi theo plan/tenant. Trait không nên tự đọc request, DB hoặc global state. Constructor không gọi network/DB nặng; destructor không phải transaction hook.

**Tip:** nếu class có quá nhiều dependency, tách use case/adapter/query service; đừng giải quyết bằng service locator hoặc `app()` rải trong domain.

## 4. Error và exception

Phân loại trước khi catch:

| Loại | Hành động |
|---|---|
| Input/validation | trả contract, không retry |
| Domain conflict | 409/domain result |
| Transient I/O/deadlock | bounded retry nếu idempotent |
| Permanent provider/auth | fail/quarantine/alert |
| Programmer/engine error | fix code, không nuốt |

```php
try {
    $result = $gateway->capture($operationId, $amount);
} catch (TransientProviderException $e) {
    throw $e; // queue/retry boundary quyết định
} catch (PaymentDeclined $e) {
    return CaptureResult::declined($e->code());
}
```

- Catch ở nơi có thể quyết định recovery.
- Giữ previous exception khi wrap.
- Không trả `null` từ repository để che lỗi connection.
- Không retry authorization/validation.
- `finally` phải tránh throw che exception gốc.
- Log exception class/code/correlation ID; redact secret/PII.

## 5. Date/time và business calendar

- Lưu instant/event timestamp theo UTC hoặc offset rõ.
- Lưu timezone/business date riêng nếu UI hoặc policy phụ thuộc local time.
- Dùng `DateTimeImmutable` và inject clock trong domain.
- Test DST gap/fold, leap day, month-end, timezone conversion.
- Phân biệt “sau 24 giờ” với “ngày mai lúc 09:00 local”.

## 6. Memory, array và stream

Array là ordered hash map và có overhead; object assignment chia sẻ identity; array assignment có thể COW; generator lazy nhưng không tự bounded toàn pipeline.

```php
function rows(string $path): Generator
{
    $handle = fopen($path, 'rb');
    try {
        while (($row = fgetcsv($handle)) !== false) {
            yield $row;
        }
    } finally {
        fclose($handle);
    }
}
```

- Đặt batch cap và checkpoint.
- Đóng file/cursor bằng `finally`.
- Không `iterator_to_array()` dataset lớn.
- Đo peak/RSS theo batch, không chỉ memory đầu request.
- Xóa buffer lớn sau batch nếu không còn reference.
- Worker dài hạn cần memory slope và restart policy.

**Case:** generator parser nhưng `persist()` gom mọi row vào array vẫn làm memory tăng; trace parser → validation → buffer → DB → logger.

## 7. Database/PDO boundary

- Prepared statement bind values; table/column/order động phải allowlist.
- Set exception mode, charset, timeout và transaction policy rõ.
- Giữ transaction ngắn; không gọi network/file parser trong transaction.
- Unique/check/FK constraint là authority cho invariant cạnh tranh.
- Conditional update/version column cho optimistic concurrency.
- Hai transaction ở hai database không phải distributed transaction.

```php
$stmt = $pdo->prepare(
    'UPDATE orders SET status = :next WHERE id = :id AND status = :current'
);
$stmt->execute(['next' => 'paid', 'id' => $id, 'current' => 'pending']);
if ($stmt->rowCount() !== 1) {
    throw new LogicException('Stale transition');
}
```

## 8. Password, crypto và secret

| Nhu cầu | Primitive |
|---|---|
| Password | `password_hash/verify` |
| Random token | `random_bytes/random_int` |
| Message integrity | HMAC/`hash_hmac` |
| Equality secret | `hash_equals` |
| Encryption | AEAD/libsodium/OpenSSL mode đúng |

- Không dùng MD5/SHA1/custom salt cho password.
- Không commit/log secret/token.
- Ghi key ID/algorithm/version để rotate.
- Encryption không thay authorization.
- Password reset/token cần expiry, one-time consume và revoke.

## 9. Composer và release

- `composer.json` là constraint; `composer.lock` là resolved graph.
- Production dùng `composer install`, không update ngầm.
- Review lock diff và platform PHP/extensions.
- Clean install, autoload dump và package discovery trong CI.
- `autoload.files`/Composer plugin có thể chạy code sớm; review supply chain.
- Artifact ghi release SHA/PHP version/vendor lock.

## 10. Performance

OPcache giảm parse/compile, không chữa DB lock/N+1/network. Benchmark phải ghi workload, warm/cold state, PHP/extensions, driver, concurrency và p50/p95/p99 khi cần.

- Profile trước khi tối ưu.
- Tách CPU, memory, I/O, DB, lock và downstream latency.
- Không tăng worker trước khi kiểm tra DB pool/quota.
- Reload worker/invalidate OPcache theo deploy discipline.
- Microbenchmark không phải capacity proof.

## 11. Testing và evidence

| Claim | Evidence tối thiểu |
|---|---|
| Pure logic/type | unit edge cases |
| Autoload/dependency | clean install/artifact smoke |
| DB transaction | real driver/concurrency |
| Queue payload | serialize/worker integration |
| Memory | large fixture + peak/RSS |
| Security | negative actor/replay/input tests |

Fake chứng minh interaction; không chứng minh driver, lock, serialization hoặc production topology. Mỗi test ghi boundary nó chứng minh và phần chưa chứng minh.

## 12. Checklist trước production

- Input có canonicalization, size/depth và unknown-field policy chưa?
- Business invariant nằm ở domain/database hay chỉ ở controller?
- Exception nào retry, exception nào fail fast?
- Transaction có chứa network/file I/O không?
- Payload cũ có đọc được sau deploy không?
- Worker memory/state có reset và restart policy không?
- Secret/password/log có redaction/rotation không?
- Benchmark/load test có workload và driver thật không?
- Có negative test cho duplicate, race, tenant khác và replay không?

## 13. Naming convention có ý nghĩa

| Đối tượng | Naming nên dùng | Tránh |
|---|---|---|
| Class | `CapturePayment`, `InvoiceNumber` | `Helper`, `Manager`, `Util` mơ hồ |
| Method command | `capture`, `refresh`, `reconcile` | `process`, `handleIt` |
| Query | `findActiveByEmail`, `ordersForTenant` | `getData`, `fetchList` |
| Boolean | `is/has/can/should` | tên state/action nhập nhằng |
| Exception | `PaymentDeclined`, `StaleOrder` | `GenericException` |
| DTO | `CreateOrderData`, `PaymentResult` | `Data`, `Response` chung chung |

Đặt tên theo business intent và state transition, không theo implementation hiện tại. `sendInvoice` nói side effect; `buildInvoiceEmail` chỉ nói preparation. Method có retry nên làm rõ `reconcilePayment` thay vì `retryPayment`.

## 14. Readability và code review

Code dễ đọc khi happy path thẳng, guard clause rõ, side effect dễ thấy và function có một mức abstraction. Không trộn parse/validation/DB/network trong một function dài.

```php
if (! $order->isPayable()) {
    throw new InvalidOrderTransition($order->status, 'paid');
}

$payment = $gateway->capture($operationId, $order->total());
$order->markPaid($payment->reference());
$orders->save($order);
```

Review theo câu hỏi: input đến từ đâu, mutation ở đâu, exception nào, retry nào, resource nào cần close, và test oracle nào. Comment giải thích vì sao, không lặp lại câu lệnh code. Tách refactor naming khỏi behavior change để diff dễ kiểm tra.

## 15. Compare: abstraction và performance

| Lựa chọn | Khi nên dùng | Khi không nên dùng |
|---|---|---|
| array | data nhỏ, shape đơn giản | object invariant/large dataset |
| DTO/value object | contract/invariant rõ | one-off glue trivial |
| generator | stream tuần tự | random access/repeated iteration |
| cache | expensive read, stale policy chấp nhận | authorization source of truth |
| process/queue | durable/isolated work | tiny synchronous calculation |
| microbenchmark | local hypothesis | capacity/p99 conclusion |

Performance tốt là giảm work/bytes/round trips và giữ concurrency trong capacity; không phải làm mọi code thành low-level. Đo trước, sửa một bottleneck, benchmark lại cùng workload và kiểm tra correctness không đổi.

## 16. Cách đọc PHP/framework source

1. Xác định public contract và version.
2. Tìm entry point/caller bằng symbol search.
3. Trace input → normalization → mutation → exception/resource cleanup.
4. Đọc test của implementation để biết behavior được bảo vệ.
5. Kiểm tra driver/extension/INI assumption.
6. Viết fixture nhỏ để phân biệt documented guarantee với implementation detail.

Đừng lấy private method hoặc một source branch làm API contract. Khi upgrade, đọc changelog/UPGRADE và chạy behavior test trước khi copy workaround.

## 17. Anti-pattern red flags

- `Utils`, `Helper`, `Manager` chứa nhiều domain action không liên quan.
- Function nhận array 20 key thay vì DTO có contract.
- Catch `Throwable` rồi return false/null.
- Global/static mutable registry trong worker dài hạn.
- `sleep()` để chữa race/replica lag thay vì protocol.
- `serialize()` model graph lớn vào queue.
- Tăng memory/worker/timeout để che query hoặc leak.
- Test chỉ mock mọi dependency và không có real-driver proof.

## 18. Decision framework: chọn practice theo rủi ro

Trước khi chọn API, ghi 6 thuộc tính của operation:

| Thuộc tính | Câu hỏi | Ví dụ |
|---|---|---|
| Lifetime | sống trong request, job hay process? | request context vs worker cache |
| Mutability | ai được mutate và khi nào? | Money immutable, Order transition |
| Durability | crash có được mất không? | telemetry vs payment intent |
| Delivery | có thể duplicate/reorder không? | webhook/queue |
| Authority | source of truth ở đâu? | DB constraint vs cache |
| Evidence | test nào chứng minh? | real DB vs mock |

Nếu không trả lời được một cột, chưa nên chọn abstraction. Ví dụ `SplQueue` giải quyết
FIFO trong memory nhưng không giải quyết durability; `serialize` giải quyết bytes nhưng
không giải quyết schema compatibility; `retry` giải quyết attempt nhưng không giải quyết
idempotency.

## 19. Sample vertical slice: tạo invoice

```php
final readonly class CreateInvoiceData
{
    public function __construct(
        public string $customerId,
        public Money $total,
        public DateTimeImmutable $dueAt,
    ) {}
}

final class CreateInvoice
{
    public function __construct(
        private InvoiceRepository $invoices,
        private InvoiceNumberGenerator $numbers,
        private Connection $db,
    ) {}

    public function handle(CreateInvoiceData $data): Invoice
    {
        return $this->db->transaction(function () use ($data): Invoice {
            $invoice = $this->invoices->create(
                customerId: $data->customerId,
                number: $this->numbers->next(),
                total: $data->total,
                dueAt: $data->dueAt,
            );

            $this->invoices->recordEvent($invoice->id, 'InvoiceCreated.v1');
            return $invoice;
        });
    }
}
```

Sample tách input DTO, domain value, repository và transaction. Production vẫn cần
unique constraint cho invoice number, retry policy cho deadlock, outbox để phát event
và authorization trước khi gọi use case.

## 20. API design và semantic naming

- Method query không mutate: `findActiveByEmail`, `forTenant`, `pendingInvoices`.
- Method command nói rõ mutation: `capture`, `cancel`, `reconcile`, `rotateKey`.
- Boolean dùng `is/has/can/should`; tránh `active()` nếu không rõ getter hay action.
- `Result` dùng khi decline/conflict là expected business outcome; exception cho lỗi
  không thể tiếp tục ở boundary hiện tại.
- DTO chỉ chứa data contract; Service/UseCase mới chứa workflow.
- Adapter đặt tên theo external capability (`StripePaymentGateway`), không đặt
  `PaymentService` chung chung.

**Readability rule:** một function nên có một mức abstraction. Nếu function vừa parse
CSV, vừa mở transaction, vừa gọi API và vừa format response, tách boundary trước khi
tối ưu.

## 21. Immutability và state transition

Immutable value object nên validate trong constructor; aggregate/entity có method
transition thay vì public setter tùy ý.

```php
final class Order
{
    public function markPaid(string $reference): void
    {
        if ($this->status !== OrderStatus::Pending) {
            throw new InvalidOrderTransition($this->status, OrderStatus::Paid);
        }

        $this->status = OrderStatus::Paid;
        $this->paymentReference = $reference;
    }
}
```

Setter tổng quát (`setStatus`) làm mất chỗ đặt invariant; public mutable array làm
mất type/ownership. Immutability tăng reasoning nhưng có thể tạo object allocation;
chọn immutable ở boundary domain quan trọng, không máy móc mọi data structure.

## 22. Concurrency và idempotency

Concurrency bug thường nằm ở khoảng giữa read và write, không phải ở một dòng đơn.

```php
$updated = $pdo->prepare(
    'UPDATE inventory SET quantity = quantity - :n
     WHERE sku = :sku AND quantity >= :n'
);
$updated->execute(['n' => $quantity, 'sku' => $sku]);
if ($updated->rowCount() !== 1) {
    throw new InsufficientInventory();
}
```

Đây là atomic conditional update; không đọc quantity rồi trừ ở PHP. Với external
side effect, dùng operation ID/provider idempotency key. Với retry, ghi attempt nhưng
không xem attempt count là dedupe key.

## 23. Security review nhanh

- Trust boundary: HTTP, CLI args, queue payload, webhook, file, env, database đều
  có input khác nhau.
- Validate path/URL/size/encoding trước khi mở resource.
- Allowlist class/table/order/redirect thay vì filter blacklist.
- Password hash không encrypt; HMAC không phải encryption; encryption không authorize.
- Raw token/PII không vào exception message, queue payload, log hoặc metric label.
- Dependency/plugin Composer là supply-chain code execution.

## 24. Performance và capacity

Capacity không phải chỉ là request/second. Tính:

`concurrency × DB connections × lock time × downstream quota × memory per worker`.

Ví dụ tăng FPM worker từ 20 lên 100 có thể làm DB pool cạn và p99 tăng. Tối ưu theo
thứ tự: giảm round trip/query, giảm payload/allocation, cải thiện algorithm, cache với
freshness policy, rồi mới tăng concurrency.

Report performance phải ghi PHP build, OPcache, extension, dataset, warm/cold,
concurrency, p50/p95/p99, peak/RSS và error rate. Không so sánh hai benchmark khác
workload.

## 25. Upgrade và backward compatibility

Giữ public method/signature, serialized payload, JSON shape, DB schema và CLI exit code
tương thích trong compatibility window. Khi rename class/job:

1. deploy reader/adapter hiểu tên cũ;
2. drain hoặc migrate payload;
3. chuyển producer sang tên mới;
4. quan sát old payload = 0;
5. mới remove compatibility code.

## 26. Review template

- [ ] Boundary và trust source đã chỉ rõ?
- [ ] Naming mô tả business intent?
- [ ] Input được normalize/validate một lần?
- [ ] Invariant có owner rõ: object, use case hay DB?
- [ ] Mutability/lifetime có chủ ý?
- [ ] Retry/duplicate/timeout có protocol?
- [ ] Resource/file/connection đóng trong mọi path?
- [ ] Test có real-driver/topology proof khi cần?
- [ ] Log/metric không chứa secret/PII?
- [ ] Performance có baseline và capacity assumption?
- [ ] Upgrade/old payload có kế hoạch?

## 27. Full flow: retryable external command

```php
final class ReconcilePayment
{
    public function __construct(
        private PaymentStore $payments,
        private PaymentGateway $gateway,
        private Clock $clock,
    ) {}

    public function handle(string $operationId): Payment
    {
        $payment = $this->payments->getByOperation($operationId);
        if ($payment->isFinal()) {
            return $payment;
        }

        $result = $this->gateway->lookup($payment->providerReference());
        return $this->payments->transitionFromProvider($payment, $result, $this->clock->now());
    }
}
```

Điểm quan trọng: retry không gọi lại command mù; trước tiên đọc state hiện tại và
lookup provider. `isFinal()` là idempotency fast path; transition method mới bảo vệ
state machine. Unit test không đủ: cần unique/transaction test và provider sandbox.

## 28. API boundary: canonical DTO

```php
final readonly class RegisterCustomer
{
    public function __construct(
        public string $email,
        public string $displayName,
    ) {}

    public static function fromArray(array $input): self
    {
        $email = strtolower(trim((string) ($input['email'] ?? '')));
        $name = trim((string) ($input['display_name'] ?? ''));
        if ($email === '' || $name === '') {
            throw new InvalidArgumentException('Required field missing');
        }
        return new self($email, $name);
    }
}
```

DTO không nên âm thầm bỏ qua field nguy hiểm nếu contract cần reject unknown key.
Canonicalization phải deterministic để idempotency hash cùng input tạo cùng kết quả.

## 29. Performance measurement có thể lặp lại

```php
function measure(callable $work, int $iterations = 10): array
{
    $samples = [];
    for ($i = 0; $i < $iterations; $i++) {
        $start = hrtime(true);
        $work();
        $samples[] = (hrtime(true) - $start) / 1e6;
    }
    sort($samples);
    return [
        'min_ms' => $samples[0],
        'median_ms' => $samples[(int) floor(count($samples) / 2)],
        'max_ms' => $samples[array_key_last($samples)],
    ];
}
```

Đây chỉ là local hypothesis. Report production cần p95/p99, concurrency, DB/query
count, lock wait, memory RSS, external latency và error rate. Đừng tối ưu median khi
người dùng chịu p99.

## 30. Security edge cases

- `basename()` không phải path authorization; vẫn cần allowlist root và canonical path.
- `filter_var` không phải business validation đầy đủ; email/URL policy cần contract.
- `json_decode` depth/number/duplicate key cần policy với untrusted input.
- `hash_equals` chỉ so sánh secret; không dùng để authorize resource.
- CSRF, CORS, cookie flags và session rotation thuộc web framework boundary, nhưng PHP
  code vẫn phải tránh tự parse trust header.
- Error page/stack trace không được trả cho user production.

## 31. Design review scoring

Chấm mỗi mục 0–2:

| Tiêu chí | 0 | 1 | 2 |
|---|---|---|---|
| Contract | implicit | doc rời | type/DTO/test rõ |
| Invariant | controller-only | service-only | object + DB phù hợp |
| Failure | nuốt lỗi | retry mù | classify/recover |
| Lifetime | global mutable | reset không rõ | scope/test rõ |
| Performance | đoán | benchmark nhỏ | workload/capacity |
| Security | blacklist | middleware đơn | defense-in-depth |
| Upgrade | breaking | migration thủ công | compatibility window |

Score thấp không có nghĩa code không chạy; nó chỉ ra rủi ro chưa được chứng minh.

## 32. Khi nào không nên áp dụng best practice

- Không tạo repository cho một query đơn giản không có variation.
- Không dùng event/queue cho logic cần response transaction ngay.
- Không dùng immutable DTO cho framework hydration nếu mapping làm code khó đọc hơn.
- Không dùng Fibers/process/fancy cache khi bottleneck là query/index.
- Không thêm abstraction chỉ để mock; integration seam thật có thể tốt hơn.
- Không chuyển mọi lỗi thành exception nếu expected result rõ hơn bằng Result object.

Best practice là tối ưu clarity + correctness + operability trong context, không phải
tối đa abstraction.

## Liên quan

- [Runtime/process/memory](01-runtime-process-memory.md)
- [Types/coercion/enums](03-types-coercion-enums.md)
- [Serialization/security](09-serialization-security.md)
- [Streams/files/CSV](10-streams-io-csv.md)
- [PDO/database boundary](17-pdo-database-boundary.md)
- [Laravel best practices](../laravel-internals/00-best-practices.md)

## Tài liệu gốc

- [PHP manual](https://www.php.net/manual/en/)
- [PHP security](https://www.php.net/manual/en/security.php)
- [Composer schema](https://getcomposer.org/doc/04-schema.md)
- [Composer install](https://getcomposer.org/doc/03-cli.md#install)
- [PHP OPcache](https://www.php.net/manual/en/book.opcache.php)
- [PHP password hashing](https://www.php.net/manual/en/book.password.php)

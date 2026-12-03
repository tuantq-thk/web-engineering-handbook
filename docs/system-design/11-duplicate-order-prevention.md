# System design: chống tạo đơn trùng

## 1. Functional requirements và invariant

### Functional scope

Chống duplicate do timeout, double-click, mobile reconnect, webhook/job duplicate. Cùng `(actor, operation, idempotency_key, payload_hash)` chỉ tạo tối đa một order; khác payload với key cũ là conflict.

### NFR và estimation

| Thông số | Mục tiêu | Ý nghĩa |
|---|---:|---|
| Correctness | at-most-one intent/order | Không tạo hai order từ cùng operation |
| Replay latency | gần bằng GET | Retry cùng key nhận response cũ |
| Retention | theo payment/order SLA | Không prune key trước khi ambiguous retry được resolve |
| Conflict | HTTP 409 | Cùng key nhưng payload khác không được mutate |
| Scope | actor + tenant + operation | Không cho user khác chiếm key |

## 2. Model/API

```text
idempotency_records(scope, key_hash, request_hash, status, resource_id, response_json, expires_at, UNIQUE(scope,key_hash))
orders(id, actor_id, client_reference UNIQUE(scope), status, total, version)
```

### Vai trò từng model

| Model | Dùng để làm gì | Constraint |
|---|---|---|
| `idempotency_records` | Claim, request hash và response/resource replay | unique `(scope,key_hash)` |
| `orders` | Resource thật được tạo một lần | client reference/scope unique nếu cần |
| Operation record | Theo dõi payment/refund/external side effect | mỗi operation có key riêng |

POST /orders requires Idempotency-Key. Same key/same hash returns previous response; same key/different hash = 409; concurrent claim waits/replays after first commit.

```mermaid
flowchart TD
    R[Request + Idempotency-Key] --> H[Canonical payload hash]
    H --> C{Record exists?}
    C -->|completed + same hash| Replay[Replay response]
    C -->|same key + different hash| Conflict[409 conflict]
    C -->|new/pending| T[(DB transaction)]
    T --> O[Create order once]
    O --> Done[Persist response snapshot]
    Done --> Replay
    T -. rollback .-> Retry[Client retry]
```

## 3. Flow/code

```php
return DB::transaction(function () use ($key, $hash, $input) {
    $record = Idempotency::claimOrGet($key, $hash);
    if ($record->isCompleted()) return $record->response();
    $order = Orders::createFromServerPrice($input);
    $record->complete($order->id, $order->response());
    return $order->response();
});
```

Unique DB constraint là authority; Redis lock chỉ giảm contention. External payment vẫn cần provider idempotency key; order idempotency không tự bảo vệ payment.

## 4. Failure/security/retention

Crash before commit: client retry; after commit before response: replay; after provider call before local commit: reconcile. Bind key to actor/tenant/operation; cap length; hash canonical payload; expiry có policy không làm retry cũ charge lại.

Test concurrent same key, different payload, crash windows, expired record, actor revoke, payment timeout, duplicate webhook and DB failover.

## 5. Testing

Test concurrent same key, different payload, transaction rollback, crash windows, expired record, actor revoke, payment timeout, duplicate webhook và DB failover.

## 6. Monitoring

Theo dõi idempotency conflict rate, pending record age, replay ratio, duplicate DB constraint errors, provider unknown age và prune lag.

## 7. Trade-offs

Response snapshot replay nhanh nhưng phải re-authorize sensitive fields. Replay bằng resource ID nhẹ hơn nhưng state có thể đã đổi. Retention lâu tăng storage nhưng giảm ambiguous retry risk.

## 8. Failure window phải trình bày được

| Window | Kết quả đúng |
|---|---|
| crash trước DB commit | retry có thể tạo order |
| DB commit, mất response | retry trả cùng resource/response |
| provider call timeout trước khi biết kết quả | giữ `unknown`, lookup bằng cùng provider key |
| provider success, app crash trước local commit | reconciliation hoặc webhook hoàn tất |
| cùng key nhưng payload khác | `409 idempotency_conflict`, không mutate record |

```php
$requestHash = CanonicalJson::hash($request->validated());
$record = IdempotencyRecord::claim($actor->id, $key, $requestHash);
if ($record->hash !== $requestHash) throw new ConflictException('idempotency_conflict');
if ($record->completed()) return $record->response();
```

## 9. Code review và test oracle

### Test oracle

Database unique constraint là correctness boundary; Redis lock chỉ là optimization.

Test:

- Hai process thật với cùng key.
- Transaction rollback.
- Response snapshot bị thiếu.
- Key hết hạn và actor đổi quyền.
- JSON field order khác nhau nhưng canonical hash giống nhau.
- Payment retry sau timeout.

### Code review checklist

- Key bind với actor/tenant/operation.
- Hash canonical, không phụ thuộc thứ tự field của JSON.
- Same hash replay; different hash trả `409`.
- Không log raw token hoặc full payload nhạy cảm.

## 10. Laravel implementation

Lưu ý Laravel:

- Tạo unique index `(scope, key_hash)`.
- Bắt `QueryException` do race.
- Không coi `firstOrCreate()` là atomic thay cho constraint.
- `Cache::lock(...)->block(...)` chỉ giảm contention.
- Transaction/database constraint vẫn là authority.

```php
$result = DB::transaction(function () use ($scope, $key, $hash, $input) {
    $record = IdempotencyRecord::query()
        ->where(compact('scope', 'key'))
        ->lockForUpdate()->first();
    // Nếu chưa có: insert record pending; duplicate insert phải được xử lý bằng unique key.
    return $this->orders->createOnce($record, $input, $hash);
});
```

Test bằng `ParallelTesting`/hai process thật nếu có thể; test `DB::transaction()` rollback và HTTP retry sau khi connection bị ngắt. `withoutMiddleware()` trong test có thể che mất lỗi idempotency key validation, nên chỉ dùng ở unit test đúng phạm vi.

## 11. Hardcore production cases

| Tình huống | Cách xử lý |
|---|---|
| Mobile retry sau 30 phút | Retention đủ dài và replay state rõ; không prune key tùy tiện |
| Cùng key khác thứ tự JSON field | Canonicalize payload trước hash |
| Key bị attacker đoán | Bind actor/tenant, giới hạn length/entropy, không expose raw key |
| Pending record bị bỏ chết | Lease/expiry + recovery state; không side effect mù |
| DB failover giữa insert và response | Retry/read-after-failover rồi replay theo unique key |
| Payment captured nhưng order pending | Provider reconciliation, không tạo payment operation mới |

Idempotency record là durable protocol giữa client và server, không phải lock vô thời hạn. `pending`, `completed`, `failed-retryable`, `failed-final` phải có semantics rõ.

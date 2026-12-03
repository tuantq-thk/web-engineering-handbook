# Dirty checking và persistence

Eloquent giữ original attributes và current attributes. Trước `save()`, dùng
`isDirty()`/`getDirty()`; sau write, dùng `wasChanged()`/`getChanges()`.

```php
$order->status = 'paid';

if ($order->isDirty('status')) {
    $order->save();
}

if ($order->wasChanged('status')) {
    $this->dispatchReceipt($order->id);
}
```

Dirty checking không phải optimistic locking. Hai process cùng đọc rồi save vẫn
last-write-wins nếu không có version/conditional update.

## Persistence traps

- `save()` có timestamps/events; `saveQuietly()` bỏ events, chỉ dùng có chủ đích.
- Mass assignment chịu `$fillable`/`$guarded`; allow-list field.
- Cast/mutator thay representation; test money, datetime, JSON, enum.
- Bulk `query()->update()` thường bỏ qua model events/observers.
- `touch()` có thể tạo cache invalidation/event cascade.

## Test

Assert dirty trước write, changes sau write, cast equality và concurrent update.
Nếu status transition quan trọng, constraint/state machine phải nằm ở use case và
database, không suy ra từ `isDirty()`.

## API state phổ biến

```php
$fresh = $order->fresh();       // model mới từ DB, object hiện tại không đổi
$order->refresh();              // reload object hiện tại
$copy = $order->replicate();   // bản copy chưa persist
$order->increment('attempts');
$order->updateQuietly(['note' => $note]);
```

`fresh()` hữu ích khi cần so sánh snapshot; `refresh()` có thể làm mất thay đổi
chưa save trên object hiện tại. `replicate()` không tự tạo identity mới hợp lệ
cho mọi schema; phải xử lý unique field.

## Dirty checking không phải conflict detection

| Cơ chế | Phát hiện gì | Không giải quyết |
|---|---|---|
| `isDirty` | object local khác original | process khác đã ghi |
| `wasChanged` | write vừa thành công đổi field | external side effect atomic |
| version column | stale writer | retry policy/UX |
| DB constraint | invariant cuối | message conflict đẹp |

Nếu cần optimistic locking, update với `where('version', $oldVersion)`, kiểm tra
affected rows, rồi increment version. Đừng giả định `save()` tự phát hiện stale
model.

## Flow persistence

Model hydrate original attributes → application mutate current attributes → dirty
set được tính → SQL update theo primary key → timestamps/events → original state
được sync. Nếu không có dirty field, thường không cần update; touch/event có thể
tạo behavior khác và cần query/event test.

## Case: hai admin sửa trạng thái

Admin A và B cùng đọc pending; A save paid, B save cancelled. Dirty checking chỉ
thấy mỗi object local đã đổi. Dùng version hoặc conditional update, kiểm tra
affected rows, trả conflict và buộc reload; không dùng last-write-wins cho money.

## So sánh write API

| API | Events/model hooks | Tốc độ | Dùng khi |
|---|---|---|---|
| save() | có | chậm hơn | domain side effect cần |
| update() | có trên model | trung bình | update allow-list |
| query update() | thường không | nhanh | bulk data không event |
| upsert() | không như từng model | nhanh | ingestion/batch |

Nếu bulk update, ghi rõ event/observer không chạy và bổ sung outbox hoặc audit
batch nếu downstream cần biết.

## API original/change đầy đủ

```php
$model->getOriginal('status');
$model->getRawOriginal('amount');
$model->getDirty();
$model->getChanges();
$model->isClean('status');
$model->syncOriginal();
$model->syncChanges();
```

getRawOriginal hữu ích khi cast/mutator làm representation khác database. Cast
JSON, datetime, enum và money cần test equality vì giá trị nhìn giống nhau chưa
chắc dirty comparison giống nhau.

## Bốn điều không được nhầm

```text
dirty checking       ≠ optimistic locking
dirty checking       ≠ conflict detection
dirty checking       ≠ transaction
dirty checking       ≠ idempotency
```

save không tự phát hiện stale writer. Optimistic locking cần version/conditional
update và affected-row check; idempotency cần business key; transaction cần DB
boundary.

## Hooks, API và best practice

Phân biệt getDirty, isDirty, wasChanged, getChanges, getOriginal, getRawOriginal, getAttribute, syncOriginal và syncChanges. original là snapshot theo model semantics; rawOriginal gần raw data hơn. Đọc snapshot trước hay sau save quyết định kết luận.

Dirty checking tránh update thừa và tạo audit chính xác nhưng không phải optimistic lock. Khi invariant cần bảo vệ, dùng unique/check constraint, version column hoặc lock/compare-and-swap; test cast, timezone, JSON và concurrent update.

## Tài liệu gốc

- [Eloquent mutators/casts](https://laravel.com/docs/13.x/eloquent-mutators)
- [Eloquent model events](https://laravel.com/docs/13.x/eloquent#events)
- [Laravel database transactions](https://laravel.com/docs/13.x/database#database-transactions)

# Search, Scout và index consistency

## Search là projection

```text
canonical DB write → index intent/job → search document
                   → query/filter/scope → hydrate/authorize
```

DB là source of truth; index có thể stale/rebuild. Ranking/score chỉ chọn thứ tự,
không grant authorization.

## Invariant

- document id deterministic;
- tenant/filter/permission enforce trước khi trả resource;
- update/delete có index lifecycle;
- version/updated marker ngăn update cũ ghi đè update mới;
- reindex có checkpoint, retry và reconciliation count.

```php
SearchableOrder::search($query)
    ->where('tenant_id', $tenantId)
    ->paginate();
```

Syntax phụ thuộc Scout engine; filter trong search engine không thay policy re-check
khi hydrate resource.

## Flow và consistency budget

Model event/explicit command tạo index intent; worker serialize document theo version
đã chọn; engine ghi upsert/delete; query trả hit rồi app hydrate hoặc kiểm tra quyền
ở thời điểm đọc. Có hai latency riêng: **write-to-index lag** và **index-to-visible
resource lag**. SLO search phải đo cả hai, không chỉ đo thời gian query.

```php
OrderIndexJob::dispatch($order->getKey(), $version)->afterCommit();
```

Job phải kiểm tra version để update cũ không ghi đè projection mới. Nếu tắt model
events trong một đường bulk/import, đường index phải là explicit và rebuildable.

## Failure matrix

| Failure | Recovery |
|---|---|
| write commit trước index job | đo lag + retry |
| replay index job | deterministic id/upsert |
| delete không tới index | tombstone/reindex |
| tenant filter thiếu | negative authorization test |
| engine down | fallback DB hoặc degraded contract |

## Case: revoke document

User mất quyền sau khi index đã chứa document. Query phải filter ACL hiện tại hoặc
fail closed; không hy vọng model tự bỏ qua chunk. Cache/index invalidation có SLA,
metric lag và reconciliation.

## Verification và tips

- Test create/update/delete, retry duplicate và reindex checkpoint.
- Negative test tenant/role bị revoke sau khi index đã cập nhật; kết quả đúng là
  không serialize resource dù search engine vẫn trả hit.
- Khi rebuild, dùng alias/versioned index và cutover sau khi count, checksum và
  permission sample đạt ngưỡng; tránh xóa index cũ trước khi index mới usable.

## Hooks, ưu nhược và best practice

Scout index hook, queued sync, searchable mapping, filter, hydrate và reindex là các điểm can thiệp. DB vẫn là source of truth; index document cần deterministic id, version và tenant filter; resource phải re-check authorization.

Search projection cho tốc độ và ranking nhưng chấp nhận stale/read-after-write gap. Đo index lag, dùng checkpoint/alias cutover, retry deterministic, tombstone/delete và degraded fallback; test revoke quyền sau khi document đã index.

## Deep dive: projection consistency

Pipeline là canonical write → intent/event → serialized document → engine upsert/delete → query hit → hydrate/authorize. Mỗi bước có thể retry, mất thứ tự hoặc stale; ranking không phải permission.

Document cần deterministic ID, tenant/filter fields, canonical version và schema version. Job index bỏ qua update cũ; delete cần tombstone/reconciliation. Reindex dùng index version/alias, checkpoint, checksum/sample authorization và đo write-to-index lag.

## Tham khảo chuẩn

- [Laravel Scout](https://laravel.com/docs/13.x/scout)
- [Laravel authorization](https://laravel.com/docs/13.x/authorization)

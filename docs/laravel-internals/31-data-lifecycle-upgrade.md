# Data lifecycle và upgrade compatibility

## Dữ liệu có vòng đời

Retention/pruning là policy liên kết DB, object storage, cache, search index,
backup và legal hold. Scheduled delete không được coi là một câu lệnh SQL đơn lẻ.

```text
active → archived → prunable
       ↘ legal hold / restore
```

Prune phải có dry-run, batch, owner, audit, retry và orphan cleanup. `MassPrunable`
nhanh hơn nhưng có thể bypass model events; nếu audit/index cần, phải có path bù.

## Upgrade compatibility

```text
old reader + new nullable schema → compatible
new writer + old reader → chỉ sau compatibility window
old worker payload + new code → deserialize/test trước deploy
```

Version matrix cần gồm PHP, Laravel, packages, DB/queue/cache driver và browser/API
clients. Chạy deprecation scan, config/route/view cache, old job payload, migration
rollback và smoke test trong topology rolling.

## Secret/config rotation

Phát hành secret mới → code đọc được → rollout/reload worker → drain old process →
revoke old secret. Không bake secret vào log/artifact ngoài policy.

## Flow maintenance an toàn

```text
discover candidates → dry-run/count → exclude legal hold
→ chunk/delete/archive → cleanup projections → verify/reconcile
```

Job pruning tốt có checkpoint, batch size, timeout, overlap policy và metrics
`candidate/processed/skipped/failed`. Nếu xóa DB trước object/search/cache, cần
orphan cleanup; nếu xóa object trước DB, phải bảo đảm UI không còn cấp URL.

## Case: đổi schema order

Add nullable column → dual write → backfill checkpoint → switch read → verify metrics
→ remove old column sau khi worker/client cũ đã drain. Rollback code không đồng
nghĩa rollback destructive migration.

## Verification và tips

- Fixture phải có active, archived, legal hold, already-deleted và orphan state.
- Test old job payload/old reader với schema mới; test rollback code trong khi
  migration mới vẫn tồn tại.
- Deprecation phải có telemetry caller, thời hạn và worker drain trước khi remove.

## Hooks, ưu nhược và best practice

Prunable/MassPrunable, scheduler, archive, legal hold, migration expand/contract, config/secret rotation và old job payload là các hook lifecycle. Mass prune nhanh nhưng có thể bypass events; destructive change phải chờ compatibility window.

Retention giúp kiểm soát cost/compliance nhưng xóa nhầm khó phục hồi. Dry-run/count, checkpoint, batch, audit, legal-hold exclusion, orphan cleanup và reconciliation; rollback code không đồng nghĩa rollback migration.

## Deep dive: maintenance là workflow

Retention liên kết DB, object, cache, search, backup và legal hold. Candidate discovery, dry-run, approval, delete/archive, projection cleanup và reconciliation cần metric riêng; một cron delete không phải lifecycle strategy.

Mass pruning nhanh nhưng bypass model events/audit/index hook. Nếu side effect bắt buộc, dùng explicit deletion workflow hoặc rebuild path; luôn có legal-hold exclusion và orphan cleanup.

Rolling upgrade yêu cầu old reader đọc schema mới và old worker đọc payload mới trong compatibility window: nullable → dual write → checkpoint backfill → switch read → verify → remove sau drain. Secret rotation cũng cần overlap và reload worker.

## API card và case production

Candidate pruning cần query có legal-hold exclusion, order ổn định, `chunkById`, checkpoint và audit; không delete theo `offset` trên dataset đang thay đổi.

`MassPrunable` phù hợp dữ liệu phụ không cần model event; audit/index/file cleanup cần workflow explicit hoặc reconciliation.

Schema upgrade phải giữ old reader/worker đọc được trong rolling window. Config/secret rotation cũng cần reload process và metric xác nhận consumer đã chuyển khỏi credential cũ.

Verification gồm restore sample, orphan scan, retention boundary/timezone, legal hold, failed batch resume, old payload deserialize và rollback code với schema mới.

## Tham khảo chuẩn

- [Laravel deployment](https://laravel.com/docs/13.x/deployment)
- [Laravel upgrade guide](https://laravel.com/docs/13.x/upgrade)
- [Eloquent pruning](https://laravel.com/docs/13.x/eloquent#pruning-models)

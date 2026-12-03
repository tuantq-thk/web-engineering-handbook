# 🧬 Zero-downtime database migration

Schema migration là một distributed deployment: nhiều app version, worker version,
replica và migration step có thể chạy đồng thời. Mục tiêu không phải chỉ là migration
chạy xanh, mà là **old code và new code cùng đọc/ghi schema trong suốt rollout**.

## 1. Expand → migrate → contract

```text
Expand: thêm schema tương thích
  → deploy code đọc cũ + mới
  → backfill/chuyển dữ liệu theo batch
  → chuyển read/write bằng flag
  → verify parity và observe
  → Contract: enforce constraint/drop cũ sau observation window
```

Không drop column trong cùng release với code không còn đọc column đó nếu rollback
vẫn có thể chạy old binary. Migration destructive phải có backup/restore test,
owner, deadline và recovery plan.

## 2. Data model và compatibility matrix

Ví dụ đổi `users.name` thành `first_name`, `last_name`:

| Version | Read | Write |
|---|---|---|
| v1 | `name` | `name` |
| v2 expand | ưu tiên first/last, fallback name | ghi cả hai |
| backfill | first/last từ name | ghi cả hai |
| v3 cutover | first/last | first/last |
| contract | first/last | first/last |

Trong mixed deploy, queue worker cũ có thể chạy hàng giờ. Compatibility phải tính
cả HTTP app, queue, cron, report/export, admin script và data pipeline.

## 3. Laravel migration pattern

Migration chỉ thay đổi schema; backfill lớn nên là command/job resumable, không nhồi
toàn bộ vào một migration giữ deploy lock:

```php
User::query()
    ->whereNull('first_name')
    ->whereKey('>', $checkpoint)
    ->orderBy('id')
    ->limit(1000)
    ->eachById(function (User $user) use (&$checkpoint) {
        [$first, $last] = splitLegacyName($user->name);

        $user->forceFill([
            'first_name' => $first,
            'last_name' => $last,
        ])->saveQuietly();

        $checkpoint = $user->id;
    });
```

Thực tế cần lưu checkpoint trong `backfill_runs`, retry từng chunk và có checksum/
count để reconcile. Không dùng model event nếu backfill cần deterministic và không
muốn phát notification như một user edit.

## 4. Các migration nguy hiểm

| Thay đổi | Rủi ro | Hướng an toàn |
|---|---|---|
| Add nullable column | low/medium | expand trước, deploy sau |
| Add default lớn | table rewrite/lock tùy engine | add nullable, backfill, enforce sau |
| Rename column | old code crash | dual read/write rồi contract |
| Change type/encoding | truncation/semantic drift | shadow column + compare |
| Add unique index | duplicate hiện hữu | audit/dedupe trước, build online nếu hỗ trợ |
| Drop column/table | rollback impossible | retention window + verified backup |
| Split table | dual-write inconsistency | outbox/backfill/reconciliation |

Online index không có nghĩa zero risk: nó vẫn tốn IO, replica lag, lock metadata và
ảnh hưởng production workload. Cần giới hạn giờ chạy, theo dõi progress và kill plan.

## 5. Backfill, dual-write và reconciliation

Backfill phải idempotent: chạy lại cùng range không tạo duplicate hoặc thay đổi kết
quả ngoài policy. Nếu dual-write, ghi cùng transaction khi cùng database; nếu khác
store, dùng outbox và chấp nhận cần reconciliation.

```text
legacy row → transform(versioned) → new row
                         ↓
                 checksum/compare report
```

Không tự overwrite mismatch chưa hiểu nguyên nhân. Phân loại mismatch: dữ liệu legacy
không hợp lệ, transform bug, concurrent update, precision/encoding hoặc contract mới.

## 6. Failure, rollback và mixed versions

- migration crash giữa chunk: resume từ checkpoint, không chạy lại toàn file;
- new code crash sau ghi new column: old code vẫn đọc field cũ;
- worker v1 ghi schema cũ: compatibility layer giữ write path;
- backfill chậm: progress/ETA, pause và không block OLTP;
- index build ảnh hưởng DB: throttle/stop theo lock/replica SLO;
- cutover mismatch: giữ old read authority, ghi diff và rollback flag;
- drop đã chạy: forward-fix/restore, không giả định `git revert` khôi phục schema.

Rollback phải được thiết kế theo từng phase. Sau khi dual-write hoặc backfill đã
chạy, rollback thường là forward-compatible fix + reconcile, không phải quay code về
commit cũ.

## 7. Test và release gate

Test với production-like volume và mixed versions:

- old binary đọc schema sau expand;
- new binary đọc dữ liệu chưa backfill;
- worker cũ/new chạy xen kẽ;
- backfill retry/crash/checkpoint;
- duplicate/unique conflict;
- rollback trước và sau cutover;
- replica lag và read-after-write contract;
- restore backup và verify checksum.

Gate rollout bằng mismatch rate, backfill lag, error rate, lock time, replica lag,
query p95 và storage growth. Không cutover chỉ vì migration command exit 0.

## 8. Laravel operational checklist

- [ ] Migration nhỏ, có index/lock impact estimate.
- [ ] Code cũ và mới tương thích trong observation window.
- [ ] Backfill là job/command resumable, có checkpoint.
- [ ] Dual-write có source of truth và reconciliation report.
- [ ] Feature flag có owner, expiry, canary và kill switch.
- [ ] Constraint destructive được enforce sau khi dữ liệu sạch.
- [ ] Có forward-fix, backup restore và rollback runbook.
- [ ] Queue, export, search và admin script đã được kiểm tra.

## 9. Compatibility của dữ liệu, không chỉ của schema

Một column có thể tồn tại nhưng semantic đã đổi: timezone, currency scale, enum,
empty string/null, case sensitivity, encoding hoặc default. Trước cutover cần có
data contract:

| Field | Cũ | Mới | Migration rule | Oracle |
|---|---|---|---|---|
| `status` | `active` | `enabled` | map versioned | không mất transition |
| `amount` | decimal | minor integer | currency + rounding | tổng không lệch |
| `email` | case-sensitive | canonical lowercase | normalize có collision report | unique đúng scope |
| `occurred_at` | local time | UTC instant | timezone mapping | timestamp không đảo |

Contract test phải kiểm tra behavior/error/empty semantics chứ không chỉ column
existence. Nếu data transform không injective, cần giữ legacy value hoặc mapping
audit để truy nguyên; không overwrite làm mất khả năng điều tra.

## Câu hỏi interview

- Vì sao `git revert` không phải rollback migration?
- Nếu old worker vẫn chạy sau khi deploy new schema thì sao?
- Khi nào dual-write là sai và outbox phù hợp hơn?
- Làm sao chứng minh backfill không bỏ sót hoặc xử lý trùng?
- Nếu unique index phát hiện dữ liệu duplicate production, cutover xử lý thế nào?

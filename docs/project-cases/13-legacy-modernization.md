# 🧱 Project case: Legacy modernization không gián đoạn business

Case này luyện strangler migration, contract discovery, dual read/write và
rollback. Mục tiêu không phải rewrite cho đẹp mà là giảm risk có đo lường.

## 1. Baseline và migration flow

Chọn capability có boundary rõ như search, billing report hoặc user profile. Ghi
traffic, latency, error, SQL, output, side effect, caller và hidden contract trước
khi sửa. Legacy behavior là baseline cần bảo vệ, kể cả khi chưa lý tưởng.

```text
observe → characterize → anti-corruption layer → shadow read
→ compare → canary → gradual cutover → decommission
```

Không dual-write mù. Nếu cần dual-write, outbox và reconciliation phải chỉ ra
source of truth, conflict policy và cách replay. Feature flag có owner, expiry,
audit và rollback command.

## 2. Contract và data model

```text
GET /v1/search            (legacy contract)
GET /v2/search            (new implementation)
POST /migration-runs
GET  /migration-runs/{id}
```

Lưu `migration_runs`, `comparison_results`, `replay_inputs`, `cutover_decisions`
và `compatibility_errors`. Normalize request id/timestamp khi compare nhưng giữ
khác biệt business như thứ tự, encoding, empty result và error status.

## 3. Laravel implementation

Route chọn implementation qua feature flag sau khi authorize actor. Anti-corruption
layer chuyển DTO legacy sang domain command; không để model mới đọc schema cũ ở mọi
nơi. Shadow read chạy async/sampling có budget, không tăng latency và không log PII.

Schema migration theo expand/contract: thêm field tương thích, deploy code đọc được
cũ+mới, backfill chunk, bật write/read mới, rồi mới enforce constraint hoặc drop
field sau observation window. Mỗi bước cần rollback thực tế, không chỉ `git revert`.

## 4. Failure, testing và operations

- new path timeout: fallback legacy nếu semantic an toàn;
- mismatch: giữ legacy authority, lưu diff và sample input;
- backfill retry: upsert stable key, checkpoint và checksum;
- mixed-version deploy: schema tương thích hai chiều;
- flag sai scope: audit, kill switch và blast-radius limit;
- data lệch: reconciliation report, không overwrite mù.

Test characterization, contract snapshot, empty/null/encoding, parity sampling,
migration resume, rollback và mixed-version deployment. Theo dõi mismatch rate,
fallback rate, p95 delta, backfill lag và stale flag.

## 5. Trade-off và câu hỏi interview

Rewrite toàn bộ dễ tạo big bang và mất hidden behavior; strangler lâu hơn nhưng
rollback từng capability. Dual read tăng cost tạm thời nhưng tạo evidence.

- Khi nào mismatch là bug và khi nào là contract change có chủ ý?
- Rollback ra sao nếu new write đã chạy một phần?
- Vì sao feature flag cần expiry và owner?
- Chỉ số nào chứng minh migration giảm risk thay vì chuyển risk sang job?

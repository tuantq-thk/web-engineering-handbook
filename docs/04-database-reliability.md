# 🛟 Database reliability, backup & disaster recovery

Database reliability không chỉ là “có backup”. Cần chứng minh khi mất instance,
region, dữ liệu bị xóa nhầm hoặc migration lỗi, hệ thống phục hồi được trong RTO/RPO
đã cam kết và dữ liệu sau restore còn đúng business invariant.

## 1. RTO, RPO và các failure domain

| Khái niệm | Ý nghĩa |
|---|---|
| RTO | tối đa bao lâu để service trở lại usable |
| RPO | tối đa bao nhiêu dữ liệu có thể mất |
| PITR | phục hồi tới thời điểm cụ thể từ log/backup |
| Failover | chuyển sang instance/region dự phòng |
| Restore | tạo database mới từ backup để kiểm chứng/phục hồi |

Ghi “high availability” không đủ. Cần biết mất process, disk, AZ, region, credential,
network hay operator access thì plan nào chạy; mỗi failure domain có blast radius khác.

## 2. Backup strategy

```text
logical/physical backup + WAL/binlog/archive log
        ↓ encrypted, immutable, cross-region copy
        ↓ restore drill + checksum + invariant verification
```

Kết hợp full backup, incremental/snapshot và transaction log theo RPO. Backup phải
được mã hóa, access-controlled, có retention/immutability và không dùng chung credential
với production writer.

Backup thành công không chứng minh restore thành công. Lưu metadata: source version,
LSN/binlog position, encryption key version, schema migration level, checksum và thời
điểm. Nếu backup chứa PII, áp dụng retention và deletion/legal-hold policy phù hợp.

## 3. Restore drill và oracle

Quy trình drill:

1. chọn snapshot/log window và ghi expected RPO;
2. restore vào isolated environment;
3. chạy migration/schema compatibility check;
4. verify row/checksum và business invariant;
5. replay outbox hoặc đánh dấu event đã phát;
6. chạy smoke/read/write/permission test;
7. đo restore time, lag và operator steps;
8. ghi gap, owner và deadline sửa.

Oracle không chỉ là “database mở được”: order/payment reference không duplicate,
ledger balance cân bằng, tenant không leak, outbox không phát side effect hai lần,
và dữ liệu sau RPO được công bố rõ.

## 4. Failover và split-brain

Failover cần một write authority. Nếu hai region cùng nhận write vì network partition,
split-brain có thể tạo duplicate order, divergent balance hoặc sequence conflict.

Checklist promotion:

- fencing old primary để nó không còn nhận write;
- biết replica lag/last durable position;
- cập nhật connection/DNS/secret với cache TTL đã tính;
- chống double worker/cron chạy ở cả hai region;
- xác nhận idempotency/reconciliation cho request retry;
- smoke test critical write trước khi mở traffic rộng.

Multi-primary chỉ phù hợp khi conflict model, merge policy và business owner đã rõ.
Không gọi active-active là nâng cấp nếu chưa chứng minh correctness khi partition.

## 5. Data corruption và accidental delete

Phân biệt:

| Loại sự cố | Phục hồi |
|---|---|
| instance chết | failover/restore latest |
| operator delete nhầm | PITR tới trước thao tác, export diff |
| application ghi sai | xác định time window, quarantine/compensate |
| migration lỗi | stop rollout, restore/forward-fix theo phase |
| backup corrupt | dùng bản khác, kiểm tra checksum/restore drill |
| key mất/hết quyền | key recovery/rotation, không tắt encryption mù |

Không restore production trực tiếp rồi overwrite dữ liệu mới. Thường restore vào
temporary database, so sánh diff theo business key, tạo correction/replay có approval
và audit. Với ledger/payment, correction entry tốt hơn update lịch sử.

## 6. Laravel và operational safety

- Migration destructive có confirmation, environment guard và release owner.
- Artisan command purge/backfill phải có `--dry-run`, batch size, checkpoint và limit.
- Queue pause trước restore; sau restore replay event theo watermark, không `queue:retry all` mù.
- Cache/search/read model phải invalidate hoặc rebuild theo restored source version.
- Health check phân biệt process alive với database writable/replication healthy.
- Secret/connection rotation phải hỗ trợ old/new overlap trong rollout.

Ví dụ dry-run command cần hiển thị count/sample trước mutation:

```text
php artisan data:purge-events --before=2026-01-01 --tenant=42 --dry-run
→ candidates=1,240,000, partitions=3, estimated_io=...
```

## 7. Monitoring và alert

Theo dõi:

- backup freshness/completion và restore test age;
- WAL/binlog/archive lag và storage;
- replica lag/role/health;
- connection, lock, IO, disk headroom;
- checksum/invariant/reconciliation mismatch;
- PITR window và oldest recoverable point;
- failover duration, failed promotion và stale DNS;
- backup access/audit bất thường.

Alert phải gắn action: backup stale thì ai kiểm tra, replica lag cao thì route read
ra sao, disk còn bao nhiêu thì purge/scale thế nào. Alert không có runbook chỉ tạo noise.

## 8. Testing và game day

Ít nhất cần test định kỳ:

- restore full backup + log tới target time;
- failover khi replica lag;
- old primary vẫn gửi write sau promotion;
- migration rollback/forward-fix;
- accidental delete và diff recovery;
- outbox/inbox replay không duplicate side effect;
- expired key/credential rotation;
- traffic cutover và DNS/client pool behavior.

Game day ghi rõ người điều phối, start/stop condition, command đã chạy, thời gian
RTO thực tế, dữ liệu mất theo RPO và action items. Không thử failover lần đầu trong
production incident.

## 9. Trade-off

Snapshot rẻ và nhanh để restore lớn nhưng RPO phụ thuộc log archive. Synchronous
replication giảm data loss nhưng tăng write latency và có thể lan failure. Cross-region
backup bảo vệ region nhưng tăng egress/cost. PITR mạnh cho operator mistake nhưng
không tự sửa business data đã ghi sai.

## 10. Checklist review

- [ ] RTO/RPO ghi bằng phút/giây và dữ liệu cụ thể.
- [ ] Backup encrypted, immutable, cross-domain và có owner.
- [ ] Restore drill có business invariant oracle.
- [ ] Failover có fencing, write authority và split-brain policy.
- [ ] Có kế hoạch queue/cache/search sau restore.
- [ ] Destructive command có dry-run, checkpoint và approval.
- [ ] Có alert freshness/lag/recovery window và runbook.
- [ ] Game day đo RTO/RPO thực tế, không dựa vào suy đoán.

## Câu hỏi interview

- Backup xanh nhưng restore thất bại thì phát hiện khi nào?
- Làm sao ngăn old primary tiếp tục ghi sau failover?
- RTO và RPO khác nhau thế nào trong payment system?
- Nếu application ghi sai dữ liệu 30 phút nhưng database vẫn healthy, restore hay compensate?
- Sau restore, outbox và search projection xử lý ra sao?

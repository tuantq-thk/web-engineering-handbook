# 🛠️ Production engineering

## Những năng lực cần có

- Backward-compatible migration.
- Feature flag.
- Rollback.
- Health/readiness check.
- Structured log.
- Metrics: latency, error rate, throughput, saturation.
- Trace và request ID.
- Incident response.

## Migration an toàn

```text
Add nullable column → dual write → backfill → switch read → remove old field
```

## Deploy an toàn

Trước deploy cần biết artifact/version nào đang chạy, migration nào đã apply,
rollback có khả thi không và metric nào báo regression. Migration phải backward-
compatible với code đang chạy song song trong thời gian rollout.

Ví dụ đổi tên cột: thêm cột mới, đọc fallback cột cũ, dual-write, backfill theo
batch có checkpoint, chuyển read, rồi chỉ xóa cột cũ ở release sau.

## Reliability budget

Theo dõi bốn tín hiệu:

- latency p50/p95/p99 theo endpoint;
- error rate theo loại lỗi, không chỉ HTTP 500;
- traffic/throughput;
- saturation của CPU, memory, DB pool và queue lag.

Alert phải gắn với hành động: ai nhận, ngưỡng nào, mitigation nào và khi nào
escalate. Log đẹp nhưng không có correlation id, retention và sampling policy
thì chưa đủ để điều tra incident.

## Incident checklist

```text
Detect → Triage → Mitigate → Communicate → Recover → Verify → Learn
```

Postmortem tập trung vào điều kiện hệ thống và guardrail cần thêm, không săn tìm
người để đổ lỗi.


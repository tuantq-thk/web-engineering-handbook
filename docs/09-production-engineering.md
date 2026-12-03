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


# 🏆 Capstone 30 ngày

Chọn Order Platform hoặc Task Management.

## Sprint 1 — Correctness

Requirement, state machine, schema, constraint, transaction, feature test.

## Sprint 2 — Reliability

Queue, retry, timeout, idempotency, failed jobs, audit log.

## Sprint 3 — Security/performance

Policy, tenant isolation, rate limit, index, profiling, cache.

## Sprint 4 — Production/AI

Health check, structured log, metrics, migration plan, AI assistant có permission và evaluation.

## Definition of Done

- Chạy được trên máy mới.
- Có test happy path, duplicate, unauthorized và failure.
- Có architecture diagram.
- Có trade-off document.
- Có README và demo interview 30 phút.

## Artifact bắt buộc

- decision record gồm assumptions, invariant và trade-off;
- schema/seed có constraint thật, không chỉ validation ở application;
- test matrix gồm happy path, duplicate, unauthorized, timeout, retry và concurrency;
- dashboard hoặc sample log có request id, latency, error và queue lag;
- runbook deploy, rollback, migration và incident;
- demo ghi rõ phần nào đã chạy thật, phần nào mới là thiết kế.

## Tiêu chí đánh giá

Chấm theo correctness trước, sau đó reliability, security, operability và
communication. Một hệ thống có nhiều service nhưng không chứng minh được
invariant, retry và rollback sẽ thấp điểm hơn một modular monolith nhỏ nhưng có
evidence rõ ràng.


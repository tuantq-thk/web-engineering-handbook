# 🔁 Project case: Workflow orchestration và long-running job

Case này luyện saga, durable state machine, human approval, retry và compensation.
Phù hợp onboarding tenant, loan approval, order fulfillment hoặc data pipeline.

## 1. Scope và state

Workflow gồm nhiều step ngoài process: gọi provider, chờ callback, chờ người duyệt,
timeout và resume. State phải durable; queue job chỉ là executor, không phải source
of truth.

```text
pending → running → waiting_callback
             ├→ waiting_approval → running
             ├→ completed
             └→ failed → compensating → compensated/manual_review
```

## 2. Model và command API

```text
workflow_runs, workflow_steps, step_attempts
workflow_events, approvals, compensation_actions
```

```text
POST /workflow-runs
GET  /workflow-runs/{run}
POST /workflow-runs/{run}/approve
POST /workflow-runs/{run}/cancel
POST /callbacks/{provider}
```

Mỗi step có input snapshot, version, timeout, retry policy, idempotency key và
compensation command. Event append-only giúp audit/replay; current state là projection
có thể rebuild. Không lưu closure hoặc cả Eloquent graph trong queue payload.

## 3. Laravel implementation

Command transaction ghi `workflow_steps` và outbox; worker claim step bằng compare-
and-set để hai worker không execute cùng một attempt. Callback verify signature,
dedupe provider event và transition guard. Approval re-check actor, expiry, policy
version và input hash; executor không tin approval nếu workflow đã đổi.

Retry chỉ dành cho transient error. Side effect không hỗ trợ idempotency phải có
reconciliation hoặc manual gate; compensation không phải rollback transaction cũ.

## 4. Edge case và vận hành

- crash sau provider accept: state `unknown`, query/reconcile trước retry;
- callback đến trước worker commit: lưu event pending và replay sau khi aggregate có;
- step timeout nhưng provider hoàn thành muộn: late event không làm state lùi;
- deploy giữa workflow: version step phải immutable hoặc tương thích;
- poison step: bounded retry, DLQ, operator replay từ attempt cụ thể;
- cancel đang chạy: cancellation policy phải nêu step nào được stop/compensate.

Test crash points trước/sau commit, duplicate callback, out-of-order event, approval
expiry, compensation failure và mixed-version worker. Theo dõi active runs, step
latency, retry/unknown, stuck workflow, DLQ age, compensation success và manual queue.

## 5. Trade-off và câu hỏi

Orchestrator tập trung visibility nhưng tạo coupling; choreography giảm central
component nhưng khó trace. Durable workflow tăng storage nhưng tốt hơn cron chain.

- Khi nào dùng queue chain, state machine hay Temporal-like engine?
- Nếu compensation cũng fail, user-facing state nói gì?
- Làm sao resume sau deploy mà không chạy lại side effect?

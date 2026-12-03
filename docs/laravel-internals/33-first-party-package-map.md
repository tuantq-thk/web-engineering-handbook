# First-party packages và boundary

Các package này mở rộng capability nhưng không làm mất invariant của application.
Mỗi package cần đọc theo contract, version, driver, permission và failure model.

| Package | Boundary chính | Câu hỏi phải trả lời |
|---|---|---|
| Sanctum | SPA cookie/PAT | CSRF, ability, expiry, revoke? |
| Passport | OAuth2 delegated access | redirect/state/scope/key rotation? |
| Scout | search projection | index lag, tenant filter, rebuild? |
| Horizon | Redis queue operations | worker scaling, backlog, retry? |
| Reverb/Broadcasting | realtime delivery | channel auth, reconnect, order? |
| Pulse/Telescope | observability | PII, sampling, retention, access? |
| Cashier | billing/provider state | webhook/reconciliation/entitlement? |
| Socialite | OAuth linking | state, account takeover, unlink? |
| AI SDK/MCP | tool/provider boundary | approval, authorization, cost, audit? |

## Cách chọn

Package giải quyết transport/integration/operations; application vẫn sở hữu domain
state, permission, idempotency và policy. Ví dụ Scout index không phải source of
truth; Cashier subscription status cần reconciliation; Horizon không thay queue
idempotency.

## Flow đánh giá một package

```text
capability cần có → package boundary/driver
→ provider/config/cache artifact → runtime state
→ failure/retry/reconciliation → upgrade/rollback
```

Đọc README để biết installation chưa đủ. Hãy tìm public contract, migration,
queued payload, event, dashboard authorization, network call và persistence mà
package tạo ra. Package càng nhiều stateful infrastructure thì càng cần sandbox,
contract test và runbook rollback.

## Upgrade checklist

- supported PHP/Laravel/package matrix;
- config/cache artifact và provider discovery;
- migration/schema/payload compatibility;
- fake test và sandbox/provider test;
- permission/audit/PII boundary;
- rollback và old worker/job payload;
- metric/health/failed state ownership.

## Verification và tips

- Test clean install, existing app upgrade, config/cache artifacts và provider
  discovery.
- Tách fake/unit proof khỏi sandbox/provider proof; package fake không chứng minh
  webhook, billing, Redis hoặc realtime topology thật.
- Ghi rõ package sở hữu transport nào và application sở hữu state/invariant nào.

## Hooks, ưu nhược và best practice

Mỗi first-party package có provider/config/cache, driver, migration, queue/event, dashboard authorization và external provider hook riêng. Đọc contract và failure model trước API; package không sở hữu domain invariant của app.

Package rút ngắn delivery nhưng tạo coupling vào driver/version/topology. Chốt supported matrix, sandbox test, fake limitation, PII/permission boundary, health metric, rollback và state reconciliation; ưu tiên package khi boundary thật sự ổn định.

## Deep dive: package boundary matrix

| Capability | Package có thể sở hữu | Application vẫn phải sở hữu |
|---|---|---|
| Auth/token | transport/storage | principal policy, tenant, revoke |
| Search | index adapter/sync | source of truth, ACL, rebuild |
| Billing | provider SDK/webhook | entitlement, ledger, reconciliation |
| Queue ops | dashboard/scaling | idempotency, workflow |
| Realtime | transport/channel | authorization, re-fetch state |
| Observability | ingest/dashboard | redaction, retention, access |

Đánh giá package theo driver, persistence, queue/event payload, provider call, dashboard gate, migration và rollback. Fake chứng minh integration code gọi package; sandbox/topology test mới chứng minh provider, Redis, WebSocket hoặc billing behavior.

Đừng để package abstraction trở thành domain model. Giữ adapter ở boundary để thay version/driver mà không lan dependency vào use case.

## Tham khảo chuẩn

- [Laravel Sanctum](https://laravel.com/docs/13.x/sanctum)
- [Laravel Scout](https://laravel.com/docs/13.x/scout)
- [Laravel Horizon](https://laravel.com/docs/13.x/horizon)
- [Laravel broadcasting](https://laravel.com/docs/13.x/broadcasting)
- [Laravel Cashier](https://laravel.com/docs/13.x/billing)

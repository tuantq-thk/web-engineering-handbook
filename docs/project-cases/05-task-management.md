# ✅ Project case: Multi-user task management

Case này luyện authorization, optimistic update, deadline, activity history và
search/filter. Kết hợp [Business logic & API](../05-business-logic-api.md),
[Security](../07-security.md) và [Testing](../08-testing-debugging.md).

## Scope

User thuộc workspace tạo task, assign member, đổi status/priority, đặt deadline,
comment và xem activity. Ngoài scope: full project accounting và real-time editor.

## Invariant

- User chỉ thao tác task trong workspace mình có quyền.
- Assignee phải thuộc workspace và còn active.
- Transition status hợp lệ, không update tùy ý bằng mass assignment.
- Activity history append-only và actor không thể sửa lịch sử.
- Optimistic update không silently overwrite thay đổi của người khác.
- Notification là side effect retryable, không quyết định task state.

## Data model

```text
workspaces, workspace_members, roles
tasks, task_labels, task_dependencies
task_comments, task_activities, notifications
```

`tasks` có `version` hoặc `updated_at` để detect conflict. Index theo
`(workspace_id, status, priority, due_at)` và full-text/search projection theo
access pattern; không mặc định query toàn bộ task rồi filter ở PHP.

## Write/read flow

Create/update đi qua policy → validation → use case → transaction → activity/outbox.
List dùng workspace scope, filter/sort allow-list và cursor pagination nếu dữ liệu
lớn. Activity ghi trước khi commit; notification dispatch sau commit.

Nếu update gửi version cũ, trả conflict và dữ liệu hiện tại; UI phải cho user
merge/reload thay vì ghi đè im lặng.

## API contract và Laravel boundary

```text
POST   /workspaces/{workspace}/tasks
PATCH  /workspaces/{workspace}/tasks/{task}   + If-Match/version
POST   /tasks/{task}/comments
GET    /workspaces/{workspace}/tasks?cursor=&status=&assignee=
```

Form Request kiểm tra input và actor; Policy kiểm tra workspace/action; query luôn bắt đầu từ
workspace scope. Use case mở transaction cho task + activity, sau commit mới dispatch notification
hoặc search projection. Không nhận `workspace_id` từ body làm authority và không serialize cả
model graph vào job.

## Concurrency và failure nâng cao

- Hai update cùng version: chỉ một `UPDATE ... WHERE version = ?` thành công; request còn lại
  nhận `409` kèm version hiện tại.
- Comment tạo được nhưng notification fail: comment vẫn committed, notification retryable và
  có delivery key.
- Member bị revoke khi đang mở form: mutation re-check Policy tại server, không tin UI state.
- Deadline qua DST: lưu UTC + business timezone, test missing/duplicated local time.
- Search projection trễ: task detail đọc authority; list hiển thị lag/refresh policy rõ.

## Monitoring và definition of done

Theo dõi conflict rate, task mutation p95, query count/N+1, search lag, notification lag, audit
write failure và permission denial bất thường. Case chỉ “done” khi có migration/index, negative
tenant test, optimistic-concurrency test, retry-safe notification, audit retention và runbook
cho search/queue degradation.

## Failure và test oracle

- assign user ngoài workspace: bị từ chối, không đổi task;
- hai user sửa cùng task: một thành công, một conflict;
- worker notification retry: không gửi duplicate nhờ delivery key;
- xóa workspace member: task history vẫn giữ actor id/snapshot policy;
- query list tenant khác: không leak qua filter, search hoặc cache;
- deadline timezone khác nhau: lưu canonical time, hiển thị theo user timezone.

## Trade-off

Modular monolith phù hợp trước; websocket chỉ thêm khi có requirement về freshness.
Search index tăng write complexity và eventual consistency, nên phải có fallback
database và metric lag.

## Interview prompts

- Vì sao dùng optimistic lock thay vì lock database cho task edit?
- Activity history và audit log khác nhau thế nào?
- Cache key phải chứa workspace/role ở đâu?
- Nếu search index trễ sau khi task đổi permission thì fail-safe ra sao?

## Hard mode và rollout

Khi workspace có một triệu task, filter/sort mới phải chạy trên index phù hợp và
cursor ổn định, không load collection vào PHP. Khi đổi status đồng thời với archive
workspace, mutation phải re-check lifecycle và trả conflict rõ ràng. Migration thêm
`version` nên expand/contract; deploy cũ vẫn ghi được trước khi bật optimistic lock.

Canary theo workspace, theo dõi conflict rate, query p95, search lag và có kill
switch cho projection. Rollback code không tự khôi phục task đã commit; cần
reconcile activity, notification và search projection theo event/version.

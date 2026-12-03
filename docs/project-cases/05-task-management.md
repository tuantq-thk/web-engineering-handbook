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

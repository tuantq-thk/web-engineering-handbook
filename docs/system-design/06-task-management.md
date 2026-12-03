# System design: task management

## 1. Functional requirements, scope và NFR

### Functional scope

Multi-user workspace with projects, tasks, assignee, status, comments, due dates, activity, search and notifications.

### NFR và estimation

| Thông số | Giả định | Ý nghĩa |
|---|---:|---|
| Workspaces | 100k | Sizing membership/index và noisy-neighbor risk |
| Tasks | 10M | Dung lượng và search projection cần xử lý |
| List latency | p95 < 300ms | Query có index/cursor, không load toàn project |
| Consistency | permission strong, realtime eventual | Quyền đúng quan trọng hơn event đến tức thì |
| Edit model | optimistic concurrency | Không giữ DB lock qua request/network |

## 2. Data model

```text
workspaces(id)
memberships(workspace_id, user_id, role, UNIQUE)
projects(id, workspace_id, ...)
tasks(id, project_id, workspace_id, status, assignee_id, version, due_at)
task_comments(id, task_id, author_id)
activity_events(id, workspace_id, aggregate_id, version, type)
```

### Vai trò từng model

| Model | Dùng để làm gì | Index/constraint |
|---|---|---|
| `workspaces` | Boundary team và permission root | active/offboarding lifecycle |
| `memberships` | Quan hệ user–workspace–role | unique `(workspace_id,user_id)` |
| `projects` | Nhóm task và query boundary | luôn có `workspace_id` |
| `tasks` | Aggregate có version | index workspace/status/due; conditional update |
| `task_comments` | Discussion append-mostly | FK task + author, policy workspace |
| `activity_events` | Timeline/audit/search projection | append-only, versioned event |

Composite tenant/workspace keys and indexes `(workspace_id,status,due_at)`; version for optimistic edit.

## 3. API/flow

```text
POST /workspaces/{w}/tasks
PATCH /tasks/{id} with If-Match/version
GET /projects/{id}/tasks?cursor=...
POST /tasks/{id}/comments
```

Scoped query → policy → validate transition → conditional update → outbox activity/notification. Realtime is hint; client refetches on version gap.

```mermaid
sequenceDiagram
    participant C as Client
    participant A as Laravel API
    participant DB as Primary DB
    participant Q as Queue/Search
    C->>A: PATCH task(version=7)
    A->>DB: scope + policy + UPDATE WHERE version=7
    alt updated = 1
        DB-->>A: version=8
        A->>Q: activity/search after commit
        A-->>C: 200 version=8
    else updated = 0
        A-->>C: 409 stale_version + current state
    end
```

## 4. Concurrency/failure

Two edits: version mismatch returns 409 and current representation. Delete/restore policy explicit. Notification/search stale is repairable; permission query fail-closed.

## 5. Scaling và security

Partition by workspace if necessary; cursor pagination; search projection async; cache only non-sensitive aggregates.

## 6. Testing

Test cross-workspace IDOR, concurrent edit, reorder, bulk update, deleted assignee, queue lag và search projection gap.

## 7. Monitoring

Theo dõi p95 task list/query, 409 conflict rate, search/index lag, notification backlog, websocket disconnect, slow query và hot workspace.

## 8. Trade-offs

Relational monolith gives transaction/permission clarity. CQRS/realtime/search adds UX/scale but creates projection lag and rebuild obligations.

## 9. Interview walkthrough và code path

Task update là command có precondition, không phải `UPDATE tasks SET ...` tùy ý. Client gửi `version`/`If-Match`; server kiểm tra workspace membership, policy, valid transition rồi update có điều kiện.

```php
$updated = Task::query()
    ->whereKey($taskId)
    ->where('workspace_id', $workspaceId)
    ->where('version', $expectedVersion)
    ->update(['status' => $next, 'version' => DB::raw('version + 1')]);

abort_if($updated !== 1, 409, 'task_version_conflict');
TaskChanged::dispatch($taskId)->afterCommit();
```

Realtime chỉ là optimization. Nếu client nhận event bị mất hoặc version nhảy từ 4 lên 7, client refetch theo cursor/version; permission vẫn kiểm tra ở API chứ không tin event channel.

## 10. Test oracle và monitoring

### Test oracle

- User A đọc/sửa task workspace B: `404/403`, không leak existence ngoài policy.
- Hai edit cùng version: một success, một `409 stale_version`.
- Reorder/bulk update concurrent: không mất update hợp lệ.
- Search projection trễ: API source of truth đúng, projection có thể repair/rebuild.
- Assignee bị remove: transition policy rõ, không tạo notification sai.

### Monitoring

Theo dõi p95 query/list, 409 conflict rate, outbox/search lag, websocket disconnect, slow query và hot workspace. Trigger tách search service khi DB read workload hoặc rebuild time vượt SLA.

## Laravel implementation

Phân chia trách nhiệm trong Laravel:

- Form Request xử lý input shape.
- Policy xử lý project/task ownership.
- Service/use case xử lý transition và version.
- Query phải có `whereBelongsTo($workspace)` hoặc tenant condition rõ ràng.
- Không dựa duy nhất vào route model binding mặc định.

```php
$task = Task::query()
    ->whereBelongsTo($workspace)
    ->whereKey($taskId)
    ->firstOrFail();

$this->authorize('update', $task);
abort_if($task->version !== $request->integer('version'), 409);
```

Test cần tách theo boundary:

- Policy: user A/B và cross-workspace access.
- HTTP: stale version trả `409` và current representation.
- Event: `Event::fake()` kiểm tra activity.
- Queue: `Queue::fake()` kiểm tra notification.
- Broadcasting: test authorization callback của private channel.
- Client event chỉ là hint, không phải source of truth.

## 11. Hardcore production cases

| Tình huống | Cách xử lý |
|---|---|
| Một workspace có triệu task | Cursor/index theo workspace, archive/cold partition, không `OFFSET` sâu |
| User edit cùng lúc trên mobile/web | Version/ETag, trả 409 + current representation |
| Reorder burst | Lưu rank có khoảng cách hoặc batch command; tránh renumber toàn list mỗi click |
| Search index backlog | API vẫn đọc DB source of truth, hiển thị projection lag và có rebuild |
| Role bị revoke khi websocket còn mở | Channel auth/reconnect kiểm tra lại policy; không tin subscription cũ |
| Notification loop task → event → task | Event type/version + idempotent consumer + max fan-out |

Laravel nên dùng query scope + Policy ở server; WebSocket/broadcast chỉ là tối ưu UX. Không serialize toàn bộ Task model vào job khi task có quan hệ lớn hoặc quyền có thể đổi.

# 💬 Project case: Chat và collaborative workspace

Case này luyện ordering, unread state, presence, reconnect và permission khi có
realtime. WebSocket là transport; database/event log mới quyết định lịch sử.

## 1. Scope và invariant

User gửi message, đọc/unread, reaction, attachment và nhận realtime trong room.
Room membership có thể revoke; message không được lộ sau revoke theo policy.

- Mỗi message có client idempotency key và server sequence.
- Retry/reconnect không duplicate hoặc bỏ message trong history.
- Ordering được định nghĩa theo room sequence, không theo client timestamp.
- Read receipt không làm mất message unread của device khác ngoài policy.
- Presence là best-effort, không dùng làm authorization.

## 2. Model và protocol

```text
rooms, room_members, messages, message_reactions
read_cursors, delivery_attempts, presence_leases, attachments
```

```text
POST /rooms/{room}/messages       {client_id, body}
GET  /rooms/{room}/messages?cursor=
POST /rooms/{room}/read-cursor
GET  /sync?cursor=
```

`sync` trả snapshot + events sau cursor để reconnect. Message insert unique
`(room_id, sender_id, client_id)`; sequence có thể cấp bởi room partition hoặc
transactional counter. Không dùng `created_at` làm ordering duy nhất.

## 3. Laravel boundary

HTTP/WebSocket gateway authenticate connection nhưng mỗi send/read vẫn re-check
membership/policy tại server. Use case ghi message + outbox trong transaction;
broadcaster publish sau commit. Consumer dedupe event id; client ack chỉ có nghĩa
server đã persist, không đồng nghĩa mọi device đã nhận.

Unread/read cursor nên là monotonic max; update cũ không được kéo cursor lùi. Khi
member bị revoke, stop subscription, invalidate cache/token và chặn history API;
đừng chỉ hide room trên UI.

## 4. Failure, scale và test

- gateway chết: client reconnect bằng cursor, sync missing events;
- publish timeout sau commit: event outbox retry, không gửi duplicate nhờ event id;
- hot room: partition theo room, backpressure và giới hạn message rate;
- offline device: retention/sync window, pagination và expired cursor contract;
- attachment scan chưa xong: message tham chiếu pending asset, không serve mù.

Test duplicate send, out-of-order delivery, reconnect, revoke giữa sync, cursor
monotonicity, hot-room burst và multi-device read. Theo dõi persist-to-delivery
latency, reconnect rate, sync lag, duplicate suppression, hot rooms và dropped events.

WebSocket cho freshness nhưng tăng connection/state cost; polling đơn giản hơn và
đủ cho dashboard. Exactly-once delivery thường đắt; durable history + idempotent
client/server là trade-off thực tế hơn.

## Câu hỏi interview

- Làm sao client phân biệt ack persist với ack delivery?
- Nếu hai device update read cursor ngược thứ tự thì sao?
- Revoke membership khi socket vẫn mở xử lý thế nào?
- Khi nào dùng room partition và khi nào dùng fan-out broker?

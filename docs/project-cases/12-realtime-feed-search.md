# 📰 Project case: Realtime feed & search projection

Case này luyện read model, ordering, fan-out, cursor pagination và consistency,
áp dụng cho activity feed, dashboard và search suggestion.

## 1. Invariant và data model

Domain service ghi activity; feed/search là projection có thể trễ. Source event có
id duy nhất, cursor ổn định, visibility được kiểm tra, projection rebuild được và
read path có fallback khi index down.

```text
posts, follows, domain_events, feed_entries, search_documents, outbox_messages
```

```text
write transaction → outbox → fanout/index workers → feed/search projection
                                      ↓
                              read API + cursor
```

Fan-out-on-write nhanh cho read nhưng tốn write theo follower; fan-out-on-read rẻ
write nhưng query nặng. Hybrid materialize user thường, merge celebrity ở read.

## 2. API và Laravel boundary

```text
GET  /feed?cursor=&limit=
POST /posts
DELETE /posts/{post}
GET  /search?q=&cursor=
```

Transaction chỉ ghi authority + outbox. Worker upsert bằng `event_id`; delete/revoke
là tombstone hoặc versioned event để event cũ không hồi sinh item. Resource/Policy
kiểm tra visibility tại read boundary; search index không phải authorization DB.

Cursor encode `(rank_time, id, projection_version)` và ký/validate để client không
sửa điều kiện. Không dùng OFFSET trên feed thay đổi liên tục. WebSocket/SSE chỉ là
hint refresh; không hứa exactly-once nếu product không cần.

## 3. Failure, burst và hard mode

- duplicate/out-of-order: idempotent upsert + version check;
- worker chết sau upsert: retry không nhân feed entry;
- index lag: hiển thị last indexed time hoặc fallback recent DB search;
- delete sau cache: TTL phải đáp ứng revoke SLA hoặc purge event;
- celebrity post: queue budget, hybrid fanout và backpressure;
- reconnect storm: snapshot + cursor, không replay vô hạn.

## 4. Test, monitoring và trade-off

Test cursor không duplicate/miss dưới concurrent writes, visibility negative,
rebuild parity, out-of-order event, delete-after-cache, hot-key và reconnect.
Theo dõi projection lag, feed p95, index error, fanout queue age, cache hit và
top fanout key.

Search projection UX tốt nhưng eventual consistency; DB fallback đúng hơn nhưng
chậm. Chốt rõ endpoint nào cần `read-your-writes`, thay vì ép strong consistency
toàn hệ thống.

## Câu hỏi interview

- Cursor gồm field nào để không duplicate khi cùng timestamp?
- Làm sao rebuild projection không gián đoạn read?
- Visibility đổi thì purge feed entry hay filter ở read?
- Vì sao WebSocket không thay thế source of truth?

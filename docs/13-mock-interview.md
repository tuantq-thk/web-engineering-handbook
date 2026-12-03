# 🎯 Mock interview hub

Mock interview đã được tách theo level để tránh trộn câu hỏi technical core, production và
technical leadership vào cùng một file dài.

## Chọn track theo level

| Level/track | Câu hỏi | Trọng tâm |
|---|---:|---|
| Senior technical core | 20 câu, đánh số 1–20 | Database, concurrency, cache, security, queue, AI và Laravel boundary |
| Senior production & reliability | 20 câu, đánh số 1–20 | Incident, timeout, retry, failover, backlog, security incident và production readiness |
| Tech Lead | 20 câu, đánh số 1–20 | Architecture judgement, legacy, technical debt, delegation, hiring, release và vision |

## Lộ trình luyện

1. Bắt đầu với [Senior technical core](interview/06-senior-technical-mock.md).
2. Chuyển sang [Senior production & reliability](interview/07-senior-production-mock.md) khi đã
   nói được failure window và test oracle.
3. Luyện [Tech Lead](interview/08-tech-lead-mock.md) khi đã có thể giải thích decision boundary,
   ownership, trade-off và cách nâng leverage qua team.
4. Dùng [Interview standards](interview/00-interview-standards.md) để tự chấm thống nhất.

## Cách chọn câu trong một buổi 30 phút

```text
5m   assumption + invariant/outcome
10m  flow + decision + implementation boundary
8m   failure/concurrency/security
5m   test/metric/runbook
2m   trade-off + what changes at 10x load
```

Không cần trả lời tất cả câu trong một buổi. Chọn 2–3 câu cùng một track, trả lời bằng timer,
sau đó mở follow-up để kiểm tra chiều sâu. Mục tiêu là nói rõ điều gì đúng, điều gì chưa biết,
và cách bạn sẽ chứng minh hoặc phục hồi khi hệ thống chạy thật.

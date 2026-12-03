# 📅 Lộ trình 8 tuần

| Tuần | Trọng tâm | Đầu ra |
|---|---|---|
| 1 | Database/index | EXPLAIN report |
| 2 | Concurrency | Inventory race-condition demo |
| 3 | API/business | Idempotent order API |
| 4 | Queue/cache | Retry và failed-job demo |
| 5 | Laravel/PHP internals | Request lifecycle note |
| 6 | Security/testing | Feature + security tests |
| 7 | System design/AI | RAG/tool boundary design |
| 8 | Mock interview | 3 project presentations |

## Nhịp học mỗi tuần

Mỗi tuần có hai buổi đọc, một buổi build demo có failure và một buổi nói thành
tiếng trong giới hạn thời gian. Mỗi đầu ra phải có README, test oracle và đoạn
trade-off; đọc xong mà chưa tạo artifact thì chưa chứng minh đã hiểu.

## Cổng kiểm tra

- Cuối tuần 2: tái hiện oversell bằng hai worker rồi sửa bằng atomic update.
- Cuối tuần 4: chứng minh retry không tạo duplicate và queue lag có metric.
- Cuối tuần 6: viết test IDOR, tenant isolation và migration rollback plan.
- Cuối tuần 8: trình bày một case trong 30 phút, trả lời được “hỏng thế nào?”.

Nếu trượt cổng, quay lại đúng failure chưa giải thích được thay vì học thêm công
nghệ mới.


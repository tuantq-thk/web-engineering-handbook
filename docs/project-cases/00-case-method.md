# 🧩 Cách phân tích project case

Mọi project phải được phân tích theo thứ tự:

```text
Actor → Use case → Business invariant → State machine → Data model
→ Write/read path → Failure → Concurrency → Permission → Test → Observe → Scale
```

Không bắt đầu bằng controller hoặc framework. Hãy bắt đầu bằng điều hệ thống tuyệt đối không được làm sai.

## Phiếu phân tích một case

| Trường | Câu hỏi |
| --- | --- |
| Actor/asset | Ai thao tác, tài sản nào cần bảo vệ? |
| Invariant | Điều gì tuyệt đối không được sai? |
| Source of truth | Trạng thái cuối cùng nằm ở đâu? |
| Failure | Timeout, duplicate, retry và partial failure ra sao? |
| Permission | Boundary nào kiểm tra quyền và tenant? |
| Verification | Test oracle, metric và alert là gì? |

Nếu không điền được source of truth, failure hoặc test oracle, thiết kế vẫn đang
là ý tưởng chứ chưa phải production design.

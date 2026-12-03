# 🧩 Cách phân tích project case

Mọi project phải được phân tích theo thứ tự:

```text
Actor → Use case → Business invariant → State machine → Data model
→ Write/read path → Failure → Concurrency → Permission → Test → Observe → Scale
```

Không bắt đầu bằng controller hoặc framework. Hãy bắt đầu bằng điều hệ thống tuyệt đối không được làm sai.


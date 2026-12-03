# 🧠 Khung tư duy phỏng vấn

## Khung 7 bước

```text
Context → Assumption → Baseline → Risk → Improvement → Trade-off → Verification
```

Đừng bắt đầu câu trả lời bằng tên công nghệ. Hãy biến câu hỏi mơ hồ thành một
contract có thể kiểm chứng:

| Bước | Câu hỏi | Đầu ra |
|---|---|---|
| Context | Ai dùng, thao tác gì, giá trị nào quan trọng? | actor, use case |
| Assumption | Điều gì chưa được cung cấp? | traffic, SLA, consistency |
| Baseline | Cách đơn giản nhất hiện tại là gì? | flow, bottleneck |
| Risk | Điều gì có thể sai? | invariant, failure, security |
| Improvement | Thay đổi nào giải quyết đúng risk? | schema, API, queue, index |
| Trade-off | Đổi latency/cost/complexity lấy gì? | lý do chọn, giới hạn |
| Verification | Làm sao biết giải pháp đúng? | test, metric, rollback |

## Câu hỏi cần hỏi trước khi thiết kế

- Ai là actor?
- Happy path là gì?
- Business rule nào tuyệt đối không được phá vỡ?
- Quy mô dữ liệu và traffic?
- Latency chấp nhận được?
- Có cần consistency tuyệt đối không?
- Khi external service lỗi thì sao?
- Ai được xem hoặc thay đổi dữ liệu?

## Tư duy Senior

Senior không chỉ trả lời “dùng công nghệ gì”, mà trả lời “vì sao, giới hạn ở đâu, hỏng thế nào và đo kết quả bằng gì”.

## Ví dụ: tạo order

Giả sử người dùng có thể bấm thanh toán nhiều lần. Câu trả lời yếu là “disable
button và dùng transaction”. Câu trả lời có thể triển khai phải nêu:

1. `Idempotency-Key` được lưu unique theo user và operation; retry trả lại kết quả cũ.
2. Tồn kho được trừ bằng atomic update hoặc row lock trong transaction.
3. Payment provider là hệ thống ngoài; trạng thái cuối cùng đến từ webhook đã verify.
4. Email không nằm trong transaction; nó là side effect retryable sau commit.
5. Test request đồng thời, webhook trùng, webhook đến trước response và timeout.

## Red flags

- Chọn microservices, Redis hoặc Kafka trước khi biết constraint.
- Nói “transaction đảm bảo an toàn” nhưng không chỉ ra isolation và constraint.
- Chỉ mô tả happy path, bỏ qua retry, duplicate, timeout và rollback.
- Dùng average latency mà không nói p95/p99, error rate và saturation.


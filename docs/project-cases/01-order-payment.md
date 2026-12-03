# 🛒 Order & payment platform

## Business invariant

- Không bán vượt tồn kho.
- Order number unique.
- Payment intent idempotent.
- Webhook có thể trùng và đến sai thứ tự.
- Giá order item là snapshot.

## Flow và failure boundary

1. API tạo order trong transaction, reserve inventory và lưu idempotency key.
2. Payment intent được tạo với provider reference duy nhất.
3. Timeout từ provider không đồng nghĩa payment thất bại; trạng thái là unknown.
4. Webhook verify chữ ký, dedupe theo event id và áp dụng transition hợp lệ.
5. Fulfillment/email chạy sau commit, có retry và audit.

Không giữ DB transaction mở trong lúc gọi provider. Nếu reserve hết hạn, cần
compensation rõ ràng thay vì tự ý chuyển order sang paid.

## Data model

```text
orders → order_items → products
orders → payment_intents → payment_events
products → inventory_movements
```

## Câu hỏi phỏng vấn

- Hai người mua item cuối cùng xử lý thế nào?
- Webhook `paid` đến trước API response thì sao?
- Payment thành công nhưng email lỗi thì sao?
- AI được phép đề xuất gì nhưng không được thay đổi gì?

## Test matrix

- hai request mua item cuối cùng đồng thời: chỉ một reserve thành công;
- cùng idempotency key: một order/payment intent;
- webhook paid trùng hoặc đến trước response: state cuối vẫn đúng;
- webhook sai chữ ký/sai thứ tự: bị từ chối hoặc đưa vào reconciliation;
- email lỗi sau commit: order không rollback, job được retry;
- refund/reconciliation có audit và không tạo double refund.


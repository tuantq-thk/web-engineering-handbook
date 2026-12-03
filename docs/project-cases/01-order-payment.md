# 🛒 Order & payment platform

## Business invariant

- Không bán vượt tồn kho.
- Order number unique.
- Payment intent idempotent.
- Webhook có thể trùng và đến sai thứ tự.
- Giá order item là snapshot.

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


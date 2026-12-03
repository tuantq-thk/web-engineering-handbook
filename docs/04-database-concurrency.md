# 🗄️ Database và concurrency

## Nguyên tắc

Database không chỉ là nơi lưu dữ liệu; nó là lớp bảo vệ invariant cuối cùng.

## Case tồn kho

```sql
UPDATE products
SET stock = stock - :quantity
WHERE id = :id AND stock >= :quantity;
```

Sau đó kiểm tra affected rows. Đây là một cách atomic update; với flow phức tạp hơn cần transaction, lock và constraint phù hợp.

## Cần luyện

- Index theo access pattern.
- `EXPLAIN`.
- Transaction/isolation.
- Optimistic/pessimistic lock.
- Deadlock và retry.
- Unique constraint.
- Cursor pagination.

## Câu hỏi sâu

- Transaction có tự chống race condition không?
- Lock giữ trong phạm vi nào?
- Vì sao thêm index có thể làm write chậm?
- Khi nào chấp nhận eventual consistency?


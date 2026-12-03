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

`affected_rows = 1` là thành công; `0` phải được map thành hết hàng hoặc resource
không tồn tại theo contract. Không đọc `stock` trước rồi mới quyết định trừ, vì
khoảng giữa hai câu lệnh tạo race condition.

## Chọn cơ chế theo invariant

| Tình huống | Cơ chế | Rủi ro còn lại |
|---|---|---|
| Trừ một counter | atomic `UPDATE ... WHERE` | phải xử lý affected rows |
| Đọc rồi sửa nhiều bảng | transaction + lock | deadlock, lock duration |
| Phát hiện ghi đè | version column | cần retry và UX conflict |
| Không cho duplicate | unique constraint | map duplicate thành response |
| Đồng bộ ngoài DB | outbox/event log | eventual consistency |

Transaction chỉ tạo boundary atomic theo isolation level; nó không làm API ngoài
thành transactional và không ngăn mọi race nếu câu lệnh/lock sai.

## Deadlock và test concurrency

Giữ transaction ngắn, truy cập nhiều bảng theo cùng thứ tự và index đúng predicate.
Deadlock có thể retry hữu hạn với backoff nếu operation idempotent; phải log để
phân biệt deadlock với lỗi nghiệp vụ.

Tạo hai worker cùng mua quantity cuối cùng. Oracle: tổng quantity bán không vượt
stock, chỉ một request thành công, rollback không để lại movement mồ côi. Chạy
thêm case duplicate key, deadlock và hai transaction đọc khác nhau.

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


# PDO và database boundary trong PHP

## Bản chất

PDO là abstraction connection/prepared statement/transaction, không phải ORM và không tự bảo vệ domain invariant. Prepared statement bind value, không bind table/order identifier; identifier động phải allowlist.

```php
$pdo->beginTransaction();
try {
    $stmt = $pdo->prepare('UPDATE orders SET status = :next WHERE id = :id AND status = :current');
    $stmt->execute(['next' => 'paid', 'id' => $id, 'current' => 'pending']);
    if ($stmt->rowCount() !== 1) { throw new LogicException('Stale transition'); }
    $pdo->commit();
} catch (Throwable $e) {
    if ($pdo->inTransaction()) { $pdo->rollBack(); }
    throw $e;
}
```

Conditional update là optimistic concurrency primitive: state transition chỉ thành công nếu current state còn đúng. Unique/check/FK constraint vẫn cần cho invariant cạnh tranh.

## So sánh

| Layer | Ưu điểm | Không tự đảm bảo |
|---|---|---|
| PDO | control SQL/transaction | relation/auth/idempotency |
| Query Builder | fluent/portable hơn | invariant tự động |
| ORM | productivity/identity | query plan/hidden N+1 |
| Stored procedure | gần DB | portability/version coupling |

Set error mode exception, charset/timeout rõ, không giữ transaction trong network/file I/O. Isolation, replica và pooling phụ thuộc driver/deployment.

## Case và verification

Payment ghi intent trong transaction, gọi provider ngoài transaction với idempotency key rồi reconcile. Test deadlock, lock timeout, concurrent update, rollback, duplicate unique key và connection loss.

## Tài liệu gốc

- [PDO](https://www.php.net/manual/en/book.pdo.php)
- [PDO prepared statements](https://www.php.net/manual/en/pdo.prepared-statements.php)
- [PDO transactions](https://www.php.net/manual/en/pdo.transactions.php)

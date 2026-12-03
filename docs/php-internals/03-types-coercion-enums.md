# PHP types, coercion, union/intersection và enum

## Strictness là boundary

`declare(strict_types=1)` ảnh hưởng scalar parameter/return ở file gọi; nó không
biến PHP thành type system hoàn toàn tĩnh. Internal function, input HTTP và data
decoded từ JSON vẫn cần validation/normalization.

```php
declare(strict_types=1);

function total(int $quantity, float $price): float
{
    return $quantity * $price;
}
```

Union type biểu diễn nhiều state hợp lệ; intersection yêu cầu object thỏa nhiều
contract. Dùng union để mô hình hóa boundary, không để che input mơ hồ. Nullable
khác optional/default; `null` có thể là business state.

## Enum và value object

Backed enum hữu ích khi domain state có tập hữu hạn và cần map string/int persistence.
DB constraint vẫn cần vì dữ liệu có thể được ghi bởi migration/raw SQL/ứng dụng khác.
Value object giúp invariant gần dữ liệu nhưng cần cast/serialization rõ.

## Hooks và trade-off

Type declaration cho container/reflection/autoload tốt hơn, nhưng type-hint interface
chưa có nghĩa đã bind. Coercion thuận tiện khi boundary tin cậy; nguy hiểm ở tiền,
ID và boolean từ HTTP (`"0"`, `"false"`, `"1abc"`). Normalize rồi validate trước
domain calculation.

## Verification

Test scalar edge, numeric string, invalid enum, JSON null/missing, return type,
serialization và PHP minor version. Ghi rõ input type trước khi dùng `cast`, không
coi model cast là validation.

## So sánh type ở boundary

| Boundary | Cách xử lý | Lý do |
|---|---|---|
| HTTP/JSON | normalize + validate | dữ liệu ngoài không đáng tin |
| Domain | strict scalar/value object/enum | invariant rõ |
| DB | cast + constraint | authority ở persistence |
| Queue | versioned scalar payload | tương thích deploy |

Enum backed chỉ giới hạn code path; migration/raw SQL vẫn có thể ghi giá trị lạ.
Map enum invalid thành validation/domain error, không để `ValueError` rơi thành 500
mù. Tiền nên dùng integer minor units hoặc value object, không dựa float.

## Case business logic

`status` của order nên là enum/transition policy, không phải `if` rải trong controller.
Enum biểu diễn state vocabulary; transition service kiểm tra `paid -> refunded` hợp lệ,
database constraint/unique bảo vệ cạnh tranh.

## Sample: Money value object và enum transition

```php
enum OrderStatus: string
{
    case Pending = 'pending';
    case Paid = 'paid';
    case Refunded = 'refunded';
}

final readonly class Money
{
    public function __construct(
        public int $minor,
        public string $currency,
    ) {
        if ($minor < 0 || !preg_match('/^[A-Z]{3}$/', $currency)) {
            throw new InvalidArgumentException('Invalid money');
        }
    }
}
```

Enum chỉ biểu diễn vocabulary; transition policy vẫn phải chặn `refunded → paid`.
Money dùng integer minor unit để tránh floating-point surprise; database nên có
check/precision constraint tương ứng.

## Case business: input HTTP và coercion

Chuỗi `'false'` là truthy trong nhiều context; `'1abc'` không nên tự động thành số
hợp lệ. Boundary nên parse explicit boolean/integer, reject trailing data và lưu
canonical value. Model cast giúp hydrate/serialize, không thay validation hoặc DB
constraint.

## Tips/tricks và so sánh

- `match` exhaustive tốt hơn chuỗi if/else cho enum; test case mới khiến compiler/runtime fail rõ.
- Union type mô tả boundary tạm thời; domain core nên converge về một type/value object.
- `readonly` bảo vệ property re-assignment, không làm nested object immutable.
- `mixed`/array shape tiện migration nhưng làm mất contract; dùng DTO khi logic tăng.
- Liên quan: [object model](04-object-model.md), [serialization](09-serialization-security.md).

## Tài liệu gốc

- [PHP type declarations](https://www.php.net/manual/en/language.types.declarations.php)
- [PHP union types](https://www.php.net/manual/en/language.types.unions.php)
- [PHP intersection types](https://www.php.net/manual/en/language.types.intersections.php)
- [PHP enumerations](https://www.php.net/manual/en/language.enumerations.php)

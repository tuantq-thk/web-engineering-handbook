# PHP object model: class, interface, trait và composition

## Bản chất

Class định nghĩa state/behavior; interface định nghĩa capability; trait là code
reuse ngang, không phải subtype; composition giữ dependency bên ngoài object thay
vì kéo inheritance tree dài.

```php
interface Clock { public function now(): DateTimeImmutable; }

final class ExpiryPolicy
{
    public function __construct(private Clock $clock) {}
}
```

`final` bảo vệ invariant và giảm extension surface; inheritance phù hợp is-a thật,
không dùng để chia sẻ vài method. Trait hữu ích cho behavior nhỏ nhưng có thể giấu
dependency và tạo method collision.

## Lifecycle và hooks

Constructor phải tạo object hợp lệ, không nên gọi network/DB nặng. Destructor không
phải reliable shutdown hook trong worker; đóng resource bằng scope/try-finally.
Magic methods (`__get`, `__call`, `__serialize`) làm API mềm hơn nhưng che typo và
dependency; dùng có giới hạn.

## Ưu nhược và verification

Composition dễ test/fake và thay adapter; nhược điểm là wiring nhiều hơn. Test
interface contract, object invariant, clone/serialization, visibility/final behavior
và dependency cycle. Không dùng reflection để bypass encapsulation trong domain.

## So sánh inheritance, trait và composition

| Cách | Ưu điểm | Rủi ro |
|---|---|---|
| Inheritance | polymorphism trực tiếp | coupling/base-class fragile |
| Trait | reuse nhanh | dependency ẩn, collision |
| Composition | boundary rõ, dễ fake | wiring nhiều hơn |
| Interface | contract thay implementation | không chứa invariant tự động |

Business rule nên nằm trong object/use case có invariant rõ; trait không nên chứa
query, global state hoặc side effect khó đoán. `final` là lựa chọn tốt khi subclass
có thể phá invariant hoặc security assumption.

## Case

Thay vì `PremiumOrder extends Order` với nhiều override, giữ `Order` ổn định và
inject `PricingPolicy`. Test policy độc lập, thay policy theo tenant/plan tại composition

## Sample: composition cho business policy

```php
interface DiscountPolicy
{
    public function discountFor(Customer $customer, Money $subtotal): Money;
}

final class Checkout
{
    public function __construct(private DiscountPolicy $discounts) {}

    public function total(Customer $customer, Money $subtotal): Money
    {
        return $subtotal->subtract($this->discounts->discountFor($customer, $subtotal));
    }
}
```

Composition cho phép thay policy theo campaign/tenant mà không subclass `Checkout`.
Dependency được thấy ở constructor, test dùng fake policy, invariant total không âm
được giữ trong Money.

## Case business: trait vs service

Trait `HasAudit` có thể nhanh cho timestamp, nhưng nếu trait tự query user/current
request thì mọi model thừa dependency ẩn. Audit bắt buộc nên là explicit listener/service
hoặc database mechanism; trait chỉ giữ behavior thuần và dependency rõ.

## Tips/tricks

- `final` class/value object khi subclass có thể phá invariant.
- Constructor nên validate state nhưng tránh network/DB để object creation deterministic.
- `__get/__call` tiện adapter nhưng che typo; không dùng cho core domain API.
- Destructor không phải nơi đảm bảo commit/cleanup quan trọng; dùng try/finally hoặc scope.
- Liên quan: [container binding](../laravel-internals/03-container-binding.md), [types](03-types-coercion-enums.md).

## Tài liệu gốc

- [PHP classes and objects](https://www.php.net/manual/en/language.oop5.php)
- [PHP interfaces](https://www.php.net/manual/en/language.oop5.interfaces.php)
- [PHP traits](https://www.php.net/manual/en/language.oop5.traits.php)

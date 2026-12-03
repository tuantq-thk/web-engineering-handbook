# PHP serialization, payload compatibility và security

## Bản chất

Serialization biến state thành bytes/string để queue, cache, session hoặc storage.
Payload là compatibility contract qua deploy: class rename, property change, enum
case, private field và package version có thể làm payload cũ không đọc được.

Không `unserialize()` dữ liệu untrusted. PHP object deserialization có thể kích hoạt
magic methods và gadget chain; dùng JSON/scalar DTO cho boundary ngoài process.

## Hooks và best practice

`__serialize/__unserialize` rõ hơn legacy `__sleep/__wakeup`; `JsonSerializable`
kiểm soát representation nhưng không tự validate input. Queue job nên chứa ID,
version, tenant/operation key cần thiết; worker query state mới và re-check authorization.

Đừng serialize service client, DB connection, closure, secret hoặc graph model lớn.
Nếu cần snapshot, ghi schema/version/checksum và migration adapter.

## Failure matrix

| Failure | Xử lý |
|---|---|
| old payload, new code | backward reader/adapter, test fixture |
| class missing | quarantine, không retry vô hạn |
| secret trong payload | rotate/redact, invalidate payload |
| duplicate delivery | idempotency key/inbox |
| untrusted bytes | JSON/allowlist, không unserialize |

## So sánh format

| Format | Ưu điểm | Rủi ro |
|---|---|---|
| PHP serialize | giữ object graph | unsafe với untrusted, class coupling |
| JSON | portable, inspectable | mất type/object semantics |
| Scalar DTO | explicit/compatibility tốt | mapping thủ công |
| Binary/custom | nhỏ/nhanh | tooling/version complexity |

Queue/session nội bộ vẫn là trust boundary vận hành: payload có thể chứa secret và
được lưu trong broker/log/failed_jobs. Encrypt hoặc redact theo policy; đừng đưa
model graph lớn vì relation state có thể stale và payload khó migrate.

## Case

Đổi namespace job không chỉ là code refactor; old payload còn nằm trong queue. Giữ
alias/adapter hoặc drain/migrate queue có kiểm soát, rồi test deserialize fixture của

## Sample: versioned scalar payload

```php
final readonly class SendInvoicePayload
{
    public function __construct(
        public int $version,
        public string $invoiceId,
        public string $operationId,
    ) {}

    public function toArray(): array
    {
        return ['version' => $this->version, 'invoice_id' => $this->invoiceId, 'operation_id' => $this->operationId];
    }
}
```

Worker đọc version và map adapter tương ứng; không serialize service client/model graph
lớn. Payload cần tenant/actor ID khi authorization/recovery yêu cầu, nhưng worker vẫn
re-check state hiện tại.

## Case business: old queue payload

Đổi namespace hoặc rename property có thể làm unserialize fail sau deploy. Chọn drain
queue, compatibility class/adapter, hoặc migration payload có kiểm soát; failed job cần
quarantine thay vì retry vô hạn.

## Tips/tricks

- Không `unserialize()` bytes từ request/upload/cookie không tin cậy.
- JSON portable hơn nhưng mất PHP type; validate schema/version trước dùng.
- Encrypt payload không giải quyết class compatibility và key rotation.
- Failed_jobs/broker/log cũng là nơi payload có thể lộ secret.

## Verification matrix

| Scenario | Expected oracle |
|---|---|
| old payload | decode bằng adapter/version handler |
| unknown version | quarantine/fail rõ, không retry vô hạn |
| duplicate event | cùng operation không tạo effect thứ hai |
| secret field | không xuất hiện trong broker/log/failed job |
| untrusted bytes | không gọi PHP object deserialization |

Schema payload nên có contract test và fixture lưu cùng source; khi đổi class/property, test deploy rolling chứ không chỉ test code mới từ đầu.

## Tài liệu gốc

- [PHP serialization](https://www.php.net/manual/en/language.oop5.serialization.php)
- [PHP unserialize](https://www.php.net/manual/en/function.unserialize.php)
- [PHP JSON](https://www.php.net/manual/en/book.json.php)

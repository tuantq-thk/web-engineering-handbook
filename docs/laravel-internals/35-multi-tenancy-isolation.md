# Multi-tenancy và data isolation

## Bản chất

Tenant không chỉ là một cột `tenant_id`; đó là security boundary đi qua HTTP,
database, cache, queue, file, search, broadcast, export và log. Mục tiêu là không có
đường bypass duy nhất có thể đọc hoặc ghi dữ liệu tenant khác.

| Mô hình | Ưu điểm | Nhược điểm |
|---|---|---|
| Shared DB/schema + `tenant_id` | Chi phí thấp, migration đơn giản | Rủi ro thiếu scope cao, noisy neighbor |
| Database/schema mỗi tenant | Cách ly tốt hơn, restore riêng | Routing, pool, migration phức tạp |
| Cluster riêng | Blast radius và capacity riêng | Chi phí vận hành và upgrade cao |

## Flow resolve và enforcement

```text
trusted host/route → resolve tenant → authenticate principal
→ verify membership → scoped query → policy → use case/DB constraint
→ partition side effects → serialize allowed representation
```

`tenant_id` trong body/header không phải nguồn sự thật. Route binding chọn resource
nhưng không cấp membership. Global scope là guardrail giảm sơ suất, không thay
policy, composite foreign key hoặc query path trong export/raw SQL.

## Context và lifecycle

Tenant context phải là `scoped`, không phải mutable singleton/static. Middleware đặt
context sau membership check và clear trong `finally`; queue/console/webhook phải
tự resolve lại tenant và truyền ID tường minh.

```php
final class TenantContext
{
    private ?string $id = null;

    public function set(string $id): void { $this->id = $id; }
    public function id(): string
    {
        return $this->id ?? throw new LogicException('Tenant is not initialized.');
    }
    public function clear(): void { $this->id = null; }
}
```

Long-lived worker là nơi dễ leak context nhất. Test hai job liên tiếp thuộc tenant
khác nhau, exception trước khi clear, deferred callback và concurrent task.

## Database và side channel

Mọi bảng tenant cần `tenant_id NOT NULL`; business unique key thường là composite.
Child table nên lưu tenant ID và dùng composite FK để DB chặn parent khác tenant.
Cache key, object path, search filter, broadcast channel và export query đều phải
partition theo tenant; prefix chỉ là namespace, không tự authorize.

## Hooks/API và trade-off

- Middleware: resolve/auth context sớm, nhưng không bảo vệ command/job trực tiếp.
- Global scope: giảm query quên scope, nhưng bị bypass bởi raw SQL/bulk query.
- Policy: quyết định actor-action, nhưng không thay tenant query.
- Scoped binding: giảm IDOR ở route, nhưng cần kiểm tra các endpoint khác.
- Composite constraint: authority mạnh nhất cho quan hệ DB, nhưng không bảo vệ file,
  cache hoặc search.

Best practice là defense-in-depth: resolve + membership + scoped query + policy + DB
constraint + negative tests cho mọi entry point.

## Case và verification matrix

| Path | Negative case | Oracle |
|---|---|---|
| HTTP detail | đổi resource ID sang tenant B | 404/403 theo contract, không leak |
| Create child | gửi `tenant_id=B` | server lấy tenant A, DB constraint pass |
| Queue job | payload tenant A nhưng resource đổi trạng thái | re-resolve, không dùng object cũ |
| Cache/file | đoán key/path tenant B | miss/deny, không trả metadata |
| Export/search | filter bỏ tenant | query/policy vẫn fail closed |

## Deep dive: defense-in-depth và proof

Shared-schema tenancy cần tenant_id NOT NULL, composite unique/index và composite FK để child không trỏ parent tenant khác. Global scope chỉ là guardrail; raw SQL, bulk update, export, search, cache và file path đều là bypass candidates.

Context resolve từ trusted host/route/session sau membership check; không tin body/header. Context scoped và clear trong finally; queue payload chỉ mang tenant ID/version rồi worker re-resolve. Proof phải chạy HTTP, job, command, export, file, cache, search và broadcast.

## Tài liệu gốc

- [Laravel service container](https://laravel.com/docs/13.x/container)
- [Laravel authorization](https://laravel.com/docs/13.x/authorization)
- [Laravel database](https://laravel.com/docs/13.x/database)
- [Laravel queues](https://laravel.com/docs/13.x/queues)

# PHP foundation hỗ trợ Laravel

## Vì sao thuộc Laravel internals?

Container, route binding, config và queue đều dựa trên PHP type system, Composer,
closure, reflection, attributes và serialization. Không hiểu nền PHP thì dễ gán
“Laravel magic” cho behavior vốn là runtime PHP.

## Các nền tảng cần nắm

| PHP surface | Laravel dùng ở đâu |
|---|---|
| Composer autoload/PSR-4 | class discovery, package/provider load |
| type/union/nullable | container resolution, method injection |
| closure capture | route callback, retry, transaction, job callback |
| reflection | constructor/method dependency resolution |
| attributes | metadata cho scope/listener/config tùy version |
| serialization | queued job/event/model payload |
| generators | streaming CSV/query result |

## Closure capture và retry

Closure bọc trong transaction/retry có thể chạy nhiều lần. Không capture mutable
external state rồi tưởng callback exactly-once; giữ callback deterministic và tách
I/O ngoài DB transaction.

## Composer/package boundary

`composer.lock` là bằng chứng dependency/version; `composer.json` chỉ là constraint.
Deploy phải build autoload/artifact cùng version, kiểm tra package discovery và old
serialized job. Không kết luận API tồn tại chỉ vì IDE local có package mới.

## Reflection và type

Container resolve constructor parameter dựa trên type/metadata; primitive cần config
contextual binding. Nullable/default parameter có semantics khác required dependency.
Circular dependency thường là vấn đề thiết kế graph, không phải thiếu `app()`.

## Flow runtime cần phân biệt

Composer resolve class name qua PSR-4; PHP autoload class khi code chạm symbol;
Laravel reflection đọc constructor/method type để container tạo object. Ba bước này
khác nhau: class autoload được chưa có nghĩa container biết primitive nào để inject,
và type-hint interface chưa có nghĩa đã có binding.

```php
final class Importer
{
    public function __construct(private Clock $clock, private string $disk) {}
}
```

`Clock` có thể bind qua container; `$disk` phải có contextual/config binding. Khi
debug, kiểm tra class, binding, lifetime và primitive config tại composition root.

## Serialization

Job/event payload nên scalar/ID/version nhỏ. Model restore có thể re-query state mới;
đừng serialize graph lớn hoặc secret. Test deploy code mới deserialize payload cũ.

## Verification và tips

- Test artifact với autoload mode production và dependency lock đúng release.
- Serialize fixture job/event từ release cũ rồi deserialize bằng code mới; kiểm tra
  payload nhỏ, không chứa secret hoặc object graph không cần thiết.
- Dùng reflection/container introspection cho diagnosis, không biến reflection thành
  dependency của domain code.

## Hooks, ưu nhược và best practice

Composer PSR-4/autoload, type/union/nullable, closure capture, reflection, attributes, serialization và generators là nền cho container, route, queue và streaming. Phân biệt class autoload được với dependency đã bind.

PHP abstraction linh hoạt nhưng primitive/context và serialized object dễ tạo hidden coupling. Payload queue nên scalar/ID/version; tránh capture mutable state; test old payload, production autoload artifact, nullable/default injection và memory khi stream.

## Deep dive: PHP runtime phía sau Laravel

Composer PSR-4 map class tới file; PHP autoload nạp symbol; reflection đọc type/constructor; container mới quyết định binding/lifetime. Interface autoload được chưa có nghĩa đã bind.

Closure capture mutable state không biến callback thành exactly-once. Retry/transaction có thể chạy lại; tránh capture request object, open stream hoặc external state mà không reset. Generator giảm memory nhưng giữ resource lâu.

Job/event serialization là compatibility contract. Ưu tiên scalar ID/version; không serialize secret, service client hoặc graph lớn; test payload release cũ với code release mới và artifact autoload production.

## Tham khảo chuẩn

- [PHP type declarations](https://www.php.net/manual/en/language.types.declarations.php)
- [Composer autoload](https://getcomposer.org/doc/04-schema.md#autoload)
- [Laravel queues](https://laravel.com/docs/13.x/queues)
- [Laravel service container](https://laravel.com/docs/13.x/container)

# Form Request

Form Request gom authorization và validation tại HTTP boundary:

```php
final class UpdateOrderRequest extends FormRequest
{
    public function authorize(): bool
    {
        return $this->user()->can('update', $this->route('order'));
    }

    protected function prepareForValidation(): void
    {
        $this->merge(['reference' => trim((string) $this->reference)]);
    }

    public function rules(): array
    {
        return ['reference' => ['required', 'string', 'max:80']];
    }
}
```

Authorization thất bại trước action; validation không thay policy. Chỉ truyền
`validated()`/`safe()` vào use case, không đưa `$request->all()` vào model.

## Hooks và tips

- `prepareForValidation()` normalize input, không gọi business service.
- `passedValidation()` chỉ dùng cho transformation rõ ràng, có test.
- `exists`/`unique` không thay database constraint vì vẫn có race.
- Test owner, non-owner, tenant khác, unauthenticated và malformed input.
- Error code ổn định nếu frontend/integration phụ thuộc, không parse message tự do.

## Rule API thường gặp

```php
use Illuminate\Validation\Rule;

return [
    'email' => ['bail', 'required', 'email'],
    'role' => ['required', Rule::in(['member', 'manager'])],
    'name' => ['sometimes', 'nullable', 'string'],
    'published_at' => ['exclude_if:status,draft', 'date'],
    'slug' => [
        'required',
        Rule::unique('posts', 'slug')->ignore($this->route('post')),
    ],
];
```

`bail` dừng rule của field khi lỗi; `sometimes` khác `nullable`: một cái bỏ qua
field nếu không có, một cái cho phép giá trị null. `exclude_if` loại field khỏi
validated data, hữu ích để không vô tình mass-assign field không áp dụng.

## Cross-field và post-validation

Dùng `withValidator()`/`after()` cho rule phụ thuộc nhiều field, nhưng giữ business
decision quan trọng ở use case để command từ queue/CLI cũng được bảo vệ. `prepareForValidation`
normalize; validator kiểm tra shape; use case kiểm tra state/permission/concurrency.

## Case: update partial resource

PATCH không nên biến field không gửi thành `null`. Dùng `sometimes`, lấy
`$request->validated()`, rồi update allow-list. Test field bị bỏ qua, field null,
field immutable và request cùng lúc với state transition khác.

## Flow đầy đủ

Request được instantiate → prepareForValidation normalize → authorize quyết định
access → rules chạy → passedValidation nếu hợp lệ → controller nhận validated input.
Nếu authorization fail, rules không phải là lớp permission thay thế.

## Ưu và nhược điểm

Form Request làm HTTP contract rõ và tái sử dụng error response; nhược điểm là rule
domain có thể bị nhốt trong lớp HTTP, khiến queue/CLI bỏ qua. Giữ shape/type ở
Form Request, giữ invariant/state transition ở use case/database.

## Case: unique có race

Rule unique giúp trả lỗi sớm nhưng hai request đồng thời vẫn cùng pass validation.
Unique index là authority; bắt duplicate exception và map về conflict response.
Validation cải thiện UX, constraint bảo vệ correctness.

## Mẹo

- validated() trả dữ liệu allow-list; safe() hữu ích khi lấy subset.
- sometimes khác nullable: một cái nói field có thể vắng, một cái cho phép null.
- exclude_if giúp field không đi vào persistence khi không áp dụng.
- Không gọi network/DB nặng trong prepareForValidation().

## Hooks, ưu nhược và best practice

Hook quan trọng là authorize, prepareForValidation, rules, after, passedValidation, failedAuthorization và failedValidation. Normalize trước rules; dùng validated/safe thay vì all(); authorization dựa trên principal và route-bound model.

Form Request gom HTTP concern tốt nhưng không nên chứa transaction, domain workflow hoặc query nặng. Test authorization matrix, nested allowlist, normalization, file/resource bounds và gọi use case trực tiếp để chứng minh invariant không phụ thuộc controller.

## Deep dive: lifecycle của Form Request

Request được resolve qua container; authorization chạy trước validation hoàn tất. prepareForValidation thay đổi input dùng cho rules; withValidator/after phù hợp cross-field checks. validated/safe là boundary output, không truyền toàn bộ request vào mass assignment.

Form Request gom HTTP concern tốt nhưng không nên chứa transaction, external call hoặc domain workflow. Giữ request mỏng, chuyển command/use case vào application layer. Test unauthenticated, non-owner, tenant khác, nested unknown key, prohibited field, file bounds và direct use-case invocation.

## Tài liệu gốc

- [Laravel validation](https://laravel.com/docs/13.x/validation)
- [Form Request validation](https://laravel.com/docs/13.x/validation#form-request-validation)
- [Laravel authorization](https://laravel.com/docs/13.x/authorization)

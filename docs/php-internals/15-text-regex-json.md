# PHP text, Unicode, regex và JSON

## Bản chất

PHP string là byte sequence; Unicode character và byte length không đồng nhất. strlen đếm byte, mb_strlen cần encoding; regex với u flag có Unicode semantics tương ứng. JSON có null, missing, number precision và malformed input riêng.

```php
$payload = json_decode($body, true, 512, JSON_THROW_ON_ERROR);
$title = trim($payload['title'] ?? '');
if (mb_strlen($title, 'UTF-8') > 120) {
    throw new InvalidArgumentException('Title is too long');
}
```

JSON_THROW_ON_ERROR tốt hơn trả null mơ hồ; vẫn phải validate shape/type sau decode. Không dùng regex để parse HTML/JSON hoặc validate email hoàn hảo.

## So sánh và security

| Task | Primitive | Lưu ý |
|---|---|---|
| byte limit | strlen/stream bytes | upload/network cap |
| user-visible length | mb_strlen | encoding phải rõ |
| pattern | preg_match | anchors, u, backtracking |
| structured data | json_decode | depth/number/error policy |

Regex user-supplied có thể gây ReDoS; giới hạn length/pattern và có engine policy. JSON input cần cap body/depth, reject unknown keys khi contract yêu cầu, không tin number làm tiền exact.

## Case business

Search normalization cần xác định case-folding, accent, locale và preserve original. Đừng mutate canonical customer name chỉ vì search normalization; lưu projection riêng.

## Tips và verification

- Test emoji, combining mark, invalid UTF-8, newline, null/missing và deep nesting.
- Encode output đúng boundary; tránh double-encode JSON/HTML.
- So sánh signature bằng hash_equals.

## Tài liệu gốc

- [PHP strings](https://www.php.net/manual/en/language.types.string.php)
- [Multibyte string](https://www.php.net/manual/en/book.mbstring.php)
- [PCRE](https://www.php.net/manual/en/book.pcre.php)
- [JSON](https://www.php.net/manual/en/book.json.php)

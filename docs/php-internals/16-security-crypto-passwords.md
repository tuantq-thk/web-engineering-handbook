# PHP cryptography, password và secrets

## Bản chất

Hash một chiều để verify password/integrity; encryption để khôi phục plaintext; HMAC để integrity + shared secret; random cryptographic để token/nonce. Không thay thế lẫn nhau.

```php
$hash = password_hash($password, PASSWORD_DEFAULT);
if (!password_verify($input, $hash)) {
    throw new RuntimeException('Invalid credentials');
}
if (password_needs_rehash($hash, PASSWORD_DEFAULT)) {
    $hash = password_hash($input, PASSWORD_DEFAULT);
}
```

## So sánh

| Nhu cầu | Dùng | Không dùng |
|---|---|---|
| password | password_hash/verify | MD5/SHA1/custom salt |
| random token | random_bytes/random_int | rand/timestamp |
| integrity | HMAC/hash_hmac | plain hash không secret |
| encrypted data | AEAD/libsodium | tự chế crypto |
| secret equality | hash_equals | so sánh timing-sensitive bằng == |

Key rotation, key ID, nonce uniqueness, redaction và recovery là business design. Encryption không giải quyết authorization; người có key vẫn decrypt được.

## Case business

Webhook verify raw bytes trước parse; password reset token random, expiry, one-time consume và revoke semantics rõ. Idempotency key nên lưu hash/metadata, không lưu raw secret nếu không cần replay.

## Tips và verification

- Dùng CSPRNG, secret manager/env injection, không commit key hoặc log token.
- Test wrong key, expired token, replay, rotation overlap và timing-safe comparison.
- Ghi algorithm/key ID/version; đừng chỉ ghi encrypted=true.

## Tài liệu gốc

- [Password hashing](https://www.php.net/manual/en/book.password.php)
- [Randomness](https://www.php.net/manual/en/book.random.php)
- [Hash functions](https://www.php.net/manual/en/book.hash.php)
- [Sodium](https://www.php.net/manual/en/book.sodium.php)

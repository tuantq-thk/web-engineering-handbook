# Composer dependency và autoload

## Bản chất

`composer.json` là constraint; `composer.lock` là dependency graph đã resolve.
PSR-4 map namespace tới directory; classmap/files và package discovery có behavior
khác nhau. Autoload thành công không có nghĩa service container đã bind interface.

```text
composer install --no-dev
→ install locked packages → generate vendor/autoload.php
→ PHP autoload class khi symbol được dùng → framework discovery/provider
```

## Hooks và best practice

`autoload`, `autoload-dev`, `files`, `classmap`, `exclude-from-classmap` là các seam;
package script/plugin có thể chạy code trong install nên phải review trust boundary.
Production build dùng lock, không resolve lại ngoài chủ ý; build artifact cùng PHP
extensions/version, `dump-autoload --classmap-authoritative` nếu phù hợp.

Ưu điểm Composer là reproducibility và dependency graph; nhược điểm là transitive
upgrade, abandoned package, autoload conflict và old serialized payload. Không copy
API từ IDE/package mới nếu lock production chưa có.

## Verification

Clean install, lock diff review, PHP platform check, autoload authoritative, package
discovery, config/cache compile và old job payload là minimum release checks.

## Dependency resolution và release logic

`composer update` thay lock graph; `composer install` tái tạo đúng lock graph. Review
lock diff như code: package nào đổi, transitive nào đổi, PHP extension/platform nào
bị yêu cầu, license/security advisory nào liên quan.

PSR-4 phù hợp source tree; classmap phù hợp generated/legacy class; `files` autoload
có side effect sớm và nên rất hạn chế. Package scripts/plugins là executable supply
chain, cần pin/trust và build isolation.

## Case

Local IDE thấy method mới nhưng production artifact dùng lock cũ. CI phải build từ
clean checkout, `composer install --no-dev`, validate platform, generate autoload và
smoke provider/package discovery trước deploy.

## Sample: package contract

```json
{
  "autoload": {
    "psr-4": { "App\\\\": "app/" }
  },
  "autoload-dev": {
    "psr-4": { "Tests\\\\": "tests/" }
  },
  "require": {
    "php": ">=8.3"
  }
}
```

PSR-4 chỉ map class → file; nó không đăng ký container binding, route hay provider.
Framework/package discovery là bước sau autoload và có cache/boot semantics riêng.

## Case business: rolling deploy

Release N+1 có package mới nhưng worker cũ vẫn đọc payload/job class cũ. Giữ backward
reader hoặc drain queue trước khi remove class; `composer.lock` và artifact SHA phải
được ghi trong deploy evidence.

## Tips/tricks

- Review lock diff, platform PHP/extensions và transitive package khi update.
- `autoload.files` có side effect sớm; tránh đặt DB/config runtime logic ở đó.
- Plugin/script Composer là supply-chain execution; pin/trust và build isolation.
- Clean install là test bắt buộc; local vendor cũ không phải proof.

## Verification matrix

| Check | Bằng chứng |
|---|---|
| lock reproducibility | clean install + identical lock hash |
| autoload | classmap/PSR-4 smoke |
| platform | PHP/extensions check |
| package discovery | provider/route/config boot |
| rollback | previous artifact + old payload |

Một package upgrade hoàn chỉnh phải test cả fresh install và existing app upgrade; chỉ chạy unit trên package không phát hiện config/cache/migration incompatibility.

## Tài liệu gốc

- [Composer schema](https://getcomposer.org/doc/04-schema.md)
- [Composer install](https://getcomposer.org/doc/03-cli.md#install)
- [Composer autoloading](https://getcomposer.org/doc/04-schema.md#autoload)

# Application bootstrap, local tooling và frontend adapters

## Composition root

`bootstrap/app.php`, providers, middleware aliases/groups, starter kit, Fortify,
Vite, Inertia/Livewire và cache artifact tạo application composition root. Skeleton
không phải domain contract; phải inventory app thật trước khi thêm convention.

```text
bootstrap → provider.register → provider.boot
→ middleware/router → controller/use case
→ frontend adapter/assets → response
```

Không đọc request/user/tenant state trong provider. Singleton chỉ hợp stateless shared
service; request-scoped mutable data phải là scoped hoặc được tạo trong boundary.

## Tool boundary

| Tool | Chứng minh | Không chứng minh |
|---|---|---|
| Sail | local service topology | production orchestration |
| Tinker | query/fixture exploration | auth workflow nếu gọi bypass |
| Pint | formatting/style | type/business correctness |
| Dusk | browser journey | mọi API branch/driver semantics |
| Testbench | package wiring | toàn bộ Laravel/PHP matrix |
| Envoy | remote task exit/ordering | rollback an toàn nếu task không idempotent |

Feedback ladder nên là unit → feature → integration/driver → browser/smoke. Mỗi tầng
thêm một boundary, không dùng nhiều tool để lặp cùng một claim.

## Frontend adapters

Blade, Inertia và Livewire có state/round-trip khác nhau nhưng server vẫn sở hữu
authorization, validation và resource contract. Asset manifest/CSP/nonce là deploy
boundary; browser cache và optimistic UI không phải source of truth.

## Hooks, ưu nhược và best practice

Kiểm tra provider order, middleware priority/alias, route inventory, cache compile,
health route và worker bootstrap. Tooling local tăng feedback speed nhưng topology
lệch production có thể tạo pass giả; ghi PHP extension, driver, image, seed và exit
code trong evidence.

## Verification

Chạy clean bootstrap với config/route/view cache, feature test cùng acceptance case,
browser test với fixture reset và smoke test artifact. Assert app boot, no request
state leak, auth middleware đúng route, asset build đúng manifest và command lỗi trả
exit code khác 0.

## Deep dive: composition root và proof boundary

Provider register/boot, middleware alias/priority, starter-kit routes, auth UI, Vite manifest và frontend adapter là composition inputs. Cache artifact phải build từ đúng release/config; health route không lộ secret.

Sail/Tinker/Pint/Dusk/Testbench/Envoy chỉ chứng minh boundary riêng. Tinker có thể bypass auth; Dusk phụ thuộc fixture/browser; Testbench không thay package matrix; Envoy cần exit code/idempotency/rollback. Frontend adapter không sở hữu authorization/domain invariant.

## API card và case production

Composition root có thể cấu hình routing/middleware/provider, nhưng tên API phụ thuộc Laravel version; phải inventory `bootstrap/app.php`, providers, middleware groups/priority và route cache trước khi copy.

Case frontend: server policy/validation/resource contract → Inertia/Livewire/Blade adapter → Vite manifest/CSP → browser. Optimistic UI chỉ là hint; mutation vẫn re-authorize và trả authoritative state.

Verification: boot với config/route/view cache, health route không lộ secret, route inventory không mất auth middleware, Dusk fixture reset, asset hash đúng release và tool thất bại trả non-zero exit code.

## Tài liệu gốc

- [Laravel lifecycle](https://laravel.com/docs/13.x/lifecycle)
- [Laravel service providers](https://laravel.com/docs/13.x/providers)
- [Laravel Sail](https://laravel.com/docs/13.x/sail)
- [Laravel Pint](https://laravel.com/docs/13.x/pint)
- [Laravel Dusk](https://laravel.com/docs/13.x/dusk)
- [Laravel Vite](https://laravel.com/docs/13.x/vite)

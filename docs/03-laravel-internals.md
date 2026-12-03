# 🟠 Laravel internals

## Request lifecycle

```text
public/index.php → bootstrap → providers → middleware → router → action → response
```

## Cần giải thích được

- Service container và binding.
- `register()` khác `boot()`.
- Middleware pipeline.
- Route model binding.
- Form Request authorization.
- Eloquent eager loading và N+1.
- Event/listener và queued listener.
- Job retry, timeout, failed job.
- Config/cache route/view.

## Câu hỏi mẫu

> Vì sao không gọi `env()` trực tiếp trong business code?

Vì production thường dùng config cache; application nên đọc configuration đã được load, không phụ thuộc trực tiếp vào trạng thái `.env` tại runtime.


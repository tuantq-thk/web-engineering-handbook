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

## Một request đi qua đâu?

1. PHP-FPM chuyển request vào `public/index.php`.
2. Container bootstrap và providers đăng ký binding.
3. Middleware xử lý auth, CSRF, rate limit và các boundary chung.
4. Router chọn action và thực hiện route model binding.
5. Form Request authorize rồi validate input.
6. Use case thay đổi domain state; transaction bao quanh write cần atomic.
7. Response được serialize; queued side effect phải có boundary rõ ràng.

`register()` nên đăng ký binding; `boot()` dùng cho việc cần provider khác đã sẵn
sàng. Không đặt business side effect trong provider boot vì startup và test trở nên
khó đoán.

## Bẫy production

- `Model::all()` trong endpoint list làm memory tăng theo dữ liệu.
- eager loading sai quan hệ vẫn tạo N+1; phải kiểm tra query count.
- queued listener có thể chạy trước commit nếu transaction boundary sai.
- config/route cache làm thay đổi deploy; artifact cần được kiểm tra như code.

Khi trả lời interview, đưa ra bằng chứng: query log cho N+1, feature test cho
authorization, integration test cho transaction/queue và metric cho latency.


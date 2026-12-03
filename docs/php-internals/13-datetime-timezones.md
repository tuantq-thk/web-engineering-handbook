# PHP DateTime, timezone và business time

## Bản chất

Phân biệt instant (thời điểm tuyệt đối), local date/time (giờ hiển thị) và business calendar (ngày làm việc, DST, holiday). DateTimeImmutable tránh mutate object đang chia sẻ.

```php
$local = new DateTimeImmutable('2026-12-03 09:00:00', new DateTimeZone('Asia/Ho_Chi_Minh'));
$utc = $local->setTimezone(new DateTimeZone('UTC'));
$next = $local->modify('+1 hour');
```

setTimezone đổi cách hiển thị cùng instant; modify tạo object mới theo calendar semantics. Lưu UTC/instant cho event; lưu timezone/business date riêng khi nghiệp vụ cần lịch local.

## So sánh và hooks

| Cách | Hợp với | Bẫy |
|---|---|---|
| UTC instant | payment/event/audit | không đủ để hiển thị local date |
| Local datetime + timezone | lịch người dùng | DST/ambiguous time |
| Date-only | birthday/closing date | không được cộng giờ như instant |
| DateTimeImmutable | domain calculation | cần map DB/serialization |

Dùng createFromFormat với timezone rõ, kiểm tra getLastErrors, không parse ngày client bằng timezone server ngầm. Inject Clock để test thay vì gọi now rải trong domain.

## Case business

Invoice due “23:59 tenant local” phải resolve theo timezone tenant tại thời điểm tạo, chuyển thành instant để scheduler xử lý. Không tính bằng +24 hours mù qua DST.

## Tips và verification

- Test DST gap/fold, leap day, month-end, UTC/local conversion và frozen clock.
- So sánh instant bằng DateTimeImmutable/timestamp, không so formatted string.
- Serialize ISO-8601 có offset/version.
- Liên quan: scheduler, queue deadline, database timestamp và API contract.

## Tài liệu gốc

- [DateTimeImmutable](https://www.php.net/manual/en/class.datetimeimmutable.php)
- [Date and time formats](https://www.php.net/manual/en/datetime.formats.php)
- [DateTimeZone](https://www.php.net/manual/en/class.datetimezone.php)

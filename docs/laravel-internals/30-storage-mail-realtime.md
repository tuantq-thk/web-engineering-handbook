# Filesystem, mail, notifications và realtime

## Filesystem là trust boundary

Upload không phải chỉ là `store()`. Validate content/type/size, quarantine scan,
server-generated path, private disk và short-lived URL. Metadata DB và bytes object
storage có thể lệch nên cần state `pending/approved/deleted` và cleanup retry.

```php
$path = $request->file('document')->store('private', 's3');
$url = Storage::disk('s3')->temporaryUrl($path, now()->addMinutes(5));
```

Không tin extension/MIME client; không public file trước policy. Copy/move giữa
disks là operation ngoài DB, cần retry/checksum và orphan cleanup.

## Mail/notification delivery

Mail/provider là side effect sau commit. Ghi intent/outbox hoặc queue delivery,
phân loại 4xx/5xx, template version, PII redaction và delivery status. Provider
accepted chưa chắc delivered.

## Flow và failure boundary

Filesystem có boundary bytes/object store; mail có boundary provider acceptance;
broadcast có boundary socket delivery. Không dùng một trạng thái `sent=true` cho cả
ba. Mô hình tối thiểu nên tách `intent`, `accepted`, `delivered` và `failed` theo
khả năng mà provider thật sự xác nhận.

```php
Mail::to($user)->queue(new InvoiceReady($invoiceId));
BroadcastInvoiceReady::dispatch($invoiceId)->afterCommit();
```

Queue chỉ đảm bảo delivery attempt theo queue contract; nó không chứng minh email
đã vào inbox hay client realtime đã nhận event.

## Realtime

Broadcast là hint, không phải source of truth. Private/presence channel cần auth;
client reconnect có thể mất event, nhận duplicate hoặc sai thứ tự. Event nên mang
aggregate id/version để client re-fetch khi gap.

## Case: approved document

Upload vào private quarantine → scan/validate → DB commit approved → signed URL;
revoke xóa permission trước, object cleanup async. Nếu storage down, user thấy
pending/retryable chứ không thấy URL giả.

## Verification và tips

- Test private/public disk, path traversal, file quá lớn, object thiếu và cleanup
  retry; assert bytes không lộ trước authorization.
- Mail test kiểm tra recipient/subject/template và queue assertion; provider sandbox
  kiểm tra acceptance/failure thật. Không coi `Mail::fake()` là delivery proof.
- Realtime test channel authorization, reconnect, duplicate/out-of-order event và
  client re-fetch theo aggregate version.

## Hooks, ưu nhược và best practice

Filesystem hook là disk/visibility/temporary URL/stream; mail là queued mailable/provider response; notification là channel routing; realtime là private/presence authorization, broadcast và reconnect.

Mỗi transport có delivery semantics khác nhau. Quarantine upload, server-generated path, checksum/cleanup; queue mail sau commit; broadcast aggregate version để client re-fetch; test provider acceptance khác delivered và object orphan.

## Deep dive: delivery semantics

Filesystem có metadata DB và object bytes; mail provider thường chỉ xác nhận accepted; broadcast chỉ xác nhận publish/socket attempt. State nên tách intent, accepted, delivered, failed và unknown tùy provider contract.

Upload pipeline: validate size/content → server-generated path → private quarantine → scan → DB state transition → short-lived URL. DB commit không rollback object store; cleanup cần idempotent orphan scan.

Mail/notification queue sau commit, template version rõ, recipient allowlist và PII redaction. Realtime event mang aggregate ID/version; reconnect phải re-fetch authoritative state vì event có thể mất, trùng hoặc đảo thứ tự.

## Deep dive: bytes, delivery và reconnect

Storage upload phải tách filename client, object key server-generated, MIME khai báo và content scan. Private disk + temporary URL giảm exposure nhưng URL là bearer credential trong TTL; revoke cần chặn cấp URL mới và cleanup.

Mail/notification có recipient/template/queue/provider response; broadcast có channel authorization/reconnect/gap recovery. Accepted không đồng nghĩa delivered. Test orphan object, path traversal, oversized file, provider 4xx/5xx, duplicate notification và event version gap.

## Tham khảo chuẩn

- [Laravel filesystem](https://laravel.com/docs/13.x/filesystem)
- [Laravel mail](https://laravel.com/docs/13.x/mail)
- [Laravel notifications](https://laravel.com/docs/13.x/notifications)
- [Laravel broadcasting](https://laravel.com/docs/13.x/broadcasting)

# 🎬 Project case: File upload & media processing pipeline

Case này luyện upload an toàn, object storage, asynchronous processing, progress
và lifecycle chi phí. “Upload xong” không đồng nghĩa “asset đã usable”.

## 1. Contract và state machine

```text
initiated → uploading → uploaded → scanning → processing
                                      ├→ ready
                                      └→ rejected/failed
```

Client upload trực tiếp qua signed URL hoặc multipart session. Server chỉ coi file
đã `uploaded` sau khi verify object key, size, checksum và ownership. Worker scan,
probe metadata, transcode/thumbnail rồi phát `asset.ready`.

## 2. Model và API

```text
assets, asset_parts, processing_jobs, derived_assets, access_grants
```

| Model | Vai trò |
|---|---|
| `assets` | logical file, tenant/owner, checksum, lifecycle và retention |
| `asset_parts` | multipart progress, etag và retry state |
| `processing_jobs` | operation/version/attempt, không chạy trùng |
| `derived_assets` | thumbnail, HLS segment, transcript từ immutable input |

```text
POST /assets/uploads
POST /assets/{asset}/complete
GET  /assets/{asset}/status
GET  /assets/{asset}/download-url
```

## 3. Security và Laravel boundary

Signed URL scope theo asset, method, content length, expiry và object prefix; không
để client tự chọn bucket/path. Form Request validate metadata; Policy kiểm tra
owner/tenant; download URL re-check quyền và không expose storage credential.

`complete` dùng unique `(asset_id, operation_version)` và outbox sau commit. Job
ghi output vào temporary key, verify checksum/duration rồi atomic promote sang
derived key. Retry cũ không được ghi đè output ready.

## 4. Failure, scaling và cost

- client mất mạng: multipart resume, không tạo session mới mù;
- scanner down: asset pending, không serve file chưa scan;
- transcode timeout: retry bounded hoặc DLQ, input immutable;
- video bomb: giới hạn duration, bitrate, decoded pixels và worker resource;
- xóa asset: retention/legal hold, revoke URL, stop job, dọn derived objects.

Tách queue theo loại/cost, giới hạn concurrency theo CPU/GPU và quota tenant.
Lifecycle policy chuyển file ít truy cập sang storage rẻ; tính cả egress và orphan
object, không chỉ queue latency.

## 5. Test oracle, monitoring và trade-off

Test signed URL scope, MIME spoof, path traversal, checksum mismatch, duplicate
complete, retry sau promote, scan rejection, partial multipart và tenant isolation.
Đo upload completion, scan/processing p95, ready SLA, failed ratio, orphan bytes,
egress cost và DLQ age.

Synchronous processing đơn giản nhưng timeout; asynchronous chịu file lớn nhưng
phức tạp. CDN giảm latency nhưng khó revoke; TTL URL ngắn và origin authorization
là trade-off phải nói rõ.

## Câu hỏi interview

- Vì sao không upload file qua PHP worker?
- Job tạo thumbnail xong nhưng chết trước khi mark ready thì sao?
- Làm sao ngăn user đoán object key hoặc dùng URL asset khác?
- Khi nào reject ngay thay vì đưa file vào quarantine?

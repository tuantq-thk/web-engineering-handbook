# System design: upload và xử lý video

## 1. Functional requirements, scope và NFR

### Functional scope

User upload video lớn, resumable/multipart, scan/validate, transcode nhiều resolution, thumbnail, status và playback. File bytes không đi qua app server; app giữ metadata/job state.

### NFR và estimation

| Thông số | Giả định | Ý nghĩa |
|---|---:|---|
| Upload volume | 10k video/day | Số pipeline cần khởi tạo |
| Average file size | 1GB | Object storage growth khoảng 10TB raw/ngày trước variant/replica |
| Upload mode | multipart/resumable | Có thể retry part, không upload lại toàn file |
| Processing | async | Request complete chỉ ghi intent, không chờ encoder |
| Original | private | Chỉ variant/manifest đã authorize mới được playback |

### Tính nhanh

- `10k video/day`: số upload cần scan/transcode mỗi ngày.
- `1GB/video`: average giả định; nên hỏi thêm p95/max.
- `10k × 1GB = 10TB/day`: raw ingress/object storage trước variant/replica.
- `10TB × retention_days`: raw retention; nhân thêm variant, thumbnail, backup và CDN origin.

Đây là worst-case theo giả định; không chốt storage budget trước khi biết retention và số variant.

## 2. Data model

```text
videos(id, owner_id, status, object_key, size, checksum, duration, version)
video_variants(id, video_id, codec, resolution, object_key, status)
upload_parts(video_id, part_no, etag UNIQUE)
processing_jobs(id, video_id, stage, attempt, status, error)
```

### Vai trò từng model/object

| Model/object | Dùng để làm gì | Lưu ý |
|---|---|---|
| `videos` | Metadata và public lifecycle | chỉ `ready` sau khi manifest required đã publish |
| `video_variants` | Codec/resolution/format riêng | unique `(video_id, version, profile)` |
| `upload_parts` | Multipart completion và ETag | verify part number/ETag khi complete |
| `processing_jobs` | Stage, attempt, error và checkpoint | claim theo video/stage/version |
| Object storage | Bytes lớn, quarantine và playback assets | private-by-default; key tenant/video/version |

## 3. API/flow

```text
POST /videos/uploads → create intent + presigned multipart URLs
POST /videos/{id}/complete → verify parts/checksum, enqueue scan
GET /videos/{id} → status/progress
GET /videos/{id}/playback → authorize + signed manifest
```

Flow: authorize/quota → upload private quarantine → complete/checksum → malware/content validation → probe metadata → transcode fan-out → package HLS/DASH → publish manifest atomically.

```mermaid
flowchart LR
    U[Client] --> A[Laravel create upload intent]
    A --> S[(Private object storage)]
    U -->|multipart parts| S
    U --> C[Complete upload]
    C --> Q[Queue scan job]
    Q --> V{Safe + valid?}
    V -->|no| X[Rejected]
    V -->|yes| T[Transcode fan-out]
    T --> M[Package manifest]
    M --> P[Publish ready atomically]
    P --> CDN[CDN / signed playback]
```

## 4. Failure/concurrency

Multipart retry idempotent by upload ID/part number; orphan multipart cleanup; duplicate processing guarded by unique `(video_id, stage, version)`; worker crash resumes checkpoint; partial variants remain unpublished until manifest complete.

## 5. Security/scaling

Presigned URL short TTL/scope, content-length cap, MIME sniff, malware scan, SSRF-safe metadata, private object, signed playback URL. Transcoding CPU queue autoscale by backlog/age; object storage/CDN serves playback.

## 6. Code skeleton

```php
$video = Video::create(['status' => 'uploading', 'object_key' => $key]);
$url = Storage::disk('s3')->temporaryUploadUrl($key, now()->addMinutes(15));
VideoUploadCompleted::dispatch($video->id)->afterCommit();
```

## 7. Testing

Test part retry/order, checksum mismatch, disconnect, malicious file, quota, duplicate job, encoder failure, revoke during playback và orphan multipart cleanup.

## 8. Monitoring

Theo dõi upload completion, orphan bytes, scan latency, queue age, transcode duration/cost, variant failure, manifest publish delay và CDN errors.

## 9. Trade-offs

Direct-to-object-storage thêm client complexity nhưng tránh app bottleneck. Giữ original lâu giúp reprocess nhưng tăng storage/cost; publish từng variant sớm giảm time-to-first-play nhưng phức tạp manifest consistency.

## 10. Interview walkthrough và state machine

```text
uploading → uploaded → scanning → processing → ready
                         └→ rejected/failed
```

`complete` chỉ xác nhận object đủ part và checksum:

- Không đồng nghĩa video đã an toàn để publish.
- Scan/probe phải chạy trước publish.
- Manifest tạo ở key/version mới.
- Chỉ đổi `videos.status=ready` sau khi required variant tồn tại.
- Client polling/webhook; không giữ HTTP request trong lúc encoder chạy.

```php
public function complete(CompleteUpload $command): Video
{
    return DB::transaction(function () use ($command) {
        $video = Video::query()->lockForUpdate()->findOrFail($command->videoId);
        $this->storage->assertMultipartComplete($video->object_key, $command->parts);
        $video->markUploaded($command->checksum);
        ProcessVideo::dispatch($video->id, $video->version)->afterCommit();
        return $video;
    });
}
```

## 11. Failure matrix và test oracle

### Test oracle

- Part retry/order: complete chỉ thành công khi part, ETag và checksum hợp lệ.
- Encoder crash: retry cùng stage/version, không tạo variant duplicate.
- Scan reject: original vẫn private và manifest không được publish.
- Quota race: không vượt quota khi hai upload complete đồng thời.
- Revoke: signed playback mới bị chặn theo policy.

Worker phải claim `(video_id, stage, version)` duy nhất; retry stage không được publish variant cũ.

## 12. Monitoring chi tiết

Theo dõi upload completion rate, bytes orphan, scan latency, processing backlog age, processing cost/video, variant failure, manifest publish delay và CDN 4xx/5xx. Cảnh báo theo backlog age và tỷ lệ reject bất thường, không log raw video hoặc token upload.

## Laravel implementation

Lưu ý Laravel:

- `Storage::temporaryUploadUrl()`/presigned URL chỉ là capability ngắn hạn.
- Laravel app không nhận bytes video trên request.
- Job khai báo `$tries`, `$backoff`, `$timeout` và `failed()`.
- Stage idempotent theo `video_id + version`.

```php
final class TranscodeVideo implements ShouldQueue
{
    public int $tries = 4;
    public array $backoff = [10, 60, 300];
    public int $timeout = 900;

    public function handle(VideoPipeline $pipeline): void
    {
        $pipeline->runStage($this->videoId, $this->version);
    }
}
```

Validate size/content type ở cả Laravel request và object metadata; MIME do client gửi không phải bằng chứng an toàn. Test `Storage::fake()` cho authorization/cleanup, còn multipart/checksum/encoder cần integration contract hoặc fixture nhỏ riêng.

## 13. Hardcore production cases

| Tình huống | Cách xử lý |
|---|---|
| Upload burst làm scan queue đầy | Admission quota, queue priority, reject sớm theo tenant/file size |
| Multipart bỏ dở hàng triệu part | Lifecycle cleanup theo upload ID, metric orphan bytes |
| MIME giả/zip bomb | Sniff/probe trong sandbox, giới hạn decompression/CPU, quarantine |
| Encoder chạy quá lâu | Timeout/lease/checkpoint; tránh worker thứ hai chạy chồng |
| Một variant lỗi | Giữ video chưa ready hoặc policy publish rõ; không publish manifest thiếu required |
| Revoke giữa playback | Signed URL ngắn, authorize manifest/object; chấp nhận URL đã phát không revoke tuyệt đối |

Laravel job chỉ lưu `video_id`, `stage`, `version`; không serialize UploadedFile/model graph lớn. Worker phải idempotent trước encoder và update `ready` atomically sau manifest.

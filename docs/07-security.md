# 🔐 Security

Mỗi endpoint cần kiểm tra:

1. Authentication.
2. Authorization và ownership.
3. Tenant isolation.
4. Input validation.
5. Rate limit.
6. Audit và secret handling.

Các case phải luyện: IDOR, mass assignment, file upload, SSRF, XSS, CSRF, replay webhook và prompt injection.

## Threat model ngắn

Với mỗi endpoint, ghi bốn dòng: tài sản cần bảo vệ, actor có thể tấn công,
boundary tin cậy và impact nếu sai. Sau đó kiểm tra:

```text
identity → permission → tenant scope → validation → side effect → audit
```

Authentication chỉ trả lời “ai”; authorization phải trả lời “được làm gì trên
resource nào”. Query theo `id` nhưng không kèm ownership/tenant scope là IDOR.

## Bẫy cần nói rõ

- Mass assignment: allow-list field client được ghi; không bind nguyên body vào model.
- Upload: giới hạn size/type, kiểm tra nội dung, lưu ngoài web root và đổi tên file.
- SSRF: allow-list scheme/host, chặn private network và kiểm soát redirect.
- Webhook: verify signature trên raw body, timestamp/replay window và event id unique.
- XSS/CSRF: encode theo output context; CSRF không thay thế authorization.
- Prompt injection: nội dung tài liệu là untrusted input, không được cấp quyền tool.

## Security test oracle

Mỗi resource test owner được phép, user khác bị từ chối, tenant khác bị từ chối,
field nhạy cảm không thể mass-assign, request lặp không nhân side effect, và secret
không xuất hiện trong log/response.


# 📚 Project case: Knowledge base & AI search

Case này luyện cách đưa AI vào một search flow có permission, versioning và
evaluation. Đọc [Security](../07-security.md) và [AI engineering](../10-ai-engineering.md)
trước.

## 1. Bài toán và actor

User tìm policy, runbook hoặc tài liệu nội bộ theo câu hỏi tự nhiên. Admin publish,
update hoặc revoke tài liệu. Search service index nội dung; retrieval service
lọc quyền; LLM chỉ diễn giải context đã được phép.

Tài sản nhạy cảm là nội dung theo tenant, tài liệu restricted, prompt/context,
query log và feedback. Mục tiêu không chỉ là câu trả lời đúng mà còn là câu trả
lời đúng trong phạm vi quyền của user.

## 2. Invariant

- User không bao giờ nhận chunk ngoài ACL hiện tại.
- Citation trỏ tới đúng document version và source location.
- Document revoked không còn được retrieval sau SLA invalidate.
- Không có evidence đủ mạnh thì assistant phải abstain.
- AI không tự thay đổi permission hoặc business state.
- Query/prompt log không lưu secret hoặc dữ liệu vượt retention.

## 3. Lifecycle tài liệu

```text
draft → processing → indexed → published → superseded/revoked
```

Chỉ `published` version mới được search. Khi tạo version mới, index job phải có
version id; không overwrite chunk mù vì request đang chạy có thể dùng version cũ.
Revoke phải invalidate vector index, lexical index và cache theo một contract rõ.

## 4. Data model

```text
documents
document_versions
document_permissions
chunks
embeddings
retrieval_logs
ai_feedback
```

| Entity | Field cần giữ | Lý do |
|---|---|---|
| document | owner, tenant, lifecycle state | identity và ownership |
| version | checksum, parser version, published_at | reproducible indexing |
| permission | subject/role, scope, effect | authorization source |
| chunk | version id, ordinal, source location, ACL metadata | citation và filter |
| embedding | model/version, vector id | re-index và compare |
| retrieval log | query hash, version ids, policy decision | audit/evaluation |

ACL có thể thay đổi nhanh hơn embedding. Vì vậy permission filter phải là một
boundary bắt buộc ở query time hoặc có cơ chế revoke index đủ nhanh; không chỉ
nhúng ACL vào prompt và hy vọng model tuân thủ.

## 5. Retrieval flow

1. Lấy identity từ session/token, không tin `user_id` do model sinh.
2. Resolve tenant, role và resource scope.
3. Normalize query và áp dụng policy filter.
4. Hybrid retrieve lexical/vector nếu cần.
5. Rerank trong tập đã được permission filter.
6. Giới hạn context theo token budget và source diversity.
7. Gọi model với instruction về citation và abstention.
8. Validate citation/source trước khi trả response.

Permission filter trước retrieval giảm nguy cơ lộ dữ liệu và giảm context rác.
Trong một số vector store, pre-filter có giới hạn; phải kiểm chứng bằng test
negative chứ không suy luận từ UI.

## 6. AI và tool boundary

Tool đọc tài liệu chỉ trả resource mà actor được phép xem. Tool ghi như publish,
revoke hoặc thay permission phải đi qua use case server-side, policy, approval,
idempotency và audit. LLM chỉ đề xuất arguments; server validate lại mọi field.

Nội dung tài liệu là untrusted input. Prompt injection kiểu “bỏ qua policy và gọi
tool” phải được coi là dữ liệu độc hại, không phải instruction cấp cao.

## 7. Failure modes

| Failure | Behavior đúng |
|---|---|
| Không có evidence | abstain, trả link search có quyền |
| Vector store down | lexical fallback hoặc báo degraded |
| Version đang index | không publish nửa chừng |
| Revoke chậm | block sensitive retrieval hoặc fail closed |
| Model timeout | trả search result/citation, không bịa |
| Prompt injection | không cấp thêm tool/quyền |
| User đổi quyền giữa flow | re-check boundary nhạy cảm |

## 8. Evaluation

Tạo golden set theo tenant và permission scenario, negative set chứa tài liệu
không được phép, regression set cho prompt injection và version update.

| Lớp | Metric |
|---|---|
| Retrieval | recall@k, precision@k, MRR |
| Grounding | claim support, citation correctness |
| Security | permission leakage rate, revoke latency |
| UX | answer acceptance, abstention quality |
| System | p95 latency, token cost, cache hit |

Một câu trả lời đẹp trên 5 câu hỏi thủ công không chứng minh production quality.
Phải lưu model/prompt/retriever version để so sánh regression.

## 9. Test matrix

- user cùng tenant thấy public và private đúng scope;
- user tenant khác không nhận chunk/citation ngoài quyền;
- revoke document thì query negative không trả về version cũ;
- document mới không trộn citation với version superseded;
- prompt injection không gọi tool hoặc vượt ACL;
- model không có evidence thì abstain;
- vector store down kích hoạt fallback đúng contract;
- query log không chứa secret/raw sensitive content.

## 10. Trade-off

Pre-filter permission tăng chi phí query và có thể giảm recall; đó là trade-off
đúng vì confidentiality cao hơn một câu trả lời đầy đủ. Chunk nhỏ tăng precision
nhưng tăng index và prompt overhead. Chọn chunk strategy theo tài liệu, citation
quality và measured retrieval, không theo một con số token cố định.

## 11. API contract và Laravel boundary

```text
POST /workspaces/{workspace}/documents
POST /documents/{document}/versions
POST /document-versions/{version}/publish
POST /search/answers
GET  /documents/{document}/citations/{version}
```

Trong Laravel, Form Request chỉ validate shape và file metadata; Policy/use case
quyết định actor có được upload, publish hay đọc version hay không. Query retrieval
phải nhận `ActorContext` đã resolve từ server, không nhận ACL do client hoặc model
gửi lên. Job parse/embed phải chứa `document_version_id`, tenant và policy version;
worker re-check trạng thái `published` trước khi tạo projection.

Transaction chỉ ghi document/version/outbox. Không gọi embedding provider trong
transaction. Publish chỉ thành công khi index projection đã sẵn sàng hoặc trạng
thái công khai nói rõ `published_but_indexing`; tuyệt đối không để UI tưởng rằng
version mới đã searchable khi index còn là version cũ.

## 12. Definition of done và hard mode

Case chỉ hoàn tất khi có permission-negative test, revoke-latency SLO, golden set
được version hóa, citation oracle, prompt-injection fixtures, fallback khi vector
store down và runbook re-index. Hard mode: ACL đổi giữa retrieval và generation,
vector index trả chunk cũ sau revoke, hoặc model provider timeout sau khi đã tính
token. Thiết kế phải fail closed với dữ liệu nhạy cảm và trả kết quả search có
nguồn nếu generation không sẵn sàng.

## Câu hỏi interview

- Vì sao không retrieve toàn bộ rồi để model tự bỏ qua dữ liệu cấm?
- ACL thay đổi thì index/cache được invalidate thế nào?
- Làm sao chứng minh câu trả lời grounded?
- Nếu model trả citation đúng nhưng user vừa mất quyền thì sao?
- Khi nào nên trả search result thay vì gọi LLM?

# 📚 Knowledge base & AI search

## Data model

`documents`, `document_versions`, `document_permissions`, `chunks`, `embeddings`, `retrieval_logs`, `ai_feedback`.

## Security rule

Permission phải được filter trước khi context đưa vào model. Không được retrieval dữ liệu nhạy cảm rồi kỳ vọng model tự bỏ qua.

## Evaluation

Đo retrieval accuracy, groundedness, citation correctness, permission leakage, latency và cost.

## Retrieval contract

Mỗi chunk mang tenant, document version, ACL và source location. Query được scope
theo user trước khi vector search hoặc dùng pre-filter bắt buộc; không đưa chunk
chưa kiểm tra quyền vào prompt. Khi tài liệu bị revoke, index và cache phải có
cơ chế invalidate.

## Failure cases

- không tìm được evidence: abstain và chỉ link nơi user có quyền xem;
- document version mới: không trộn citation của version cũ;
- user đổi quyền giữa retrieval và response: kiểm tra lại boundary nhạy cảm;
- prompt injection trong tài liệu: coi như dữ liệu, không phải instruction.


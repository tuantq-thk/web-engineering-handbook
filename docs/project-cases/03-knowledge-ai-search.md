# 📚 Knowledge base & AI search

## Data model

`documents`, `document_versions`, `document_permissions`, `chunks`, `embeddings`, `retrieval_logs`, `ai_feedback`.

## Security rule

Permission phải được filter trước khi context đưa vào model. Không được retrieval dữ liệu nhạy cảm rồi kỳ vọng model tự bỏ qua.

## Evaluation

Đo retrieval accuracy, groundedness, citation correctness, permission leakage, latency và cost.


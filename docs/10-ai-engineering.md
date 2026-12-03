# 🤖 AI engineering trong web system

## AI flow

```text
Business problem → data → context → model → tool → guardrail → evaluation → observability
```

## RAG

```text
Documents → clean → chunk → embedding → retrieve → permission filter → answer → citation
```

Không được để model tự quyết định quyền truy cập. Permission phải được áp dụng trước khi context đưa vào model.

## Tool calling

Tool cần schema, authorization, idempotency, audit, confirmation và structured output.

## AI evaluation

- Correctness.
- Groundedness.
- Permission leakage.
- Latency p95.
- Cost/request.
- Prompt injection resistance.

## Nguyên tắc

AI hỗ trợ diễn giải và đề xuất; business invariant quan trọng vẫn phải nằm trong code có thể kiểm thử.

## RAG không chỉ là vector search

Cần lưu metadata đủ để enforce scope: `tenant_id`, document version, ACL,
classification, source và timestamp. Retrieval gồm filter quyền trước, hybrid
retrieval khi cần, rerank, rồi mới giới hạn context. Citation phải trỏ về chunk và
version đã dùng; nếu không có evidence, model phải abstain thay vì bịa.

## Tool boundary

Tách tool đọc và tool ghi. Tool ghi cần authorization server-side, schema chặt,
idempotency key, audit log và confirmation cho hành động nguy hiểm. Model chỉ đề
xuất arguments; server vẫn validate policy, resource scope và invariant.

## Evaluation matrix

| Lớp | Metric | Failure cần bắt |
|---|---|---|
| retrieval | recall@k, permission leakage | thiếu/chui ACL |
| answer | groundedness, citation accuracy | hallucination |
| action | policy pass rate | tool sai quyền |
| system | p95, cost/request | timeout, runaway cost |
| safety | injection resistance | prompt/tool hijack |

Đánh giá phải có golden set, negative set và regression set; một demo chạy tốt
không chứng minh production readiness.


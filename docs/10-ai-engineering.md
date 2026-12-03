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


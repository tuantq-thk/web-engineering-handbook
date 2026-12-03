# Contributing

## Quy tắc viết bài

Mỗi bài mới nên có:

1. Vấn đề thực tế.
2. Bối cảnh và giả định.
3. Business rule/invariant.
4. Thiết kế dữ liệu.
5. Flow thành công và flow lỗi.
6. Code hoặc pseudocode.
7. Test strategy.
8. Security và permission.
9. Performance và scaling.
10. Trade-off và khi nào không nên dùng.

## Quy tắc AI

Không mô tả AI như một tính năng thần kỳ. Bài viết AI phải đề cập permission, hallucination, prompt injection, evaluation, latency và cost.

## Quy tắc code sample

- Code phải có context.
- Không dùng secret thật.
- Ưu tiên PHP 8.2+ và Laravel hiện đại.
- Ghi rõ phần nào là pseudocode.
- Bổ sung test cho business rule quan trọng.

## Pull request checklist

- [ ] Nội dung có case thực tế.
- [ ] Có failure case.
- [ ] Có trade-off.
- [ ] Link nội bộ hoạt động.
- [ ] `mkdocs build --strict` chạy thành công.


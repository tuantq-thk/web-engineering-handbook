# 🧭 Web Engineering Interview Handbook

Handbook ôn luyện dành cho lập trình viên web muốn nâng cấp từ mức “biết dùng framework” lên khả năng sở hữu business flow trong production.

## Nội dung chính

- Database, transaction, locking và concurrency.
- Business logic, state machine và idempotency.
- PHP/Laravel internals.
- Queue, cache, retry và reliability.
- Security, testing, debugging và production.
- System design và behavioral interview.
- AI engineering: RAG, tool calling, permission, evaluation và cost.
- Project case: order/payment, CSV import, knowledge base và monitoring assistant.

## Chạy local

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
mkdocs serve
```

Mở `http://127.0.0.1:8000`.

## Build production

```bash
mkdocs build --strict
```

Website tĩnh được tạo trong thư mục `site/`.

## Deploy GitHub Pages

1. Push repository lên GitHub với branch `main`.
2. Vào **Settings → Pages**.
3. Chọn **GitHub Actions** làm source.
4. Mỗi lần push vào `main`, workflow sẽ build và deploy.

## Nguyên tắc học

Mỗi chủ đề phải đi qua:

```text
Problem → Data model → Business invariant → Flow → Failure → Test → Trade-off
```

## Tác giả

TuanTQ — [github.com/tqt97](https://github.com/tqt97)


# 🧭 Web Engineering Interview Handbook

> Từ “biết dùng Laravel” đến “biết thiết kế và bảo vệ một hệ thống production”.

## Mục tiêu

Tài liệu này giúp bạn luyện khả năng trả lời phỏng vấn bằng tư duy hệ thống, dựa trên các project thực tế thay vì học thuộc API hoặc design pattern rời rạc.

## Bản đồ năng lực

```mermaid
flowchart LR
    A[Business problem] --> B[Data model]
    B --> C[Business invariant]
    C --> D[API and flow]
    D --> E[Failure and concurrency]
    E --> F[Test and observe]
    F --> G[Scale and trade-off]
```

## Cách sử dụng

1. Đọc khung tư duy.
2. Chọn một project case.
3. Thiết kế database trước khi viết controller.
4. Viết business invariant và state machine.
5. Tạo failure case có chủ đích.
6. Viết test và trình bày trade-off.
7. Dùng AI để hỗ trợ phân tích, nhưng tự kiểm chứng bằng test và dữ liệu.

## Bắt đầu

- [Đọc roadmap tổng quan](00-handbook.md)
- [Học cách phân tích project case](project-cases/00-case-method.md)
- [Bắt đầu với database và concurrency](04-database-concurrency.md)
- [Học AI engineering](10-ai-engineering.md)

## Chọn một project để học xuyên suốt

Đừng đọc tất cả bài theo thứ tự tuyến tính. Chọn một case, đọc các bài nền mà
case đó yêu cầu, rồi quay lại case để hoàn thành schema, failure, test và
observability.

| Mục tiêu | Project nên bắt đầu |
|---|---|
| Backend correctness | [Order & payment](project-cases/01-order-payment.md) |
| Xử lý dữ liệu lớn | [CSV import](project-cases/02-csv-import.md) |
| AI có permission | [Knowledge base & AI search](project-cases/03-knowledge-ai-search.md) |
| Production/incident | [Monitoring assistant](project-cases/04-monitoring-assistant.md) |
| Multi-user SaaS | [Multi-tenant API](project-cases/08-multi-tenant-api.md) |


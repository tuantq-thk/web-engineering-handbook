# 🎯 Mock interview

## 20 câu cần luyện

1. Transaction khác lock thế nào?
2. Deadlock xử lý ra sao?
3. Chống duplicate order thế nào?
4. Job chạy trùng có nguy hiểm không?
5. Cache invalidation ra sao?
6. Chống IDOR thế nào?
7. Khi nào dùng Repository?
8. Modular monolith hay microservices?
9. Query chậm điều tra thế nào?
10. Migration không downtime ra sao?
11. Redis down thì sao?
12. Traffic tăng 10 lần thì nghẽn ở đâu?
13. RAG chống lộ dữ liệu thế nào?
14. Đánh giá AI answer ra sao?
15. Tool calling cần guardrail gì?
16. Rollback release thế nào?
17. Log production cần context gì?
18. Mock và integration test khác nhau thế nào?
19. Payment webhook trùng xử lý ra sao?
20. CSV import một triệu dòng thiết kế thế nào?

## Cách luyện mỗi câu

Trả lời trong 3 phút theo nhịp: assumption → invariant → design → failure →
verification. Trong 2 phút tiếp theo, tự phản biện một edge case và nêu trade-off.

## Rubric tự chấm

| Tiêu chí | 0 điểm | 1 điểm | 2 điểm |
|---|---|---|---|
| Correctness | chỉ happy path | nêu một failure | bảo vệ invariant và race |
| Depth | gọi tên công nghệ | giải thích flow | nói boundary, trade-off |
| Evidence | ý kiến chung | có test đề xuất | có metric/oracle cụ thể |
| Communication | lan man | có cấu trúc | chốt assumption và giới hạn |

Một câu đạt tối thiểu 6/8 khi người nghe có thể implement test hoặc đặt câu hỏi
tiếp theo mà không phải đoán contract.


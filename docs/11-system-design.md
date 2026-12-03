# 📐 System design

## Template 30 phút

1. Requirement và scope.
2. Traffic, storage, latency, consistency.
3. Data model và API.
4. Main flow.
5. Failure/concurrency/security.
6. Scaling, monitoring, deployment.
7. Trade-off.

## Không vẽ kiến trúc quá sớm

Thiết kế đúng cho 100 request/giây có thể sai ở 100.000 request/giây. Hãy hỏi constraint trước khi chọn microservices, queue, cache hoặc replica.

## Cách tính nhanh trong interview

Nêu giả định trước: request/giây trung bình và peak, tỉ lệ read/write, kích thước
payload, retention và SLA. Từ đó ước lượng request/ngày, storage growth và peak
traffic. Ước lượng không cần tuyệt đối chính xác; nó giúp chứng minh vì sao một
database đơn giản đủ dùng hoặc vì sao cần queue, partition, CDN hay read replica.

## Review theo failure boundary

Với mỗi dependency, hỏi timeout bao nhiêu, retry có an toàn không, circuit breaker
ở đâu, dữ liệu nào được cache, và khi dependency down user thấy gì. Queue phải có
retry, DLQ, ordering, deduplication và replay plan; không chỉ là một mũi tên trên
diagram.

## Kết thúc câu trả lời

Chốt bằng trade-off giữa correctness, availability, latency, cost và operability.
Nêu rõ baseline hôm nay và trigger nào khiến thiết kế phải tiến hóa.


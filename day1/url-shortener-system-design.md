# Future Software Engineers - URL Shortener System Design

## Đề bài

Thiết kế một hệ thống cho phép người dùng nhập URL dài và nhận lại một URL ngắn. Khi truy cập URL ngắn sẽ redirect về URL gốc. Hệ thống cần xử lý lượng truy cập lớn, độ trễ thấp và đảm bảo tính sẵn sàng cao.

## Hướng tư duy

- Trước hết cần làm rõ yêu cầu: hệ thống phải tạo link ngắn nhanh, redirect nhanh, đảm bảo link không bị trùng và có khả năng mở rộng khi traffic tăng.
- Về functional, cần có API tạo short link và API redirect. Non-functional tập trung vào scalability, high availability và low latency.
- Tiếp theo là ước lượng: giả sử vài trăm triệu link, đọc nhiều hơn ghi rất nhiều -> read heavy system. Điều này ảnh hưởng đến việc chọn cache và database.

## Thiết kế giải pháp

### High level flow

User gửi URL -> API server -> tạo short code -> lưu DB -> trả về short URL.

Khi truy cập short URL -> load balancer -> app server -> cache/DB -> redirect.

### Thành phần chính

- Load Balancer để phân phối traffic
- App servers xử lý logic
- Database (NoSQL như DynamoDB/Cassandra) để scale tốt
- Cache (Redis) để tăng tốc redirect
- ID generator để tạo short code unique

### Cách tạo short URL

Có 2 cách phổ biến:

- Hash URL rồi encode Base62 -> nhanh nhưng có thể collision
- Dùng auto-increment ID rồi encode Base62 -> đơn giản và đảm bảo unique

Thực tế thường chọn ID generator + Base62.

### Chi tiết xử lý redirect

Khi request đến short link:

- Check Redis cache trước
- Nếu miss -> query DB
- Trả về URL gốc và set cache

Điều này giúp giảm tải DB rất nhiều vì traffic đọc lớn.

### Scale hệ thống

Khi traffic tăng:

- Horizontal scale app servers
- DB sharding theo short code
- Cache cluster
- Thêm CDN để giảm latency global

## Các vấn đề cần lưu ý

- Collision khi generate code
- Hot key (link viral) -> cần cache tốt
- Spam link -> cần rate limit
- Analytics tracking (optional)

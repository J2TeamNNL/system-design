# URL Shortener System Design

## Đề Bài

Thiết kế một hệ thống cho phép người dùng nhập URL dài và nhận lại một URL ngắn. Khi truy cập URL ngắn sẽ redirect về URL gốc. Hệ thống cần xử lý lượng truy cập lớn, độ trễ thấp và đảm bảo tính sẵn sàng cao.

## Vấn Đề Cần Nhận Ra

- Hệ thống read-heavy: redirect thường nhiều hơn tạo link rất nhiều.
- Redirect path cần latency thấp và availability cao.
- Short code phải unique, ổn định, dễ shard/cache.
- Cần xử lý hot key, spam/abuse, expiration và analytics nếu được yêu cầu.
- Phải chọn consistency phù hợp giữa tạo link, cache và database.

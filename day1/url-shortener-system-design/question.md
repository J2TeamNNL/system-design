# URL Shortener System Design

Thiết kế một hệ thống rút gọn URL.

Người dùng nhập một URL dài và nhận lại một URL ngắn. Khi truy cập URL ngắn, hệ thống chuyển người dùng về URL gốc.

Hệ thống cần phục vụ lượng truy cập lớn, phản hồi nhanh và hạn chế gián đoạn khi có lỗi hoặc lưu lượng tăng đột biến.

Bạn cần nêu rõ cách hệ thống tạo URL ngắn, cách xử lý khi người dùng truy cập URL ngắn, và cách đảm bảo hệ thống vẫn hoạt động ổn định ở quy mô lớn.

## Chú thích thuật ngữ

- `URL`: địa chỉ tài nguyên trên web.
- `short URL`: URL ngắn được tạo từ URL dài.
- `redirect`: chuyển hướng truy cập từ URL này sang URL khác.

# Video Upload System Design

Bạn đang xây dựng hệ thống cho phép người dùng tải video lên và xem lại video đó.

Một người dùng tải lên một video MP4 có dung lượng khoảng 10GB. Hãy thiết kế hệ thống để quá trình tải lên không làm backend quá tải hoặc sập.

Sau khi video đã có trong hệ thống, có 1000 người dùng cùng mở và xem video gần như cùng lúc. Hãy thiết kế hệ thống để phục vụ lượt xem này ổn định.

Bạn cần nêu rõ cách hệ thống xử lý tải lên file lớn, cách phục vụ nhiều người xem cùng lúc, cách đảm bảo hệ thống vẫn hoạt động khi có lỗi hoặc lưu lượng tăng đột biến.

## Chú thích thuật ngữ

- `backend`: phần hệ thống xử lý phía máy chủ.
- `upload`: tải file từ máy người dùng lên hệ thống.
- `MP4`: định dạng file video phổ biến.
- `server`: máy chủ.

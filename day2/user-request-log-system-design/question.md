# User Request Log System Design

Thiết kế một hệ thống lưu request log của người dùng để hỗ trợ tra cứu và debug lỗi production.

Khi người dùng báo lỗi, đội vận hành cần tìm lại các request liên quan theo người dùng, request id, endpoint, mã lỗi hoặc khoảng thời gian. Hệ thống có nhiều service và một request có thể đi qua nhiều service khác nhau.

Thiết kế cần đảm bảo việc ghi log không làm chậm request chính, dữ liệu log có thể tra cứu hiệu quả và thông tin nhạy cảm của người dùng được kiểm soát.

Bạn cần nêu rõ cách hệ thống ghi nhận log, tìm kiếm log, theo dõi một request qua nhiều service và xử lý khi lượng log tăng cao hoặc một phần hệ thống gặp lỗi.

## Chú thích thuật ngữ

- `request log`: nhật ký ghi lại thông tin về request.
- `debug`: tìm nguyên nhân lỗi.
- `production`: môi trường thật đang phục vụ người dùng.
- `request`: yêu cầu được gửi từ client tới hệ thống.
- `request id`: mã định danh của một request.
- `endpoint`: điểm truy cập cụ thể của hệ thống.
- `service`: dịch vụ hoặc thành phần xử lý trong hệ thống.
- `log`: bản ghi sự kiện hoặc thông tin vận hành.

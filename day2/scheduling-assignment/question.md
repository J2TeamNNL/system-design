# Scheduling Assignment System Design

Thiết kế một hệ thống xếp lịch và phân công nhân sự cho nhiều ca làm tại nhiều địa điểm.

Mỗi ca làm có thời gian bắt đầu, thời gian kết thúc, địa điểm, số lượng người cần phân công và yêu cầu kỹ năng. Mỗi nhân sự có kỹ năng, lịch rảnh/bận, ngày nghỉ và giới hạn số giờ làm việc.

Hệ thống cần giúp quản lý tạo lịch, phân công nhân sự, phát hiện xung đột và cập nhật lịch khi có thay đổi.

Bạn cần nêu rõ cách hệ thống đảm bảo lịch phân công đúng, dễ kiểm tra, tránh phân công sai người và không bị ghi đè khi nhiều quản lý cùng thao tác.

## Chú thích thuật ngữ

- `scheduling`: xếp lịch.
- `assignment`: phân công.
- `shift`: ca làm.
- `availability`: lịch rảnh/bận.
- `time off`: ngày nghỉ hoặc thời gian nghỉ đã đăng ký.
- `conflict`: xung đột lịch.
- `concurrent edit`: chỉnh sửa đồng thời.

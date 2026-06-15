# Scheduling Assignment System Design

## Đề

Thiết kế hệ thống xếp lịch và phân công nhân sự cho nhiều ca làm, nhiều địa điểm, có ràng buộc về kỹ năng, ngày nghỉ, giới hạn giờ làm và tránh xung đột lịch.

## Vấn Đề Cần Nhận Ra

- Đây là bài constraint satisfaction, không chỉ CRUD lịch làm.
- Data model phải biểu diễn shift, location, employee, skill, availability, time off và assignment.
- Cần conflict detection: trùng ca, thiếu kỹ năng, vượt giờ, ngày nghỉ, khoảng nghỉ tối thiểu.
- Cần phân biệt auto scheduling và manual override.
- Cần audit log, notification và concurrency control khi nhiều người sửa lịch.
- Scale thường nằm ở số ca, số nhân sự, số constraints và tần suất re-schedule.

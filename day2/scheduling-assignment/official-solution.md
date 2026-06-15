# Lời Giải Mẫu

## Cách Hiểu Đề

Bài này không chỉ là lưu danh sách ca làm. Core problem là gán nhân sự vào ca theo nhiều constraints:

- Nhân sự có kỹ năng phù hợp.
- Không bị trùng lịch hoặc ngày nghỉ.
- Không vượt giới hạn giờ làm.
- Đáp ứng nhu cầu nhiều địa điểm.
- Cho phép quản lý override khi thuật toán không tìm được lịch hoàn hảo.

## Requirements

Functional:

- Quản lý nhân sự, kỹ năng, địa điểm, ca làm.
- Tạo lịch và phân công nhân sự.
- Kiểm tra conflict trước khi lưu assignment.
- Hỗ trợ manual override có lý do.
- Gửi thông báo khi lịch thay đổi.
- Lưu audit log.

Non-functional:

- Correctness quan trọng hơn latency tuyệt đối khi tạo lịch.
- Conflict detection phải nhất quán.
- Hỗ trợ concurrent edits của nhiều manager.
- Có thể scale theo số shift/employee/location.

## Data Model

```text
Employee(id, name, status)
Skill(id, name)
EmployeeSkill(employeeId, skillId, level)
Location(id, name)
Shift(id, locationId, startTime, endTime, requiredSkills, requiredHeadcount)
Availability(employeeId, timeRange, status)
TimeOff(employeeId, startTime, endTime, status)
Assignment(id, shiftId, employeeId, status, overrideReason)
AuditLog(id, actorId, entityType, entityId, action, before, after, createdAt)
```

Query quan trọng:

- Lấy candidate employees cho một shift.
- Lấy assignments/time off của employee trong time range.
- Lấy staffing coverage của một shift/location/day.

## Architecture

```text
Client -> API Service -> Scheduling Service -> Database
                         Conflict Service
                         Notification Queue -> Worker
                         Audit Log
```

API service xử lý auth và request. Scheduling service tạo assignment tự động hoặc validate manual assignment. Conflict service gom rules để tránh logic rải rác. Notification worker gửi thông báo async sau khi lịch được commit.

## Scheduling Flow

1. Manager tạo hoặc import shifts.
2. Scheduling service lấy danh sách candidate theo location, skill, availability.
3. Filter candidate bị time off, trùng ca, vượt giờ, không đủ nghỉ giữa ca.
4. Rank candidate theo rule đơn giản trước: matching skill, số giờ đã làm, fairness, preference.
5. Tạo assignments nháp.
6. Validate toàn bộ conflicts trước khi publish.
7. Khi publish, ghi assignment, audit log và enqueue notification.

## Conflict Handling

Các conflict nên được biểu diễn rõ:

- `skill_missing`
- `overlapping_shift`
- `time_off_conflict`
- `max_hours_exceeded`
- `minimum_rest_violation`
- `understaffed_shift`

Manual override chỉ nên cho phép với một số conflict, ví dụ understaffed hoặc preference mismatch. Không nên override các conflict hard như nhân sự đang nghỉ đã được approve, trừ khi policy cho phép và có audit.

## Concurrency

- Dùng transaction khi ghi assignment.
- Dùng optimistic locking/version trên shift schedule để tránh hai manager publish đè nhau.
- Tạo unique constraint để tránh cùng employee bị assign vào hai shift overlapping nếu database hỗ trợ bằng exclusion constraint hoặc kiểm tra trong transaction.
- Idempotency key cho thao tác publish/retry.

## Tradeoffs

- Greedy scheduling đơn giản, dễ debug, phù hợp phiên bản đầu nhưng không tối ưu toàn cục.
- Solver/optimization engine tốt hơn cho nhiều constraints phức tạp nhưng khó giải thích và vận hành hơn.
- Notification async giảm latency publish nhưng cần retry và trạng thái delivery.
- Audit log tăng storage nhưng rất quan trọng vì lịch làm ảnh hưởng con người và payroll.

## Câu Trả Lời Phỏng Vấn 3-5 Phút

Tôi sẽ model hệ thống quanh shift, employee, skill, availability, time off và assignment. Core flow là khi tạo lịch, scheduling service tìm candidate đủ kỹ năng, không nghỉ, không trùng ca, không vượt giờ, rồi rank theo fairness/preference để gán vào shift. Trước khi publish, conflict service validate các rule như overlapping shift, missing skill, max hours, minimum rest và understaffed shift.

Tôi sẽ cho phép manual override nhưng bắt buộc ghi reason và audit log. Khi publish thành công, hệ thống ghi assignment trong transaction, tăng version schedule để tránh concurrent edits, rồi enqueue notification async cho nhân sự. Với v1, tôi chọn greedy/rule-based scheduling để dễ debug; nếu constraints phức tạp hơn, có thể thay scheduling engine bằng optimizer nhưng vẫn giữ API và conflict model ổn định.

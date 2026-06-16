# Lời Giải Mẫu

## Cách Hiểu Đề

Bài này không chỉ là lưu và hiển thị lịch làm. Core problem là phân công nhân sự vào ca sao cho lịch luôn đúng theo nhiều ràng buộc.

Hệ thống phải tránh trùng ca, thiếu kỹ năng, ngày nghỉ đã duyệt, vượt giới hạn giờ làm và ghi đè khi nhiều quản lý cùng thao tác. Correctness quan trọng hơn việc tạo lịch thật nhanh.

## Mục Tiêu Hệ Thống

- Tạo và quản lý lịch theo ca, địa điểm và nhân sự.
- Đảm bảo phân công không vi phạm ràng buộc quan trọng.
- Phát hiện thiếu người hoặc xung đột trước khi công bố lịch.
- Cho phép một số trường hợp cần phê duyệt hoặc override có lý do.
- Ghi lại lịch sử thay đổi để truy vết trách nhiệm.
- Tránh ghi đè khi nhiều quản lý cùng sửa lịch.

## Thiết Kế Hệ Thống

Thiết kế nên xoay quanh lịch nháp và lịch đã công bố. Quản lý có thể chỉnh lịch ở trạng thái nháp; chỉ lịch đã công bố mới là lịch chính thức cho nhân viên.

Một thành phần kiểm tra xung đột cần chạy trước khi lưu hoặc công bố lịch. Các ràng buộc cứng như trùng ca, thiếu kỹ năng bắt buộc hoặc ngày nghỉ đã duyệt nên bị chặn. Các ràng buộc mềm như vượt giờ hoặc điều phối khác địa điểm có thể yêu cầu phê duyệt.

## Dữ Liệu Và Lưu Trữ

Hệ thống cần lưu các nhóm dữ liệu chính: nhân sự, kỹ năng, địa điểm, ca làm, lịch rảnh/bận, ngày nghỉ, phân công, trạng thái lịch và audit log.

Lịch nên có version hoặc cơ chế tương đương để phát hiện chỉnh sửa đồng thời. Khi một quản lý công bố lịch dựa trên phiên bản cũ, hệ thống phải báo xung đột thay vì âm thầm ghi đè.

Audit log cần lưu ai thay đổi, thay đổi gì, thời điểm nào và lý do nếu có override/phê duyệt.

## Luồng Chính

1. Quản lý tạo hoặc import lịch ca làm cho một khoảng thời gian.
2. Hệ thống gợi ý nhân sự phù hợp dựa trên kỹ năng, lịch rảnh/bận, địa điểm và giới hạn giờ.
3. Quản lý chỉnh phân công trong lịch nháp.
4. Hệ thống kiểm tra xung đột trước khi lưu hoặc công bố.
5. Nếu thiếu người hoặc vượt rule mềm, hệ thống đưa vào luồng phê duyệt.
6. Khi lịch được công bố, hệ thống ghi version mới, audit log và thông báo cho nhân viên.
7. Nếu có đổi ca hoặc báo nghỉ sau đó, lịch quay lại quy trình kiểm tra/phê duyệt phù hợp.

## Bottlenecks Và Failure Handling

- Scheduling nhiều ràng buộc có thể phức tạp; phiên bản đầu nên dùng rule đơn giản, dễ debug.
- Chỉnh sửa đồng thời dễ gây ghi đè; cần version/locking và thông báo conflict rõ ràng.
- Thiếu nhân sự ở một địa điểm cần cơ chế leo thang cho quản lý tổng.
- Thông báo cho nhân viên nên bất đồng bộ; lỗi gửi thông báo không được làm mất dữ liệu lịch đã commit.
- Override thiếu kiểm soát sẽ làm lịch sai; cần quyền, lý do và audit log.
- Round robin chỉ hỗ trợ fairness, không thay thế kiểm tra xung đột.

## Chú Thích Thuật Ngữ

- `scheduling`: xếp lịch.
- `assignment`: phân công.
- `shift`: ca làm.
- `availability`: lịch rảnh/bận.
- `time off`: ngày nghỉ hoặc thời gian nghỉ đã đăng ký.
- `conflict`: xung đột lịch.
- `correctness`: tính đúng của hệ thống.
- `hard constraint`: ràng buộc bắt buộc, không được vi phạm.
- `soft constraint`: ràng buộc có thể cảnh báo hoặc cần phê duyệt.
- `override`: cho phép vượt qua một cảnh báo theo quyền hạn.
- `audit log`: nhật ký thay đổi để truy vết.
- `version`: phiên bản dữ liệu dùng để phát hiện ghi đè.
- `locking`: cơ chế khóa hoặc kiểm soát truy cập đồng thời.

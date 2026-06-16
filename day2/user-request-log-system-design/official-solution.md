# Lời Giải Mẫu

## Cách Hiểu Đề

Bài này hỏi cách thiết kế hệ thống request logging để hỗ trợ tra cứu và debug production. Core problem không phải là lưu mọi request vào một bảng rồi tìm sau, mà là xây pipeline ghi log lớn, không làm chậm request chính và vẫn tìm nhanh khi cần điều tra lỗi.

Cần phân biệt request log với audit log. Request log phục vụ observability/debug và có thể có retention ngắn hơn. Audit log phục vụ truy vết hành động quan trọng, thường cần kiểm soát truy cập và retention chặt hơn.

## Mục Tiêu Hệ Thống

- Ghi structured log từ nhiều service.
- Tra cứu theo người dùng, request id, endpoint, mã lỗi hoặc khoảng thời gian.
- Theo dõi một request đi qua nhiều service.
- Không làm chậm request path chính khi ghi log.
- Kiểm soát dữ liệu nhạy cảm và quyền truy cập log.
- Có chính sách retention và lưu trữ chi phí hợp lý.

## Thiết Kế Hệ Thống

Thiết kế nên dùng pipeline bất đồng bộ. Service ghi log qua SDK/agent, log được buffer rồi gửi tới collector. Collector đẩy log vào stream để hấp thụ spike. Processor chuẩn hóa, enrich và redact dữ liệu nhạy cảm trước khi ghi vào hot store và cold storage.

Hot store phục vụ tra cứu nhanh dữ liệu gần đây. Cold storage lưu log lâu hơn với chi phí thấp. Query service kiểm tra quyền trước khi cho người vận hành tra cứu log người dùng.

## Dữ Liệu Và Lưu Trữ

Log nên là structured log với các field như thời điểm, request id, trace id, user id, service, route/endpoint, status, latency, error code và metadata đã được kiểm soát.

Không nên mặc định lưu raw request/response body. Nếu cần payload để debug, chỉ lưu field allowlist, đã masking, và có TTL ngắn hơn.

Hot store có thể giữ 7-30 ngày để query nhanh. Cold storage có thể giữ lâu hơn theo partition ngày/service/environment để tối ưu chi phí.

## Luồng Chính

1. Gateway hoặc service đầu tiên tạo request id/trace id.
2. Các service truyền id này qua những lời gọi downstream.
3. Mỗi service ghi structured log bất đồng bộ.
4. Collector nhận log và đẩy vào stream.
5. Processor validate, enrich, redact rồi ghi vào hot store và cold storage.
6. Người vận hành tra cứu qua query service có kiểm soát quyền.
7. Kết quả được nhóm theo trace id và sắp xếp theo thời gian để debug end-to-end.

## Bottlenecks Và Failure Handling

- Ghi log đồng bộ có thể làm chậm request chính; cần buffer và gửi bất đồng bộ.
- Collector hoặc stream quá tải cần backpressure và ưu tiên giữ log lỗi.
- Processor parse lỗi nên đưa vào dead letter queue để điều tra.
- Hot store quá tải có thể ghi cold storage trước rồi index lại sau.
- Log volume lớn làm tăng chi phí; cần sampling cho success/debug log nhưng giữ full log cho lỗi quan trọng.
- Dữ liệu nhạy cảm cần masking/redaction trước khi index.
- Truy cập log người dùng cần RBAC và audit access.

## Chú Thích Thuật Ngữ

- `request log`: nhật ký ghi lại thông tin về request.
- `debug`: tìm nguyên nhân lỗi.
- `production`: môi trường thật đang phục vụ người dùng.
- `pipeline`: chuỗi xử lý dữ liệu theo nhiều bước.
- `structured log`: log có cấu trúc field rõ ràng.
- `collector`: thành phần thu nhận log.
- `stream`: luồng dữ liệu dùng để hấp thụ và xử lý sự kiện.
- `processor`: thành phần xử lý/chuẩn hóa dữ liệu.
- `hot store`: nơi lưu dữ liệu nóng để query nhanh.
- `cold storage`: nơi lưu dữ liệu lâu hơn với chi phí thấp.
- `trace id`: mã dùng để theo dõi một request qua nhiều service.
- `redact`: che hoặc loại bỏ dữ liệu nhạy cảm.
- `masking`: thay một phần dữ liệu nhạy cảm bằng ký tự che.
- `retention`: thời gian lưu dữ liệu.
- `RBAC`: phân quyền truy cập theo vai trò.
- `dead letter queue`: hàng đợi chứa dữ liệu xử lý lỗi để điều tra sau.

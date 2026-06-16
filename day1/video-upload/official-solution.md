# Lời Giải Mẫu

## Cách Hiểu Đề

Bài này hỏi cách xử lý file video rất lớn và lượt xem đồng thời mà không để máy chủ ứng dụng gánh toàn bộ dữ liệu video.

Điểm cốt lõi là tách đường đi của dữ liệu lớn khỏi phần xử lý nghiệp vụ. Hệ thống vẫn cần kiểm soát quyền, trạng thái và metadata, nhưng bytes của video nên đi qua storage/CDN thay vì đi xuyên qua backend.

## Mục Tiêu Hệ Thống

- Tải lên video lớn mà không làm backend nghẽn băng thông, memory hoặc connection.
- Cho phép retry/resume khi upload lỗi giữa chừng.
- Phục vụ nhiều người xem cùng lúc mà backend không phải stream video trực tiếp.
- Theo dõi trạng thái xử lý video: đang upload, đang xử lý, sẵn sàng xem hoặc lỗi.
- Kiểm soát quyền truy cập, quota, file độc hại và chi phí lưu trữ/băng thông.

## Thiết Kế Hệ Thống

Thiết kế nên tách thành ba phần: control plane, storage plane và delivery plane.

- Control plane xử lý xác thực, quota, trạng thái video, quyền xem và orchestration.
- Storage plane lưu file gốc, thumbnail, manifest và các segment đã xử lý.
- Delivery plane phục vụ playback qua CDN để giảm tải origin và backend.

Sau khi upload xong, hệ thống xử lý video bất đồng bộ: scan file, tạo thumbnail, transcode và cắt video thành các segment phù hợp cho streaming. Người dùng chỉ xem được khi video ở trạng thái sẵn sàng.

## Dữ Liệu Và Lưu Trữ

Hệ thống cần lưu metadata của video, trạng thái xử lý, owner, object key, thời lượng, kích thước, quyền xem và thông tin phiên upload. File gốc và output sau xử lý nên nằm trong object storage.

Với video hot, CDN cache các segment phổ biến để phần lớn request xem video không chạm backend và ít chạm origin. Object key nên có version hoặc naming ổn định để tránh cache stale khi video được thay đổi.

## Luồng Chính

1. Người dùng yêu cầu tạo phiên upload.
2. Hệ thống kiểm tra quyền, quota, loại file và tạo trạng thái `uploading`.
3. Client upload từng phần trực tiếp lên object storage.
4. Khi upload hoàn tất, hệ thống xác nhận file và chuyển sang trạng thái `processing`.
5. Worker xử lý video bất đồng bộ rồi ghi output vào object storage.
6. Khi người xem mở video, hệ thống kiểm tra quyền và trả thông tin playback.
7. Player tải nội dung video từ CDN.

## Bottlenecks Và Failure Handling

- Backend nhận file trực tiếp sẽ nghẽn bandwidth và connection; tránh bằng direct multipart upload.
- Upload lỗi giữa chừng cần retry/resume từng part và cleanup phiên upload dang dở.
- Worker xử lý video có thể fail; cần retry có giới hạn và trạng thái lỗi rõ ràng.
- Video hot có thể làm origin quá tải; CDN cần cache-control và monitoring hit ratio.
- Nếu video chưa xử lý xong, client nên thấy trạng thái `processing` thay vì URL lỗi.
- Signed URL/token cần có thời hạn để giảm rủi ro chia sẻ trái phép.

## Chú Thích Thuật Ngữ

- `backend`: phần hệ thống xử lý phía máy chủ.
- `control plane`: phần điều phối nghiệp vụ và quyền truy cập.
- `object storage`: hệ thống lưu file dạng object.
- `CDN`: mạng phân phối nội dung gần người dùng.
- `origin`: nguồn dữ liệu gốc phía sau CDN.
- `multipart upload`: upload file lớn theo nhiều phần.
- `retry/resume`: thử lại hoặc tiếp tục từ phần đã upload.
- `transcode`: chuyển video sang định dạng/chất lượng phù hợp.
- `segment`: đoạn nhỏ của video dùng khi streaming.
- `cache-control`: cấu hình cách cache nội dung.
- `signed URL`: URL có chữ ký và thời hạn truy cập.

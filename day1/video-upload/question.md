# Video Upload System Design

## Đề

Nếu user upload 1 video nặng 10GB vào hệ thống, BE của bạn xử lý sao để không bị sập server?

Sau đó 1000 user cùng mở video đó. BE của bạn xử lý sao để không bị sập server?

Nếu chỉ upload 1 file hình để làm avatar thì công việc khá nhẹ. Nếu nâng độ khó lên đó là 1 file video (mp4) khá nặng thì sao. Quả thật lúc này là 1 bài toán căng não đối với một lập trình viên. Theo bạn, đâu là cách xử lý nhanh và hiệu quả nhất?

## Vấn Đề Cần Nhận Ra

- Backend không nên nằm trên data path của file lớn.
- Upload file lớn cần direct upload, multipart upload, retry/resume và cleanup upload dang dở.
- Video playback cho nhiều user cần CDN/origin storage, không dùng backend làm video server.
- Streaming production thường cần HLS/DASH, adaptive bitrate và cache-control/versioning.
- Cần nghĩ tới auth, quota, rate limit, malware scan, signed URL và quyền xem.

# Lời Giải Mẫu

## Cách Hiểu Đề

Bài này không phải chỉ hỏi "lưu video ở đâu", mà hỏi làm sao để backend không sập khi:

- Một user upload file rất lớn, ví dụ 10GB.
- Nhiều user cùng xem một video hot.

Trọng tâm là không để backend gánh bytes lớn, tách upload/playback khỏi business API, và dùng storage/CDN đúng vai trò.

## Thiết Kế Ngắn Gọn

### Upload

1. Client gọi backend tạo upload session.
2. Backend kiểm tra auth, quota, loại file, kích thước tối đa và tạo record `video` trạng thái `uploading`.
3. Backend trả pre-signed URLs cho multipart upload.
4. Client upload từng part trực tiếp lên object storage.
5. Client gọi complete upload; backend verify với object storage và chuyển trạng thái sang `uploaded`.
6. Backend enqueue job để worker scan virus, tạo thumbnail, transcode và cắt HLS/DASH segments.
7. Worker lưu output vào object storage với versioned object key.

### Playback

1. User mở video, client gọi backend lấy playback info.
2. Backend kiểm tra quyền xem và trả signed CDN URL hoặc playback token.
3. Player tải manifest và segments từ CDN.
4. CDN cache hot segments; object storage chỉ là origin.
5. Backend không stream video trực tiếp cho từng user.

## Thành Phần Chính

- API service: auth, quota, upload session, metadata, playback authorization.
- Object storage: lưu original video, thumbnails, manifests, segments.
- Queue + worker: xử lý async scan/transcode/thumbnail.
- CDN: serve playback traffic, cache hot content.
- Database: lưu metadata, status, owner, object key, duration, encoding status.
- Monitoring: upload failure, transcode failure, CDN hit ratio, origin load, storage cost.

## Failure Handling

- Retry/resume từng part upload.
- Timeout và cleanup multipart upload dang dở.
- Idempotent complete upload để client retry an toàn.
- Retry job transcode có giới hạn và trạng thái failed rõ ràng.
- Fallback khi video chưa transcode xong: báo `processing`, không trả URL lỗi.

## Tradeoffs

- Direct upload phức tạp hơn backend proxy, nhưng giảm bandwidth, memory, timeout và connection pressure trên backend.
- HLS/DASH mất thêm chi phí storage/transcoding, nhưng playback tốt hơn cho nhiều thiết bị và mạng yếu.
- CDN cache làm giảm tải origin, nhưng cần cache-control/versioning để tránh stale content.

## Câu Trả Lời Phỏng Vấn 3-5 Phút

Với video 10GB, tôi không để backend nhận và proxy toàn bộ file. Backend chỉ tạo upload session, kiểm tra auth/quota/file type rồi trả pre-signed URLs để client multipart upload trực tiếp lên object storage. Client có thể retry/resume từng part nếu lỗi. Sau khi upload hoàn tất, backend lưu metadata và enqueue job để worker scan, tạo thumbnail, transcode, cắt HLS/DASH segments nhiều bitrate.

Khi 1000 user cùng xem, backend cũng không stream video. Backend chỉ authorize và trả signed CDN URL hoặc playback token. Player tải manifest và segment từ CDN, origin là object storage. CDN cache hot segments nên phần lớn traffic không chạm backend và giảm tải origin. Tôi sẽ bổ sung rate limit, quota, signed URL hết hạn, cleanup upload dang dở, idempotent complete upload, retry job và monitoring cho CDN hit ratio, upload/transcode failure.

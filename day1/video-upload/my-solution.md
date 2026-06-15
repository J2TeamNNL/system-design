# Lời Giải Của Tôi

- upload dần lên S3 Amazon
- khi mở video đó thì truyền dạng stream về thay vì toàn bộ. cách làm tương tự IDM. param start=xxx&end=yyy. ở giao diện sẽ nối lại với nhau sau. thế sẽ hoàn toàn hỗ trợ được tải tiếp file. video hay file ở trên google drive là dạng peer - to - peer. vì tôi từng thấy 1 người trong mạng LAN tải được file rồi những người kia load file đó rất nhanh, nhưng khi thay đổi file origin thì bị cache lại file cũ. phải mở ẩn danh để load file mới. nên tôi nghĩ có thể tham khảo cách đó

## Chấm Và Chữa - 2026-06-15

### Điểm Tổng Quan

**4/10**

Bài làm đi đúng hướng ban đầu: không xử lý video 10GB giống avatar, nên đưa file lớn ra object storage và khi xem thì không tải nguyên file về một lần. Tuy nhiên, câu trả lời vẫn còn thiếu nhiều phần cốt lõi để backend thật sự không sập khi upload file lớn và khi 1000 user cùng xem.

### Nhận Xét Nhanh

Ý đúng nhất trong bài là dùng S3 và stream theo từng đoạn. Nhưng trong phỏng vấn system design, chỉ nói "upload dần lên S3" và "stream về" chưa đủ. Cần nói rõ backend có nằm trên data path của file 10GB không, client upload bằng cơ chế gì, video được xử lý sau upload ra sao, và 1000 user xem thì traffic được CDN gánh như thế nào.

Phần nhận định Google Drive là peer-to-peer chưa chắc đúng. Hiện tượng load nhanh trong cùng mạng LAN có thể đến từ browser cache, CDN edge cache, proxy cache, cache của ứng dụng hoặc cơ chế cache nội bộ khác. Khi trả lời phỏng vấn, nên tránh kết luận P2P nếu không có bằng chứng.

### Điểm Đúng

- Biết không nên xử lý video nặng như file avatar.
- Nghĩ tới S3/object storage để tránh lưu file lớn trên backend server.
- Nghĩ tới upload theo từng phần, phù hợp với multipart upload.
- Nghĩ tới streaming/range để user không phải tải toàn bộ video trước khi xem.
- Nhận ra cache có ảnh hưởng lớn khi nhiều user cùng mở một video.

### Điểm Thiếu Hoặc Sai

- Chưa nói rõ backend không nên nhận trực tiếp file 10GB rồi mới upload lên S3. Nếu làm vậy, backend vẫn dễ sập vì bandwidth, memory, timeout, connection lâu và retry khó.
- Chưa nêu **pre-signed URL** hoặc **direct multipart upload**, đây là ý quan trọng nhất cho phần upload.
- Chưa có bước lưu metadata: video id, owner, size, status, object key, upload parts, duration, encoding status.
- Chưa có async processing: sau khi upload xong cần queue job để transcode, tạo thumbnail, tạo HLS/DASH segments.
- Chưa có CDN. Với 1000 user cùng xem, nếu tất cả đọc từ backend hoặc origin storage thì backend/origin có thể quá tải và latency cao.
- `start=xxx&end=yyy` là ý gần đúng, nhưng cách chuẩn hơn là HTTP `Range` header hoặc video streaming qua HLS/DASH chunks.
- Chưa nói về cache invalidation/versioning. Vấn đề "load file cũ" nên được giải bằng versioned object key, cache-control và invalidation policy, không chỉ mở ẩn danh.
- Chưa có failure handling: retry từng part, resume upload, timeout, idempotent complete upload, cleanup multipart upload dang dở.
- Chưa có security/abuse: auth, quota file size, rate limit, signed URL hết hạn, malware scan, kiểm soát quyền xem.

### Phản Biện Thiết Kế

Nếu backend nhận request upload 10GB rồi stream tiếp sang S3, backend vẫn phải giữ kết nối rất lâu và tiêu tốn băng thông gấp đôi: client -> backend và backend -> S3. Khi nhiều user upload cùng lúc, server dễ nghẽn network, thread/connection pool và timeout. Thiết kế tốt hơn là để client upload trực tiếp lên S3 bằng pre-signed URLs, backend chỉ cấp quyền và lưu metadata.

Nếu 1000 user cùng xem video mà backend tự đọc S3 rồi stream về từng user, backend lại trở thành bottleneck. Video là dữ liệu tĩnh lớn, nên đường đi tốt hơn là client -> CDN -> object storage. Backend chỉ tham gia bước authorize và trả playback URL/token.

Nếu chỉ dùng range request trên file MP4 gốc, có thể xem được nhưng chưa tối ưu cho nhiều thiết bị và mạng yếu. Với video production, nên transcode thành nhiều bitrate và cắt thành HLS/DASH segments để player tự chọn chất lượng phù hợp.

### Gợi Ý Nâng Cấp

Thiết kế nên tách hai flow:

1. **Upload flow**
  - Client gọi backend tạo upload session.
  - Backend kiểm tra auth/quota/file size, tạo video record ở trạng thái `uploading`.
  - Backend trả pre-signed URLs cho multipart upload.
  - Client upload từng part trực tiếp lên S3.
  - Client báo complete, backend xác nhận với S3 và chuyển trạng thái sang `uploaded`.
  - Backend đẩy job vào queue để xử lý video.
2. **Playback flow**
  - Worker transcode video thành nhiều resolution/bitrate.
  - Worker tạo HLS/DASH segments và manifest.
  - Segments được lưu ở object storage sau CDN.
  - User mở video thì gọi backend để kiểm tra quyền.
  - Backend trả signed CDN URL hoặc playback token.
  - Player tải manifest và từng segment từ CDN, không đi qua backend.

### Lời Giải Mẫu Ngắn Gọn

Với video 10GB, backend không nên nhận và proxy toàn bộ file. Backend chỉ tạo upload session, kiểm tra quyền/quota và trả pre-signed URLs để client multipart upload trực tiếp lên S3. Client upload từng part, có thể retry/resume từng part nếu lỗi. Sau khi upload xong, backend lưu metadata và enqueue job để worker transcode video, tạo thumbnail, cắt thành HLS/DASH segments nhiều bitrate rồi lưu lại object storage.

Khi 1000 user cùng xem, backend không stream video trực tiếp. Backend chỉ authorize request và trả signed playback URL. Video manifest và segments được serve qua CDN, origin là S3. CDN cache các segment hot, nên phần lớn traffic không chạm backend và cũng giảm tải origin. Cần thêm rate limit, quota, signed URL hết hạn, cleanup upload dang dở, retry job, cache-control/versioned key và monitoring cho upload failure, transcoding failure, CDN hit ratio.

### Bài Học Rút Ra

- Với file lớn, nguyên tắc quan trọng là **backend không nằm trên data path của bytes lớn**.
- Upload lớn nên dùng **direct multipart upload** qua object storage.
- Xem video cho nhiều user nên dùng **CDN + HLS/DASH segments**, không dùng backend làm video server.
- Range request là nền tảng đúng, nhưng với video production nên nghĩ thêm adaptive bitrate streaming.
- Cache nhanh là tốt, nhưng phải có cache-control, versioning và invalidation để tránh phục vụ file cũ.

## Những Vấn Đề Tôi Cần Ôn

| Vấn đề | Dấu hiệu trong đề | Câu cần nhớ |
| --- | --- | --- |
| Backend proxy file lớn | Upload video 10GB | Backend chỉ cấp quyền và metadata, bytes lớn đi trực tiếp client -> object storage. |
| Direct multipart upload | File rất lớn, upload có thể fail giữa chừng | Dùng pre-signed URL, multipart upload, retry/resume từng part. |
| Video playback nhiều user | 1000 user cùng mở video | Playback đi qua CDN, backend chỉ authorize và trả signed playback URL. |
| Adaptive streaming | Video mp4 lớn, network người xem khác nhau | Production video nên dùng HLS/DASH segments nhiều bitrate. |
| Cache stale | Origin đổi nhưng client vẫn thấy file cũ | Dùng cache-control, versioned object key và invalidation policy. |
| Security/abuse | Upload file lớn, quyền xem video | Thêm auth, quota, rate limit, malware scan, signed URL hết hạn. |

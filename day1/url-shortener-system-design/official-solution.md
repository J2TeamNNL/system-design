# Lời Giải Mẫu

## Cách Hiểu Đề

URL shortener có hai luồng chính: tạo URL ngắn từ URL dài và chuyển hướng từ URL ngắn về URL gốc.

Luồng redirect thường có lưu lượng lớn hơn rất nhiều so với luồng tạo link, nên trọng tâm là tra cứu nhanh, sẵn sàng cao và không để database chính bị quá tải bởi các request đọc lặp lại.

## Mục Tiêu Hệ Thống

- Tạo URL ngắn ổn định và không trùng.
- Redirect nhanh với độ trễ thấp.
- Chịu được lượng đọc lớn, đặc biệt với link hot.
- Hỗ trợ trạng thái link như active, expired hoặc disabled.
- Có kiểm soát abuse ở mức cơ bản như spam, phishing hoặc tạo link quá nhiều.

## Thiết Kế Hệ Thống

Hệ thống nên tách create path và redirect path.

Create path ít traffic hơn, tập trung vào validate URL, tạo short code và ghi mapping bền vững. Redirect path là đường nóng, cần cache phía trước database để trả kết quả nhanh.

Short code có thể sinh từ một ID duy nhất rồi encode bằng Base62. Cách này dễ kiểm soát collision hơn so với hash thuần, vì hệ thống kiểm soát nguồn sinh ID.

## Dữ Liệu Và Lưu Trữ

Dữ liệu cốt lõi là mapping từ short code sang URL gốc, kèm trạng thái, thời điểm tạo, thời điểm hết hạn và thông tin owner nếu có.

Access pattern chính là tra cứu theo short code. Vì vậy storage, cache và partitioning nên tối ưu cho lookup `code -> original URL`. Analytics hoặc click event không nên ghi đồng bộ trên redirect path; nên đẩy sang luồng log/event riêng.

## Luồng Chính

1. Người dùng gửi URL dài.
2. Hệ thống validate URL, kiểm tra abuse/quota nếu cần.
3. Hệ thống sinh short code duy nhất và lưu mapping.
4. Khi người dùng truy cập short code, hệ thống kiểm tra cache.
5. Nếu cache hit, redirect ngay.
6. Nếu cache miss, hệ thống đọc storage chính, kiểm tra trạng thái/hết hạn, set cache rồi redirect.
7. Sự kiện click được ghi bất đồng bộ nếu cần analytics.

## Bottlenecks Và Failure Handling

- Redirect path dễ thành bottleneck; cache giúp giảm tải database và giảm latency.
- Link hot có thể tạo hot key; có thể dùng cache phân tán và local cache ngắn hạn.
- Cache down cần fallback về database nhưng phải có rate limit/circuit breaker để tránh đập vỡ database.
- Database read fail có thể trả lỗi rõ ràng hoặc fallback cache stale nếu policy cho phép.
- Short code collision phải được xử lý bằng nguồn ID duy nhất hoặc retry khi phát hiện trùng.
- Link spam/phishing cần rate limit, blocklist và trạng thái disabled.

## Chú Thích Thuật Ngữ

- `URL`: địa chỉ tài nguyên trên web.
- `URL shortener`: hệ thống rút gọn URL.
- `redirect`: chuyển hướng truy cập.
- `short code`: mã ngắn đại diện cho URL dài.
- `cache`: lớp lưu tạm dữ liệu để đọc nhanh.
- `cache hit`: đọc thấy dữ liệu trong cache.
- `cache miss`: không thấy dữ liệu trong cache.
- `hot key`: key bị truy cập quá nhiều.
- `partitioning`: chia dữ liệu thành nhiều phần để scale.
- `Base62`: cách mã hóa dùng chữ hoa, chữ thường và số.
- `circuit breaker`: cơ chế ngắt tạm để bảo vệ hệ thống phía sau.

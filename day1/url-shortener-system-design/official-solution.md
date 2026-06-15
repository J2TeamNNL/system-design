# Lời Giải Mẫu

## Cách Hiểu Đề

URL shortener có hai flow chính:

- Tạo short link từ URL dài.
- Redirect từ short code về URL gốc.

Redirect thường là path quan trọng nhất vì traffic đọc lớn, cần nhanh và sẵn sàng cao.

## Requirements

Functional:

- Tạo short URL.
- Redirect short URL về original URL.
- Optional: custom alias, expiration, analytics, abuse report.

Non-functional:

- Redirect latency thấp, ví dụ p95 dưới 50-100ms ở region gần.
- High availability cho redirect.
- Scale đọc lớn hơn ghi.
- Không collision short code.
- Chống spam và link độc hại ở mức cơ bản.

## API

```text
POST /urls
Body: { "longUrl": "...", "expiresAt": optional }
Response: { "shortUrl": "https://sho.rt/abc123" }

GET /{code}
Response: 301/302 Location: longUrl
```

## Data Model

```text
ShortUrl {
  code: string
  longUrl: string
  userId: string optional
  createdAt: timestamp
  expiresAt: timestamp optional
  status: active | disabled
}
```

Primary lookup là `code -> longUrl`, nên partition/shard theo `code`.

## Generate Short Code

Một cách đơn giản và chắc chắn:

1. Sinh unique numeric ID bằng ID generator phân tán hoặc database sequence theo shard.
2. Encode ID bằng Base62 để ra short code.
3. Lưu mapping `code -> longUrl`.

Hash URL cũng được nhưng phải xử lý collision. ID + Base62 dễ giải thích hơn trong phỏng vấn.

## Architecture

```text
Client -> Load Balancer -> API Servers -> Cache -> Database
                                      -> ID Generator
```

Redirect flow:

1. Request `GET /{code}` vào API edge/app.
2. Check Redis/cache theo `code`.
3. Cache hit: trả redirect ngay.
4. Cache miss: đọc DB, validate status/expiration, set cache, trả redirect.

Create flow:

1. Validate URL, auth/rate limit nếu có user.
2. Generate ID/code.
3. Lưu DB.
4. Trả short URL.

## Scale Và Bottlenecks

- Read-heavy nên cache rất quan trọng.
- Hot link có thể tạo hot key; cache cluster và local cache ngắn hạn có thể giúp giảm load.
- Database shard theo `code` để scale storage/throughput.
- Multi-region có thể dùng replication cho read path; create path cần chọn consistency rõ hơn.
- Analytics không nên ghi đồng bộ trên redirect path; đẩy event vào queue/log stream.

## Failure Handling Và Abuse

- Nếu cache down, fallback DB nhưng có circuit breaker/rate limit để tránh DB bị đập vỡ.
- Nếu DB read fail, trả lỗi rõ hoặc fallback cache stale có giới hạn nếu chấp nhận.
- Rate limit tạo link để chống spam.
- Validate scheme/domain, blocklist malware/phishing nếu scope yêu cầu.
- Expired/disabled link trả 404/410.

## Câu Trả Lời Phỏng Vấn 3-5 Phút

Tôi sẽ tách hệ thống thành create path và redirect path. Create path validate URL, generate unique ID, encode Base62 thành short code rồi lưu mapping vào database. Redirect path là read-heavy nên request vào app sẽ check cache trước; cache hit thì trả 301/302 ngay, cache miss thì đọc DB theo code, validate expiration/status, set cache rồi redirect.

Database có thể shard theo short code vì query chính là `code -> longUrl`. Với traffic lớn, Redis/cache cluster giảm tải DB, còn hot link có thể dùng local cache ngắn hạn. Analytics không ghi đồng bộ trong redirect path mà gửi event vào queue/log stream. Tôi cũng thêm rate limit, spam/malware checks, expiration, disabled status và monitoring cho cache hit ratio, redirect latency, DB errors.

# Nhật Ký Tự Luyện Và Chữa Bài System Design

Repo này dùng để tự luyện system design hằng ngày. Người học tự viết đề, assumptions và lời giải trước; AI đóng vai reviewer/mentor để chấm, phản biện, chữa bài và gợi ý cách trình bày tốt hơn trong phỏng vấn.

Mục tiêu không phải là để AI giải thay. Mục tiêu là rèn tư duy: đọc đề, đặt câu hỏi, tự thiết kế, nhận feedback, sửa điểm yếu và tích lũy bài học qua từng ngày.

## Mục Tiêu

- Lưu lại lời giải system design do người học tự làm.
- Chấm bài theo góc nhìn phỏng vấn backend/system design.
- Chỉ ra điểm đúng, điểm thiếu, hiểu nhầm và rủi ro trong thiết kế.
- Rèn thói quen phản biện assumptions, bottlenecks, tradeoffs và failure cases.
- Tạo nhật ký học tập theo thư mục `day1/`, `day2/`, `day3/`, v.v.
- Dùng AI như người chấm bài và người hướng dẫn, không dùng AI để bỏ qua quá trình suy nghĩ.

## Workflow Học Mỗi Ngày

1. Người học tạo thư mục bài trong `dayN/problem-slug/`.
2. Người học ghi đề vào `question.md`.
3. Người học tự viết lời giải vào `my-solution.md` trước khi xem lời giải mẫu.
4. AI đọc bài và xác nhận lại cách hiểu đề.
5. AI chấm điểm theo thang `/10` và append kết quả vào chính `my-solution.md`.
6. AI chỉ ra điểm mạnh, điểm yếu, phần thiếu và phần sai.
7. AI phản biện assumptions, data flow, bottlenecks và tradeoffs.
8. AI đề xuất hướng thiết kế tốt hơn, ưu tiên đơn giản và đúng bản chất.
9. AI chốt những vấn đề cần ôn ngay trong file bài làm.
10. Người học đọc `official-solution.md` để tham khảo lời giải mẫu chuẩn hơn.
11. Khi cần ôn lại, dùng quiz theo bài, theo ngày hoặc toàn khoá học.

Nguyên tắc quan trọng: AI phải chấm lời giải hiện có trước khi đưa lời giải mẫu. Không nhảy thẳng vào đáp án hoàn chỉnh.

## Khi User Gửi Ảnh Đề Bài

Nếu người học gửi ảnh đề bài thay vì text:

1. AI đọc `README.md`.
2. AI OCR/trích xuất chữ từ ảnh.
3. AI trả lại nguyên văn đề đã trích xuất để người học xác nhận.
4. Nếu OCR chưa chắc, AI nói rõ phần chưa chắc.
5. Sau khi đề đã rõ, người học nên tự làm trước.
6. AI chỉ chấm/chữa khi đã có lời giải hoặc khi người học yêu cầu giải mẫu rõ ràng.

Workflow ảnh chỉ là phụ trợ. Trọng tâm repo vẫn là tự làm rồi chữa bài.

## Cấu Trúc Thư Mục

```text
.
├── README.md
├── AGENTS.md
├── .agents/
│   └── skills/
│       ├── sd-grade/
│       │   └── SKILL.md
│       └── sd-quiz/
│           └── SKILL.md
├── day1/
│   ├── video-upload/
│   │   ├── question.md
│   │   ├── my-solution.md
│   │   └── official-solution.md
│   └── url-shortener-system-design/
│       ├── question.md
│       └── official-solution.md
├── day2/
│   └── scheduling-assignment/
│       ├── question.md
│       └── official-solution.md
└── dayN/
    └── problem-name/
        ├── question.md
        ├── my-solution.md
        └── official-solution.md
```

Mỗi bài học dùng kebab-case và lưu theo mẫu:

```text
dayN/problem-name/
```

Ví dụ:

```text
day2/rate-limiter-system-design/
day3/news-feed-system-design/
day4/video-upload-system-design/
```

## Format Gợi Ý Cho Một Bài

Mỗi thư mục bài có các file sau. `my-solution.md` có thể chưa tồn tại nếu bài đó chỉ mới có đề và lời giải mẫu.

### `question.md`

```markdown
# Problem Name

## Đề

## Vấn Đề Cần Nhận Ra

- ...
```

`Vấn Đề Cần Nhận Ra` không phải đáp án. Đây là gợi ý pattern từ đề: scale, bottleneck, consistency, failure mode, abuse/security hoặc tradeoff chính.

### `my-solution.md`

```markdown
# Lời Giải Của Tôi

## Assumptions

## Kiến Trúc Đề Xuất

## Bottlenecks / Tradeoffs

## Câu Hỏi Còn Lăn Tăn
```

Đây là bài làm thật hoặc bài tham khảo của người học. Khi chạy `$sd-grade`, phần chấm/chữa và `Những Vấn Đề Tôi Cần Ôn` sẽ được append vào chính file này.

Nếu bạn pull repo về để tự luyện, hãy viết đè `my-solution.md` trong máy/fork của bạn rồi chạy command chấm. Không gửi bài làm cá nhân của bạn lên upstream trừ khi bạn cố ý muốn chia sẻ.

### `official-solution.md`

File này là lời giải mẫu chuẩn hơn để tham khảo sau khi đã tự làm và chấm bài.

```markdown
# Lời Giải Mẫu

## Cách Hiểu Đề

## Thiết Kế Ngắn Gọn

## Tradeoffs

## Câu Trả Lời Phỏng Vấn 3-5 Phút
```

## Format Chấm Bài Chuẩn

Khi chữa một bài, AI nên trả lời theo cấu trúc:

```markdown
## Điểm Tổng Quan

## Nhận Xét Nhanh

## Điểm Đúng

## Điểm Thiếu Hoặc Sai

## Phản Biện Thiết Kế

## Gợi Ý Nâng Cấp

## Lời Giải Mẫu Ngắn Gọn

## Bài Học Rút Ra
```

Chấm nghiêm nhưng phải giúp người học biết sửa gì ngay.

## AI Agent Skills

Repo có 2 skill trong `.agents/skills/`:

- `$sd-grade`: chấm một bài và append kết quả vào `my-solution.md` hoặc file answer được chỉ định.
- `$sd-quiz`: tạo flashcard và trắc nghiệm để ôn theo bài, theo ngày hoặc toàn khoá học.

Codex sẽ tự scan repo-scoped skills khi mở repo. Nếu skill mới chưa xuất hiện ngay, hãy mở chat mới hoặc restart Codex.

Ví dụ dùng command:

```text
$sd-grade TARGET=day1/video-upload
$sd-grade TARGET=day1/video-upload ANSWER=my-solution.md
$sd-quiz TARGET=day1/video-upload
$sd-quiz DAY=day1
$sd-quiz SCOPE=course OUTPUT=quizzes/course-quiz.md
```

Nếu `$sd-grade` thấy file bài làm đã có phần chấm/chữa, skill phải hỏi lại trước khi append hoặc thay thế. Nếu `$sd-quiz` chưa đủ dữ kiện về phạm vi hoặc nơi lưu quiz, skill phải hỏi lại trước khi viết file.

## Rubric Chấm Bài

Một lời giải system design tốt cần được đánh giá trên các nhóm sau:

- Hiểu đúng đề và core problem.
- Tách functional requirements, non-functional requirements và optional features.
- Assumptions đủ cụ thể: scale, traffic, latency, availability, consistency, data size.
- Capacity estimate có dẫn đến quyết định kiến trúc.
- API và data model phục vụ đúng query pattern.
- High-level architecture có lý do cho từng component.
- Core flows rõ happy path và edge cases quan trọng.
- Bottlenecks và tradeoffs thực tế.
- Failure handling có timeout, retry, backpressure, idempotency hoặc fallback khi phù hợp.
- Security/abuse prevention có auth, rate limit, quota, privacy khi cần.
- Final interview answer ngắn, mạch lạc, nói được trong 3-5 phút.

## Cách Dùng AI Hiệu Quả

Prompt tốt khi đã tự làm bài:

```text
Tôi mới làm xong bài này. Hãy chấm nghiêm theo góc nhìn phỏng vấn senior backend/system design.
Chỉ ra điểm đúng, điểm thiếu, hiểu nhầm, ưu nhược, phản biện và đề xuất lời giải tốt hơn.
```

Prompt nên tránh:

```text
Giải bài này.
```

Nếu cần lời giải mẫu, hãy yêu cầu sau khi đã nhận feedback để không bỏ qua bước học quan trọng nhất.

## Roadmap Học Gợi Ý

| Ngày | Chủ đề | Trọng tâm |
| --- | --- | --- |
| Day 1 | Upload / URL Shortener | Object storage, cache, ID, read-heavy |
| Day 2 | Rate Limiter | Token bucket, sliding window, Redis |
| Day 3 | Pastebin | Storage, TTL, access pattern |
| Day 4 | Notification System | Queue, retry, delivery state |
| Day 5 | News Feed | Fanout, ranking, cache |
| Day 6 | Chat System | WebSocket, ordering, presence |
| Day 7 | File Storage | Metadata, object storage, consistency |
| Day 8 | Search Autocomplete | Prefix index, cache, ranking |
| Day 9 | Distributed Cache | Eviction, replication, consistent hashing |
| Day 10 | Video Streaming | Chunking, CDN, adaptive bitrate |
| Day 11 | Payment System | Idempotency, consistency, audit log |
| Day 12 | Ride Hailing | Geo index, matching, real-time updates |
| Day 13 | Ad Click Aggregation | Stream processing, deduplication |
| Day 14 | Metrics Monitoring | Time-series storage, alerting |

Sau Day 14, có thể lặp lại chủ đề cũ với constraints khó hơn: traffic lớn hơn, multi-region, stricter latency, disaster recovery hoặc cost optimization.

## Quy Ước

- Viết tiếng Việt có dấu đầy đủ.
- Dùng thuật ngữ tiếng Anh khi đó là thuật ngữ chuẩn trong system design.
- Không sửa `CLAUDE.md` nếu có, trừ khi người dùng yêu cầu rõ.
- Không sửa `official-solution.md` nếu nhiệm vụ chỉ yêu cầu chấm/chữa.
- Khi chấm bài, append vào file bài làm, mặc định là `my-solution.md`.
- Không dùng `keywords.md` riêng. Keyword/pattern từ đề nằm trong `question.md`; vấn đề cần ôn sau chấm nằm trong file bài làm.
- Không commit git nếu người dùng chưa yêu cầu rõ.
- Ưu tiên feedback có reasoning, tradeoff và hành động sửa cụ thể hơn là liệt kê công nghệ.

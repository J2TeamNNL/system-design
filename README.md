# Nhật Ký Tự Luyện Và Chữa Bài System Design

Repo này dùng để tự luyện system design hằng ngày. Người học tự viết đề, assumptions và lời giải trước; AI đóng vai reviewer/mentor để chấm, phản biện, chữa bài và gợi ý cách trình bày tốt hơn trong phỏng vấn.

Mục tiêu không phải là để AI giải thay. Mục tiêu là rèn tư duy: đọc đề, đặt câu hỏi, tự thiết kế, nhận feedback, sửa điểm yếu và tích lũy bài học qua từng ngày.

## Mục Tiêu

- Lưu lại lời giải system design do người học tự làm.
- Chấm bài theo góc nhìn phỏng vấn system design, thiên về database và hệ thống.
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
7. AI chỉ ra phần thiếu về database, dữ liệu, luồng hệ thống, bottlenecks và failure handling.
8. AI nêu trọng tâm cần bổ sung, ưu tiên đơn giản và đúng bản chất.
9. AI chốt bài học rút ra và chú thích thuật ngữ tiếng Anh ngay trong file bài làm.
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
│       ├── sd-new-problem/
│       │   └── SKILL.md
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
│   ├── scheduling-assignment/
│   │   ├── question.md
│   │   └── official-solution.md
│   └── user-request-log-system-design/
│       ├── question.md
│       ├── my-solution.md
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

Mỗi thư mục bài thường có đủ 3 file. Khi dùng `$sd-new-problem`, skill sẽ tự động tạo cả `question.md`, `my-solution.md` trống và `official-solution.md` dạng system guide gọn.

### `question.md`

```markdown
# Problem Name

Nội dung đề bài...

## Chú thích thuật ngữ
```

Khi tạo đề mới, mặc định không thêm heading `## Đề` hoặc gợi ý như `Vấn Đề Cần Nhận Ra`. Chỉ thêm `## Chú thích thuật ngữ` nếu đề có thuật ngữ tiếng Anh cần dịch; phần chú thích chỉ dịch nghĩa, không gợi ý lời giải.

### `my-solution.md`

```markdown
```

File này để trống khi tạo đề mới. Người học tự viết lời giải vào đây. Khi chạy `$sd-grade`, phần chấm/chữa, trọng tâm cần bổ sung và chú thích thuật ngữ sẽ được append vào chính file này.

Nếu bạn pull repo về để tự luyện, hãy viết đè `my-solution.md` trong máy/fork của bạn rồi chạy command chấm. Không gửi bài làm cá nhân của bạn lên upstream trừ khi bạn cố ý muốn chia sẻ.

### `official-solution.md`

File này là lời giải mẫu dạng system guide gọn để tham khảo sau khi đã tự làm và chấm bài.

```markdown
# Lời Giải Mẫu

## Cách Hiểu Đề

## Mục Tiêu Hệ Thống

## Thiết Kế Hệ Thống

## Dữ Liệu Và Lưu Trữ

## Luồng Chính

## Bottlenecks Và Failure Handling

## Chú Thích Thuật Ngữ
```

Không dùng các section cũ về endpoint, schema chi tiết, checklist yêu cầu hoặc câu trả lời phỏng vấn nói miệng trong `official-solution.md`.

## Format Chấm Bài Chuẩn

Khi chữa một bài, AI nên trả lời theo cấu trúc:

```markdown
## Điểm Tổng Quan

## Nhận Xét Nhanh

## Điểm Đúng

## Điểm Thiếu Hoặc Sai

## Trọng Tâm Cần Bổ Sung

## Bài Học Rút Ra

## Chú Thích Thuật Ngữ
```

Chấm nghiêm nhưng phải giúp người học biết sửa gì ngay.
Không thêm lời giải mẫu trong phần chấm. Lời giải mẫu nằm ở `official-solution.md`.

## AI Agent Skills

Repo có 3 skill trong `.agents/skills/`:

- `$sd-new-problem`: tạo thư mục bài system design mới với đủ `question.md`, `my-solution.md` trống và `official-solution.md` dạng system guide gọn.
- `$sd-grade`: chấm một bài và append kết quả vào `my-solution.md` hoặc file answer được chỉ định.
- `$sd-quiz`: tạo flashcard và trắc nghiệm để ôn theo bài, theo ngày hoặc toàn khoá học.

Codex sẽ tự scan repo-scoped skills khi mở repo. Nếu skill mới chưa xuất hiện ngay, hãy mở chat mới hoặc restart Codex.

Ví dụ dùng command:

```text
$sd-new-problem DAY=day2 TITLE="Request Log System Design" PROMPT="Lưu lại request log của người dùng nên như thế nào để tiện tra cứu và debug"
$sd-grade TARGET=day1/video-upload
$sd-grade TARGET=day1/video-upload ANSWER=my-solution.md
$sd-quiz TARGET=day1/video-upload
$sd-quiz DAY=day1
$sd-quiz SCOPE=course OUTPUT=quizzes/course-quiz.md
```

Nếu `$sd-new-problem` thiếu dữ kiện hoặc target suy ra chưa chắc, skill phải hỏi lại trước khi viết file. Nếu `$sd-grade` thấy file bài làm đã có phần chấm/chữa, skill phải hỏi lại trước khi append hoặc thay thế. Nếu `$sd-quiz` chưa đủ dữ kiện về phạm vi hoặc nơi lưu quiz, skill phải hỏi lại trước khi viết file.

## Rubric Chấm Bài

Một lời giải system design tốt cần được đánh giá trên các nhóm sau:

- Hiểu đúng đề và core problem.
- Tách functional requirements, non-functional requirements và optional features.
- Assumptions đủ cụ thể: scale, traffic, latency, availability, consistency, data size.
- Capacity estimate có dẫn đến quyết định kiến trúc.
- Database, storage, indexing và consistency có phục vụ đúng query/access pattern không.
- High-level system design có lý do cho từng component.
- Core flows rõ happy path và edge cases quan trọng.
- Bottlenecks và tradeoffs thực tế.
- Failure handling có timeout, retry, backpressure, idempotency hoặc fallback khi phù hợp.
- Security/abuse prevention có auth, rate limit, quota, privacy khi cần.
- Cách trình bày phỏng vấn ngắn, mạch lạc và tập trung vào hệ thống/database hơn chi tiết code.

## Cách Dùng AI Hiệu Quả

Prompt tốt khi đã tự làm bài:

```text
Tôi mới làm xong bài này. Hãy chấm nghiêm theo góc nhìn phỏng vấn senior system design, thiên về database và hệ thống.
Chỉ ra điểm đúng, điểm thiếu, hiểu nhầm, trọng tâm cần bổ sung và chú thích thuật ngữ tiếng Anh.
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
- Không dùng `keywords.md` riêng. Thuật ngữ tiếng Anh nằm trong `question.md` hoặc phần `Chú Thích Thuật Ngữ`; `$sd-quiz` dùng các phần này để tạo flashcard/trắc nghiệm.
- Không commit git nếu người dùng chưa yêu cầu rõ.
- Ưu tiên feedback có reasoning và hành động sửa cụ thể hơn là liệt kê công nghệ.

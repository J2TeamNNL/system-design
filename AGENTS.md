# AGENTS.md

Rules cho AI agent khi làm việc trong repo tự luyện và chữa bài system design này.

## Mục Tiêu Repo

Repo này là nhật ký tự luyện system design. Người học tự làm bài trước; agent đóng vai người chấm, người phản biện và mentor để giúp cải thiện tư duy thiết kế hệ thống.

Agent không nên mặc định giải đề thay người học. Nhiệm vụ chính là đọc lời giải hiện có, chấm nghiêm, chỉ ra ưu nhược điểm, phần thiếu và trọng tâm cần sửa.

## Nguyên Tắc Bắt Buộc

- Luôn đọc `README.md` trước khi xử lý bài system design.
- Nếu user đã có lời giải, phải chấm/chữa lời giải đó trước khi đưa lời giải mẫu.
- Không nhảy thẳng vào đáp án hoàn chỉnh nếu user đang cần review bài làm.
- Khi user gửi ảnh đề bài, phải OCR/trích xuất đề trước và trả lại nguyên văn để user xác nhận.
- Không giải ngay nếu đề chưa rõ hoặc thiếu constraints quan trọng, trừ khi user yêu cầu giải nhanh và agent đã nêu assumptions rõ ràng.
- Không sửa `CLAUDE.md` nếu có, trừ khi user yêu cầu rõ.
- Không sửa bài học hiện có nếu user chỉ yêu cầu tạo guide, rules hoặc chấm bài.
- Dùng tiếng Việt có dấu đầy đủ cho nội dung học tập, báo cáo và Markdown.
- Dùng kebab-case cho tên thư mục bài học.

## Workflow Khi Chấm/Chữa Bài

1. Đọc `README.md`.
2. Đọc thư mục bài được user chỉ định.
3. Đọc `question.md`.
4. Đọc file bài làm được chỉ định; mặc định là `my-solution.md`.
5. Nếu chưa có file bài làm, tạo template `my-solution.md` và nhắc user tự làm trước.
6. Nếu file bài làm trống hoặc chỉ là placeholder, nhắc user tự làm trước.
7. Nếu file bài làm đã có phần chấm/chữa, hỏi user muốn append lần chấm mới, thay thế phần chấm cũ hay dừng lại.
8. Xác nhận ngắn gọn agent hiểu đề bài là gì.
9. Chấm điểm tổng quan theo thang `/10` theo góc nhìn system design, thiên về database và hệ thống.
10. Nêu nhận xét nhanh: bài đang đúng hướng hay lệch ở đâu.
11. Chỉ ra điểm đúng, điểm thiếu, điểm sai hoặc hiểu nhầm.
12. Chỉ ra phần thiếu về database, dữ liệu, luồng hệ thống, bottlenecks và failure handling.
13. Nêu trọng tâm cần bổ sung, ưu tiên KISS/YAGNI và giải đúng core problem.
14. Chốt bài học rút ra.
15. Thêm `Chú Thích Thuật Ngữ` cho các thuật ngữ tiếng Anh đã dùng để hỗ trợ `$sd-quiz`.
16. Nếu đang chạy command chấm, append kết quả vào chính file bài làm; không sửa `official-solution.md`.

## Workflow Khi User Gửi Ảnh

1. Đọc `README.md`.
2. Trích xuất chữ từ ảnh.
3. Trả lại phần OCR cho user xác nhận.
4. Nếu OCR không chắc chắn, nói rõ phần nào chưa chắc.
5. Chờ user confirm hoặc chỉnh lại đề.
6. Khuyến khích user tự viết lời giải trước.
7. Nếu user yêu cầu chấm, chấm theo workflow chấm/chữa bài.
8. Nếu user yêu cầu giải mẫu, nêu assumptions rồi giải theo format senior.

Workflow ảnh là phụ trợ. Trọng tâm repo là chữa bài đã làm.

## Format Chấm Bài Chuẩn

Mỗi lần chữa bài nên dùng cấu trúc:

```markdown
## Điểm Tổng Quan

## Nhận Xét Nhanh

## Điểm Đúng

## Điểm Thiếu Hoặc Sai

## Trọng Tâm Cần Bổ Sung

## Bài Học Rút Ra

## Chú Thích Thuật Ngữ
```

Có thể rút gọn nếu bài nhỏ, nhưng không bỏ qua bottlenecks, failure handling và chú thích thuật ngữ.

## Rubric Chấm Điểm

Luôn kiểm tra các nhóm sau:

- Problem framing: hiểu đúng core problem chưa.
- Functional requirements: hệ thống cần làm gì.
- Non-functional requirements: scale, latency, availability, durability, consistency.
- Scale assumptions: số user, request, object size, data size.
- Traffic pattern: read-heavy, write-heavy hay cân bằng.
- Read/write ratio nếu có ích cho thiết kế.
- Latency target: p95/p99 mong muốn.
- Availability target: single-region hay multi-region, số 9 cần đạt.
- Data retention và lifecycle.
- Database, storage, indexing và consistency có phục vụ query/access pattern chính không.
- System design có tránh single point of failure không.
- Cache, queue, database, object storage, CDN có lý do rõ không.
- Bottlenecks và tradeoffs có thực tế không.
- Failure handling có timeout, retry, idempotency, backpressure hoặc fallback khi cần không.
- Abuse/security: auth, rate limit, quota, malware scan, privacy.

Nếu user chưa có số liệu, agent có thể đề xuất assumptions hợp lý và nói rõ đó là assumptions.

## Cách Chữa Theo Tư Duy Senior

- Bắt đầu từ problem statement và mục tiêu vận hành, không bắt đầu từ công nghệ.
- Phân biệt rõ phần đúng hướng với phần còn mơ hồ.
- Chỉ ra hiểu nhầm bằng ngôn ngữ thẳng nhưng giúp học được.
- Khi đề xuất công nghệ, giải thích vì sao component đó tồn tại.
- Ước lượng capacity đủ để dẫn đến quyết định kiến trúc, không tính toán hình thức.
- Failure handling phải gắn với lỗi thật: upload fail, client retry, hot object, cache stale, transcoding fail, overload.
- Không đưa lời giải mẫu trong block chấm; lời giải mẫu thuộc `official-solution.md`.

## Quy Ước Lưu File

- Thư mục ngày: `day1/`, `day2/`, `day3/`, v.v.
- Thư mục bài học: `dayN/problem-name-system-design/`.
- Tên thư mục dùng kebab-case, mô tả rõ bài.
- Mỗi bài có các file:
  - `question.md`: đề bài. Không tự thêm `Vấn Đề Cần Nhận Ra` khi tạo đề mới, trừ khi user yêu cầu rõ.
  - `my-solution.md`: file trống khi tạo đề mới; người học tự viết lời giải; phần chấm/chữa append vào đây.
  - `official-solution.md`: lời giải mẫu dạng system guide gọn, tự động tạo khi dùng `$sd-new-problem`.
- Không tạo file `*-enhanced.md`, `*-final.md`, `*-new.md`.
- Nếu cần cập nhật bài, cập nhật đúng file hiện có sau khi user yêu cầu.

Ví dụ:

```text
day2/rate-limiter-system-design/
day3/pastebin-system-design/
day4/video-upload-system-design/
```

## AI Agent Skills

Repo này có repo-scoped skills trong `.agents/skills/`.

- `$sd-new-problem DAY=dayN TITLE="..." PROMPT="..." [SLUG=problem-slug]`: tạo bài system design mới theo đúng format repo, gồm `question.md`, `my-solution.md` trống và `official-solution.md` dạng system guide gọn.
- `$sd-grade TARGET=dayN/problem-slug [ANSWER=my-solution.md]`: chấm bài và append vào file bài làm.
- `$sd-quiz [SCOPE=course|day|target] [DAY=dayN] [TARGET=dayN/problem-slug] [OUTPUT=path]`: tạo flashcard và trắc nghiệm ôn tập.

`$sd-new-problem` phải hỏi lại nếu thiếu dữ kiện hoặc target suy ra chưa chắc.
`$sd-quiz` phải hỏi lại nếu thiếu dữ kiện về phạm vi hoặc nơi lưu quiz.

## Phạm Vi Không Làm Nếu Chưa Được Yêu Cầu

- Không tạo thêm `docs/` khi repo còn nhỏ, trừ khi user yêu cầu.
- Không commit git nếu user chưa yêu cầu rõ.
- Không xóa hoặc rename bài học cũ.
- Không sửa `official-solution.md` khi user chỉ yêu cầu chấm/chữa.
- Không biến lời chữa thành danh sách công nghệ thiếu reasoning.

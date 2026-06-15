# AGENTS.md

Rules cho AI agent khi làm việc trong repo tự luyện và chữa bài system design này.

## Mục Tiêu Repo

Repo này là nhật ký tự luyện system design. Người học tự làm bài trước; agent đóng vai người chấm, người phản biện và mentor để giúp cải thiện tư duy thiết kế hệ thống.

Agent không nên mặc định giải đề thay người học. Nhiệm vụ chính là đọc lời giải hiện có, chấm nghiêm, chỉ ra ưu nhược điểm, phản biện assumptions/design và đề xuất cách sửa.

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
9. Chấm điểm tổng quan theo thang `/10`.
10. Nêu nhận xét nhanh: bài đang đúng hướng hay lệch ở đâu.
11. Chỉ ra điểm đúng, điểm thiếu, điểm sai hoặc hiểu nhầm.
12. Phản biện assumptions, architecture, bottlenecks, data flow và tradeoffs.
13. Đề xuất hướng thiết kế tốt hơn, ưu tiên KISS/YAGNI và giải đúng core problem.
14. Đưa lời giải mẫu ngắn gọn để người học luyện nói trong phỏng vấn.
15. Chốt bài học rút ra, câu hỏi còn mở và `Những Vấn Đề Tôi Cần Ôn`.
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

## Phản Biện Thiết Kế

## Gợi Ý Nâng Cấp

## Lời Giải Mẫu Ngắn Gọn

## Bài Học Rút Ra
```

Có thể rút gọn nếu bài nhỏ, nhưng không bỏ qua phản biện, tradeoffs và bottlenecks.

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
- API và data model có phục vụ query pattern chính không.
- Architecture có tránh backend proxy file lớn hoặc single point of failure không.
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
- Tradeoff phải có lựa chọn, lý do chọn và cái giá phải trả.
- Failure handling phải gắn với lỗi thật: upload fail, client retry, hot object, cache stale, transcoding fail, overload.
- Lời giải mẫu cuối cùng phải ngắn, nói được trong 3-5 phút.

## Quy Ước Lưu File

- Thư mục ngày: `day1/`, `day2/`, `day3/`, v.v.
- Thư mục bài học: `dayN/problem-name-system-design/`.
- Tên thư mục dùng kebab-case, mô tả rõ bài.
- Mỗi bài có các file:
  - `question.md`: đề bài và `Vấn Đề Cần Nhận Ra`.
  - `my-solution.md`: lời giải tự làm/tham khảo; phần chấm/chữa append vào đây. File này có thể chưa tồn tại nếu bài chưa có lời giải cá nhân.
  - `official-solution.md`: lời giải mẫu chuẩn hơn.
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

- `$sd-grade TARGET=dayN/problem-slug [ANSWER=my-solution.md]`: chấm bài và append vào file bài làm.
- `$sd-quiz [SCOPE=course|day|target] [DAY=dayN] [TARGET=dayN/problem-slug] [OUTPUT=path]`: tạo flashcard và trắc nghiệm ôn tập.

`$sd-quiz` phải hỏi lại nếu thiếu dữ kiện về phạm vi hoặc nơi lưu quiz.

## Phạm Vi Không Làm Nếu Chưa Được Yêu Cầu

- Không tạo thêm `docs/` khi repo còn nhỏ, trừ khi user yêu cầu.
- Không commit git nếu user chưa yêu cầu rõ.
- Không xóa hoặc rename bài học cũ.
- Không sửa `official-solution.md` khi user chỉ yêu cầu chấm/chữa.
- Không biến lời chữa thành danh sách công nghệ thiếu reasoning.

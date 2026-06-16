---
name: sd-new-problem
description: Tạo bài system design mới trong repo học này. Dùng khi user muốn tạo thư mục dayN/problem-slug với question.md sạch, my-solution.md trống, và official-solution.md dạng system guide gọn từ một đề bài mới.
---

# SD New Problem

Tạo một bài system design mới đúng convention của repo `system-design`: đề bài sạch để tự luyện, file bài làm trống, và lời giải mẫu riêng để xem sau.

## 1. Guard Bắt Buộc

Trước khi tạo bài:

1. Đọc `README.md`.
2. Đọc `AGENTS.md`.
3. Chỉ tiếp tục nếu thư mục hiện tại là repo học system design có `README.md`, `AGENTS.md` và thư mục `day*/`.
4. Parse dữ kiện từ user request:
   - `DAY=dayN`
   - `TITLE=...`
   - `PROMPT=...` hoặc đề bài dạng free text
   - `SLUG=...` nếu user muốn slug cụ thể
5. Nếu thiếu `DAY`, thiếu đề bài, hoặc thiếu slug/title đủ rõ, hỏi lại trước khi viết file.
6. Luôn tạo đủ 3 file: `question.md`, `my-solution.md`, `official-solution.md`.
7. Trước khi ghi file, hỏi lại nếu đề bài bị mơ hồ, target path suy ra không chắc, hoặc request có thể hiểu theo nhiều cách.
8. Nếu target folder đã tồn tại, hỏi user muốn dừng, ghi đè hay cập nhật file cụ thể.

Không tạo file `*-enhanced.md`, `*-final.md`, `*-new.md`. Không commit git.

## 2. Resolve Target

- Target path là `{DAY}/{slug}/`.
- Nếu `SLUG` không được truyền, đề xuất slug kebab-case từ `TITLE` hoặc core topic trong đề.
- Slug nên mô tả rõ bài và thường kết thúc bằng `system-design` nếu phù hợp, ví dụ `request-log-system-design`.
- Tạo thư mục `DAY` nếu user xác nhận và thư mục chưa tồn tại.

## 3. File Cần Tạo

Luôn tạo `question.md`:

```markdown
# Problem Name

...

## Chú thích thuật ngữ

- `english term`: nghĩa tiếng Việt.
```

Không tự thêm `## Đề` hoặc `## Vấn Đề Cần Nhận Ra` vào đề bài mới. Chỉ thêm `## Chú thích thuật ngữ` nếu đề có thuật ngữ tiếng Anh cần dịch.

Luôn tạo `my-solution.md` là file trống thật. Không thêm placeholder, heading hoặc lời nhắc trong file này.

Luôn tạo `official-solution.md` có system guide gọn:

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

Không thêm các section cũ về endpoint, schema chi tiết, checklist yêu cầu hoặc câu trả lời phỏng vấn nói miệng.

## 4. Nội Dung Bài Mới

Khi viết `question.md`:

- Dùng tiếng Việt có dấu.
- Giữ đúng đề user đưa, chỉ chỉnh nhẹ cho rõ câu chữ nếu user đồng ý hoặc đề quá cụt.
- Không thêm hint, pattern, cạm bẫy, solution outline hoặc keyword gợi ý.
- Chú thích thuật ngữ tiếng Anh ở cuối file, chỉ dịch nghĩa, không gợi ý lời giải.
- Nếu đề mơ hồ, hỏi lại thay vì tự mở rộng quá nhiều.

Khi viết `official-solution.md`:

- Viết như một system guide để tham khảo sau khi đã tự làm, không phải câu trả lời nói miệng 3-5 phút.
- Tập trung vào database, storage, consistency, hệ thống, bottlenecks và failure handling.
- Nêu mục tiêu và constraints ở mức hệ thống, không liệt kê API/endpoint/tên bảng chi tiết.
- Phần `Dữ Liệu Và Lưu Trữ` mô tả nhóm dữ liệu, access pattern và consistency ở mức khái niệm; không tạo schema/tên bảng chi tiết.
- Phần `Chú Thích Thuật Ngữ` chỉ dịch thuật ngữ tiếng Anh đã dùng trong file.
- Ưu tiên KISS/YAGNI, có reasoning ngắn cho các component chính.

Không biến `official-solution.md` thành danh sách công nghệ hoặc bài chấm.

## 5. Validate

Sau khi tạo hoặc sửa file:

1. List target folder để chắc file đúng chỗ.
2. Chạy `git diff --check`.
3. Nếu vừa tạo/sửa skill, chạy quick validate cho skill đó nếu có thể:

```bash
python3 /Users/hangvalong/.codex/skills/.system/skill-creator/scripts/quick_validate.py .agents/skills/sd-new-problem
```

## 6. Final Report

Trả lời ngắn gọn:

- Target đã tạo.
- File đã tạo/cập nhật.
- Xác nhận `question.md`, `my-solution.md` trống và `official-solution.md` đã có system guide gọn.
- Cách gọi skill lần sau, ví dụ `$sd-new-problem DAY=day2 TITLE="..." PROMPT="..."`.

---
name: sd-grade
description: Chấm/chữa lời giải system design trong repo này và append feedback vào chính file bài làm. Dùng khi user muốn chấm bài, review bài làm, hoặc chạy workflow grade cho TARGET=dayN/problem-slug.
argument-hint: "TARGET=dayN/problem-slug [ANSWER=my-solution.md]"
---

# SD Grade

Chấm nghiêm một bài system design trong repo `system-design`, rồi append kết quả vào chính file bài làm.

## 1. Guard Bắt Buộc

Trước khi chấm:

1. Đọc `README.md`.
2. Chỉ tiếp tục nếu thư mục hiện tại là repo học system design có `README.md` và `AGENTS.md`.
3. Parse `TARGET=...` từ user request.
4. Parse `ANSWER=...` nếu có; default là `my-solution.md`.
5. `TARGET` phải là thư mục dạng `dayN/problem-slug`.
6. Đề bài chuẩn mới là `{TARGET}/question.md`.
7. File bài làm mặc định là `{TARGET}/my-solution.md`. Nếu không có `ANSWER` explicit, `my-solution.md` chưa tồn tại, nhưng `{TARGET}/solution.md` tồn tại từ layout cũ, dùng `solution.md` làm file bài làm cho lần chấm đó.
8. Nếu thiếu `TARGET`, target sai, hoặc thiếu `question.md`, dừng lại và nói rõ cần sửa gì.

Không chấm từ trí nhớ. Luôn đọc file thật.

## 2. Input

Đọc:

- `{TARGET}/question.md`
- file bài làm đã resolve
- `{TARGET}/official-solution.md` nếu có, chỉ dùng để đối chiếu, không chấm theo kiểu "phải giống hệt".

Nếu file bài làm đã resolve chưa tồn tại:

1. Tạo template `{TARGET}/{ANSWER}`:

```markdown
# Lời Giải Của Tôi

Viết lời giải của bạn ở đây.
```

2. Dừng lại và nhắc user tự viết lời giải trước khi chấm.

Nếu file bài làm trống hoặc chỉ có placeholder như `Viết lời giải của bạn ở đây.` / `Chưa có lời giải.`, không đưa lời giải mẫu ngay. Hãy nhắc user tự viết lời giải trước.

Nếu file bài làm đã có section `## Chấm Và Chữa`, `## Lần Chấm`, hoặc `## Những Vấn Đề Tôi Cần Ôn`, phải hỏi user muốn:

- append lần chấm mới,
- thay thế phần chấm cũ,
- hoặc dừng lại.

Không tự quyết định khi thấy bài đã có phần chấm.

## 3. Cách Chấm

Chấm bằng tiếng Việt có dấu, theo góc nhìn phỏng vấn senior backend/system design.

Luôn kiểm tra:

- Problem framing.
- Functional requirements.
- Non-functional requirements.
- Scale assumptions.
- Traffic pattern và read/write ratio nếu liên quan.
- API và data model.
- Architecture và data flow.
- Bottlenecks, tradeoffs, failure handling.
- Security/abuse prevention.
- Cách trình bày trong phỏng vấn.

Không biến bài chấm thành danh sách công nghệ. Mỗi đề xuất phải có lý do.

## 4. Output Append Vào File Bài Làm

Append vào cuối file bài làm đã resolve một block mới:

```markdown

## Chấm Và Chữa - YYYY-MM-DD HH:mm

### Điểm Tổng Quan

### Nhận Xét Nhanh

### Điểm Đúng

### Điểm Thiếu Hoặc Sai

### Phản Biện Thiết Kế

### Gợi Ý Nâng Cấp

### Lời Giải Mẫu Ngắn Gọn

### Bài Học Rút Ra

## Những Vấn Đề Tôi Cần Ôn

| Vấn đề | Dấu hiệu trong đề/bài làm | Câu cần nhớ |
| --- | --- | --- |
| ... | ... | ... |

### Câu Hỏi Còn Mở
```

Nếu không có câu hỏi còn mở, ghi `Không có.`.

Không sửa `question.md` hoặc `official-solution.md` trong skill này.

## 5. Final Report

Sau khi ghi file, trả lời ngắn gọn:

- Target đã chấm.
- Điểm tổng quan.
- File đã cập nhật.
- 3-7 vấn đề quan trọng nhất để ôn lại.
- Gợi ý dùng `$sd-quiz` khi muốn tạo flashcard/trắc nghiệm ôn tập.

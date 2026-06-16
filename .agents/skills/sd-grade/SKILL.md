---
name: sd-grade
description: Chấm/chữa lời giải system design trong repo này và append feedback vào chính file bài làm. Dùng khi user muốn chấm bài, review bài làm, hoặc chạy workflow grade cho TARGET=dayN/problem-slug theo format ngắn gọn có chú thích thuật ngữ.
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
- `{TARGET}/official-solution.md` nếu có, chỉ dùng để đối chiếu khái niệm hệ thống, bottlenecks và failure handling; không chấm theo kiểu "phải giống hệt".

Nếu file bài làm đã resolve chưa tồn tại:

1. Tạo template `{TARGET}/{ANSWER}`:

```markdown
# Lời Giải Của Tôi

Viết lời giải của bạn ở đây.
```

2. Dừng lại và nhắc user tự viết lời giải trước khi chấm.

Nếu file bài làm trống hoặc chỉ có placeholder như `Viết lời giải của bạn ở đây.` / `Chưa có lời giải.`, không đưa lời giải mẫu ngay. Hãy nhắc user tự viết lời giải trước.

Nếu file bài làm đã có section `## Chấm Và Chữa`, `## Lần Chấm`, `## Những Vấn Đề Tôi Cần Ôn`, hoặc `## Chú Thích Thuật Ngữ`, phải hỏi user muốn:

- append lần chấm mới,
- thay thế phần chấm cũ,
- hoặc dừng lại.

Không tự quyết định khi thấy bài đã có phần chấm.

## 3. Cách Chấm

Chấm bằng tiếng Việt có dấu, theo góc nhìn phỏng vấn senior system design, thiên về database và hệ thống.

Luôn kiểm tra:

- Problem framing.
- Functional requirements.
- Non-functional requirements.
- Scale assumptions.
- Traffic pattern và read/write ratio nếu liên quan.
- Database, storage, indexing, consistency và cách hệ thống đảm bảo dữ liệu đúng.
- System components và data flow ở mức hệ thống, không sa vào chi tiết endpoint/code backend.
- Bottlenecks, failure handling và khả năng vận hành.
- Security/abuse prevention.
- Cách trình bày trong phỏng vấn.

Không biến bài chấm thành danh sách công nghệ. Mỗi đề xuất phải có lý do.
Không yêu cầu hoặc chấm nặng endpoint/tên bảng chi tiết. Chỉ nhắc khi chúng trực tiếp ảnh hưởng tới tính đúng của database/hệ thống.
Không đưa lời giải mẫu, không tạo phần `Những Vấn Đề Tôi Cần Ôn`, và không thêm `Câu Hỏi Còn Mở`.
Không sửa hoặc rewrite `official-solution.md`; skill này chỉ append feedback vào file bài làm.
Nếu dùng thuật ngữ tiếng Anh trong phần chấm, phải gom chú thích dịch thuật ở cuối block để `$sd-quiz` có thể dùng làm nguồn flashcard/trắc nghiệm.

## 4. Output Append Vào File Bài Làm

Append vào cuối file bài làm đã resolve một block mới:

```markdown

## Chấm Và Chữa - YYYY-MM-DD HH:mm

### Điểm Tổng Quan

### Nhận Xét Nhanh

### Điểm Đúng

### Điểm Thiếu Hoặc Sai

### Trọng Tâm Cần Bổ Sung

### Bài Học Rút Ra

### Chú Thích Thuật Ngữ
```

Không sửa `question.md` hoặc `official-solution.md` trong skill này.

## 5. Final Report

Sau khi ghi file, trả lời ngắn gọn:

- Target đã chấm.
- Điểm tổng quan.
- File đã cập nhật.
- 3-7 trọng tâm cần bổ sung.
- Gợi ý dùng `$sd-quiz` khi muốn tạo flashcard/trắc nghiệm từ chú thích thuật ngữ và bài chấm.

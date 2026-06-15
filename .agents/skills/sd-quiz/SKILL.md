---
name: sd-quiz
description: Tạo quiz ôn system design dạng flashcard và trắc nghiệm từ question, my-solution, official-solution trong repo này. Dùng khi user muốn ôn theo bài, theo day hoặc toàn khoá học.
argument-hint: "[SCOPE=course|day|target] [DAY=dayN] [TARGET=dayN/problem-slug] [OUTPUT=path]"
---

# SD Quiz

Tạo quiz ôn tập system design dạng flashcard hỏi-đáp và trắc nghiệm. Quiz có thể theo toàn khoá học, theo một ngày, hoặc theo một bài cụ thể.

## 1. Guard Bắt Buộc

Trước khi tạo quiz:

1. Đọc `README.md`.
2. Chỉ tiếp tục nếu thư mục hiện tại là repo học system design có `README.md` và `AGENTS.md`.
3. Parse các argument nếu có:
   - `SCOPE=course|day|target`
   - `DAY=dayN`
   - `TARGET=dayN/problem-slug`
   - `OUTPUT=path`
4. Nếu dữ kiện chưa đủ để biết phạm vi quiz hoặc nơi lưu file, hỏi user để chốt trước khi viết.

Không tự chọn phạm vi hoặc output file khi user chưa nói rõ.

## 2. Resolve Scope

- `SCOPE=target`: cần `TARGET=dayN/problem-slug`; đọc bài đó.
- `SCOPE=day`: cần `DAY=dayN`; đọc tất cả bài trong ngày đó.
- `SCOPE=course`: đọc toàn bộ `day*/problem-slug/`.

Nếu user chỉ truyền `TARGET`, hiểu là `SCOPE=target`.

Nếu user chỉ truyền `DAY`, hiểu là `SCOPE=day`.

## 3. Resolve Output

Nếu `OUTPUT` không được truyền:

- `SCOPE=target`: đề xuất `{TARGET}/quiz.md`.
- `SCOPE=day`: đề xuất `{DAY}/quiz.md`.
- `SCOPE=course`: đề xuất `quizzes/course-quiz.md`.

Sau khi đề xuất path, hỏi user xác nhận trước khi tạo hoặc sửa file.

Nếu output file đã tồn tại, hỏi user muốn append, thay thế, hay dừng lại.

## 4. Source Files

Đọc các file có tồn tại:

- `question.md`: lấy đề và `## Vấn Đề Cần Nhận Ra`.
- `my-solution.md`: lấy lỗi, bài chấm, `## Những Vấn Đề Tôi Cần Ôn`.
- `official-solution.md`: lấy lời giải chuẩn, tradeoff và failure handling.

Không cần quiz phải giống đề bài cũ. Được phép suy ra câu hỏi sâu hơn từ keywords/patterns, lỗi thường gặp, tradeoffs và failure modes.

## 5. Quiz Format

Tạo file Markdown:

```markdown
# Quiz Ôn Tập

## Phạm Vi

## Flashcards

### Card 1

**Hỏi:** ...

**Đáp:** ...

## Trắc Nghiệm

### Câu 1

...

A. ...
B. ...
C. ...
D. ...

**Đáp án:** ...

**Giải thích:** ...
```

Yêu cầu:

- Dùng tiếng Việt có dấu.
- Ưu tiên câu hỏi đánh vào reasoning, tradeoff, bottleneck và failure handling.
- Mỗi câu trắc nghiệm có 4 đáp án, chỉ 1 đáp án đúng.
- Giải thích vì sao đáp án đúng và vì sao distractor dễ gây nhầm nếu cần.
- Nếu scope nhỏ, tạo 5-10 flashcards và 5-10 câu trắc nghiệm.
- Nếu scope lớn, nhóm theo topic/day để dễ ôn.

## 6. Final Report

Sau khi ghi file, trả lời ngắn gọn:

- Scope đã dùng.
- Số flashcard.
- Số câu trắc nghiệm.
- File đã cập nhật.

# 2026-12-17 — Exercise archive-all, hybrid AI grading, session UI 2-column

## 1. Archive any exercise ("Lưu trữ tất cả")
- Trước: nút "Lưu trữ" trên thẻ bài tập chỉ hiện khi `status === "completed"` → các bài todo/in_progress không lưu trữ được.
- Fix (`src/app.js` renderPractice): hiện "Lưu trữ" cho mọi bài `status !== "trash" && !== "archived"`; thêm nút "Bỏ lưu trữ" (action `unarchive-exercise` → status `todo`) cho bài đã lưu trữ. Backend `set_exercise_status_cmd` đã cho phép mọi status nên chỉ cần sửa frontend + handler mới (DB trước, local cache fallback).

## 2. Chấm điểm không còn "cứng" (hybrid fuzzy + LLM-as-judge)
- Research (web): ASAG hiện đại = hybrid — normalized Levenshtein (typo) + token Jaccard (word overlap) + LLM/embedding (ngữ nghĩa); LLM-as-judge cần strict JSON verdict + rubric rõ ràng, tránh verbosity bias.
- Client (`src/app.js`): `normalizeSessionAnswer` (lowercase, punctuation→space, collapse), `levenshtein`, `tokenJaccard`, `fuzzyTextMatch` (exact → lev sim ≥ 0.85 → Jaccard ≥ 0.8). `isSessionAnswerCorrect` dùng fuzzy.
- AI: command Rust mới `ai_grade_answer_cmd` (`src-tauri/src/lib.rs`, đã đăng ký handler) — prompt strict JSON `{"verdict":"correct|incorrect","reason":"..."}`, so sánh NGỮ NGHĨA không so câu chữ, reason tiếng Việt 1 câu. Frontend `aiGradeText` parse JSON chống lỗi (fallback null → giữ verdict fuzzy).
- Áp dụng cho: session flow `submitSessionAnswer` (fuzzy ngay; nếu sai & free-text → AI chấm lại, entry có `aiPending`/`aiReason`, SRS record dùng verdict cuối; feedback screen hiển thị trạng thái AI), và form bài DB `db-exercise-form` cả single lẫn multi.
- Kết quả test logic: typo 1 từ / đảo thứ tự / thiếu 1 từ → đúng; "hate" vs "love" → sai; tương đương ngữ nghĩa (100° Celsius vs 100 degrees) → để AI judge.

## 3. UI màn làm bài 2 cột
- `renderSessionQuestion`/`renderSessionFeedback` chuyển sang `.grid.session-layout`: cột trái `.session-main` (đề, input, nút), cột phải `.session-side` (sticky: tiến trình, timer chip giữ id `#session-timer`/`#session-timer-val` để tick cập nhật in-place, question dots, hint + Gợi ý AI).
- CSS mới trong `src/styles.css`: `.session-layout` (1.7fr/1fr), `.session-side` sticky top 20px; collapse 1 cột ở ≤839px.

## Verify
- `npx vite build` green; `cargo check` (src-tauri) green; fuzzy logic unit-check bằng node (7 case, đúng thiết kế).

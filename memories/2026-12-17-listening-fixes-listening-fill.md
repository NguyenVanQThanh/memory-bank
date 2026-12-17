# 2026-12-17 — Listening fixes + new `listening_fill` exercise type

## Fixes (app.js)
1. **Transcript chỉ hiện sau khi làm xong**: IELTS listening test screen và DB `ielts_listening` form không còn `<details>` transcript khi làm bài; transcript + nút "Nghe lại" (speak-db) được hiện ở màn kết quả (ieltsResultsHtml) và finish panel sau khi nộp (db-exercise-finish).
2. **TTS không đọc tên người nói**: helper `ttsScript()` bỏ nhãn `A:` / `Speaker 1:` ở đầu dòng trước khi đọc (regex `^\s*(?:Speaker\s*\d+|[A-Z])\s*:\s*`, giữ nguyên câu thường như "I went home"). Áp dụng ở `play-db-listening` và các nút speak-db của transcript.
3. **Notify khi kết thúc**: `submitIelts` toast điểm/band; màn kết quả thêm nút "Xem báo cáo"; `ielts_listening` multi và `listening_fill` có toast + finish panel báo cáo.

## Type mới: `listening_fill` (nghe điền từ / chọn từ vào chỗ trống)
- Migration `0009_listening_fill.sql`: `ALTER TYPE exercise_type ADD VALUE IF NOT EXISTS 'listening_fill'` (sqlx::migrate tự chạy khi khởi động).
- `exercise_gen.rs`: thêm vào EXERCISE_TYPES + `db_exercise_type` + schema prompt: transcript có `_____` và mảng `blanks:[{n, answer, options?, hint?}]`; số đoạn văn theo cấp (1: 1 đoạn ngắn, 2: 2 đoạn, 3: 3 đoạn), 3-6 chỗ trống.
- `data.js`: meta `listening_fill: ['Nghe điền từ', 'headphones', 'warm']`.
- `app.js` exercise(): nhánh render passage với input text hoặc radio cho từng blank (split transcript theo `_{3,}`); handler `db-exercise-form` kind="listening_fill": chấm fuzzy từng blank + AI re-grade bản tự do, record_attempt + completed + grade, finish panel xem lại từng chỗ + transcript + nghe lại + link báo cáo.

## Verify
- vite build + cargo check green; unit check ttsScript (strips A:/Speaker, giữ "I went…") và split blank đúng.

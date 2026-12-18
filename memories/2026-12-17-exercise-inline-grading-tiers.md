# 2026-12-17 — Inline blanks, A/B/C/F AI grading, status persistence, type picker

## 1. Inline fill-in-the-blank (no separate box)
- `inlineBlankInputs()` splits text on `_{3,}` and renders small `.blank-inline` inputs directly inside the sentence (session fill questions, single fill_blank DB exercises, listening_fill passages). Single blank keeps name="answer"; multiple blanks answer0..n joined on submit.
- listening_fill choice blanks render as an inline `<select>` of options.

## 2. AI never re-grades multiple choice
- multi handler + listening_fill handler skip AI when the question/blank has options — A/B/C/D answers are fixed keys. AI only for free-text.

## 3. Audio does not read "underscore"
- `ttsScript()` now also replaces `_{3,}` with " ... " (spoken pause). Full transcript (blanks filled with answers) shown as "Transcript đầy đủ (đáp án mẫu)" in the finish report; replay button speaks the blanked version.

## 4. Graded tiers A/B/C/F
- `ai_grade_answer_cmd` prompt now returns strict JSON `{"grade":"A|B|C|F","reason":...}`: A fully correct, B right meaning but wrong preposition/wording, C right meaning but wrong tense, F fully wrong. Frontend `aiGradeText` parses grade (backward-compat with verdict), correct = A|B, letter shown via gradeBadgeHtml in feedback/review.

## 5. "Đã làm vẫn hiện chưa hoàn thành" — fixed
- multi (ielts_listening/reading) branch now calls set_exercise_status_cmd(completed); exercise_status_map persisted to localStorage via setLocalExerciseStatus() at every mutation; session flow also writes dbId key.

## 6. Type picker when generating a batch
- Header has "Loại bài tập ▾" checkbox chips (vocab_fill, grammar_fill, translation, listening_fill, ielts_reading, ielts_listening); none checked = all. `gen_exercises_now_cmd(level, types)` → `gen_exercises_batch(..., types)` restricts allowed types in prompt + validation. listening_fill choice blanks: options are BASE forms, answer is inflected form; graded by stemOf last-word match (choiceBlankMatch).

## Verify
- vite build + cargo check green; unit checks: ttsScript strips labels + pauses blanks; choiceBlankMatch("will depart","depart")=true, ("had compiled","compile")=true, wrong word=false.

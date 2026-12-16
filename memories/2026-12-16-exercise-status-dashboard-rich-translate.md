# 2026-12-16 — Exercise status/grades + dashboard tracking + rich translation

## What landed (commit on feature/lazy-learn-ui-port, exe 18 MB)
- Migration 0006: exercises.status (todo/in_progress/completed/archived), exercise_attempts.grade (A-F),
  wordnet_entries += word_forms/collocations/register/frequency
- Backend commands: lookup_word_rich_cmd (full lexical payload), set_exercise_status_cmd,
  grade_attempt_cmd (A>=90/B>=75/C>=60/D>=40/F), dashboard_stats_range_cmd (1d/7d/30d per-day
  exercises/vocab/minutes + streak), list_exercises_by_status_cmd
- Practice view: status tabs + colored grade badges + archive action; session results mark completed + grade
- Dashboard: 1N/7N/1T range toggle, 4 stat cards incl. streak, per-day bar chart with series legend
- Popup + Dịch nhanh: rich dictionary card (IPA/POS/audio/frequency stars, synonym & antonym chips,
  word-forms table, collocations, EN+VI examples, register badge); VI->EN keeps vi_en result on top
- Research: dashboard analytics patterns (Ninja/LanguaTracker/WaniKani), LMS status workflow best
  practices 2026, Oxford/Cambridge learner-dictionary entry structure — plan at
  docs/plan/exercise-status-dashboard-rich-translate.md

## Verified
cargo check 0 errors, vite build green, smoke-test GREEN, tauri build exe 18 MB.

## Next
Merge branch to main; live Windows visual check of dashboard charts + rich popup card.

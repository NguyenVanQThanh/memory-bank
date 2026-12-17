# Practice & reports fixes (2026-12-16, commit 5e361ef)

## Issues fixed
1. Missing SVG icons (refresh showed raw text "refresh") — added full icon set to SVG_ICONS in src/data.js (refresh, archive, delete_forever, restore_from_trash, all nav icons, mic, send, search, star, etc.)
2. Deleted/trashed exercise still counted on dashboard — `refresh_generation_status` (crates/core/src/scheduler.rs) now recomputes total_count excluding exercises with status='trash' or missing rows, and completed_count only from attempts on live exercises; practice batch list also filters trashed/missing ids. Verified: gen #3 total_count 5->4->3 as exercises were trashed.
3. Reports view: attempts list rows now have "Xem bài tập" button (action open-db-exercise) that navigates into the exercise session; both attempts and sessions lists paginated 5/page with pager controls (state.reportsAttemptsPage/reportsSessionsPage, actions reports-page-attempts/sessions); date/time shown with calendar icon on every row (fmtDateTime vi-VN).

## Verification (live, release exe 9.06 MB, UIA automation)
- Practice page: 20 cards, refresh button present, 0 raw-text icon fallbacks
- Trash flow: confirm dialog -> DB status='trash' persisted, app alive
- Dashboard: pending banner count drops after trashing (backend recompute)
- Reports: 2 pagers rendered (12 attempts -> 3 pages, 7 sessions -> 2 pages), page-2 click works, dates visible, "Xem bài tập" navigates to exercise view ("Làm bài", nav Bài tập active)
- cargo test 13 pass; seeded test data cleaned from DB afterwards

## Note for future UIA tests
- PowerShell dot-sourcing of /tmp files fails; concatenate scripts into one file
- window MainWindowTitle stays "Dashboard" (stale); check nav-link active class + page text instead
- Seed session_reviews requires conversations rows first (FK + mode check constraint: mode must be 'text', difficulty in easy/medium/hard)

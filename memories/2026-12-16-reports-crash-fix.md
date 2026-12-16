# Reports view crash — root cause & fix (2026-12-16)

## Symptom
Clicking "Xem báo cáo" / nav "Báo cáo" killed the whole app (process gone, Windows Event Log: exception 0xc0000409 STATUS_STACK_BUFFER_OVERRUN in translation-app.exe).

## Root cause
`crates/core/src/db.rs` `list_exercise_attempts` queried `e.type` (Postgres ENUM `exercise_type`) and decoded it via `r.get::<Option<String>, _>("type")` -> `ColumnDecode` Err -> unwrap panic. Release profile uses `panic = "abort"`, so the panic aborted the entire process (not just the tokio task).

## Fix (commit 5583ebe)
- SQL: `e.type::text AS type` (same pattern already used in `list_exercises`).
- Row decoding switched to `try_get(...).unwrap_or(...)` so any future schema drift degrades to null instead of aborting the process.
- Audited: `exercise_type` is the only ENUM in migrations; no other raw `r.get::<` remain in core/src-tauri.

## Verification
Ran release exe, drove real clicks via PowerShell UI Automation (mouse_event at nav-link "Báo cáo" bounding rect): before fix process died with panic message in stderr; after rebuild (exe 9.06 MB, 22:49) app stays alive, nav shows active, stderr clean. cargo test 13 pass.

## Lesson
With `panic = "abort"`, ANY unwrap in a DB row decode is a full app kill. Prefer try_get + explicit SQL casts for enum/numeric columns in anything the UI hits.

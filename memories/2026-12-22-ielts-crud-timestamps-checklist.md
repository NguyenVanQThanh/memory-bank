# 2026-12-22 — Recurring mistake class: list views without CRUD + timestamps

## What happened
User had to ask twice for basics on the "Đề trong CSDL" (ielts_tests) list:
- no `created_at`/`updated_at` shown per row,
- no edit/delete (CRUD) — only "Mở đề" + AI-generate.

## Rule going forward (checklist for ANY new list/CRUD surface)
1. Every DB-backed list row shows a timestamp (created_at, and updated_at when edits are possible) via `fmtDateTime`.
2. Every DB-backed entity gets full CRUD commands in the same change: `create_*_cmd`, `update_*_cmd`, `delete_*_cmd` registered in `src-tauri/src/lib.rs`, backed by `db.rs` functions, plus a migration adding timestamp columns if missing (`ADD COLUMN IF NOT EXISTS created_at/updated_at timestamptz NOT NULL DEFAULT now()`).
3. New table/list must ship with: migration, model struct fields (DateTime<Utc>), SELECT including timestamps, UI list row with timestamp + edit/delete buttons, action handlers with confirmDialog for destructive ops.
4. Migrations are embedded at compile time — after adding one, `touch crates/core/src/db.rs` before `cargo build --release` so sqlx re-embeds; also apply it to the live docker DB (`cat migrations/N.sql | docker exec -i translation-app-db psql -U app -d translation_app`) so the running app works immediately.

## Applied here (migration 0011 + commit 6dc8600 series)
- 0011_ielts_tests_timestamps_crud.sql adds created_at/updated_at to ielts_tests.
- db.rs: create_ielts_test / update_ielts_test / delete_ielts_test; IeltsTest model has created_at/updated_at.
- lib.rs: create_ielts_test_cmd / update_ielts_test_cmd / delete_ielts_test_cmd registered.
- app.js: "Đề trong CSDL" rows show calendar icon + created (and edited) time; "Thêm đề thủ công" form; Sửa (prompt title/duration/band) and Xóa (confirmDialog) per row.

## Related recurring pitfalls (keep in mind)
- LLM-generated IELTS JSON: always run `normalize_ielts_parts` (string-only options, one blank max, valid types) — fixes `[object Object]` and multi-blank rendering.
- repair_json v2 before failing on invalid model JSON.
- Kill running translation-app.exe before cargo build (file lock); CARGO_BUILD_JOBS=2.
- Build via nohup background + poll /tmp/buildN.log (bash tool times out at 120s).

## Update 2026-12-23 — IELTS generation must be per-part
- LLM reply for a full 40-question test gets truncated ("EOF while parsing a list") → generate ONE part per call: Reading passage 1-3 / Listening section 1-4, max 10 questions, user-picked question types (chips), duration scales (20 min passage / 10 min section).
- ChatProvider now has `complete_with_max_tokens` / `stream_chat_with_max_tokens` (ChatRequest carries optional max_tokens); gen_ielts_test uses Some(16384).

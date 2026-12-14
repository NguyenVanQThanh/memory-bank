# 2026-12-15 — Full v1.0 Code Review, Security Scrub, Tray Fix & WordNet Import

## 1. Security Scrub
- Audited Git history and purged `93b1d22` / merge `67dd69a` containing `docs/reports/e2e/M7/images/dashboard-running.png` (which had exposed `.env` on the desktop).

## 2. System Tray & Window Lifecycle Fix
- Root cause of unresponsive right-click on tray icon: `src-tauri/tauri.conf.json` defined `"trayIcon"` (creating a menu-less `LL` icon) while `src-tauri/src/lib.rs` built a second `TrayIconBuilder` without `.icon(...)` (creating an invisible blank slot with the menu).
- Removed `"trayIcon"` from `tauri.conf.json`; consolidated into a single `TrayIconBuilder::with_id("main")` using `app.default_window_icon()`, right-click menu (`Open Dashboard`, `Quick Translate (Ctrl+Shift+D)`, `Quit Translation App`), left-click show/focus dashboard, and `WindowEvent::CloseRequested` hide-to-tray.

## 3. Core & Backend Fixes
- Workspace updated to Rust `edition = "2024"`.
- Synchronous `AppState` initialization in `setup()` + smart `.env` path search + `db_status_cmd` / `reconnect_db_cmd` banner + `app_sessions` 30s ticker + `LocalEventBus` -> Tauri `app-event` bridge.
- Windows 3-tier selection capture (`UIA -> Win32 EM_GETSEL/WM_GETTEXT -> Ctrl+C + clipboard restore`) triggered *before* showing/focusing `popup`, cursor-clamped popup coordinates, persistent UI-thread `GlobalHotKeyManager`, and Windows Run-at-Startup registry helpers.
- Lossless SSE stream parser (`sse_byte_stream_to_tokens` keeping `(stream, buf, eof)` across chunks, fixing dropped leading `"t"` in `"tương thích"`) + direct `complete()` (`stream: false`) on `MistralProvider` and `OllamaProvider`.
- Migration `0003_v1_fixes.sql` (`idx_vocab_headword_lower` unique index, `wordnet_entries` table, default `settings`) + `scripts/import-wordnet.py` loading **155,287** Princeton WordNet `(headword, pos)` entries into Postgres.
- `HybridProvider::lookup_en_en` upgraded with punctuation stripping, multi-POS lookup, suffix lemmatization (`-s/-es/-ies/-ed/-ing/-ly`), `vocab` fallback, and Mistral EN-EN fallback; concurrent `tokio::join!` in popup flow.
- Fixed `save_review` SQL parameter offset, added `parse_proposed_missions` + `extract_json_object`, and added Windows `.NET` `System.Speech` offline STT/TTS providers.

## 4. Frontend Overhaul
- Linked `src/styles.css` in `index.html`; built 8-tab dark UI (`Dashboard`, `Vocabulary` CRUD/topic filter/pronounce, `Mindmap` with `parent_id` tree + cross-links + CRUD + inspector, `Exercises` type-aware player, `IELTS` exam mode with countdown + 1x audio lock, `AI Chat` with dedicated streaming bubble + 16kHz WAV mic recorder + interactive mission buttons, `Reports` with transcript + Markdown/PDF export, `Settings` + Run-at-Startup).
- Fixed `popup.html` URL in `tauri.conf.json`, added topic selector, manual search, pronounce, copy, and "Explain in Chat" jump.

## 5. Verification
- `cargo test --workspace`: 12/12 pass (8 unit tests incl. multi-event SSE chunk test + 4 smoke tests), 0 compiler warnings.
- `autobot` M1–M6: all GREEN against Docker Postgres 16 (`127.0.0.1:5433`).
- `npm run build` & `cargo build --release -p translation-app`: built cleanly and verified running on Windows (`translation-app.exe`).

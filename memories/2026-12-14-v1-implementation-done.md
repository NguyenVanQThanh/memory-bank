# 2026-12-14 — v1.0 implementation completed (M1–M7) + verification results

Full product built in translation-app-customize per docs/plan/v1.0-translation-app-plan.md.

## What was built (per phase)
- M1: Rust workspace (app-core, capture, autobot, src-tauri/Tauri v2), docker-compose (postgres:16 @127.0.0.1, libretranslate profile), sqlx migrations 0001 (full schema) + 0002 (seed: 7 topics, 3 links, 5 vocab, 6 exercises, 2 self-written IELTS tests), .env.example, Tauri skeleton (tray + dashboard + always-on-top popup windows).
- M2: capture crate (Windows-only UIA via uiautomation-rs → clipboard via arboard; global hotkey via global-hotkey; non-Windows stubs), TranslationProvider trait (Hybrid = WordNet-in-Postgres EN-EN + LibreTranslate EN↔VI; Mock), popup flow + add-to-study-list.
- M3: dashboard stats (vocab count, exercises done/pending, usage time, ended sessions), app_sessions tracking, dashboard UI tab + IPC commands.
- M4: mindmap — topics adjacency list + topic_links, vis-network view in webview.
- M5: exercises (6 seeded, enum types incl. IELTS reading/listening), exercise_attempts scoring, IELTS tab.
- M6: ChatProvider trait — MistralProvider (priority; api.mistral.ai/v1/chat/completions, Bearer from .env, SSE) + OllamaProvider (local) + StubProvider; SSE parser; UI mode toggle; voice Stt/Tts traits + VoxtralStt + stubs; session lifecycle: difficulty → 1..N missions (easy=1/medium=3/hard=5), voice end-command grammar ("kết thúc"/"end session"/"stop"/"tạm biệt") ends instantly pre-model, AI-suggested end when all missions done, transcript in messages + AI review in session_reviews; Reports tab.
- M7: tauri.conf.json (dashboard+popup), tray menu, hotkey wiring, MSIX bundle target, README, scripts (smoke-test.ps1, gen-e2e-report.ps1, ci-verify.sh).

## Verification (real runs, 2026-12-14, rust:latest container vs real Postgres 16 via docker compose)
- `cargo test -p app-core`: 9 passed, 0 failed (unit + smoke).
- autobot phases: M1 GREEN, M2 GREEN, M3 GREEN, M4 GREEN, M5 GREEN, M6 GREEN — `scripts/ci-verify.sh` exit 0.
- Per-phase reports: docs/reports/e2e/M1..M7/report.md.

## Known environment limitation
- This CI sandbox is headless Linux: Tauri GUI build (MSIX) and native Windows capture/hotkey/STT/TTS run only on Windows; GUI screenshots (docs/reports/e2e/*/images/) are produced on a Windows desktop via autobot + gen-e2e-report.ps1. All API/DB/logic layers are verified green here.

## Fixes applied during bring-up
- package renamed core → app-core (sysroot collision); reqwest multipart feature; sqlx migrate path ../../migrations; seed SQL FK-safe (parents first, name-based refs) + column-count fix; exercise_type enum cast ::text; placeholder renumber in record_attempt.

## Update 2026-12-14 19:30 — real Windows build DONE
- Installed Rust (cargo 1.100.1, MSVC via VS2022) on the host; `npm install && npm run build` (vite, es2022 target for top-level await) OK.
- Logo (user-provided 1024x1024 PNG) set as `src-tauri/icons/icon.png` (converted to RGBA) + generated `icon.ico`.
- `cargo build --release` succeeded: **D:\Code\translation-app-customize\target\release\translation-app.exe** (~19.8 MB). Smoke-ran the exe: starts and stays alive (no crash).
- Fixes during Windows bring-up: global-hotkey 0.7 API (hotkey::HotKey + GlobalHotKeyEvent::receiver), uiautomation 0.25 `patterns::UITextPattern`, tauri setup closure error type, Send future (tray moved out of async block), icon RGBA requirement, vite es2022 target.
- Runtime needs: Postgres via `docker compose up -d db` and `.env` (DATABASE_URL; MISTRAL_API_KEY left for the user).

## Update 2026-12-14 19:36 — app launched + desktop shortcut created
- Postgres running (docker compose), translation-app.exe running in background (tray app, PID tracked).
- Desktop shortcut created: C:\Users\Thanh\OneDrive\Desktop\Translation App.lnk -> target\release\translation-app.exe, working dir = repo root (so .env loads), icon = src-tauri\icons\icon.ico (user logo).
- User filled MISTRAL_API_KEY in .env; chat defaults to Mistral mode (mistral-small-latest).

## Update 2026-12-14 19:58 — fixed "app opens but shows nothing"
- Root cause: dashboard window was visible:false (tray-only design) -> user saw nothing. Changed to visible:true, rebuilt, verified MainWindowTitle = "Translation App - Dashboard".
- Also: host port 5432 was taken by another project's postgres container -> moved our compose DB to 127.0.0.1:5433 (DATABASE_URL updated in .env/.env.example). Machine froze during one release build (Tauri MSVC compile is heavy) — build completed fine on retry (34s incremental).

## Update 2026-12-14 20:06 — fixed "Edge error page" in release exe
- Root cause: Tauri 2.x sets cfg(dev) unless the `custom-protocol` feature is enabled, so plain `cargo build --release` loaded devUrl (localhost:1420) instead of embedded ../dist. Fixed by adding `custom-protocol` to the tauri dep; rebuilt; relaunched; screenshot originally captured at docs/reports/e2e/M7/images/dashboard-running.png (subsequently removed during the 2026-12-15 security scrub because the desktop background exposed `.env`).

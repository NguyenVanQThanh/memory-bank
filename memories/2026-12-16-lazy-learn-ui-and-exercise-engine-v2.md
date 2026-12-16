# 2026-12-16 — Lazy Learn UI port + Exercise Engine v2 + UI redesign v3 (branch feature/lazy-learn-ui-port)

## What was done (11 commits on feature/lazy-learn-ui-port, not yet merged to main)

### 1. Lazy Learn UI port (6f9a822)
- Ported single-file `lazy-learn-responsive.html` design into the Tauri dashboard: sidebar rail + hash router + 3 themes (galaxy/daylight/focus) + mobile bottom nav + Ctrl+K search dialog. Files: index.html, src/app.js, src/styles.css, src/data.js (new).
- CSP fix: added `font-src 'self' data:` + `http://localhost:*` to connect-src (base64 icon font was blocked).
- Build: `npx tauri build` (added @tauri-apps/cli devDep), exe ~17.6 MB + MSI + NSIS.

### 2. Exercise Engine v2 (2c8c2ec + fd4c8da)
- Migration 0004: vocab_progress (levels 1-5, SM-2-like points, thresholds 3/6/10/15), exercise_generations, exercises.level/generation_id/band_target, ielts_tests.band_target/generated_by, 10 default settings rows.
- Rust: scheduler (tokio 60s tick, skip if pending >= batch), exercise_gen (Mistral AI batch + IELTS reading/listening 14/10 question types, band clamped max 8.0), vocab_progress record_answer, hourly notify-rust toast when >=2 incomplete generations, get_pending_generations_cmd.
- Frontend: DB-first views (dbOrDemo), settings exercise config form (interval 1-24h, batch 3-20, level 1-3, band 5.0-8.0), practice level badges, vocab L1-L5 badges, IELTS band selector, pending alert.
- Bug fixes found by e2e/review bots: created_at→generated_at, config→config_snapshot, band_score→band_target, tuple→object return for vocab progress, auto DB reconnect in db_status_cmd.

### 3. UI redesign v3 + session flow (34ab42e)
- CSS: body 15px/1.6, smaller headings, custom 8px scrollbars, tighter layout, WCAG AA muted contrast, transitions.
- Exercise flow: multi-question sessions (5-7 Q), guide screen, per-question timer, progress bar, hint, immediate feedback + explanation, results (score ring, accuracy, XP, per-question review).
- IELTS flow: guide→test→results, question dots nav, 60/30min timer, band estimate from raw score table.

### 4. Fixes (fb9c857, 0116290, 0728252, d98e9b5, 5a715b9, afb7d50)
- Meaning-based hints {vi,en} + i18n EN/VI toggle (vi→EN-VI, en→EN-EN WordNet).
- Review capture: html2canvas → save_screenshot_cmd → {app_data}/captures/*.png.
- JSON parse tolerance (streaming Deserializer, ignores trailing chars).
- Mindmap recursive vocab count; rebuilt as flex column (core→trunk→branches).
- Sidebar collapse button + icon swap; brand overflow fix; Enter key submits in exercise/IELTS/search.
- AI explain (ai_explain_answer_cmd) + unlimited AI hints (ai_hint_cmd).
- Popup VI-EN auto-detect via diacritics heuristic; Dịch nhanh has Auto/EN-VI/EN-EN/VI-EN modes.
- Word progress screen (route "Tiến trình"): all words with L1-L5 badges, points, stats.
- Removed color-mix (html2canvas compat); window.confirm overridden with in-app styled dialog.

## Key decisions
- App runs on Tauri WebView2 (embedded Chromium), NOT a standalone browser.
- Tauri build quirk: `beforeBuildCommand "npm run build --prefix .."` resolves wrong CWD — run `npx vite build` first, temporarily blank it, build, restore.
- Exe file locks while app running — kill `translation-app.exe` before rebuild.
- IELTS band max 8.0 = 35/40 correct (reading/listening conversion tables in docs/plan/exercise-engine-v2.md).

## Verification state
- cargo check 0 errors, cargo test 12/12 pass, autobot M1-M6 all GREEN, smoke-test GREEN, vite build green, tauri build green (exe 17.7 MB at afb7d50).

## Next steps
- Merge feature/lazy-learn-ui-port to main.
- Live visual check on Windows of new UI (mindmap, sessions, progress screen, popup VI-EN).
- Consider scheduling Windows toast via WinRT for app-closed notifications (currently only while app runs).

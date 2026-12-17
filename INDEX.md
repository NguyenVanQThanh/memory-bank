# INDEX — memory for translation-app-customize

## Sketches
- project structure → sketches/translation-app-customize.md — repo layout + planned Tauri v2 app layout

## Memories
- 2026-12-11 — memories/2026-12-11-harness-antigravity-setup.md — harness cleanup, .agents/ setup, non-submodule memory-bank
- 2026-12-14 — memories/2026-12-14-translation-app-v1-plan.md — harness cloned from the previous project repo, domain scoped to translation app; v1.0 plan + stack decisions (Rust/Tauri v2/Postgres Docker/WordNet+LibreTranslate/Mistral API + Ollama dual-mode/SSE/no broker local) + testing strategy (smoke/autobot/e2e image reports)
- 2026-12-14 — memories/2026-12-14-v1-implementation-done.md — v1.0 implemented M1–M7 and verified: cargo test 9/9 pass, autobot phases M1–M6 all GREEN vs real Postgres; per-phase reports in docs/reports/e2e/; Windows-only GUI/MSIX/screenshots deferred to a Windows desktop run
- 2026-12-15 — memories/2026-12-15-v1-review-fixes-and-wordnet.md — full code review & v1.0 fixes: tray right-click quit, 3-tier Windows capture, lossless SSE parser, 155k Princeton WordNet import, 8-tab dark UI + voice/IELTS/reports/settings, leaked screenshot purged
- 2026-12-16 — memories/2026-12-16-ui-fixes-and-vocab-progress-merge.md — Lazy Learn UI v3 & Exercise Engine v2 updates + inline SVG icon fixes (sidebar toggle & trash delete), async confirmDialog fix, IELTS form row alignment, and unified Vocabulary + SRS Progress module
- 2026-12-16 — memories/2026-12-16-lazy-learn-ui-and-exercise-engine-v2.md — branch feature/lazy-learn-ui-port (11 commits): Lazy Learn UI port (sidebar rail, hash router, 3 themes, CSP font-src fix), Exercise Engine v2 (migration 0004, cron scheduler, vocab SRS L1-L5, IELTS band config max 8.0, notify toast), UI redesign v3 (15px font, custom scrollbars, session flow with timer/hints/results), AI explain + unlimited AI hints, i18n EN/VI, popup VI-EN auto-detect, word progress screen, review capture (html2canvas), custom confirm dialog replacing native WebView2 popup. Verified: cargo test 12/12, autobot M1-M6 GREEN, smoke GREEN, exe 17.7 MB.
- 2026-12-16 — memories/2026-12-16-exercise-status-dashboard-rich-translate.md — exercise status workflow (todo/doing/done/archived tabs + A-F grades), dashboard 1d/7d/30d tracking with streak, rich translation (synonyms/antonyms/word forms/collocations/examples/register/frequency via lookup_word_rich_cmd + migration 0006)
- 2026-12-16 — memories/2026-12-16-voice-streaming-fixes.md — Voxtral STT model fix (voxtral-mini-latest / realtime-3), streaming mic via WebSocket + stt-partial events (SSE-like), per-sentence AI TTS buttons in chat
- 2026-12-16 — exercise completion persistence: migration 0007 external_key upsert, completion toast/banner, reports exercise-attempts section with grades
- [2026-12-16-reports-crash-fix](memories/2026-12-16-reports-crash-fix.md) — Reports view crash root cause (enum decode panic under panic=abort) and fix
- [2026-12-16-practice-reports-fixes](memories/2026-12-16-practice-reports-fixes.md) — icon set completed, trashed exercises excluded from pending generations, reports pagination + click-through + dates
- [2026-12-17-practice-autofill-trash-pagination](memories/2026-12-17-practice-autofill-trash-pagination.md) — autofill dropdown off, trash isolated from "Tất cả", exercise grid paginated 9/page
- [2026-12-17-daily-loop-first-run](memories/2026-12-17-daily-loop-first-run.md) — cron loop 779b57ec (daily 09:00) created; first run: exerciseStatusOf dbId fallback bug fix, memoized topic descendant counts, exercise SRS review plan
- [2026-12-17-sherpa-onnx-voice-research](memories/2026-12-17-sherpa-onnx-voice-research.md) — sherpa-onnx local STT/TTS research: zipformer-vi-30M-int8 streaming model ~100MB, Rust crate embed directly in Tauri or rust-asr-server sidecar WS; Kokoro TTS multilingual incl. VI
- [2026-12-17-sherpa-onnx-integration](memories/2026-12-17-sherpa-onnx-integration.md) — local vi STT via sherpa-onnx OfflineRecognizer verified 3/3, TTS local dropped (v2 espeak), deploy plan doc added
- [2026-12-17-phase-b-cloud-server](memories/2026-12-17-phase-b-cloud-server.md) — axum app-server (health/auth/chat-SSE/STT HTTP+WS), Dockerfile.server + compose.prod + Caddy, desktop api_base_url adapter; verified via curl/WS live
- [2026-12-17-exercise-archive-ai-grading-ui](memories/2026-12-17-exercise-archive-ai-grading-ui.md) — archive-all exercises + unarchive, hybrid fuzzy+LLM-judge grading (ai_grade_answer_cmd), exercise session UI 2-column redesign
- [2026-12-17-listening-fixes-listening-fill](memories/2026-12-17-listening-fixes-listening-fill.md) — transcript hidden until submit + replay, TTS strips speaker labels, submit toast/báo cáo, new listening_fill exercise type (migration 0009 + generator + UI)

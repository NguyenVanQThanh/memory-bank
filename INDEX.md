# INDEX — memory for translation-app-customize

## Sketches
- project structure → sketches/translation-app-customize.md — repo layout + planned Tauri v2 app layout

## Memories
- 2026-12-11 — memories/2026-12-11-harness-antigravity-setup.md — harness cleanup, .agents/ setup, non-submodule memory-bank
- 2026-12-14 — memories/2026-12-14-translation-app-v1-plan.md — harness cloned from the previous project repo, domain scoped to translation app; v1.0 plan + stack decisions (Rust/Tauri v2/Postgres Docker/WordNet+LibreTranslate/Mistral API + Ollama dual-mode/SSE/no broker local) + testing strategy (smoke/autobot/e2e image reports)
- 2026-12-14 — memories/2026-12-14-v1-implementation-done.md — v1.0 implemented M1–M7 and verified: cargo test 9/9 pass, autobot phases M1–M6 all GREEN vs real Postgres; per-phase reports in docs/reports/e2e/; Windows-only GUI/MSIX/screenshots deferred to a Windows desktop run
- 2026-12-15 — memories/2026-12-15-v1-review-fixes-and-wordnet.md — full code review & v1.0 fixes: tray right-click quit, 3-tier Windows capture, lossless SSE parser, 155k Princeton WordNet import, 8-tab dark UI + voice/IELTS/reports/settings, leaked screenshot purged

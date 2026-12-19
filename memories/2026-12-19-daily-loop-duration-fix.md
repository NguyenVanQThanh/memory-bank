# 2026-12-19 — Daily improvement loop run #2

- Research: Tauri 2/WebView2 leak & listener-cleanup best practices (wry 0.57.4 drag-drop
  leak fix, unlisten discipline). Repo's 4 top-level Tauri `listen()` calls are registered
  once at module scope — no leak; no change needed.
- Bug fix: `record_attempt_cmd` calls in all three DB-exercise submit paths (multi /
  listening_fill / single) hardcoded `durationSec` (10/15s), skewing Reports time stats.
  Now measured via `dbExerciseDurationSec()` from `state.dbExerciseStartedAt` set in the
  `open-db-exercise` handler.
- Optimization: listening_fill grading normalized each blank's answer inside the loop;
  precomputed once into `normAnswers`.
- Feature plan: `docs/plan/attempt-sync-queue-2026-12-19.md` — Pending Attempt Sync
  Queue (offline attempts currently dropped silently) with before/after comparison.
- Verified: `vite build` green (540ms).

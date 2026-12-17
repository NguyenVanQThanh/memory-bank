# 2026-12-17 — Daily improvement loop: scheduled + first run

- Created cron scheduled loop `779b57ec` (daily 09:00 local, cron `0 9 * * *`) for repo
  `translation-app-customize`: web research -> read code/plan -> daily optimize ->
  daily bug hunt & fix -> new feature plan with before/after comparison -> verify ->
  AGENTS.md checkpoint workflow. Safety rules embedded: no real .env reads, English-only
  repo files, no push.
- First manual run (2026-12-17 02:09 UTC):
  - Research: Tauri 2 IPC/perf best practices (batch invokes, async commands, avoid large
    IPC payloads) — repo already batches with Promise.all; kept as reference.
  - Bug fix: `exerciseStatusOf` in `src/app.js` only looked up
    `state.exerciseStatusMap[ex.id]`; built-in exercises use a string external key in `id`
    while persisted status rows are keyed by numeric DB id, so completed built-ins showed
    "Chưa làm" again after re-entering Practice. Now checks `ex.dbId` as fallback key
    (status map + attempts).
  - Optimization: `countWithDescendants` in mindmap view recomputed overlapping subtrees
    per root (O(n^2) on deep topic trees); memoized -> O(n).
  - Feature plan: `docs/plan/exercise-srs-review-2026-12-17.md` — Exercise SRS Review Queue
    (migration 0008 next_review_at, `list_due_reviews_cmd`, "Ôn tập" tab, dashboard banner)
    with comparison table vs current version.
  - Verified: `vite build` green (430ms).

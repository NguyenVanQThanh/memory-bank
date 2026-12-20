# 2026-12-20 — Daily improvement loop run #3

- Research: sqlx/Postgres optimization 2026 (N+1 avoidance, statement cache, keyset over
  OFFSET). Backend audit: no N+1 loops in crates/core/src/db.rs; attempts listing already
  LIMIT-bound with enum-safe decoding. Kept keyset pagination as the next plan item.
- Bug fix: async render() race — rapid hash navigation let a slow view overwrite a newer
  one. Added monotonic `renderSeq` guard; stale renders now discard their HTML.
- Optimization: practice view re-upserted every built-in exercise into the DB on each tab
  visit; now skips built-ins already mapped in `state.builtinDbId` this session.
- Feature plan: `docs/plan/reports-keyset-pagination-2026-12-20.md` — server-side keyset
  pagination for Reports attempts (migration 0009 index) + search debounce, with
  before/after comparison.
- Verified: `vite build` green (475ms).

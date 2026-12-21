# 2026-12-21 — Daily improvement loop run #4

- Research: Rust/Tauri error-handling 2026 (thiserror AppError at command boundary +
  anyhow internally, structured errors to frontend). Frontend has 10 silent `catch {}`
  sites — captured as the next plan item.
- Bug fix: `repair_json` in crates/core/src/exercise_gen.rs iterated raw bytes and cast
  each byte to char, corrupting multi-byte UTF-8 (Vietnamese text) inside string
  literals whenever the repair path ran. Rewritten to iterate `Vec<char>` — non-ASCII
  content is now preserved byte-for-byte.
- Feature plan: `docs/plan/structured-command-errors-2026-12-21.md` — AppError enum +
  `invokeOr` frontend helper so only true offline errors stay silent, with before/after
  comparison.
- Verified: `cargo test -p app-core` 13/13 pass, `vite build` green (723ms).

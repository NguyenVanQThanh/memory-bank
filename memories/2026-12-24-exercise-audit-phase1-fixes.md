/* createdAt: 2026-12-24 | createdBy: Mistral Vibe | updatedAt: 2026-12-24 | updatedBy: Mistral Vibe */

# Exercise audit + phase-1 bug fixes (2026-12-24)

Orchestrator (main session) split the exercise-redesign request into workers:
- Worker A (audit, read-only) found 20 bugs in the exercise feature; then fixed all 20 in phase 1.
- Worker B (research) wrote the gamified redesign spec at `docs/plan/gamified-exercise-redesign.md` (magicui effects ported to vanilla JS/CSS; phase 2 implementation follows).

## Bug highlights fixed in phase 1 (uncommitted at note time)
1. **Critical — fill exercises always graded F**: inline blank inputs were rendered OUTSIDE `<form id="db-exercise-form">` (FormData missed them) and the submit handler only read `answer0..n` when `blankCount > 1`. Fix: inputs moved inside the form; fallback reads `answer{i}` for `blankCount >= 1`.
2. **Dedupe broken**: Rust `Exercise` lacked `external_key`, so JS dedupe by `external_key` never matched → built-in exercises duplicated as DB cards. Fix: `external_key: Option<String>` added to `models.rs` + all `list_exercises*` SELECTs (column exists via migration 0007, no new migration).
3. IELTS exam attempts were never persisted → now upsert test row + `record_attempt_cmd`/`grade_attempt_cmd`/status completed; tracking rows hidden from practice board.
4. Enter-key in IELTS text answers lost typed value; band estimate floored at 5.5 even for 0 score (now percentage-based, 4.0 floor); status merge read wrong field names (`best_grade`/`attempt_count`); listening_fill choice blanks now use the previously dead `choiceBlankMatch`/`stemOf`; replay speaks full transcript with answers; built-in DB rows open in multi-question player; single submit guarded against empty `expected`; consistent `dbId ?? id` cache keys; IELTS sessions parked per skill + timer pause/resume on route change; built-in session timer resumes; blank join keeps empty slots + radios `required`; `recordAnswerForWord` exact headword match only; `statusMeta` trash case; array answers flattened; `matching_headings` generator prompt aligned to exact option string; double-submit guard (`data-submitted`); single-kind grade prefers AI judge grade; `lang="vi"` for translation input, IELTS dots use new `answered` class, `aiGradeText` regex non-greedy `\{[^{}]*\}`.

Verified: `cargo check --workspace` green, `npm run build` green. Files changed: `src/app.js`, `src/styles.css`, `crates/core/src/{models,db,exercise_gen}.rs`.

## Next
Phase 2: worker B implements the gamified UI per `docs/plan/gamified-exercise-redesign.md` (session layout, XP + count-up, streak flame, confetti, score-ring animation, border beam, shiny button, text reveal — CSS variables only, prefers-reduced-motion respected).

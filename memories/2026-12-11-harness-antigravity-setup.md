# 2026-12-11 — harness cleanup, Antigravity `.agents/` setup, and non-submodule git push

- Cleaned stale `Bazi_Main` references across `.claude/rules/pstack-models.md`, `CLAUDE.md`, `AGENTS.md`, and `.vibe/harness/pstack.md`.
- Harmonized `.vibe/config.toml` (`write_file` denylist) and `.vibe/harness/model-routing.md` (`deepseek-v4-1-flash-1017` effort).
- Created `.agents/` workspace harness for Antigravity:
  - `.agents/README.md`
  - `.agents/rules/project-harness.md`
  - `.agents/rules/model-routing.md` (Orchestrator / Gemini 4 Neon High, Carbon, Neon, Hydrogen)
  - `.agents/skills/memory-sync/SKILL.md`
- Kept `memory-bank/` as an independent gitignored repo (no Git submodule), fixed verify-before-merge in `scripts/memory-pull.sh`, and configured branch `aim2-harvard` for remote `https://github.com/NguyenVanQThanh/memory-bank.git`.

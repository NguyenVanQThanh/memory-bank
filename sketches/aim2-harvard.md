# Sketch: aim2-harvard

- **Purpose**: Harvard AIM 2 (BMIF 203 / BMI 702) workspace with tool-scoped agent harnesses (`.claude/`, `.vibe/`, `.agents/`), model routing, and layered memory (`MEMORY.md` + Mem0 MCP + independent remote `memory-bank/`).
- **Structure**:
  - `.claude/pstack/` & `.claude/rules/pstack-models.md` — Claude Code / Cursor harness and model routing.
  - `.vibe/` — Vibe CLI config (`.vibe/config.toml` with Mem0 MCP & secret denylists) and `.vibe/harness/` (`pstack.md`, `model-routing.md`, `memory-security.toml`).
  - `.agents/` — Antigravity workspace harness (`rules/project-harness.md`, `rules/model-routing.md`, `skills/memory-sync/SKILL.md`).
  - `MEMORY.md` — committed in-repo checkpoints, project map, and decisions log.
  - `memory-bank/` — independent gitignored repository (no Git submodule) synced on branch `aim2-harvard`.
  - `docs/milestones/` — AIM-2 13-week self-study roadmap.
- **Key decisions**:
  - 2026-12-08 — Vibe API-key model split: `zai/glm-5.4` (orchestrator), `mistral-large-4-0` (planner/testing), `deepseek-v4-1-flash-1017` (workers), `zai-glm-5-3-flash` (fan-out); context clamp 250k–300k.
  - 2026-12-11 — Added `.agents/` harness for Antigravity (`Orchestrator / Neon High`, `Carbon`, `Neon`, `Hydrogen`) and decoupled `memory-bank/` as an independent gitignored repository (no submodule) on branch `aim2-harvard`.

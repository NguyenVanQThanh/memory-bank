# 2026-12-08 — project setup

- Copied pstack harness (.claude, .vibe, CLAUDE.md, AGENTS.md) from Bazi_Main into this repo.
- Model routing file: `.vibe/harness/model-routing.md` (GLM-5.4 orchestrator max / Mistral Large 4 planner-test high / DeepSeek workers medium / glm-5.3-flash fan-out low; context clamp 250k–300k).
- Memory: `MEMORY.md` checkpoints + mem0 MCP server (`.vibe/config.toml`, key only in `~/.vibe/.env`) + remote brain `memory-bank/` synced to private GitHub repo with SHA-256 integrity check.

# Sketch — translation-app-customize (v1.0 local translation/vocab app)

```
translation-app-customize/
├── .claude/pstack/            # vendored pstack harness (Claude Code/Cursor) + .claude/rules/pstack-models.md
├── .vibe/                     # Vibe CLI: config.toml (mem0 MCP + secret denylist) + harness/*.md
├── .agents/                   # Antigravity: rules (project-harness, model-routing) + skills/memory-sync
├── AGENTS.md / CLAUDE.md      # shared project rules (short replies, secret safety, file headers)
├── MEMORY.md                  # in-repo checkpoints + decisions log (Layer 1 memory)
├── memory-bank/               # gitignored independent repo -> github.com/NguyenVanQThanh/memory-bank, branch translation-app-customize (Layer 2)
├── scripts/memory-pull.sh     # pull + verify SHA-256 of INDEX.md before merge
├── scripts/memory-push.sh     # push + recompute index_sha256 into .vibe/harness/memory-security.toml
├── docs/plan/v1.0-translation-app-plan.md   # researched v1.0 plan (stack, schema, milestones)
└── (sẽ thêm) src-tauri/       # Rust + Tauri v2 app: capture / translate / db(sqlx+Postgres Docker) / chat(Ollama+SSE) / events
    └── docker-compose.yml     # postgres:16 (127.0.0.1) + libretranslate
```

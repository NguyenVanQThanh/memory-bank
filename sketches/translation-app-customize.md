# Sketch — translation-app-customize (v1.0 local translation/vocab app)

```
translation-app-customize/
├── .claude/pstack/            # vendored pstack harness (Claude Code/Cursor) + .claude/rules/pstack-models.md
├── .vibe/                     # Vibe CLI: config.toml (mem0 MCP + secret denylist) + harness/*.md
├── .agents/                   # Antigravity: rules (project-harness, model-routing) + skills/memory-sync
├── AGENTS.md / CLAUDE.md      # shared project rules (short replies, secret safety, file headers)
├── MEMORY.md                  # in-repo checkpoints + decisions log (Layer 1 memory)
├── memory-bank/               # gitignored independent repo -> github.com/NguyenVanQThanh/memory-bank, branch translation-app-customize (Layer 2)
├── crates/
│   ├── core/                  # app-core: db (sqlx), translate (WordNet/LibreTranslate), chat (Mistral/Ollama SSE), voice, session, events
│   ├── capture/               # Windows-only 3-tier selection capture (UIA -> Win32 EM_GETSEL/WM_GETTEXT -> Ctrl+C+restore), cursor pos, hotkey, startup
│   └── autobot/               # e2e driver per phase (M1..M6) against real Postgres
├── src-tauri/                 # Tauri v2 desktop shell (single tray icon + menu, dashboard + popup windows, IPC commands)
├── src/ + index.html + popup.html   # Vite + Vanilla JS Lazy Learn SPA (unified Vocabulary + SRS Progress, Mindmap, Practice, IELTS, AI Chat, Reports, Settings, Quick Translate) & always-on-top popup
├── migrations/0001..0005      # Postgres schema, seed data, WordNet entries, exercise engine v2 (vocab_progress L1-L5, IELTS config), and review fixes
├── scripts/                   # memory-pull/push, smoke-test, gen-e2e-report, ci-verify, import-wordnet.py
├── docker-compose.yml         # postgres:16 (127.0.0.1:5433) + libretranslate (profile: translate)
└── docs/plan + docs/reports   # v1.0 plan and per-phase e2e reports
```

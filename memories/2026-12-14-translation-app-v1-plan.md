# 2026-12-14 — translation-app-customize: harness clone + v1.0 plan for local translation/vocab app

- Cloned the full harness (.claude/pstack, .vibe, .agents, AGENTS.md/CLAUDE.md/MEMORY.md, scripts) from AIM-2-harvard into translation-app-customize; renamed all repo refs to `translation-app-customize` (branch/mem0 user id/config headers included); pstack upstream left untouched.
- Re-scoped domain in `.agents/rules/project-harness.md` (section 4), `.agents/README.md`, `.agents/rules/model-routing.md` from AIM-2 to the translation app.
- Wrote the researched v1.0 plan at `docs/plan/v1.0-translation-app-plan.md`.

## v1.0 product (user requirements)
- Local Windows app, EN-EN / EN-VI translation + vocabulary learning.
- Dashboard monitor: saved vocab, app usage time, exercises done/pending (fill full word, fill-in-the-blank, translate sentence, AI conversation, IELTS-style reading/listening), all organized as mindmap (nodes + links + modules/topics).
- Unikey-style background popup: highlight text anywhere on Windows -> popup with translate / add-to-study-list (DB) actions.

## Stack decisions (researched 2026-12-14)
- Rust + Tauri v2: tray + dashboard window + always-on-top popup, webview UI, small single binary.
- PostgreSQL 16 in Docker + sqlx (compile-time checked, migrations); schema identical to future cloud.
- EN-EN: Princeton WordNet loaded into Postgres full-text search. EN<->VI: LibreTranslate/Argos container (offline, CPU) behind a `TranslationProvider` trait (cloud API swappable later).
- AI conversation: local Ollama (127.0.0.1:11434) with SSE streaming via reqwest; cloud API optional fallback.
- Text capture hybrid: uiautomation-rs -> windows-rs Win32 -> clipboard fallback; trigger via global hotkey and/or UIA selection event.
- No RabbitMQ/Kafka in v1.0 (overkill for single-user local): in-process tokio broadcast event bus + Postgres outbox table behind an `EventBus` trait; broker reserved for the cloud version.
- Mindmap: topics adjacency list (parent_id) + topic_links edge table; recursive CTE traversal.
- Milestones M1 (skeleton+DB) -> M2 (popup translate) -> M3 (dashboard stats) -> M4 (mindmap) -> M5 (exercises incl. IELTS) -> M6 (AI chat) -> M7 (installer/polish).

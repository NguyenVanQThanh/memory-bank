# 2026-12-14 — translation-app-customize: harness setup + v1.0 plan for local translation/vocab app

- Cloned the full harness (.claude/pstack, .vibe, .agents, AGENTS.md/CLAUDE.md/MEMORY.md, scripts) from the previous project repo into translation-app-customize; renamed all repo refs to `translation-app-customize` (branch/mem0 user id/config headers included); pstack upstream left untouched.
- Scoped domain in `.agents/rules/project-harness.md` (section 4), `.agents/README.md`, `.agents/rules/model-routing.md` to the translation app.
- Wrote the researched v1.0 plan at `docs/plan/v1.0-translation-app-plan.md`.

## v1.0 product (user requirements)
- Local Windows app, EN-EN / EN-VI translation + vocabulary learning.
- Dashboard monitor: saved vocab, app usage time, exercises done/pending (fill full word, fill-in-the-blank, translate sentence, AI conversation, IELTS-style reading/listening), all organized as mindmap (nodes + links + modules/topics).
- Unikey-style background popup: highlight text anywhere on Windows -> popup with translate / add-to-study-list (DB) actions.

## Stack decisions (researched 2026-12-14)
- Rust + Tauri v2: tray + dashboard window + always-on-top popup, webview UI, small single binary.
- PostgreSQL 16 in Docker + sqlx (compile-time checked, migrations); schema identical to future cloud.
- EN-EN: Princeton WordNet loaded into Postgres full-text search. EN<->VI: LibreTranslate/Argos container (offline, CPU) behind a `TranslationProvider` trait (cloud API swappable later).
- Text capture hybrid: uiautomation-rs -> windows-rs Win32 -> clipboard fallback; trigger via global hotkey and/or UIA selection event.
- No RabbitMQ/Kafka in v1.0 (overkill for single-user local): in-process tokio broadcast event bus + Postgres outbox table behind an `EventBus` trait; broker reserved for the cloud version.
- Mindmap: topics adjacency list (parent_id) + topic_links edge table; recursive CTE traversal.

## AI Conversation — dual mode (updated 2026-12-14)
- **Priority: Mistral API key (La Plateforme)** — OpenAI-compatible `POST https://api.mistral.ai/v1/chat/completions`, `Authorization: Bearer $MISTRAL_API_KEY`, SSE via `stream: true` (`data: [DONE]` terminator). Key lives ONLY in local `.env` (gitignored + tool-denylisted), never in code/repo.
- **Fallback/offline: Ollama local** (`127.0.0.1:11434`, same SSE shape).
- Mode toggle button in chat UI + popup ("AI: Mistral | Local"), persisted in `settings` table; `ChatProvider` trait with `MistralProvider` / `OllamaProvider`.
- Model pick (Dec 2026 pricing): default chat = `mistral-small-latest` class (Small 4: 256K ctx, ~$0.15 in / $0.60 out per 1M tokens); escalate to Mistral Large 4 (1M ctx, $0.70/$2.10) for complex explanations; Medium 3.5 ($1.50/$7.50) for agentic tasks. Model selectable in settings.

## Testing strategy (added 2026-12-14)
- Smoke test per milestone: `scripts/smoke-test.ps1` + Rust `tests/smoke.rs` — app starts, DB ping OK, popup on synthetic hotkey, translate non-empty, first chat token streamed; exit 0/1 gate.
- Autobot: `crates/autobot` drives the real app via tauri-driver/thirtyfour (webview) + enigo/uiautomation-rs (inject selection into a sacrificial Notepad window) -> assert popup -> add-to-list -> assert DB row; scripted exercise + chat turn with stub provider (offline-safe).
- E2E report per phase: autobot runs `tests/e2e/phase-Mx/`; `scripts/gen-e2e-report.ps1` collects pass/fail + screenshots (webview via Playwright/tauri-driver; full desktop incl. popup via `screenshot` crate / GDI) into `docs/reports/e2e/Mx/report.md` + `images/*.png`.
- Milestones M1 (skeleton+DB) -> M2 (popup translate) -> M3 (dashboard stats) -> M4 (mindmap) -> M5 (exercises incl. IELTS) -> M6 (AI chat dual-mode + voice) -> M7 (installer/polish).

## Voice conversation mode (added 2026-12-14, plan §3.2)
- Flow: mic (`cpal`) -> STT -> ChatProvider (Mistral API | Ollama) SSE stream -> TTS reply -> playback (`rodio`).
  - STT by mode: Local = Windows SpeechRecognizer via `windows-rs` (MSIX packaged app) or whisper.cpp offline; Mistral = Voxtral Transcribe Realtime (~$0.008/min). WebView2 has NO Web Speech API -> native bridge required.
  - TTS by mode: Local = `SpeechSynthesizer` (OneCore, offline) or Piper (`piper-rs`); Mistral = Voxtral TTS.
- Session lifecycle: at session start the **user picks a difficulty** (easy/medium/hard or level 1–5, stored in `conversations.difficulty`) and the AI proposes **1..N missions** accordingly (easy=1, medium=2–3, hard=4–5), each tracked in its own `session_missions` row (pending/achieved/skipped); when all missions are done, AI suggests ending the session; a dedicated STT grammar ("kết thúc" / "end session" / "stop" / "tạm biệt") ends the session instantly at the STT layer (ended_reason=voice_command), plus UI button/hotkey.
- Persistence per ended session: full **transcript** in `messages` (with optional audio_url) + AI-generated **review report** in new `session_reviews` table (summary, strengths, weaknesses, new_vocabulary, per-mission results JSONB, suggested_next, provider/model) — viewable/exportable in dashboard Reports tab.
- E2E (phase M6) must cover: voice-command instant end <1s, difficulty -> mission count (1 vs 4–5), all-missions-done -> AI-suggested end, and assert transcript + `session_missions` rows + review row exist for every ended session.

## Repo conventions (added 2026-12-14)
- **English only**: all source files, code comments, docs, and commit messages in translation-app-customize are written in English (rule added to AGENTS.md, CLAUDE.md, .agents/rules/project-harness.md). User-facing chat with the agent may be Vietnamese, but anything committed is English.
- v1.0 plan rewritten in English at `docs/plan/v1.0-translation-app-plan.md`.

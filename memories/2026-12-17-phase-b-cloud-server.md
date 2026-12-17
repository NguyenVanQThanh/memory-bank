# Phase B implemented: cloud API server (2026-12-17, commit 3b53508)

## Shipped
- crates/server (axum 0.8.9 — note: WS is at axum::extract::ws::{WebSocketUpgrade, Message}):
  GET /api/health (no auth); all /api/* require X-App-Key header or ?key= query (WS).
  POST /api/chat = SSE delta stream via app_core MistralProvider (MISTRAL_API_KEY stays server-side).
  POST /api/stt = one-shot base64 WAV -> sherpa-onnx (feature local-stt).
  WS /api/stt/stream?key= accumulates base64 PCM16 frames, transcribes on close, sends {"type":"final","text"}.
- Docker: Dockerfile.server (cargo-chef, --build-arg FEATURES=local-stt), docker-compose.prod.yml
  (db not published + api + caddy), deploy/Caddyfile, .env.prod.example. compose config validated.
- Desktop adapter: settings api_base_url + app_key; when set, sendChat uses fetch SSE to /api/chat,
  mic streams PCM over WS /api/stt/stream. Slim default exe (8.67 MB) needs no local model.
- Plan doc updated (section 10 with deploy commands), README cloud section.

## Verified live
- release binary: health 200; chat/stt 401 no-key & wrong-key, 200 with key; POST /api/stt on bundled
  vi test wav -> "ÂM LƯỢNG TV GIẢM" correct; WS bad key rejected at upgrade, good key opens.
- cargo test all suites pass; desktop exe rebuilt 8.67 MB, UIA smoke GREEN.
- Docker Desktop daemon was flaky on dev box (docker build hung) — image build to run on VPS/CI.

## Deploy on remote server
cp .env.prod.example .env.prod && fill; API_FEATURES=local-stt docker build --build-arg FEATURES=local-stt -f Dockerfile.server -t app-server:local . ; docker compose -f docker-compose.prod.yml --env-file .env.prod up -d

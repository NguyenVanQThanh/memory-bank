# sherpa-onnx local STT integrated (2026-12-17, commit 3e07e48)

## What shipped
- `crates/core/src/sherpa.rs`: sherpa-onnx 2.0.4 (crates.io). Auto-download + extract of
  `sherpa-onnx-zipformer-vi-30M-int8-2026-02-09.tar.bz2` (26.4 MB compressed) into
  `<exe dir>/sherpa-models/` on first use. Extraction uses Windows built-in `tar.exe`
  (bsdtar) because bzip2-sys crashes MSVC cl.exe (0xc0000005).
- STT: OfflineRecognizer one-shot over 16 kHz mono PCM (hound WAV parse + linear
  resample). The 30M-int8 vi model is OFFLINE-only (OnlineRecognizer fails with
  'encoder_dims does not exist'); no official streaming vi model exists.
- Commands: sherpa_models_status_cmd, sherpa_download_model_cmd, voice_stt_local_transcribe_cmd.
- Settings UI: stt_mode cloud|local + download button; mic uses local one-shot when local.
- TTS local DROPPED: sherpa-onnx v2 ignores espeak data_dir ("deprecated since v2.0.0"),
  so Kokoro AND Piper vi fail phonemization client-side. TTS = Windows System.Speech.
- Verified: cargo test 16 pass; `cargo run -p app-core --example sherpa_smoke` transcribes
  the model's bundled vi test wavs 3/3 in ~1.5 s each. Release exe 28.9 MB (onnxruntime
  linked), starts clean, UIA smoke green.
- Deploy plan: docs/plan/cloud-server-deploy-2026-12-17.md (managed PG -> axum server
  crates/server with server-side API keys, SSE chat, WS STT; compose.prod + Caddy TLS;
  GH Actions release; monitoring; cost table; rollout checklist).

## Lessons
- sherpa-onnx v2 API differs from docs snippets: config fields are flat
  (enable_endpoint: bool, rule1_min_trailing_silence: f32), get_result returns
  Option<RecognizerResult>, OfflineTts uses model.vits + generate_with_config.
- Always read the vendored crate source in ~/.cargo/registry for exact field names.

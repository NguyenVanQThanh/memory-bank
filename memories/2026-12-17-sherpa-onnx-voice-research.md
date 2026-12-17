# Voice conversation upgrade research: sherpa-onnx (2026-12-17)

Current state: STT is cloud-only via Mistral Voxtral (HTTP batch `voxtral-mini-latest`, WS realtime `voxtral-mini-transcribe-realtime-3` at wss://api.mistral.ai/v1/audio/transcriptions/realtime) in crates/core/src/voice.rs. TTS is per-sentence buttons via cloud.

## sherpa-onnx findings (web research Dec 2026)
- Official Rust crate `sherpa-onnx` on crates.io + rust-api-examples (streaming_zipformer_microphone.rs) — can be embedded DIRECTLY in the Tauri app (no separate server needed). Also supports websocket server/client.
- Best Vietnamese streaming models: `sherpa-onnx-zipformer-vi-2025-04-20`, int8 variant, and newest `sherpa-onnx-zipformer-vi-30M-int8-2026-02-09` (30M params, INT8, ~100 MB archive / 120-150 MB extracted, streaming + VAD + endpointing built in). Download: github.com/k2-fsa/sherpa-onnx/releases/download/asr-models/...
- Alternative: run `rust-asr-server` (github.com/aivo0/rust-asr-server, WebSocket streaming ASR server supporting sherpa-onnx/FastConformer/Parakeet) as a sidecar process and connect from Tauri over WS — mirrors our current Voxtral WS design, easier swap.
- TTS on-device: sherpa-onnx supports Kokoro 1.0 multilingual TTS incl. Vietnamese (offline, multi-speaker) — could replace cloud TTS for per-sentence playback.

## Recommendation
Phase 1: add sherpa-onnx as an optional local STT provider (feature flag "stt_mode: cloud|local"), embed the Rust crate, use zipformer-vi-30M-int8 streaming with VAD, keep Voxtral WS as fallback. Model file bundled next to exe or downloaded on first use (~100 MB). Phase 2: Kokoro TTS local for hints/answers.

## Trade-offs
- + privacy/offline, lower latency, no API cost; - exe grows by onnxruntime (~50-100 MB) + model (~100-150 MB), RAM usage up, Vietnamese accuracy vs Voxtral needs benchmark.

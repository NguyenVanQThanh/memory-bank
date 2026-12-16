# 2026-12-16 — Voice: STT model fix + streaming mic + per-sentence TTS

- Fixed Voxtral STT 400: model `voxtral-mini-transcribe-realtime` -> `voxtral-mini-latest` (batch) and
  `voxtral-mini-transcribe-realtime-3` (realtime WS: wss://api.mistral.ai/v1/audio/transcriptions/realtime)
- Streaming mic: tokio-tungstenite WS proxy in Tauri, commands voice_stt_stream_start/send/stop,
  partials emitted as `stt-partial` events; frontend MediaRecorder 1500ms chunks -> live transcript in
  chat input; fallback to one-shot voice_transcribe_wav_cmd when WS unavailable
- Chat AI messages split per-sentence, each with own TTS play button (voice_tts_wav_cmd)
- Exe now 9 MB (tokio-tungstenite added ~0.6 MB after LTO strip)

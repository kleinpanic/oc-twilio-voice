# oc-twilio-voice

[![CI](https://github.com/kleinpanic/oc-twilio-voice/actions/workflows/ci.yml/badge.svg)](https://github.com/kleinpanic/oc-twilio-voice/actions/workflows/ci.yml)

Custom Twilio voice server for OpenClaw.

## Architecture

Failover chain for incoming and outgoing calls:

1. **OpenAI Realtime API (GPT-4o)**: Primary path for low-latency, conversational voice bridge. Audio is bridged in Twilio-native G.711 µ-law with no transcoding (`src/realtime.ts`).
2. **STT → LLM → TTS**: Fallback path if OpenAI Realtime is unavailable or fails mid-call.
   - **STT** (`src/stt.ts`): local Spark (`SPARK_STT_URL`) → OpenAI Whisper API (`OPENAI_API_KEY`) → ElevenLabs Scribe (`ELEVENLABS_API_KEY`).
   - **LLM** (`src/gateway.ts`): local Spark OpenAI-compatible chat-completions (`SPARK_LLM_URL`, default `http://dgx-spark.local:18091/v1/chat/completions`; model via `VOICE_FALLBACK_MODEL`). Authed with `SPARK_API_KEY`. OpenRouter is intentionally not used.
   - **TTS** (`src/tts.ts`): local Spark Kokoro (`SPARK_TTS_URL`) → ElevenLabs TTS (`ELEVENLABS_API_KEY`).

## Requirements

- **Node.js >= 24.16.0** (enforced in `package.json`; the bundled `openclaw` dependency requires it).
- **ffmpeg** on `PATH` (used for µ-law/WAV transcoding on the fallback path). Override the binary with `FFMPEG_PATH` if needed.
- A **Twilio** account with a voice-capable number.
- A running **OpenClaw** gateway for the companion plugin.

## Installation

```bash
npm install
npm run build
# Optional: build/validate the OpenClaw companion plugin (needs the openclaw CLI)
npm run plugin:build
npm run plugin:validate
```

## How to cut over from the old plugin

1. Stop the existing OpenClaw voice-call plugin if it's running on the same port (3334).
2. Start this service (either manually or via systemd).
3. Update your Twilio Webhook URL to: `https://{PUBLIC_URL_HOST}/voice/webhook`.

## Environment Variables

Copy `.env.example` to `.env` and fill in the values:

- `OPENAI_API_KEY`: Required for the OpenAI Realtime primary path (also used as the Whisper STT fallback).
- `OPENCLAW_HOOKS_TOKEN`: OpenClaw gateway access token; also the fallback bearer token for `POST /call`.
- `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_FROM_NUMBER`: Required for outbound calls. `TWILIO_AUTH_TOKEN` is also used to verify the `X-Twilio-Signature` on `/voice/webhook`; unsigned or forged webhook requests get a 403.
- `TWILIO_SKIP_SIGNATURE_VERIFICATION`: Set to `true` only for local testing to bypass webhook signature checks.
- `CALL_API_TOKEN`: Bearer token required by `POST /call` (falls back to `OPENCLAW_HOOKS_TOKEN`). If neither is set, `/call` is disabled (503).
- `ALLOWED_CALLERS`: Comma-separated list of authorized E.164 phone numbers. Only calls to/from an allowlisted number are accepted, and outbound calls can only target an allowlisted number.
- `SPARK_API_KEY`, `SPARK_STT_URL`, `SPARK_LLM_URL`, `SPARK_TTS_URL`, `SPARK_TTS_VOICE`, `VOICE_FALLBACK_MODEL`: Local Spark STT/LLM/TTS fallback configuration.
- `ELEVENLABS_API_KEY`, `ELEVENLABS_VOICE_ID`, `ELEVENLABS_MODEL_ID`: ElevenLabs STT/TTS fallback.
- `PUBLIC_URL_HOST`: The public hostname of your server (e.g., `yourserver.com`), used to build webhook/stream URLs and to verify Twilio signatures.
- `PORT`: Default 3334.

## Systemd Service Setup

Create `~/.config/systemd/user/oc-twilio-voice.service`:

```ini
[Unit]
Description=oc-twilio-voice — custom Twilio voice server
After=network-online.target openclaw-gateway.service

[Service]
WorkingDirectory=/home/broklein/codeWS/TypeScript/oc-twilio-voice
ExecStart=/home/broklein/.nvm/current/bin/node dist/index.js
Restart=on-failure
RestartSec=10
EnvironmentFile=/home/broklein/codeWS/TypeScript/oc-twilio-voice/.env

[Install]
WantedBy=default.target
```

Enable it:

```bash
systemctl --user daemon-reload
systemctl --user enable oc-twilio-voice.service
```

## Outbound Calls

To initiate an outbound call (the `to` number must be in `ALLOWED_CALLERS`):

```bash
curl -X POST http://localhost:3334/call \
  -H "Authorization: Bearer $CALL_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"to": "+1234567890"}'
```

## OpenClaw Companion Plugin

This package also exposes a native OpenClaw tool entrypoint at `./dist/plugin.js`.
The service still runs through systemd; the plugin only gives agents controlled
tools for service status and allowlisted outbound calls.

```bash
openclaw plugins install --link /home/broklein/codeWS/TypeScript/oc-twilio-voice
openclaw plugins inspect oc-twilio-voice --json
```

Tools:

- `oc_twilio_voice_status`: checks the local service `/status` endpoint.
- `oc_twilio_voice_call`: optional side-effect tool for POST `/call`.

## Development

```bash
npm run typecheck   # tsc --noEmit
npm test            # hermetic offline tests (webhook, gateway, security)
npm run build       # tsc → dist/
```

CI (`.github/workflows/ci.yml`) runs these on Node 24 plus `npm audit --omit=dev` and a JSON check of `openclaw.plugin.json`. The tests mock Twilio/Spark/OpenAI/ElevenLabs and never place a real call or hit a live service.

## License

GPL-3.0-only. See [LICENSE](LICENSE).

# ANJANA AI V12.0 — Hybrid AI Assistant

ANJANA AI is a Sinhala + English assistant foundation for Windows and Android/PWA, using a Node.js/Express backend and a hybrid AI provider strategy.

## V12.0 stabilization branch

This branch is a controlled V12.0 stabilization workspace based on the existing `feature/v12-live-avatar-workspace` branch. The `main`, existing feature, and backup branches are preserved. No production deployment or merge is performed automatically.

## AI provider order

With `AI_PROVIDER=hybrid`, the intended provider order is:

1. Google Gemini — primary cloud provider (`GEMINI_API_KEY`, `GEMINI_MODEL`).
2. OpenAI — backup cloud provider (`OPENAI_API_KEY`, `OPENAI_BASE_URL`, `OPENAI_MODEL`; legacy `BACKUP_OPENAI_*` variables are supported by the server).
3. Ollama — local provider (`OLLAMA_BASE_URL`, `OLLAMA_MODEL`).

Use only model identifiers enabled for the relevant provider account. A configured key is not proof of a successful connection; run the application's provider diagnostics.

## Setup

1. Install Node.js 20 or newer.
2. Run `npm install`.
3. Copy `.env.example` to `.env`.
4. Add credentials locally or in the hosting provider's secret/environment settings. Never commit real keys.
5. Install Ollama and pull the configured model if local inference is required.
6. Run `npm test`, then `npm start`.
7. Open `http://localhost:3000`.

## Memory and security

Conversation context is stored using the encrypted ContextStore only when a strong `BRAIN_ENCRYPTION_KEY` is configured. Without it, persistence is disabled and context remains process-local. Keep the encryption key backed up securely; losing it makes previously encrypted context unreadable. Do not place secrets in browser code, GitHub files, screenshots, or chat messages.

## LiveAvatar

LiveAvatar requires an account-owned avatar ID and server-side credentials. Live streaming, TTS, account eligibility, and credit usage must be verified with the provider. The example configuration uses sandbox mode; set production mode only after confirming the account and avatar are eligible.

## Platform status and limitations

- Windows: Node.js server and browser/PWA interface; validate on the target Windows machine.
- Android: responsive web/PWA path; native APK packaging and real-device testing remain separate release tasks.
- Camera preview does not imply vision-model processing.
- Research endpoint availability does not imply a completed Research UI.
- Do not treat roadmap items such as autonomous device control, robot control, generative media, or long-term semantic memory as implemented until separately tested.

## Verification

```bash
npm install
npm test
npm start
```

Tests and local startup do not replace live provider, Render, Android, microphone, camera, or LiveAvatar end-to-end verification.

## Release safety

This branch is not merged into `main`. Review the complete diff and test results before creating a pull request or deploying.

# BusinessVoice

**Describe your business out loud. Get an AI receptionist in under two minutes.**

BusinessVoice is a voice-first, no-code platform that helps Indian small business owners create personalized AI receptionists simply by talking about their business — in English, Malayalam or Hindi.

Built for the **Wispr Flow × Scaler — India Runs on Voice Hackathon**.

## Status

🚧 Early development — specifications in progress. See [`STATE.md`](STATE.md).

## Planned Features

- Voice-based business onboarding
- Automatic AI receptionist generation
- Voice-based receptionist customization
- In-browser test calls
- Real inbound phone calls and human call transfer *(pending verification)*
- English, Malayalam and Hindi conversations
- Dashboard with call history, transcripts, summaries and recordings

## Quick Start

```bash
docker compose up
```

No API keys or `.env` file required to start. *(Coming soon.)* To enable live providers, copy `.env.example` to `.env` and fill in your keys.

## Documentation

- [`specs/PRODUCT.md`](specs/PRODUCT.md) — product vision, scope, constraints
- [`STATE.md`](STATE.md) — decisions, progress, open issues
- [`CLAUDE.md`](CLAUDE.md) — development instructions for AI agents

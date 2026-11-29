# BusinessVoice — Product Spec

Status: **Draft v0.1** — requirements interview pending. Items marked *(TBV)* are To Be Verified against provider documentation.

## 1. Vision

A voice-first, no-code platform that lets Indian small business owners create a personalized AI receptionist in under two minutes by describing their business out loud.

## 2. Target User

Indian small business owners (clinics, salons, restaurants, repair shops, tutors, etc.) who are not technical and prefer speaking over typing.

## 3. Scope

### In scope (intended capabilities)

| # | Capability | Priority | Notes |
|---|---|---|---|
| C1 | Conversational voice onboarding (owner describes business) | Must | Core demo moment |
| C2 | Automatic receptionist generation from onboarding | Must | Prompt/config generated from transcript |
| C3 | Browser-based voice testing of the receptionist | Must | Works without a phone number |
| C4 | Voice-based customization ("make it more formal", "we close at 9") | Should | |
| C5 | Multilingual: English, Malayalam, Hindi | Should | Malayalam quality *(TBV)* |
| C6 | Dashboard: call history, transcripts, summaries, recordings | Should | Recordings depend on provider *(TBV)* |
| C7 | Real inbound phone calls | Could | Indian number provisioning *(TBV)* |
| C8 | Human call transfer for complex enquiries | Could | Depends on C7 *(TBV)* |

Priorities are provisional until the requirements interview is complete.

### Out of scope

CRM, WhatsApp integration, accounting, inventory, business analytics.

## 4. Hackathon Constraints

- Event: Wispr Flow × Scaler — India Runs on Voice Hackathon.
- Deadline: **2026-11-30, 11:59 PM IST**.
- Public GitHub repository; original code written during the hackathon.
- `docker compose up` must start the app **with no API keys and no `.env` file** (requires a graceful no-key/demo mode).
- `.env.example` with placeholder values.
- Working end-to-end voice-first prototype.
- Demo video ≤ 3 minutes.

## 5. Success Criteria (draft)

1. A new owner goes from landing page to a working receptionist in < 2 minutes, using voice only.
2. The receptionist answers questions about that business correctly in a browser test call.
3. `docker compose up` on a clean machine brings up the app without errors and without keys.
4. The demo video shows the full flow end to end.

## 6. Open Questions

Tracked in [`STATE.md`](../STATE.md) → Open Issues. Resolved via the requirements interview.

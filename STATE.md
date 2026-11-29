# STATE.md — Project State & Handover

Last updated: 2026-11-29 by Devin (provider research)

## Current Phase

**Initialization complete → Requirements interview in progress.** No tech stack selected, no dependencies installed, no application code.

## Decisions

| Date | Decision | Rationale |
|---|---|---|
| 2026-11-29 | Repo initialized with README, CLAUDE.md, STATE.md, specs/PRODUCT.md | Shared baseline for all agents |
| 2026-11-29 | Telephony (inbound calls, call transfer) treated as desired, pending verification | Indian number provisioning and transfer support unverified |
| 2026-11-29 | Research recommends Bolna (agent + browser web-call) + Sarvam STT/TTS + OpenAI-compatible LLM, each behind a Mock fallback (proposal, see `specs/RESEARCH.md`) | Only Bolna documents REST agent creation, browser SDK, Indian numbers and Malayalam together; Sarvam VA has no create-agent API |

## Progress

- [x] Repository scaffold and specs
- [ ] Requirements interview
- [x] Provider research (voice agent platform, STT/TTS, telephony) — `specs/RESEARCH.md`
- [ ] Tech stack decision
- [ ] Implementation
- [ ] Testing
- [ ] Demo video

## Open Issues / Needs Verification

1. **Timeline:** ~30 hours remain until the deadline (2026-11-30 11:59 PM IST). Scope must be cut to match.
2. **No-key startup:** Define what the app does under `docker compose up` with no keys (mock/demo mode vs. key entry in UI).
3. **Malayalam support:** Sarvam STT/TTS verified for ml/hi (RESEARCH §8). Malayalam on a live Bolna web call is still unverified (no Bolna key).
4. **Indian phone numbers:** Every route needs KYC or compliance approval (Bolna: CIN + GST; Sarvam/Vobiz: KYC; Plivo/Exotel: business KYC). Vapi, Retell and LiveKit sell US numbers only. Treat as a stretch goal.
5. **Call transfer:** Bolna and Sarvam document cold transfer only, on phone calls. Warm transfer exists on Retell, LiveKit and Vapi (Twilio only).
6. **Recordings:** Documented on Bolna (`GET /executions/{id}` → transcript, summary, recording_url).
7. **Unverified:** Bolna web-call pricing, free-tier concurrency, and latency with Sarvam providers. Needs one authenticated test with a Bolna key.

## Handover Notes

- Start by reading `CLAUDE.md` and `specs/PRODUCT.md`.
- Provider research done: see `specs/RESEARCH.md` (recommendation in §1, architecture and no-key mode in §3).
- Next step: tech stack decision, then implementation.

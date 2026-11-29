# STATE.md — Project State & Handover

Last updated: 2026-11-29 by Claude

## Current Phase

**Initialization complete → Requirements interview in progress.** No tech stack selected, no dependencies installed, no application code.

## Decisions

| Date | Decision | Rationale |
|---|---|---|
| 2026-11-29 | Repo initialized with README, CLAUDE.md, STATE.md, specs/PRODUCT.md | Shared baseline for all agents |
| 2026-11-29 | Telephony (inbound calls, call transfer) treated as desired, pending verification | Indian number provisioning and transfer support unverified |

## Progress

- [x] Repository scaffold and specs
- [ ] Requirements interview
- [ ] Provider research (voice agent platform, STT/TTS, telephony)
- [ ] Tech stack decision
- [ ] Implementation
- [ ] Testing
- [ ] Demo video

## Open Issues / Needs Verification

1. **Timeline:** ~30 hours remain until the deadline (2026-11-30 11:59 PM IST). Scope must be cut to match.
2. **No-key startup:** Define what the app does under `docker compose up` with no keys (mock/demo mode vs. key entry in UI).
3. **Malayalam support:** Verify STT/TTS/LLM quality for Malayalam with candidate providers.
4. **Indian phone numbers:** Verify whether candidate providers can provision Indian inbound numbers (regulatory/KYC requirements).
5. **Call transfer:** Verify warm/cold transfer support in candidate providers.
6. **Recordings:** Verify provider support for call recording retrieval.

## Handover Notes

- Start by reading `CLAUDE.md` and `specs/PRODUCT.md`.
- Next step: finish the requirements interview, then research providers for items 3–6 above.

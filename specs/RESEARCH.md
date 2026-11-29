# BusinessVoice — Technical Research & Feasibility

Researched 2026-11-29 by Devin. This is research only: no application code, no purchases, and no credentials in this file.

## Evidence labels

| Label | Meaning |
|---|---|
| **[DOC]** | Stated in official provider documentation or an official pricing page, fetched 2026-11-29 (link given). |
| **[EXP]** | Checked experimentally from the Devin VM on 2026-11-29. Result recorded in [§8](#8-experiments-run-2026-11-29). |
| **[UNV]** | Unverified assumption or inference. Check before building on it. |

Most provider docs serve Markdown copies: add `.md` to any docs URL below. Pricing changes often, so recheck it before committing.

---

## 1. Recommendation (TL;DR)

**Build on Bolna for the voice agent. Use Sarvam model APIs for onboarding speech-to-text (STT) and voice preview. Use an OpenAI-compatible LLM (Groq or Sarvam) for config extraction. Put every provider behind a small interface with a Mock implementation, so `docker compose up` works without keys.**

Why Bolna:
- It is the only candidate that documents all of the following together:
  - per-business agent creation through REST (`POST /v2/agent`);
  - an embeddable browser voice SDK with server-minted ephemeral sessions;
  - native Indian numbers, attached to an agent via API;
  - Malayalam/Hindi/English with automatic mid-call switching, using Sarvam STT/TTS underneath;
  - cold transfer to a phone number;
  - transcripts, summaries and recordings, available through webhook or polling.
- **[DOC]** All links are in §2.1.

Why not the others as the primary choice:
- **Sarvam Voice Agents:** best Indic voice quality, but the public API has **no create-agent endpoint**. Agents are authored in the dashboard, with Genie, or through an OAuth MCP server, so per-business dynamic creation from our backend is not documented.
- **Vapi / Retell / LiveKit Cloud:** sell **US numbers only** (Retell also sells Canada). Retell does not list Malayalam. Vapi's warm transfer works on Twilio only.
- See §2 for details.

Scope advice for the deadline (2026-11-30 23:59 IST):

| Priority | Capability | Feasibility |
|---|---|---|
| Must | Voice onboarding → generated receptionist config | High. Sarvam STT + LLM extraction **[EXP]** |
| Must | Browser voice test of the generated agent | High with a Bolna key **[DOC]**. Mock/text test without keys |
| Should | Malayalam / Hindi / English / mixed | High **[DOC]**. Sarvam STT/TTS quality checked **[EXP]** |
| Should | Transcripts, summaries, recordings in dashboard | High **[DOC]** (Bolna executions API) |
| Could | Indian inbound number | **Blocked by KYC/compliance**: needs company documents and approval time **[DOC]**. Treat as a stretch goal |
| Could | Transfer to owner | Cold transfer documented, but phone-only. Warm transfer is not documented on Bolna **[DOC]** |

---

## 2. Provider findings

### 2.1 Bolna — recommended

Auth: `Authorization: Bearer <BOLNA_API_KEY>`. Base URL: `https://api.bolna.ai`. Docs index: https://www.bolna.ai/docs/llms.txt

| # | Capability | Status | Endpoint / details | Docs |
|---|---|---|---|---|
| 1 | Programmatic agent creation | **[DOC]** | `POST /v2/agent` returns `{agent_id, state, version_id}`. Update with `PATCH /v2/agent/{id}`. Body: `agent_config` (tasks → `tools_config`: `llm_agent`, `synthesizer`, `transcriber`, `input`, `output`) plus `agent_prompts.task_1.system_prompt`. Knowledge bases via `/knowledgebase` | [create](https://www.bolna.ai/docs/api-reference/agent/v2/create), [patch](https://www.bolna.ai/docs/api-reference/agent/v2/patch_update), [KB](https://www.bolna.ai/docs/api-reference/knowledgebase/overview) |
| 2 | Browser voice test | **[DOC]** | `@bolna/web-call` SDK. Our backend calls `POST https://api.bolna.ai/web-call/session {agent_id, user_data}` and gets an ephemeral token: single-use, valid about 120 s. The browser joins with that token, so the API key stays on the server. Must start from a user gesture (mic/autoplay). `agent_data.language` sets the start language. `user_data` ≤ 50 KB. Closing the tab hangs up. Errors: `at_capacity` (account or global concurrency cap). | [web-call SDK](https://www.bolna.ai/docs/developer-resources/sdks/web-call), [session API](https://www.bolna.ai/docs/developer-resources/sdks/web-call-api) |
| 3 | Indian numbers | **[DOC]** | `GET /phone-numbers/search?country=IN&provider=plivo\|vobiz`, `POST /phone-numbers/buy`, `GET /phone-numbers/all`. India requires a one-time **compliance application** (Certificate of Incorporation + GST certificate) before buying. Plivo India series: Karnataka (80) and Maharashtra (22). Vobiz needs KYC. **$5/month per number**, plus per-minute call charges. | [buying numbers](https://www.bolna.ai/docs/buying-phone-numbers), [regulated numbers](https://www.bolna.ai/docs/obtaining-regulated-phone-numbers), [compliance](https://www.bolna.ai/docs/compliance-application/introduction), [search](https://www.bolna.ai/docs/api-reference/phone-numbers/search), [buy](https://www.bolna.ai/docs/api-reference/phone-numbers/buy) |
| 4 | Number → dynamic agent | **[DOC]** | `POST /inbound/setup {agent_id, phone_number_id}`. Unlink with `/inbound/unlink`. The number can be moved to a different agent at any time. | [inbound setup](https://www.bolna.ai/docs/api-reference/inbound/agent), [overview](https://www.bolna.ai/docs/api-reference/inbound/overview) |
| 5 | Inbound / outbound | **[DOC]** | Inbound via a linked number. Outbound via `POST /call {agent_id, recipient_phone_number, from_phone_number?}`. If `from_phone_number` is omitted, the account's default number is used, and it must be a number bought on Bolna. Batch calls via `/batches`. | [make call](https://www.bolna.ai/docs/api-reference/calls/make) |
| 6 | Transfer | **[DOC]** cold only | `transfer_call` tool with `call_transfer_number` (E.164 or SIP URI). SIP is Plivo / SIP trunk only. An optional pre-transfer webhook receives `%(reason)s`, `%(summary)s` and the call SID. **No warm/attended transfer found** in the docs (searched the transfer pages for "warm"). Phone calls only, not web calls **[UNV]**. | [transfer calls](https://www.bolna.ai/docs/tool-calling/transfer-calls), [troubleshooting](https://www.bolna.ai/docs/troubleshooting/call-transfer-failed) |
| 7 | ml / hi / en / mixed | **[DOC]** | Language codes `en`, `hi`, `ml`. Automatic mid-call switching between English and 10 Indic languages, including ml and hi. Malayalam STT: Sarvam `saaras:v4` (also Soniox, Gemini, Smallest). Malayalam TTS: Sarvam `bulbul:v3`, ElevenLabs and others. `bulbul:v4-flash` has no Malayalam voices. Prompt guidance: write in Malayalam script and keep English loanwords in Latin script. | [supported languages](https://www.bolna.ai/docs/customizations/supported-languages), [multilingual](https://www.bolna.ai/docs/customizations/multilingual-languages-support), [Malayalam](https://www.bolna.ai/docs/customizations/languages/malayalam) |
| 8 | Recording / transcript / summary / webhook | **[DOC]** | `GET /executions/{id}` returns `transcript`, `summary` (when `call_summary_enabled`), `extracted_data`, `telephony_data.recording_url`, `cost_breakdown`. The webhook is set per agent and fires once per status change. Read final fields only at `completed`. Webhook source IPs: `13.203.39.153`, `13.126.9.249`, `13.202.133.53`. The webhook URL must be public, so polling is easier for a local demo. | [get execution](https://www.bolna.ai/docs/api-reference/executions/get_execution), [webhooks/polling](https://www.bolna.ai/docs/guides/post-call/polling-call-status-webhooks), [limits](https://www.bolna.ai/docs/api-reference/limits) |
| 9 | Pricing / credits | **[DOC]** | **$5 free credits** on signup. Pay-as-you-go from about ₹5.52 (6¢)/min for bundled models, plus telephony and platform fees. Whether web calls bill at the same rate is **[UNV]**. Concurrency is capped per account. | [pricing](https://www.bolna.ai/pricing), [call pricing](https://www.bolna.ai/docs/pricing/call-pricing), [what it costs](https://www.bolna.ai/docs/get-started/what-it-costs) |
| 10 | Complexity | — | About 4 REST calls plus 1 npm SDK. A session-mint proxy is required. Estimate: half a day to integrate **[UNV]** | |

Experimental: the Bolna endpoints are live and return `401` without auth **[EXP]**. No Bolna key was available, so agent creation and web calls were **not** run.

### 2.2 Sarvam AI — best Indic models; Voice Agents platform not dynamic

Two products with separate auth:
- **Model APIs** (`api-subscription-key` header, `https://api.sarvam.ai`).
- **Voice Agents / Samvaad** (`X-API-Key`, `https://apps.sarvam.ai/api/...`).

| # | Capability | Status | Details | Docs |
|---|---|---|---|---|
| 1 | Agent creation | **[DOC]**: no public REST create-agent | The Voice Agents API covers deployments (`POST /api/app-authoring/v1/orgs/{org}/workspaces/{ws}/deployments`), campaigns, instant outbound, analytics, tests, webhook configs and boards. Agents themselves are built in the dashboard, with Genie, or through the remote MCP server `https://mcp.sarvam.ai/voice-agents` (OAuth SSO, one org). Workaround **[UNV]**: one shared template agent personalised per session through `agent_variables`. | [API intro](https://docs.sarvam.ai/voice-agents/api/introduction), [deployments](https://docs.sarvam.ai/api-reference/deployments/create), [variables](https://docs.sarvam.ai/voice-agents/build/variables-personalization), [MCP](https://docs.sarvam.ai/voice-agents/mcp) |
| 2 | Browser test | **[DOC]** | `sarvam-conv-ai-sdk/browser` (`ConversationAgent`, `BrowserAudioInterface`). Needs `org_id`, `workspace_id`, `app_id`, `agent_variables`. Docs: "Never embed your API key in client-side code"; use `baseUrl` pointing at a backend proxy with an empty `apiKey`. | [web SDK](https://docs.sarvam.ai/voice-agents/deploy/sdks/web) |
| 3–4 | Indian numbers | **[DOC]** | Rent through the native Vobiz integration. Requires KYC (Individual or Corporate). Costs ₹59 per 30 days. The number is routed to an inbound deployment or campaign. Bring-your-own (BYO) is also supported: Exotel, Twilio, Plivo, Smartflo, Vobiz, custom SIP. | [rent from Sarvam](https://docs.sarvam.ai/voice-agents/deploy/telephony/rent-from-sarvam), [telephony](https://docs.sarvam.ai/voice-agents/deploy/telephony), [inbound](https://docs.sarvam.ai/voice-agents/deploy/inbounds) |
| 5 | Outbound | **[DOC]** | Instant Outbound API (`/api/outbounds`) and campaigns. | [instant outbound](https://docs.sarvam.ai/api-reference/instant-outbound/create) |
| 6 | Transfer | **[DOC]** | Phone calls only; not available in the browser tester. Works with Vobiz, Plivo, Exotel (extra applets needed) and custom SIP (SIP REFER). Warm transfer not documented. | [call transfer](https://docs.sarvam.ai/voice-agents/build/tools/call-transfer) |
| 7 | Languages | **[DOC]** + **[EXP]** | Platform: 22 Indic languages + English for STT, 11 for TTS. Voice Agents support 11 Indian languages, including ml and hi, with code-mixing. Saaras v4 auto-detects the language. Bulbul v3 handles code-mixed text. | [voice & language](https://docs.sarvam.ai/voice-agents/build/voice-language), [STT](https://docs.sarvam.ai/api-reference/speech-to-text/transcribe), [TTS](https://docs.sarvam.ai/api-reference/text-to-speech/convert) |
| 8 | Recordings etc. | **[DOC]** | Analytics API returns recordings, transcripts and interactions. Webhooks for deployments, campaigns and outbound. | [recordings](https://docs.sarvam.ai/api-reference/analytics/recordings), [webhook configs](https://docs.sarvam.ai/voice-agents/api/webhook-configs/overview) |
| 9 | Pricing | **[DOC]** | Voice Agents ₹3.50/min pay-as-you-go (excluding GST). Telephony ₹0.20 per 30 s pulse. Forwarding ₹0.40 per 30 s pulse (PSTN) or ₹0.35 (SIP). ₹2 per simulated test run. Pay-as-you-go concurrency: 4. **₹100 free credits** for verified users (model APIs). | [VA pricing](https://docs.sarvam.ai/voice-agents/pricing), [API pricing](https://docs.sarvam.ai/api/getting-started/pricing) |

**Role in our architecture:** use the Sarvam model APIs for onboarding (`POST /speech-to-text` with `saaras:v4`, `language_code=unknown`) and for a TTS greeting preview (`POST /text-to-speech` with `bulbul:v3`). The Bolna agent also uses Sarvam STT/TTS internally.

### 2.3 Vapi

| Capability | Status | Details |
|---|---|---|
| Agents / browser | **[DOC]** | `POST https://api.vapi.ai/assistant`, or transient assistants passed inline to `@vapi-ai/web` (public key). Endpoints are live (`401` without auth) **[EXP]**. [Docs index](https://docs.vapi.ai/llms.txt) |
| Numbers | **[DOC]** | One free Vapi number, **US area codes only**. Other countries must be imported via Twilio, Telnyx or SIP. [free telephony](https://docs.vapi.ai/free-telephony), [import Twilio](https://docs.vapi.ai/phone-numbers/import-twilio) |
| Transfer | **[DOC]** | Blind transfer, plus warm modes (`warm-transfer-say-summary` etc.). **Warm modes work on Twilio only**; other providers fall back to blind. [warm transfer](https://docs.vapi.ai/tools/transfer-call/warm-transfer) |
| Languages | **[DOC]** / **[UNV]** | Auto-detect via Deepgram Nova-3 `multi`, Google `Multilingual` or Gladia. No Sarvam provider in the docs index. Malayalam quality unverified. [multilingual](https://docs.vapi.ai/customization/multilingual) |
| Pricing | **[DOC]** | $5 free credits, $0.05/min hosting plus models at cost, 4 concurrent calls. [pricing](https://vapi.ai/pricing) |

### 2.4 Retell AI

| Capability | Status | Details |
|---|---|---|
| Agents / browser | **[DOC]** | Agents and LLMs via API. `POST /v2/create-web-call` returns an `access_token` for `retell-client-js-sdk`. [web call](https://docs.retellai.com/deploy/web-call) |
| Numbers | **[DOC]** | Buys **US and Canada only** ($2/month, payment method required). Other countries via SIP (Twilio, Telnyx, custom). [purchase number](https://docs.retellai.com/deploy/purchase-number) |
| Transfer | **[DOC]** | Cold (SIP REFER), warm and agentic warm transfer. [transfer call](https://docs.retellai.com/build/single-multi-prompt/transfer-call) |
| Languages | **[DOC]** | `hi-IN` is supported. **Malayalam is not listed.** [language support](https://docs.retellai.com/build/language-support) |
| Pricing | **[DOC]** | $10 free credits. Testing is billed at production rates (no free sandbox). [testing pricing](https://docs.retellai.com/test/testing-pricing), [pricing](https://www.retellai.com/pricing) |

### 2.5 LiveKit (Agents + Cloud)

| Capability | Status | Details |
|---|---|---|
| Framework | **[DOC]** | Open-source WebRTC + SIP + Agents framework (Python/Node). We would write and host the agent worker ourselves. [docs](https://docs.livekit.io/llms.txt) |
| Indic | **[DOC]** | Sarvam STT/TTS plugins. STT supports Indic BCP-47 codes and `auto`. [Sarvam STT](https://docs.livekit.io/agents/models/stt/sarvam), [Sarvam TTS](https://docs.livekit.io/agents/models/tts/sarvam) |
| Numbers | **[DOC]** | LiveKit Phone Numbers: **US only**. Indian numbers need an external SIP trunk (Plivo, Twilio, Exotel), which brings that provider's KYC. [phone numbers](https://docs.livekit.io/telephony/start/phone-numbers) |
| Transfer | **[DOC]** | Cold (call forwarding via SIP REFER) and agent-assisted warm transfer (hold → consult room → summary → connect). [transfers](https://docs.livekit.io/telephony/features/transfers), [warm](https://docs.livekit.io/telephony/features/transfers/warm) |
| Pricing | **[DOC]** | Build plan $0/month, no credit card, 1 free number, inference credits included. Agent session $0.01/min. [pricing](https://livekit.io/pricing) |
| Complexity | **[UNV]** | Highest: agent worker, LiveKit server/cloud, tokens, prompt templating and recording all on us. Not advised for a 1-day build. |

### 2.6 Indian telephony providers

| Provider | Status | Key requirements / limits | Docs |
|---|---|---|---|
| **Plivo** | **[DOC]** | Indian numbers are for **India-registered businesses only**. KYC: one of GST / Certificate of Incorporation / Udyam, sealed and signed. Org must use the India data region. Media for both call legs is anchored in India. | [rent India numbers](https://www.plivo.com/docs/numbers/rent-india-numbers), [India calling](https://www.plivo.com/docs/voice/concepts/india-calling) |
| **Exotel** | **[DOC]** | Trial: 7 days, ₹500 credits. **No production virtual numbers until KYC** (1–3 business days; sole proprietors need GST or Shop & Establishment + PAN + ID). AI voice streaming (AgentStream) is a separate offering. | [KYC](https://developer.exotel.com/docs/getting-started/kyc-verification) |
| **Vobiz** (via Bolna or Sarvam) | **[DOC]** | KYC required. Sarvam allows Individual KYC. Bolna requires company documents (CIN + GST). | links in §2.1 and §2.2 |
| **Twilio** | **[DOC]** | Only Indian toll-free (`+91800`) numbers are listed. **Outbound calls to India must come from international (non-Indian) numbers.** Voice OTP is not allowed. Consent rules from TRAI (India's telecom regulator) apply. | [IN voice](https://www.twilio.com/en-us/guidelines/in/voice), [IN regulatory](https://www.twilio.com/en-us/guidelines/in/regulatory) |

**Conclusion:**
- **[DOC]** No provider lets an individual or unregistered team get a working Indian inbound number instantly. Every route requires KYC or compliance approval.
- **[UNV]** Approval is unlikely to finish before the deadline unless the team already has an approved account.
- Recommended handling:
  - make the browser test the primary demo;
  - keep phone number, inbound calls and transfer behind a feature flag;
  - if a pre-approved Bolna account is available, attach a number with `/inbound/setup`.

---

## 3. Recommended architecture

```
Browser (single web app)
 ├─ Onboarding: record mic (MediaRecorder) ─┐   or typed text (works with Wispr Flow dictation)
 ├─ Review/edit generated receptionist      │
 ├─ "Test receptionist" button ─────────────┼──► @bolna/web-call (ephemeral token)
 └─ Dashboard: calls, transcript, summary, recording
                                            ▼
Backend (one container)
 ├─ Transcriber:   SarvamTranscriber | MockTranscriber
 ├─ ConfigExtractor: LLMExtractor (Groq / Sarvam, OpenAI-compatible) | RuleBasedExtractor
 ├─ AgentProvider: BolnaProvider | MockProvider
 │     createAgent(config) -> POST /v2/agent
 │     updateAgent(id, config) -> PATCH /v2/agent/{id}
 │     createWebSession(id) -> POST /web-call/session   (key stays server-side)
 │     attachNumber(id, numberId) -> POST /inbound/setup   [feature-flagged]
 │     listCalls(id) / getCall(execId) -> GET /executions  (polling; no public webhook needed)
 └─ Storage: SQLite file on a Docker volume
```

Mapping from receptionist config to the Bolna agent:
- The **system prompt** is generated from: business name, type, hours, services/prices, FAQs, languages, and the transfer rule.
- **Transcriber:** `sarvam` `saaras:v4`, multilingual.
- **Synthesizer:** `sarvam` `bulbul:v3`, with a voice chosen for the primary language.
- **Transfer tool:** included only if the owner gave a phone number.
- **`call_summary_enabled: true`**.

### No-key mode (`docker compose up`, no `.env`)

- Each interface falls back to Mock when its env var is missing (`SARVAM_API_KEY`, `LLM_API_KEY`, `BOLNA_API_KEY`). The UI shows a "Demo mode" badge.
- **Onboarding:** typed or dictated text, or a bundled sample Malayalam/English description. Config comes from the rule-based extractor or canned output.
- **Test:** a text chat with a scripted, config-driven receptionist. The browser's `speechSynthesis` can optionally speak replies; Malayalam voice availability depends on the OS **[UNV]**.
- **Dashboard:** seeded sample calls.
- Phone and transfer features are hidden.
- The app must not crash or call any external service when keys are missing. Add a CI smoke test that runs `docker compose up` with no env and checks that `/health` responds.

`.env.example` (placeholders only): `SARVAM_API_KEY=`, `LLM_API_KEY=`, `LLM_BASE_URL=https://api.groq.com/openai/v1`, `LLM_MODEL=openai/gpt-oss-120b`, `BOLNA_API_KEY=`, `ENABLE_TELEPHONY=false`.

---

## 4. Capability matrix (summary)

| Capability | Bolna | Sarvam VA | Vapi | Retell | LiveKit |
|---|---|---|---|---|---|
| Create agent via REST | ✅ | ❌ (dashboard/MCP) | ✅ | ✅ | code |
| Browser SDK with server token | ✅ | ✅ (proxy) | ✅ (public key) | ✅ | ✅ |
| Native Indian numbers | ✅ (compliance) | ✅ (KYC) | ❌ US | ❌ US/CA | ❌ US |
| Number → agent via API | ✅ | ✅ (deployment) | ✅ | ✅ | ✅ (dispatch) |
| Cold transfer | ✅ | ✅ | ✅ | ✅ | ✅ |
| Warm transfer | ❌ not documented | ❌ not documented | Twilio only | ✅ | ✅ |
| Malayalam | ✅ (Sarvam) | ✅ | ? | ❌ not listed | ✅ (Sarvam plugin) |
| Transcript / summary / recording | ✅ | ✅ | ✅ | ✅ | DIY / egress |
| Free credits | $5 | ₹100 (model APIs) | $5 | $10 | free tier |

---

## 5. Risks and open questions

1. **[UNV]** Bolna web-call minute pricing and the free-tier concurrency cap. Hitting `at_capacity` during judging would break the demo. Mitigation: end sessions when the tab closes (the SDK does this) and keep the mock fallback.
2. **[UNV]** End-to-end latency of a Bolna web call using Sarvam STT/TTS for Malayalam. Needs one authenticated test.
3. **[UNV]** Whether Bolna's free tier allows creating agents with Sarvam providers without a paid plan or extra provider keys.
4. **[DOC]** Indian numbers require compliance/KYC on every route. Inbound and transfer cannot be demoed without an approved account.
5. **[DOC]** Warm transfer is not available on Bolna or Sarvam. Workaround: the pre-transfer webhook gets the conversation summary, which could be sent to the owner separately. Excluded from scope (no WhatsApp).
6. **[EXP]** The Groq model `llama-3.3-70b-versatile` is no longer available on the tested key. Use `openai/gpt-oss-120b`. Keep the model name configurable.
7. **[EXP]** Groq `whisper-large-v3-turbo` performs poorly on Malayalam. Use Sarvam STT for onboarding.

---

## 6. Development-speed estimate [UNV]

| Piece | Estimate |
|---|---|
| Compose + backend skeleton + Mock providers + no-key UI | 3–4 h |
| Sarvam STT + LLM extraction + review form | 2–3 h |
| Bolna create/update agent + web-call proxy + SDK button | 3–4 h |
| Calls dashboard via executions polling | 2 h |
| Telephony flag (`/inbound/setup`, transfer tool), if an approved account exists | 1–2 h |

---

## 7. What was not done

- No account signups, purchases, number rentals or real phone calls.
- No authenticated Bolna, Vapi, Retell or LiveKit calls, because no keys were available.

---

## 8. Experiments run (2026-11-29)

Run from the Devin VM with org-provided Sarvam and Groq keys (not committed). Total cost: a few rupees of free credits.

| # | Test | Result |
|---|---|---|
| E1 | Sarvam TTS `bulbul:v3`, `ml-IN`: "നമസ്കാരം, ഞങ്ങളുടെ ക്ലിനിക്ക് രാവിലെ ഒമ്പത് മണിക്ക് തുറക്കും." | 200 OK, 165 KB WAV, 2.6 s |
| E2 | Sarvam TTS `bulbul:v3`, `hi-IN` code-mixed: "नमस्ते, हमारी clinic सुबह नौ बजे खुलती है।" | 200 OK, 117 KB WAV, 2.1 s |
| E3 | Sarvam STT `saaras:v4`, `language_code=unknown` on E1 audio | Detected `ml-IN` (probability 1.0). Transcript nearly exact: one word error ("ക്ലിനിക്ക്" → "ക്ലിക്ക്"), and "ഒമ്പത്" was normalised to "9" |
| E4 | Sarvam STT on E2 audio | Detected `hi-IN` (probability 1.0). Exact transcript, with "clinic" rendered as क्लिनिक |
| E5 | Groq `openai/gpt-oss-120b` JSON-mode extraction from a mixed Malayalam/English/Manglish business description | 1.1 s, 606 tokens. Correctly extracted type (dental clinic), city (Kochi), hours, services and price, languages, transfer rule ("emergency → Dr. Anil"), and a Malayalam greeting. Unknown name → `null` |
| E6 | Groq `whisper-large-v3-turbo`, `language=ml` on E1 audio | Poor: garbled Malayalam ("നങംഗനുടിക്ലി…") |
| E7 | Groq `llama-3.3-70b-versatile` | 404 `model_not_found` |
| E8 | Unauthenticated `POST api.bolna.ai/web-call/session`, `GET /v2/agent/all`, `GET api.vapi.ai/assistant` | All return 401 (endpoints exist; auth enforced) |

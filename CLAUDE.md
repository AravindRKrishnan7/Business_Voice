# CLAUDE.md — Permanent Development Instructions

These rules apply to every agent (Claude, Devin, others) working in this repository.

## Project

BusinessVoice: voice-first, no-code AI receptionist builder for Indian small businesses. Full spec: [`specs/PRODUCT.md`](specs/PRODUCT.md). Current status and handover notes: [`STATE.md`](STATE.md).

## Workflow: Research → Implement → Test

1. **Research** — Verify provider capabilities in official documentation before designing around them. Never assume a platform lacks a feature without checking. Record findings (with doc links) in `specs/` or `STATE.md`.
2. **Implement** — Smallest change that delivers the capability. Prefer existing provider features over custom code.
3. **Test** — Verify the change actually works (run it, call it, click it). Record results in `STATE.md`.

## Roles

- **Claude** — primary engineer: architecture, implementation, specs.
- **Devin** — independent technical researcher and testing engineer.
- **GitHub** — shared workspace. Work goes through commits/PRs; decisions go in `STATE.md`.

## Hard Constraints (do not violate)

- `docker compose up` must start the app with **no API keys and no `.env` file**. Every external integration needs a graceful fallback or demo mode.
- Maintain `.env.example` with placeholder values for every env var the code reads.
- Never commit secrets, `.env` files, or real phone numbers/credentials.
- Out of scope: CRM, WhatsApp, accounting, inventory, business analytics. Do not add them.
- Deadline: 2026-11-30, 11:59 PM IST. Prefer a reliable narrow demo over a broad fragile one.

## Engineering Principles

- Simple, modular, maintainable. Few services, few dependencies.
- No speculative abstractions; build for the demo path first.
- Each provider integration sits behind a small, swappable interface.
- Keep specs concise and actionable.

## Agent Handover

- Read `STATE.md` before starting work; update it before finishing.
- Log every non-trivial decision in `STATE.md` → Decisions (what, why, date).
- Log blockers and unverified assumptions in `STATE.md` → Open Issues.

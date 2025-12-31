# Component: User AI Guide (1:1 interface)

## What it’s for
A discreet, non‑judgmental chat interface that helps users:
- make sense of what they’re consuming,
- get scripts and boundary tools,
- create a short plan (7–30 days),
- find community/cohort options,
- escalate to safeguarding resources when needed.

## Primary tracks
1) **Off‑ramp:** “I feel pulled into rage/status/scam content”
2) **Bystander:** “My friend/partner is changing”
3) **Parent/educator:** “How do I talk about this safely?”

## How it should feel
- Direct, practical, non‑preachy
- Masculine‑friendly without mirroring contempt
- Focus on outcomes (“what improves your life this week?”)

## How to implement
### UX surfaces
- Web chat on the main site
- WhatsApp/Telegram bot (optional; check policy + safeguarding)
- Discord bot inside community (with careful moderation)

### Core capabilities
- **Intent detection:** which track + risk level
- **Plan generator:** micro‑habits, streaks, social goals, “replacement” activities
- **Script generator:** boundary phrases, “call‑in” conversation starters
- **Resource router:** local/online support, safeguarding, reporting
- **Crisis safeguards:** if self‑harm/violence appears → safe response + escalation route

### Technical pattern
- RAG over curated library: scripts, playbooks, FAQs, local resources, policy
- Safety layer:
  - content policy filter
  - disallowed outputs
  - “refuse & redirect” for illegal/harmful asks

## Expected value
- Converts passive viewers into engaged participants.
- Creates measurable behaviour change (reduced doomscrolling, improved routine).
- Builds trust: “someone gets it, without mocking me.”

## KPIs
- Chat starts / 1k visitors
- Completion of first “micro‑plan”
- Return rate (7‑day)
- Escalations handled safely (and rate of harmful outputs: aim ~0)

## Risks & controls
- Jailbreak attempts → use strict tool-based “policy core”, output filters, logging, throttling.
- Dependence on AI → encourage real‑world supports, time limits, opt‑out reminders.
- Minors → age-aware flows, stricter defaults, safeguarding prompts.


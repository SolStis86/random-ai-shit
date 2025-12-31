# System architecture (one brain, many mouths)

## High-level diagram

```
                  ┌─────────────────────────────────────────┐
                  │          Policy + Knowledge Core         │
                  │  - content standards / style guide       │
Long-form input → │  - safety taxonomy (harm types)          │ → Outputs everywhere
(podcast/video)   │  - prompt library + evals               │
                  └───────────────┬─────────────────────────┘
                                  │
                                  ▼
                    ┌─────────────────────────┐
                    │   AI Content Factory     │
                    │  - clip scripts          │
                    │  - titles/captions       │
                    │  - thumbnails prompts    │
                    │  - platform variants     │
                    └─────────────┬───────────┘
                                  │
                ┌─────────────────┼─────────────────┐
                ▼                 ▼                 ▼
       Short-form feeds     Search/SEO pages    Newsletter
    (TikTok/Reels/Shorts)      (intercept)       + blog

                                  │
                                  ▼
                       ┌───────────────────┐
                       │   AI User Guide    │
                       │  - 1:1 chat        │
                       │  - scripts/plans   │
                       │  - triage/escalate │
                       └─────────┬─────────┘
                                 │
                         ┌───────┴────────┐
                         ▼                ▼
                  Community/cohorts   Safeguarding
                  (Discord/Circle)    + reporting
```

## Core design decisions
- **Single source of truth:** shared taxonomy + brand + safety guardrails.
- **Retrieval‑augmented generation (RAG):** AI uses your curated library (not random internet).
- **Human-in-the-loop:** moderation + sensitive responses + escalations.
- **Observability:** every interaction is logged (privacy‑respecting) for safety and evaluation.

## Data flows
1) Long-form content → transcript → topic map → asset generation
2) Asset generation → editorial review → scheduling → platform posting
3) AI guide chats → intent classification → response generation → safety filters → logging
4) Community signals (reports, flags) → moderation queue → actions + learnings back into policy core

## Required subsystems
- Content ingestion/transcription
- Knowledge base + vector index
- Prompt orchestration + tools
- Safety classifier + policy checks
- Analytics + experimentation
- Moderation tooling + runbooks


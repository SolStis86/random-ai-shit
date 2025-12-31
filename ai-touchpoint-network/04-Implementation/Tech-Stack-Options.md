# Tech stack options (choose one MVP path)

You can ship this with either a **Laravel-first** or **Next.js-first** stack. Both work.

## Option A: Laravel-first (matches your current toolkit)
- Backend/API: Laravel 11+
- Jobs/queues: Redis + Horizon
- DB: Postgres
- Storage: S3-compatible (Backblaze B2, Wasabi, AWS)
- Vector store: pgvector (in Postgres) or a managed vector DB
- Frontend: Inertia (Vue/React) or separate Next.js app
- Auth: Laravel Sanctum
- Admin/review UI: Filament
- Observability: Sentry + OpenTelemetry
- Analytics: PostHog

**Best for:** fast admin tooling, queues, moderation workflow, content pipeline ops.

## Option B: Next.js-first
- Frontend + API routes: Next.js
- DB: Postgres + Prisma
- Jobs: Temporal or BullMQ
- Storage: S3-compatible
- Vector store: pgvector or managed
- Auth: NextAuth
- Admin: custom + shadcn
- Analytics: PostHog

**Best for:** rapid UX, modern web chat, content sites.

## Core integrations (either option)
- Transcription provider
- LLM provider (generation + moderation)
- Scheduler/posting tools
- Email provider (Postmark/Mailgun)
- Payment provider (Stripe) if you run cohorts paid

## Non-negotiables
- Queue + retries (content factory will need it)
- Audit logs (T&S)
- Feature flags (experiments)

# Component: AI Content Factory (“Studio”)

## What it’s for
A creator‑facing system that turns one high‑quality input (weekly episode, interview, essay) into many safe, high‑performing assets across platforms.

## Inputs
- Long‑form transcript + outline
- Brand & tone guide
- Safety taxonomy + forbidden patterns (dehumanisation, harassment, doxxing, explicit hate)
- “Prebunk” templates (pattern‑spotting formats)

## Outputs
- 10–30 short‑form scripts (20–45s) with hooks
- Titles, descriptions, captions, hashtags (platform‑specific)
- “Clip list” timestamps for editors
- Thumbnail prompts + packaging suggestions
- Blog post + newsletter summary
- “Reply bank” (FAQ replies + comment responses)

## How to implement
### Workflow
1) Ingest transcript → segment into “claims / mechanisms / stories / tips”
2) Generate assets per segment using templates:
   - **Pattern spotter:** “Here’s the trick → here’s the effect → what to do”
   - **Micro‑plan:** “7‑day reset / 3 steps / 1 rule”
   - **Story:** “I used to think X → then I saw Y → now I do Z”
3) Run **policy checks**:
   - identity targeting? (remove)
   - harassment/doxxing cues? (block)
   - extremist recruitment cues? (block)
4) Human edit pass → schedule

### Suggested tooling
- Transcript: Whisper / Deepgram / AssemblyAI
- Orchestration: LangChain/LlamaIndex or a lightweight in‑house orchestrator
- Asset DB: Postgres + object storage (S3 compatible)
- Scheduling: Buffer, Hootsuite, Metricool, or native APIs where permitted
- Review UI: simple internal web app (Laravel/Next.js)

## Expected value
- **Consistency:** daily posting without burning out.
- **Quality control:** safer language and fewer platform strikes.
- **Efficiency:** 5–10× output per hour of recording.
- **Learning loop:** track which templates convert to “AI guide starts” and iterate.

## KPIs
- Assets/week shipped
- Watch time and completion rate (shorts)
- “High‑intent clicks” to site/guide
- Platform enforcement events (aim ↓)

## Risks & controls
- Risk: drifting into “reaction content wars” → Control: restrict to mechanism‑based scripts.
- Risk: policy violations → Control: automated checks + human review gate.
- Risk: sensationalism incentives → Control: success metric includes conversions + wellbeing, not only views.


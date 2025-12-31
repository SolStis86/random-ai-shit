# Component: Moderation + Trust & Safety (T&S)

## What it’s for
Keep the system safe for:
- users (especially minors),
- staff/moderators,
- platform compliance,
- legal risk.

## Safety scope
- Harassment/bullying
- Hate content
- Self-harm content
- Sexual exploitation (especially minors)
- Doxxing
- Violent threats
- Fraud/scams
- Extremist recruitment cues

## Implementation blueprint
### T&S stack
- Automated classifiers (text + image):
  - toxicity / harassment
  - self-harm
  - hate symbols/slurs
  - fraud keywords
- Human review queue:
  - triage: P0 (immediate), P1 (same day), P2 (within 72h)
- Reporting UX:
  - in chat, on community, on site
- Audit logs:
  - actions + reasons
  - retained with privacy boundaries

### Runbooks
- Harassment/doxxing: remove content → ban → preserve evidence → advise user
- Threats of violence: escalate → preserve logs → follow policy/legal guidance
- Child safety: immediate escalation route + specialist support
- Scam content: warn users + remove + pattern detection

## Expected value
- Lower platform strikes and legal exposure.
- Higher trust → higher conversion and retention.
- Reduces harm to staff by providing clear procedures.

## KPIs
- Time-to-action for P0 reports
- False positives/negatives on safety filters
- Appeal outcomes
- Platform enforcement incidents (aim ↓)


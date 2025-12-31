# Data model (conceptual)

## Entities
### ContentSource
- id, type (podcast/video/article), title, date, transcript_uri, notes
- risk_tags (array)

### ContentAtom
A reusable “idea” object.
- id, theme, mechanism, key_claim, action_step, CTA
- safety_tags, audience (at-risk / bystander / parent)
- source_id

### Asset
A platform-specific output.
- id, atom_id, platform, format (short/long/blog/email)
- script, captions, title, status (draft/review/approved/published)
- publish_at, metrics_json

### UserSession (AI guide)
- id, pseudonymous_user_id, track, risk_level
- transcript, summary, actions_taken
- flags (self_harm, threats, harassment, child_safety)

### Report
- id, reporter_id, target_type (asset/chat/community), target_id
- reason, severity, status, moderator_notes, actions

## Relationships
- ContentSource 1—N ContentAtom
- ContentAtom 1—N Asset
- UserSession 1—N Report (optional)

## Privacy notes
- Default to pseudonymous IDs
- Minimise PII
- Separate “sensitive logs” with tighter access controls

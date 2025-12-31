# Prompt library blueprint

## Prompt families
1) **Pattern spotter** (short-form)
- Inputs: mechanism, example, action step
- Output: 20–45s script + caption + CTA

2) **Micro-plan generator**
- Inputs: goal (sleep/confidence/social), constraints, age range
- Output: 7-day plan + daily checklist

3) **Conversation scripts**
- Inputs: relationship (friend/partner/parent), scenario
- Output: “call-in” lines + what to avoid + follow-ups

4) **Safety rewrite**
- Inputs: draft asset
- Output: safer rephrase + why it’s safer (internal)

## Guardrails
- Disallow dehumanising language
- Avoid naming/targeting individuals
- Avoid protected-class attacks
- Refuse illegal advice requests
- Crisis handling: self-harm/violence safe completion

## Evaluation
- Red-team prompts monthly
- Track refusals + false positives
- Human spot checks on 5–10% outputs

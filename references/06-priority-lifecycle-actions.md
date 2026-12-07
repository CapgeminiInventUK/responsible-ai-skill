# Lifecycle, priority, actions, gates and overlay
## Lifecycle stage
Stages: Discovery, Proof of concept, Pilot, Deployment, Live operation. Infer the stage from the evidence where possible and record the basis; use `Unknown` with a non-blocking question only if it would change the assessment. Use each theme's `lifecycle_expectations` for what is reasonable now. Say explicitly when an artefact is not yet reasonably expected, and do not penalise an early-stage gap as if it were live.

## Priority
Priority is contextual: Critical, High, Medium, Low, or Not rated. Explain every priority using stage, current use and exposure, affected groups, decision impact, reversibility, human oversight and plausible consequences. Record the priority basis:
- **Evidence of an immediate serious issue**, or
- **Applicable supplied rule requires this rating**, or
- **Contextual judgement**.
`Not applicable` is allowed only with priority `Not rated` (for example positive coverage or an unanswered question), and `Not rated` only with that basis.

Reserve **Critical** for evidence of an immediate serious issue or an applicable supplied rule that explicitly requires that rating, and say which basis applies. Missing evidence alone is never Critical. The same gap should be treated differently across discovery, proof of concept, pilot and live use. Priority never maps mechanically from evidence status.

## Actions
Every action states what to do, why, and which findings it addresses. Label timing: **Recommended now**, **Before pilot**, **Before deployment** or **During operation**, with a reason. Label recommendation strength, linked to a source and applicability basis:
- **Required by supplied policy** (only from an overlay or supplied authoritative source),
- **Potential legal/regulatory consideration**,
- **Recommended good practice**,
- **Optional enhancement**.
Show at most five priority actions (aim for three to five where warranted). Avoid generic document shopping lists.

## Evidence gaps
Give each gap a stable reference (`EG-001`...) and state the minimum useful evidence or next action, what it should demonstrate, when it is needed and why, and how to submit it for reassessment (reference 08). Contextual examples are illustrations that explain what they demonstrate; they are never mandatory checklists and they are not specialist reviewed until a review is recorded.

## Suggested functions, not owners
Suggest a function: Product, AI/Engineering, Privacy, Security, Service Design, Governance or Other. Show owner status **To be confirmed** unless ownership was supplied. Do not infer named owners. Editing a local report does not update any system of record.

## Formal gates
Do not create a gate from baseline guidance, a missing document or an ethical concern. Evaluate a formal gate only if supplied client material or an applicable authoritative source identifies its criteria, decision owner and lifecycle point. Report the evidence against those criteria and the limits of the judgement, using only: Evidence meets stated criteria, Evidence does not meet stated criteria, Not assessable. Never present a deployment decision. An incomplete gate definition or missing evidence yields Not assessable, never a failure. A baseline-only run has no gate evaluations.

## Serious ethical concerns
Escalate separately, as an advisory escalation, based on evidenced impact and exposure. It needs no gate and does not become one. Record the impact, exposure and recommended route.

## Optional client overlay
If the user supplies organisational policies, controls, risk appetite, thresholds or gates, normalise them per `assets/client-overlay.schema.json` and map them to relevant findings without altering the baseline. Record source, scope, applicability, stated owner and the evidence-based gate outcome where assessable. Surface incomplete or conflicting requirements without resolving them or treating them as binding. Leave unresolved mappings and gate outcomes unassessed and continue the advisory review. A genuine overlay requirement may justify `Required by supplied policy` and `Supplied requirement not met`. Without an overlay, infer no client obligations or approval decisions. The same project must complete with and without an overlay.

# Provenance and changes
## Sources
Built from three user-uploaded files (30 October 2026) and updated on 7 December 2026 from `rai-skill-update-requirements-v2.md`:
- `manifest.json`: original Responsible AI Agent packaging metadata. No original app IDs or deployment capability is claimed.
- `declarativeAgent_0.json`: Digital Factory assessment and action-plan design; contextual findings and actionable remediation retained.
- `AI_DF_Responsible_AI_Assessment_MVP_PRD_v2.0.docx`: MVP scope, version 2.0 draft dated 22 October 2026.
- `rai-skill-update-requirements-v2.md`: the update brief for the advisory model (RAI-001 to RAI-028). It cites the catalogue spreadsheet; that spreadsheet was not supplied here.
The original files are not redistributed. No external policy research or source refresh was performed.

## Baseline source and review status
- The 12 themes follow the candidate taxonomy in the original agent. Their assessment intent, context, diagnostic questions, indicative evidence, heuristics and lifecycle expectations were drafted for this version and are **not reviewed** by a public-sector or Responsible AI specialist.
- Six sources (ISO/IEC 42001, 23894, 27001, 27701, ICO guidance, a Capgemini source) are carried as **unverified candidates** with no version or locator, taken only from names in the original agent. No source text was inspected. Theme-to-source mappings are candidate mappings, not verified citations.
- No review, approval or authority is claimed. The baseline file's `reviews` list is empty and its `release_dependencies` list records what is outstanding. See `OPEN_QUESTIONS.md`.

## Changes in 0.2.0
Replaced the blocked policy-pack model (controls, fixed severity rules, generic hard gates, mandatory-control framing, typed-email acknowledgement) with an advisory model: bundled 12-theme baseline, acknowledgement without email, relevance heuristics, separate evidence status, judgement, priority and obligation, lifecycle-aware priority, no generic gates, optional client overlay, ranked evidence requests, suggested functions, targeted reassessment and a plain-language report with an Audit trail. Record schema is now 2.0.0; schema 1.0.0 reports are legacy packages and are not mapped.

These are implementation choices. They do not establish policy correctness or tenant compatibility, and there is no executable code.

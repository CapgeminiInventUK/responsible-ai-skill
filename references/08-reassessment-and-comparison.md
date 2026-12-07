# Targeted reassessment and legacy packages
No previous package: set reassessment mode `Standalone` and complete the assessment. Never search for old runs or use memory.

## Targeted reassessment
Use only the user-supplied previous `[project]-rai-assessment.html` plus newly supplied, authorised evidence. There is no persistent state, upload from the report or background retrieval. Each evidence gap in the previous report has a stable reference (`EG-nnn`) and a submission instruction, so the user can say "here is evidence for EG-002".

1. Read `assessment-data` (and `baseline-data`) from the previous HTML. Require schema `2.0.0`, same project (ask once if uncertain), no duplicate IDs and a parseable record.
2. Inventory and review the new evidence (reference 04).
3. Reassess the linked themes and any dependency affected by changed facts (for example a changed data type may touch privacy and fairness). Expand only as needed and list expanded themes.
4. Show previous and updated evidence status and conclusion, the new evidence and the reason for change for every changed finding.
5. Preserve unaffected findings as **Carried forward**, explicitly not revalidated.
6. Never silently close a concern. A resolved gap still needs the human closure route in reference 07; a finding may be `Updated` with reasons.
7. Record previous run ID, versions of schema, skill, baseline, and limits. If the baseline version differs, do not present differences as like-for-like without saying so.

## Incompatible packages
If the package is missing records, malformed, a different project, or schema `1.0.0` (legacy), mode is `Incompatible previous package`. Explain why in plain language and offer a bounded standalone assessment. Do not produce a before/after comparison. Do not silently map legacy gate outcomes, severities or control results into advisory findings; they were produced under a different model. If the legacy package is used for anything, quote it only as unverified background context.

A comparison failure must never masquerade as success. Evidence differences: same filename never proves unchanged content; hashes support byte-level equality only when both exist.

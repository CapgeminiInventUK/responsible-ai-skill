# Requirements traceability
Source: the update brief (`rai-skill-update-requirements-v2`), which maps requirement IDs `RAI-001` to `RAI-028` to its numbered sections. The Requirement Log spreadsheet itself was not supplied to this repository, so each ID is mapped by the brief's section and should be confirmed against the Log. Legacy Feedback Board IDs are not used.

Test key: **S** = structural check run on this change (schema validation, reference integrity, rendering of `evals/fixtures/defra-funding-assistant.assessment.json` in a browser DOM). **S\*** = ad hoc render check on a modified copy of that fixture, run during this change and not stored as a fixture in the repo (overlay with an incomplete gate, targeted reassessment, null baseline). **R** = reasoning case in `evals/review-cases.md`, not yet executed by a specialist or against a live model.

| ID | Brief § (priority) | Change | Test |
|---|---|---|---|
| RAI-001 | 1 (P0) | `assets/public-sector-rai.json` advisory baseline, 12 themes; `baseline.schema.json`; reference 03; baseline README | S baseline validates; R-01, R-02 |
| RAI-002 | 2 (P0) | SKILL steps 0-1; reference 02: acknowledgement without email, separate from authorisation | R-03 to R-06 |
| RAI-003 | 3 (P0) | Reference 05 relevance heuristics; `theme_results` | S 12 themes with reasons; R-07 |
| RAI-004 | 4 (P0) | Findings record reviewed, not confirmed, guidance, supplied requirement, conclusion, action | S fixture; R-12, R-13 |
| RAI-005 | 5 (P0) | Reference 06 gates; `gate_evaluations` empty without overlay; ethical escalations separate | S no gates without overlay; R-14 to R-17 |
| RAI-006 | 4 (P0) | Authority classes on guidance; evidence status separate from priority | S; R-13 |
| RAI-007 | 7 (P1) | Reference 06 lifecycle-aware priority; baseline `lifecycle_expectations` | R-18, R-19 |
| RAI-008 | 7 (P1) | Priority rationale and Critical basis in finding schema | S no Critical from missing evidence; R-18 |
| RAI-009 | 4 (P0) | Four separate evidence status, judgement, priority, obligation fields in schema and report | S; R-13 |
| RAI-010 | 2 (P0) | Questions batched, blocking vs non-blocking with rationale; reference 02 | R-08 to R-11 |
| RAI-011 | 8 (P1) | `project_context` with basis, locator, confidence; short summary only | S fixture; R-20 |
| RAI-012 | 9 (P1) | Report leads with context, evidence, positives, concerns, gaps, up to five actions | S render order; R-26 |
| RAI-013 | 1 (P0) | Baseline status, source and review limits; unavailable-baseline handling in 03 | R-01, R-02 |
| RAI-014 | 10 (P1) | `client-overlay.schema.json`; reference 06 overlay; `overlay` and `overlay_applied` | S* overlay renders; R-15, R-16, R-17, R-27 |
| RAI-015 | 11 (P2) | Ranked `evidence_gaps` with confidence gain, timing and examples | S ranked list; R-28 |
| RAI-016 | 6 (P0) | Plain UK English rules in SKILL; report default view | R-26 |
| RAI-017 | 6 (P0) | Audit trail details view holds IDs, validation, provenance, record | S audit trail collapsed |
| RAI-018 | 4 (P0) | Authority class and source verification on every guidance item | S; R-13 |
| RAI-019 | 8 (P1) | Corrections revisit only dependent findings (reference 02) | R-20 |
| RAI-020 | 9 (P1) | Each gap has minimum useful evidence, what it demonstrates, timing | S every gap finding has a gap; R-26 |
| RAI-021 | 7 (P1) | Action timing labels with reason; "not yet expected" wording | R-18, R-19 |
| RAI-022 | 9 (P1) | Recommendation strength labels with source and applicability basis | S; R-13 |
| RAI-023 | 9 (P1) | In-report glossary | S glossary renders |
| RAI-024 | 8 (P1) | Questions explain why, effect and whether Not known yet is safe | R-10, R-20 |
| RAI-025 | 11 (P2) | Contextual examples with `specialist_reviewed: false` until reviewed | S; R-28 |
| RAI-026 | 11 (P2) | I don't know / Not available yet states and confidence effect | S fixture state; R-29 |
| RAI-027 | 12 (P2) | `suggested_function`, `owner_status`, report function filter | S filter 5 to 1; R-30 |
| RAI-028 | 13 (P2) | Reference 08 targeted reassessment, stable `EG-nnn`, incompatible package handling | S* reassessment renders; R-31, R-32 |

Not covered by any check: the quality of reasoning in a live run, citation accuracy, the truth of baseline content, and specialist approval.

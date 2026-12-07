# Evaluation and release
This is a packageable implementation of an advisory model, not a production-approved assessment service. Local checks are not specialist evaluation or tenant acceptance.

## Release dependencies (unresolved unless recorded)
- Public-sector specialist review and Responsible AI specialist review of the baseline (themes, heuristics, lifecycle expectations, diagnostic questions, indicative evidence, expression limits) and of any contextual evidence examples. Reviewers must be named in the baseline `reviews`.
- Source verification: no baseline source has a verified version or locator.
- Baseline owner, effective date and review date.
- Product owner, evaluation owner and suspension authority; approved environment and handling controls; tested input formats and locator reliability; export support in the target host. See `OPEN_QUESTIONS.md`.

## Structural checks (do not establish reasoning quality)
1. Baseline validates against `assets/baseline.schema.json`, has 12 themes, no extra fields.
2. Template and any fixture validate against `assets/assessment.schema.json`; overlays against `assets/client-overlay.schema.json`.
3. The HTML template renders a populated fixture (see `evals/fixtures/`), with matching counts, function filter and audit view.
4. Zip contains exactly the intended files under `responsible-ai-assessment/`, with `SKILL.md` name matching the folder, and `bundle-manifest.json` hashes match.
5. SKILL.md links resolve to existing references; no stale references to removed model terms (controls, severity rules, hard gates, policy pack, email) except in explicit removal statements.

## Reasoning evaluations (specialist-owned, not yet run)
Run `evals/review-cases.md`, covering acknowledgement, authorisation, evidence access, ambiguity, authority and gates, lifecycle, output and follow-up. Specialists must approve labelled cases and expected outcomes. Measure coverage, material-finding recall and precision, citation accuracy, lifecycle proportionality, authority separation, overlay handling, reassessment accuracy and source integrity. Numeric thresholds and sample size are TBC and need owner approval.

## Non-negotiable checks (proposed)
All 12 themes represented; findings link to themes; no source modification; no unsupported closure; no score or trust label; no hidden retrieval; no email requested; no generic gate; no silent uncertainty. Record approval before treating these as formal release gates.

Baseline or skill changes need impact review, version notes, specialist approval and comparability decisions. Define suspension authority and user notification before release. Do not claim release readiness from packaging or structural checks alone.

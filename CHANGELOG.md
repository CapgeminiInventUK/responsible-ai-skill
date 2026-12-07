# Changelog
## 0.2.0 - 2026-12-07
Advisory model (requirements RAI-001 to RAI-028, see `evals/requirements-traceability.md`).
- Replaced the blocked policy pack with a bundled 12-theme UK public-sector advisory baseline (`assets/public-sector-rai.json`, `baseline.schema.json`). It is a draft awaiting specialist review; its sources are unverified candidates.
- Acknowledgement is now one explicit statement per run with no email; it is separate from evidence-handling authorisation. Material questions are batched and marked blocking or non-blocking; only unusable evidence or a material ambiguity pauses the run.
- Themes are labelled Relevant, Likely not relevant or Uncertain from project facts. Evidence status, judgement, priority and obligation are recorded separately; missing evidence never produces a failure, Critical rating or gate.
- Removed fixed severity rules, generic hard gates and mandatory-control framing. Formal gates are evaluated only from supplied client material; serious ethical concerns are separate advisory escalations.
- Added lifecycle-aware priority and timing, recommendation strength, suggested functions (never owners), ranked evidence requests, optional client overlay (`client-overlay.schema.json`) and targeted reassessment with stable gap references.
- Report restructured to lead with findings and next steps, with a glossary, function filter and a collapsed Audit trail. Record schema 2.0.0; schema 1.0.0 packages are legacy and are not mapped. Renamed references 03, 05, 06 and 08; renamed `policy-pack*` assets; added `evals/fixtures/`. `bundle-manifest.json` is regenerated for the new files.

## Earlier changes (before 0.2.0)
## Unreleased
HTML styling: `assets/output.template.html` now follows the Capgemini Visual Identity Playbook 2026 (Ubuntu Sans loaded from Google Fonts when online, which is the only external request, with Segoe UI/Arial fallback offline, Midnight/Capgemini/Light Blue palette, greyscale, semantic Negative/Positive colours, Tangerine for Medium severity). A header toggle switches between the Light and Dark signature themes. Logo artwork: the approved primary logo is embedded inline, positive (Capgemini Blue) on Light and white negative on Dark, switching with the theme.

HTML output: the assessment is now one `[project]-rai-assessment.html` file that embeds its data (fonts aside, see HTML styling) built from `assets/output.template.html`, which renders the embedded JSON record and policy-pack snapshot (the template is now data-driven and has no sample content). It replaces `assessment.json`, `assessment-report.md`, the `policy-pack.json` snapshot and `assets/report.template.md`. The page has a button to download the embedded JSON.

Slash command: removed `.github/prompts/responsible-ai-assessment.prompt.md`, which only worked when this repo was the open workspace and duplicated the skill name. `SKILL.md` is now invoked directly via `/responsible-ai-assessment` (added `argument-hint` and `user-invocable`). `build-zip.ps1` now wraps files in a `responsible-ai-assessment/` folder so the folder name matches the skill name without manual renaming.

Unavailable information: questions are asked once. Only the acknowledgement, authorisation/handling, a valid policy pack and project identity/purpose still pause the run. Anything the user says they do not have is logged in a new required `assumptions_and_gaps` array (schema, template, reference 02 gap protocol, reference 09 checks) and shown as an Assumptions and gaps section in the report, with conservative defaults (absent evidence is Not evidenced, unknown applicability stays Applicable).
Added Step 0 to the assessment process: before any assessment work, the user must accept responsibility for the output (as guidance, not certification or approval) and type an email address in valid format as confirmation. The email is not stored or recorded; declining leaves the status `Not started - acknowledgement not given`. Updated SKILL.md, references 02, the intake template and the prompt file.

Removed the Python helper, its tests and the `jsonschema` dependency. Pack validation, rule lookup, report generation and output validation are now model-performed checklists (references 03, 06 and 09). Output is saved as separate files rather than a checksummed ZIP, and SHA-256 hashes are recorded as `Not computed` unless the host can verifiably compute them.

## 0.1.0 - 2026-10-30
Initial packageable implementation draft derived from supplied agent and MVP v2.0. Policy pack remains blocked pending approved content. Added progressive references, templates, schemas, offline helper, technical tests and release questions. No operational approval claimed.

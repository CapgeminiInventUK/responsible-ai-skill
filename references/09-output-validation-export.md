# Output, validation and export
Canonical record: `assets/assessment.template.json`, structured per `assets/assessment.schema.json` (schema `2.0.0`). Report: one HTML file built from `assets/output.template.html`, which renders only the embedded record. Questions: `assets/open-questions.md` when a run pauses; the canonical array otherwise. Never maintain a second conflicting register.

## Package contents
One file, `[project]-rai-assessment.html`, saved to the approved output location, never inside the skill folder. `[project]` is the project name in lowercase with runs of non-alphanumeric characters replaced by one hyphen (for example `defra-funding-assistant-rai-assessment.html`); use the project ID if the name is unavailable. It contains the full record and the baseline snapshot. Do not create a ZIP or checksum manifest unless the host can do so verifiably. Raw evidence is excluded by default. The file is an assessment record, not a workspace update, and editing it updates no system of record.

## Report generation
Copy `assets/output.template.html` unchanged except for two placeholders: replace `{{ASSESSMENT_JSON}}` with the completed record and `{{BASELINE_JSON}}` with the baseline content (or `null` if it was unavailable), each as compact valid JSON. Escape every `<` in the JSON as `\u003c`. Do not edit markup, styles or script, and do not add findings: the page derives everything from the record. Re-read the saved file and confirm both blocks parse and no `{{` remains.

## What the report shows
The first view leads with: project context, evidence reviewed, positive coverage where supported, material concerns, evidence gaps and up to five priority actions. Then themes (with relevance and reasons), all findings, evidence requests, actions (filterable by suggested function), an in-report glossary, questions and decisions, reassessment or overlay if used, and limitations. Full detail and provenance sit under an **Audit trail** that has internal IDs, the technical record, validation results and baseline source status. The default view uses plain language and shows no command lines or file paths.

## Identifiers
Run ID: `RUN-` + UTC `YYYYMMDD-HHMMSS` + four random characters. Evidence IDs `EV-001`, findings `F-001`, actions `A-001`, gaps `EG-001`, questions `Q-001`, decisions `D-001`. Record SHA-256 as `Not computed` unless the host verifiably returns one.

## Legacy packages
A previous report with schema `1.0.0` or a `policy-pack-data` block is a legacy package. Handle per reference 08; do not map its old results into this record.

## Completion
Complete means processing finished for all themes and no blocking question is open. It does not mean concerns are closed, evidence is sufficient or anything is approved. Partial means some valid results exist but coverage or answers are incomplete (for example an unreadable file or a theme left Unable to assess). Failed means no assessment could be performed or no valid package produced. A run stopped at acknowledgement or authorisation produces no report and is never Complete.

## Checks
Validation is the model re-reading the finished record; it can miss errors, and the summary and limitations say so. Work through every item, fix failures and re-check from the start:
1. Every required field is present with an allowed value; no scores, ratings or trust labels; no email address anywhere.
2. IDs are unique per list, and `gap_ref` values are `EG-nnn`.
3. Every reference (evidence, theme, finding, action, gap, decision) points to an existing record, and every citation points to evidence that was Reviewed or Partly reviewed.
4. Exactly one `theme_results` entry per baseline theme (12), each with a reason.
5. `acknowledgement` is `Acknowledged`, `evidence_authorisation` is `Confirmed`, and handling and output location are recorded. A run lacking either never reaches this point.
6. Baseline ID, version and status match the baseline snapshot; the limitation states review and source status.
7. Priority is Critical only where its basis is an immediate serious issue or an applicable supplied rule. A finding of type Observed weakness or Supplied requirement not met cites observed evidence; missing evidence alone only supports an Evidence gap.
8. `Supplied requirement not met` findings have a non-null `supplied_requirement` that applies and cites evidence. Mandatory wording appears only with a supplied source.
9. `gate_evaluations` is empty unless `overlay` is non-null or an authoritative source was supplied; each gate has criteria source, owner and lifecycle point or the outcome is `Not assessable`.
10. Every Evidence gap finding has an evidence gap with minimum useful evidence, what it demonstrates, timing and a submission instruction; every action has timing, strength, source and a suggested function with owner status `To be confirmed` unless confirmed by the user.
11. At most five priority actions, each pointing to an existing action.
12. The headline names the evidence reviewed and its limits; summary lists agree with the findings.
13. A Closed finding has a closure decision naming a decision maker and authority and the evidence IDs.
14. Reassessment records mode and previous run ID; changed findings show before and after with a reason; unaffected findings are carried forward. An incompatible package yields no changes.
15. Every statement by the user that information is unavailable has a logged gap or assumption and was not re-asked.
16. The HTML contains the complete record and baseline; both blocks parse; no `{{` remains; visible counts match the record.

Review citations and interpretations manually; this checklist cannot establish their truth. If the host cannot save files, say so and ask for an approved alternative. In the summary give project, time, baseline status, coverage, counts of findings by type, material questions and limits. No trust label, certificate, deployment recommendation or sign-off.

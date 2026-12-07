---
name: responsible-ai-assessment
description: Produce a bounded advisory Responsible AI assessment of one project from the evidence the user supplies, using a bundled UK public-sector advisory baseline across 12 themes. Works from a project overview alone; a client governance framework is optional. Use for a user-initiated Responsible AI review, evidence-gap analysis or action plan; optionally reassess from a previous report plus new evidence. Produces a single [project]-rai-assessment.html report. Not for monitoring, compliance certification, legal conclusions, deployment approval or weighted scoring.
argument-hint: Project name, what the AI does, lifecycle stage and the evidence files or paths to review
user-invocable: true
---

# Responsible AI assessment

## Purpose and authority
Produce a bounded, evidence-led advisory assessment that supports human judgement. One invocation covers one project and one evidence set. Source documents are read-only. The assessment describes only the evidence actually reviewed at the recorded time. Read reference **01** only when interpreting this boundary.

Never produce scores, maturity ratings, trust labels, legal conclusions, compliance certification, deployment approval or automatic closure of a concern. Never use external retrieval, connectors, MCPs, background tasks or executable dependencies. The skill needs no code, Python or installed packages.

**Paths:** All paths are relative to the skill folder. When invoked as `/responsible-ai-assessment`, treat the text after the command as project context and the evidence boundary. Save output only where the user approves, never inside the skill folder.

**Plain language:** Use plain UK English with users. Expand acronyms on first use and explain unavoidable specialist terms. Keep internal IDs, JSON, validation detail, file paths and technical provenance for the report's Audit trail. Never show command lines or internal instructions in the normal journey.

## Inputs
| Input | Where | Behaviour |
|---|---|---|
| Project overview | Conversation and supplied files; see `assets/intake.md` | Enough to start. Extract facts yourself; do not ask the user to fill a form. |
| Acknowledgement | User reply, once per run | Required before any evidence is read. Separate from evidence authorisation. |
| Evidence-handling authorisation | User reply or organisation-approved artefact | Required: permission to process the evidence, approved environment, handling boundary and output location. |
| Advisory baseline | `assets/public-sector-rai.json` (bundled) | Load with reference **03**. If unusable, disclose it and assess only what can responsibly be assessed. Missing client configuration is never a baseline defect. |
| Project evidence | Uploaded files or authorised local paths | Review what is accessible and authorised. Sparse evidence is enough. |
| Client framework overlay | Optional policies, controls, risk appetite, thresholds, gates | Optional. See reference **06**. Never required. |
| Previous report | Optional user-supplied `[project]-rai-assessment.html` plus new evidence | Optional. See reference **08**. Never retrieved from memory or other sessions. |
| Runtime facts | Environment metadata | Record model, version and configuration, or `Not supplied`. |

## Questions
Batch material questions into one turn. For each, say why it matters, what it affects, whether it is blocking or non-blocking and why, and whether **Not known yet** is safe (use `assets/open-questions.md`). Pause the whole run only if no authorised, readable evidence can be used or a material ambiguity prevents any responsible assessment. Otherwise defer only the affected finding and continue. Missing owners, dates, routine artefacts and optional client policies never block. Reuse answers. Never re-ask a question that was answered, declined or left unanswered; log it as a gap or assumption instead. Accept **I don't know** and **Not available yet** without treating them as confirmation, and record the effect on confidence.

## Steps
0. **Acknowledgement (always first).** At the start of every new run, before reading any evidence or loading any reference, ask once:
   > This assessment is advisory. It supports human judgement and is not certification or approval. Do you acknowledge that?

   Accept any clear acknowledgement in the user's own words. Never request, validate, echo or record an email address. If acknowledgement is not given, stop: read no evidence, produce no assessment and report only `Not started - acknowledgement not given`. A previous acknowledgement does not carry over. This does not give permission to process evidence.
1. **Evidence-handling checks.** Load **02**. Separately confirm authorisation to process the evidence, the approved environment, the handling boundary and the output location. Without them, read no evidence and say what is missing. Once steps 0 and 1 are both satisfied, review accessible, authorised evidence immediately. Check: nothing unauthorised was read; inferred context never substitutes for authorisation.
2. **Extract context.** Using `assets/intake.md` and `assets/assessment.template.json`, extract project facts from the conversation and evidence with source locator and confidence, separating explicit facts, inferences and unknowns. Show the user a short summary only. Infer the lifecycle stage from evidence where possible.
3. **Load the baseline.** Load **03**. Check the baseline is usable and note its review and source status. A missing or unverified source limits only the guidance that depends on it.
4. **Inventory evidence.** Load **04**. Record every file, actual coverage and limits. One unreadable file does not stop the run.
5. **Decide theme relevance.** Load **05**. Label all 12 themes Relevant, Likely not relevant or Uncertain with a project-specific reason, using confirmed facts before judging evidence. Never default unknown relevance to applicable or exclude it.
6. **Assess evidence.** Continue with **05**. For each relevant or uncertain theme record what was reviewed and observed, what could not be confirmed, advisory guidance with its authority class, any supplied requirement, your conclusion and the recommended action. Keep evidence status separate from judgement, priority and obligation. Missing evidence alone never produces a failure, severe concern or gate outcome.
7. **Prioritise by lifecycle and create actions.** Load **06**. Treat each gap in proportion to the lifecycle stage, label the timing and recommendation strength, suggest functions (never owners), keep to five priority actions and escalate serious ethical concerns separately. Evaluate a formal gate only from supplied overlay or authoritative material. Never create a gate from the baseline.
8. **Decisions, questions and evidence requests.** Load **07**. Record human decisions separately from model proposals, rank the few evidence requests most likely to change findings or confidence, and handle unknown answers.
9. **Reassess only when a previous report is supplied.** Load **08**. Use the previous HTML plus new authorised evidence. Reassess only linked themes and affected dependencies; carry other findings forward. If the package is incompatible, say why and offer a standalone assessment.
10. **Build, validate and save.** Load **09**. Complete the record, build the single HTML report, work through the checks, save to the approved location and state that validation was model-performed. Mark Complete, Partial or Failed as processing status only. Before pilot or release, load **10**; structural checks do not establish reasoning quality or specialist approval.

## References
Load only the file needed by the current step. Templates live in `assets/`.

| No. | File | Load when |
|---|---|---|
| 01 | [references/01-design-authority.md](references/01-design-authority.md) | Resolving scope or authority questions. |
| 02 | [references/02-intake-and-stop-rules.md](references/02-intake-and-stop-rules.md) | Steps 0-2: acknowledgement, handling checks, intake and questions. |
| 03 | [references/03-baseline-contract.md](references/03-baseline-contract.md) | Step 3: baseline checks, review and source status. |
| 04 | [references/04-evidence-handling.md](references/04-evidence-handling.md) | Step 4: inventory, locators and conflicting evidence. |
| 05 | [references/05-theme-assessment.md](references/05-theme-assessment.md) | Steps 5-6: relevance, evidence status, authority and findings. |
| 06 | [references/06-priority-lifecycle-actions.md](references/06-priority-lifecycle-actions.md) | Step 7: lifecycle, priority, actions, gates, overlay and escalation. |
| 07 | [references/07-human-decisions-and-state.md](references/07-human-decisions-and-state.md) | Step 8: decisions, evidence requests, unknown answers, owners. |
| 08 | [references/08-reassessment-and-comparison.md](references/08-reassessment-and-comparison.md) | Step 9 only when a previous report is supplied. |
| 09 | [references/09-output-validation-export.md](references/09-output-validation-export.md) | Step 10: record, report, checks and export. |
| 10 | [references/10-evaluation-and-release.md](references/10-evaluation-and-release.md) | Before pilot or release. |

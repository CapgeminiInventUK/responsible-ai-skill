# Acknowledgement, handling checks, intake and questions
## Order of checks
1. **Acknowledgement (Step 0).** Ask once per new run for explicit acknowledgement that the assessment is advisory, supports human judgement and is not certification or approval. Accept a clear acknowledgement in the user's own words. Do not request, validate, echo or record an email address. If not given (declined, silent or unclear after one clarification), stop: no evidence is read, no assessment is produced, and the only status is `Not started - acknowledgement not given`. Ask again on each new run.
2. **Evidence-handling authorisation (Step 1).** Separately confirm: authority to process the evidence, the organisation-approved environment, classification and handling restrictions, project segregation and retention needs, and the permitted output location. The acknowledgement does not satisfy any of these. If authorisation or handling is missing, read no evidence, even if the evidence is described as synthetic or test material, and say what is missing. Never claim independent verification.
3. Only when both checks are satisfied, review accessible, authorised evidence immediately.

Never infer authorisation from the context, filenames or evidence content. If the user supplies a repository-approved handling artefact, cite it.

## Intake
Use `assets/intake.md` as working notes, not a form. Extract project context from the conversation and authorised evidence. For every field record source locator and confidence: **Explicit fact**, **Inference** or **Unknown**. A short command plus evidence is enough to start once authorisation is established. Show a short plain-language context summary, never the internal record. If the user corrects a field, update it and revisit only dependent findings.

Record review context (Self-assessment, Second-line review or Formal assurance support) and assessor independence (Yes, No or Not supplied). Unknown review context is Self-assessment; unknown independence is Not supplied. A project ID is user-confirmed or taken from the evidence; a run ID is a technical identifier. Record UTC timestamps from the runtime. Never invent model identity, people, ownership, dates or authority.

## Questions
Ask only where the answer could change the assessment (for example citizen-facing use, personal data, decision impact, lifecycle stage). Batch them in one turn using `assets/open-questions.md`. For each, give the question, why it matters, what it affects, blocking or non-blocking with a rationale, and whether **Not known yet** is safe.

**Blocking** only if no authorised, readable evidence can be used, or a material ambiguity prevents any responsible assessment. Otherwise **non-blocking**: defer only the affected finding and continue. Missing owners, dates, routine artefacts and optional client policies are non-blocking.

If the user answers **I don't know**, **Not known yet**, **Not available yet** or declines, say briefly that you will carry on, record the state and the effect on confidence, never treat it as confirmation, and never ask again. Log it in `assumptions_and_gaps` (Gap or Assumption, what the user said, how it was handled, affected themes).

## Handling defaults
Absent evidence is `Evidence not provided`; unknown relevance is `Uncertain`; unknown owners or dates are To be confirmed; unknown metadata is Not supplied; unreadable or conflicting evidence is `Unable to assess` or `Conflicting information` with the reason. A paused or unstarted run is never marked Complete.

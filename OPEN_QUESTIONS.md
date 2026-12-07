# Open questions and release dependencies
Packaging can be completed without answering these. Assessment can run from the bundled draft baseline, but release and any claim of authority cannot silently resolve them.

| ID | Question | Blocks | Status |
|---|---|---|---|
| OQ-01 | Who owns the advisory baseline, and what are its effective and review dates? | Release | Open |
| OQ-02 | Which public-sector specialist and which Responsible AI specialist will review all 12 themes, heuristics, lifecycle expectations and evidence examples? No review has occurred. | Release | Open |
| OQ-03 | Which sources, with exact versions and locators, should replace the six unverified candidate sources? Nothing has been verified. | Source-backed guidance | Open |
| OQ-04 | Who is the product owner and who may suspend use? | Pilot release | Open |
| OQ-05 | Who owns specialist evaluation, labelled expected outcomes and quality thresholds? | Pilot release | Open |
| OQ-06 | Which organisation-approved environment and data-handling controls apply? | Real evidence processing | Open |
| OQ-07 | Which file formats, volumes, locator guarantees and exports are tested in the target host? | Runtime readiness | Open |
| OQ-08 | Who may confirm formal exceptions, waivers and gate decisions, accept risk and close findings, in each client? | Human decisions | Open |
| OQ-09 | What baseline or skill changes allow like-for-like reassessment? | Comparability claims | Open |
| OQ-10 | Was the original Defra overview image authorised and available for the regression? The repository uses an explicitly labelled equivalent fixture. | Regression R-01 | Open |
| OQ-11 | Confirm the mapping of `RAI-001` to `RAI-028` to the Requirement Log; the log was not supplied to the repository. | Traceability | Open |

## Resolved by the brief
- Acknowledgement: one explicit acknowledgement per run replaces the typed email; evidence-handling authorisation stays separate.
- RAI-005: formal gates only from documented, applicable approval criteria; serious ethical concerns are separate advisory escalations.

Implementation choices (not policy decisions): HTML report with an embedded JSON record, schema 2.0.0, skill 0.2.0, baseline 0.1.0-draft-unreviewed, no executable code. A future assessor records project-specific questions in the report, not here.

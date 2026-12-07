# Design authority and source reconciliation
## Source order
1. The user's current explicit instructions on packaging, interaction and the update brief (requirements `RAI-001` to `RAI-028` and their priorities) govern behaviour. The Feedback Board's legacy IDs, conflicting priorities and status formulas are not requirements.
2. The earlier MVP product scope (`AI_DF_Responsible_AI_Assessment_MVP_PRD_v2.0`) still governs the boundaries kept below.
3. `declarativeAgent_0.json` and `manifest.json` (original Digital Factory agent) supply context only. Test transcripts are never policy sources.
No uploaded source is an approved policy.

## Preserved boundaries
Slash command `/responsible-ai-assessment`; one project per run; read-only evidence; authorised environment and handling checks; approved output location; one self-contained `[project]-rai-assessment.html` with a canonical embedded record; no external retrieval, connectors, background tasks or executable dependencies.

## Advisory model (this version)
- The bundled baseline is advisory guidance across 12 themes. It is not a set of controls and contains no organisation-specific obligations, owners, risk appetite, severity thresholds or gates.
- Fixed severity rules and generic hard gates are removed from the standard path. Priority is contextual and explained. Formal gates exist only where supplied client material or an applicable authoritative source defines them.
- Evidence status, judgement, priority and obligation are recorded separately.
- No compliance certification, legal conclusions, deployment approval, weighted scoring or automatic closure.
- The original 0-5 scores, weights, maturity score, score-below-4 escalation, final assurance sign-off and WebSearch / OneDrive / SharePoint / People capabilities remain removed.

## Implementation choices, not source facts
HTML report with an embedded JSON record, schema 2.0.0, baseline 0.1.0-draft-unreviewed and skill 0.2.0 are choices for this bundle. Validation is model-performed. None of this proves compatibility with a particular tenant or the correctness of any policy position.

## Candidate sources
The original agent named ISO/IEC 42001, 23894, 27001, 27701, ICO guidance and a Capgemini source. They are carried in the baseline only as unverified candidates with no locators. They do not establish applicability or obligation. See `PROVENANCE.md`.

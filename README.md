# Responsible AI assessment skill bundle
Version 0.2.0 | Advisory model | Baseline is a draft awaiting specialist review.

## What this is
One packageable skill that produces a bounded, advisory Responsible AI assessment of one project from the evidence supplied, even if the user provides only a project overview. It uses a bundled UK public-sector advisory baseline of 12 themes. A client governance framework is optional. `SKILL.md` is the entry point; detail is in numbered references loaded on demand, with separate templates and JSON schemas. It needs no Python, scripts or installed packages.

Design authority: the advisory model replaces the earlier blocked-scaffold, control, fixed-severity-rule and generic hard-gate model. No scores, maturity ratings, legal conclusions, certification, deployment approval, weighted scoring or automatic closure. See `references/01-design-authority.md`.

## Installation and use
The skill is invoked directly as `/responsible-ai-assessment`. VS Code only loads a skill when its folder name matches the `name` in `SKILL.md`, so the folder must be called `responsible-ai-assessment`.
1. Run `build-zip.ps1` to produce `responsible-ai-skill.zip`. The zip contains a single `responsible-ai-assessment/` folder.
2. Extract the zip **into** your skills folder, so the result is `<skills folder>/responsible-ai-assessment/SKILL.md`:
   - **GitHub Copilot (VS Code), personal:** `~/.copilot/skills/` (PowerShell: `Expand-Archive responsible-ai-skill.zip -DestinationPath $HOME\.copilot\skills`)
   - **GitHub Copilot (VS Code), project:** `.github/skills/`
   - **Claude Code:** `~/.claude/skills/`
3. Start a new chat and type `/responsible-ai-assessment` followed by your project details. If it does not appear in the `/` menu, run **Chat: Open Customizations**, open Skills and check it is listed.

No network, credentials, connectors or code execution are used by the skill at runtime.

## How a run works
1. You acknowledge, once per run, that the assessment is advisory (no email address is asked for).
2. You confirm permission to process the evidence, the environment, the handling boundary and where to save the report. These are separate from the acknowledgement.
3. The skill reviews the authorised evidence straight away, extracts project context, labels each of the 12 themes Relevant, Likely not relevant or Uncertain, and assesses the evidence with stage-appropriate expectations.
4. It asks only questions that could change the result, saying why each matters and whether "Not known yet" is fine. Only a genuine lack of usable evidence stops the whole run; other gaps limit just the affected finding.

**Output:** one file, `[project]-rai-assessment.html`, saved to the location you approve. It is a self-contained web page that leads with project context, evidence reviewed, positive coverage, material concerns, evidence gaps and up to five priority actions. Actions can be filtered by suggested function. Technical detail, provenance and the canonical embedded record sit under the Audit trail. The embedded baseline snapshot and record travel with the file.

**Optional extras:** a client-framework overlay (organisational requirements and gates, mapped to findings without changing the baseline) and targeted reassessment (supply a previous report plus new evidence for one gap).

## How checks work
The model performs evidence interpretation, relevance, validation and report generation, following the checklists in references 03 and 09. There is no executable code, so these checks are model-performed and can miss errors; the skill says so in its outputs. Structural checks are distinct from reasoning evaluations and from specialist release approval.

## Contents
- `SKILL.md`: inputs, question rules, steps and references index.
- `references/`: detailed rules, loaded only when needed.
- `assets/`: intake and questions templates, HTML report template, canonical record template, schemas (`assessment`, `baseline`, `client-overlay`) and the advisory baseline `public-sector-rai.json`.
- `evals/`: requirements traceability (RAI-001 to RAI-028), regression cases and a sample fixture.
- `OPEN_QUESTIONS.md`: unresolved release dependencies and decisions.
- `PROVENANCE.md`: source authority, review status and design changes.
- `bundle-manifest.json`: file list and SHA-256 hashes for the zip contents.

## Release status
The baseline has not been reviewed by public-sector or Responsible AI specialists, and its sources are unverified candidates with no locators. Do not describe the skill as release-ready on packaging or structural checks alone. See `OPEN_QUESTIONS.md`. Generated assessments remain draft advisory records, and no raw evidence is copied into exports by default.

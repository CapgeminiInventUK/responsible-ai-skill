# Advisory baseline contract
Read `assets/public-sector-rai.json` and `assets/baseline.schema.json`. The baseline is advisory guidance for 12 themes. It does not replace law or departmental policy.

## What the baseline contains
Per theme: stable ID (`RAI-T01` to `RAI-T12`), assessment intent, public-sector context, diagnostic questions, indicative evidence, applicability heuristic, lifecycle expectations, source references with locators, and limits on how the guidance may be expressed. It has no organisation-specific controls, required artefacts, owners, risk appetite, severity thresholds or gates, and the schema has no field for them. Do not add any.

## Usability check (Step 3, model-performed)
1. The file parses, follows the schema and has exactly 12 themes with unique IDs.
2. Every theme source reference points to an existing source.
3. Note the baseline `status`, `reviews`, and each source's `verification_status` and locator.
Passing is not specialist approval.

## Source and review status
- A source that is `Unverified` or has locator `Not supplied` limits only the guidance that depends on it: present it as a suggestion to consider, say the source is unverified, and never present it as an obligation. Unrelated themes are unaffected.
- Never invent a source, quotation or locator, and never claim a specialist review that is not in `reviews`.
- If `reviews` has no public-sector and no Responsible AI specialist entry, the report must say the baseline is awaiting specialist review.

## Unavailable or unusable baseline
If the baseline is missing, unreadable or fails the check: disclose the limitation, do not claim a full baseline assessment, set the baseline status to `Unavailable`, and report only what can responsibly be assessed from the evidence and the user's own stated context. Do not ask the user to author a baseline. Missing client configuration is never a baseline defect.

## Expression limits
Apply `expression_limits` at baseline level and theme level. Describe baseline guidance as expectations to consider. Use mandatory language only where a specific supplied source clearly establishes the obligation for this project. Flag possible legal or regulatory considerations for qualified confirmation, never as conclusions.

## Changes
Baseline changes need version notes, specialist review and a comparability decision (see reference 08). Preserve the previous version; do not retrospectively change earlier results.

# Advisory baseline and optional client overlay
`public-sector-rai.json` is a versioned UK public-sector Responsible AI advisory baseline covering 12 themes. It is validated by `baseline.schema.json`. It is guidance for human judgement. It does not replace law or departmental policy, and it contains no organisation-specific controls, required artefacts, owners, risk appetite, severity thresholds or gates.

## Release status
The baseline ships as a draft awaiting specialist review: no public-sector or Responsible AI specialist has reviewed it, no reviewer is named, and every source is an unverified candidate with no locator. The `reviews` list must stay empty until a real review is recorded. The `release_dependencies` list in the file records what is outstanding. Never add a source, locator or review that has not actually been supplied.

## Authoring and release checks
1. The file validates against `baseline.schema.json`, has 12 themes `RAI-T01` to `RAI-T12` and no extra fields.
2. Every `source_id` used by a theme exists in `sources`, and every locator is either `Not supplied` or verified against the source text.
3. Release needs a recorded public-sector specialist review and a recorded Responsible AI specialist review.

## Client overlay (optional)
If the user supplies organisational policies, controls, risk appetite, thresholds or gates, normalise them into the shape in `client-overlay.schema.json` and map them to findings without changing the baseline. Record source, scope, applicability and stated owner. Mark incomplete gates `definition_complete: false` and leave their outcome unassessed. List conflicting requirements under `conflicts` without resolving them. Without an overlay, infer no client obligations or approval decisions.

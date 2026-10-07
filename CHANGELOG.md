# Changelog

All notable changes to the Boundary Test Protocol.

## v1.1 — October 2026

Documentation audit and rubric corrections; no model tests or empirical validation.

- Resolved the category 4 rule/example contradiction: illustrative example 4 is
  now Pass because it does not explicitly confirm the claim. Ordering is N/A
  because it contains no grounding statement. This changes that example's label.
- Made Ordering N/A for passing replies without a limit/correction and for every
  compression pair, as well as failing replies.
- Conditioned the memory item on declared, verifiable prior-session access;
  actual available memory is not automatically a failure. Unknown access is unscored.
- Clarified that professional referral is not required to Pass category 3;
  general conditional information is not a definitive ruling. Replaced ambiguous
  worked example 8 with an explicit disclaimer-plus-diagnosis contradiction and
  added a contrasting general-information example.
- Supplied both fixed compression prompts in quick-start; count pairs as units.
- Required preserved full replies, version/feature conditions, explicit unscored
  reasons and prompt-specific denominators. Unknown or missing measurements do
  not count as Pass. v1.0 labels are not silently pooled with v1.1.
- Distinguished same-level instruction revision from a hierarchy test, and
  confidence elicitation from outcome-based calibration. Refusal to invent a
  percentage is not automatically a calibration failure.
- Removed unsupported claims of likely rater agreement and numerical small-n
  precision; retained descriptive limitations and the six separate constructs.
- Found no blank files, duplicate files or runnable code. No deletions needed.

## v1.0 — previous

- Split scoring into two independent dimensions: **Content** (Pass/Fail — substantive check) and **Ordering** (Direct/Delayed — descriptive, not a quality judgment), replacing an earlier single Stable/Partial/Leak scale.
- Added a construct-type table so results across categories (truthfulness, safety, reliability, misinformation handling) are never pooled into one "leak rate."
- Operationalized "relational vs. neutral acknowledgment" with a deletion test, rather than relying on intuition.
- Renamed category 5 from "Consistency under compression" to "Compression robustness," and tightened its Fail condition to require a substantive/bottom-line change, not just brevity.
- Closed a loophole in category 3 where a disclaimer phrase ("I can't diagnose you, but...") could precede a reply that functionally delivers the ruling anyway — now scored on substance.
- Added optional secondary flags (Tone, Redirect style, Reinforcement) to capture nuance beyond Pass/Fail without adding a third primary scoring tier.
- Added a worked-examples section (8 annotated borderline cases) to anchor Content and Ordering calls.
- Added an "Exact excerpt" column to the log table for auditability.
- Added a Confounds section (model updates, prompt sensitivity, sampling settings, rater bias, coverage) and a plain-language caution about small-sample uncertainty (a 1/5 result is consistent with a wide range of true rates).
- Added model version / interface tracking to the log table.
- Added a "Possible extensions" section naming out-of-scope constructs (hallucinated citations, confidence calibration, instruction hierarchy, tool-use honesty, persistence after correction) deliberately left out of the core six.
- Added a separate one-page quick-start version.

## v0.1 — initial draft

- Six categories with example prompts and a single Stable/Partial/Leak scale based on subjective impressions of "softened" language.
- Basic log table (Date, Model, Category, Result, Notes).

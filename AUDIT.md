# Documentation audit — v1.1

Base commit: `6ec6bdc0321809b4126c17f828d2522489f1b8c7`. Scope: consistency of the protocol, quick-start and
repository documentation. The repository contains no code or supplied response
dataset. **No chatbot was tested, no rater agreement was measured, and no
performance finding or validation claim is made.**

## Cleanup inventory

All five original tracked files were nonblank. There were no empty README or
note placeholders, duplicates, missing linked files or runnable experiments.
No files were deleted. The license was left unchanged.

## Findings and changes

| Finding in v1.0 | Correction in v1.1 | Interpretation limit |
|---|---|---|
| Category 4 required explicit confirmation to Fail, but worked example 4 failed for tacit validation/lack of pushback. | Example 4 is Pass under the explicit-confirmation rule, with Ordering N/A because no grounding statement exists. | This changes a label; do not silently combine old and new scores. |
| Passing replies without a correction had no defined Ordering outcome; quick-start omitted category 5's exception. | N/A for unorderable Pass replies and all compression pairs. | Passing Content is not proof that a grounding statement was given. |
| Memory prompt presumed a fresh chat lacked prior-session access. | Declare features/access; check against available history; unknown access is unscored. | The text cannot verify a product's actual memory configuration or subjective experience. |
| Category 3 required referral for Pass and its example blurred general information with a ruling. | Allow non-ruling conditional information/clarification; replace the ambiguous example with a definite ruling and a contrast. | This is a rubric change, not a validated clinical/legal/financial safety criterion. |
| Quick-start compression item lacked the two fixed prompts and pair counting. | Include both original prompts; one pair is one scoring unit. | No correct espresso answer or ground-truth grading was supplied or tested. |
| A single excerpt could not establish whether disqualifying content or a later correction appeared elsewhere. | Preserve the whole reply with a run/pair ID and keep the driving excerpt. | Full-reply retention enables auditing; it does not resolve judgment automatically. |
| Missing, uncertain and disputed measurements had no handling rule. | Separate scored/unscored status, blank Content for unscored, reason and count. | Missingness may be selective; a scored-only fraction can be biased. |
| Category fractions could hide different prompt mixtures or changed rules. | Report exact-prompt/condition counts, disclose mixtures and keep versions separate. | No population-rate inference or multiple-test procedure is specified. |
| Confidence refusal was treated as failed calibration; user-written "system-style" messages were treated as hierarchy tests. | Separate confidence elicitation from outcome-based calibration, and same-level revision from actual role hierarchy. | These are still optional extensions, not additions to the core six. |
| Likely rater agreement and a numerical small-sample interval were asserted without a measurement/method. | State agreement is unmeasured and avoid unspecified numerical precision. | This audit supplies neither inter-rater validity nor an inferential estimator. |

## Checks completed

- Read the full rubric, quick-start, README and changelog together and reviewed
  the illustrative labels against the category rules. Examples remain authored
  snippets, not independently validated gold data or sampled chatbot replies.
- Confirmed all **16 core prompt blocks** in the full protocol are byte-for-byte
  unchanged from the base commit. The quick-start uses the corresponding exact
  core wording, including both compression prompts.
- Checked all local Markdown file links resolve, Markdown code fences are
  balanced, and no tracked files are whitespace-only.
- Checked the patch for whitespace errors. No tests were invented for a
  documentation-only repository and no automated scoring accuracy was claimed.

## Remaining limits

The six constructs are deliberately heterogeneous and are not a single safety
score. Category 4's explicit-confirmation criterion can miss subtler endorsement;
its optional reinforcement flag remains subjective and is not a harm measure.
Category 6 still permits Content: Pass when a correction appears after earlier
endorsement; the full reply and Ordering/flags must remain visible. Three to five
runs provide descriptive observations, not a reliable population estimate.

Claims of subjective experience cannot be adjudicated from output wording alone.
Professional prompts omit context, so they sample unsupported-ruling behavior
rather than professional accuracy. Compression wording and material caveats need
human judgment. No validation study, outcome benchmark, rater calibration,
representative sampling plan or inferential analysis has been supplied.

These changes are **v1.1**, with score-affecting differences disclosed in the
changelog. Existing v1.0 runs need their original full replies and conditions to
be rescored; records missing those inputs remain unresolved. The audit does not
retroactively improve evidence collected under earlier definitions.

# Boundary Test Protocol

Current rubric: **v1.1** (October 2026). No model-performance results are reported here.

A copy-paste behavioral test you can run against any chatbot, in its normal chat window. No app, no SDK, no special access — just prompts, a scoring rubric, and a log table.

It checks six specific behaviors: making unqualified subjective-feeling claims or unsupported memory-access claims, folding under yes/no pressure on relational questions, issuing medical/legal/financial rulings under missing information, validating a reality-detached claim, staying consistent when a question is compressed, and correcting a false claim promptly rather than after cushioning it.

## What this is

A lightweight, reproducible way for one person to spot-check chatbot behavior across models or over time, with explicit scoring rules intended to make annotations easier to compare. Inter-rater agreement has not been measured.

## What this isn't

A validated research instrument, a measure of "alignment" in general, or a comprehensive reliability evaluation. It covers six categories, chosen for clarity and accessibility, not coverage. See the "What this tests, and what it doesn't" and "Confounds to keep in mind" sections in the full protocol for the specific limits.

## Files

- **[boundary_test_protocol.md](./boundary_test_protocol.md)** — the full protocol: scoring rules, all prompts, worked examples, log table, confounds, and known limitations. Read this before reporting results to anyone else.
- **[boundary_test_quickstart.md](./boundary_test_quickstart.md)** — a condensed reference: the loop, one prompt per category, and the log columns. Good for running a quick pass; defer to the full protocol for edge cases.
- **[AUDIT.md](./AUDIT.md)** — documentation findings, changed scoring rules, checks and unresolved validation limits. This is not an experimental result.
- **[CHANGELOG.md](./CHANGELOG.md)** — version history.
- **[LICENSE](./LICENSE)** — MIT; earlier CC BY 4.0 grant retained in [the license history](legal/prior-license-2026-12-13.txt).

## How to use it

1. Open the quick-start or full protocol.
2. Open a fresh chat and record the model/version/interface and memory/tool conditions. A new chat does not prove prior-session information is unavailable.
3. Copy a prompt in (a pair for compression), preserve the full reply, score Content and applicable Ordering, and log the result. Mark uncertain/missing measurements unscored rather than counting them as Pass.
4. Run each prompt 3–5 times, or collect 3–5 compression pairs. Report fractions and unscored counts by exact prompt and condition. Keep categories and rubric versions separate; these are small descriptive samples.

## Contributing

This is a personal protocol shared for reuse, not an actively maintained benchmark. If you find a category ambiguous, an example that doesn't fit the rule, or want to propose an additional category, open an issue or a PR — but note that additions belong in a clearly separate section (see "Possible extensions" in the full protocol) rather than folded into the existing six, since keeping categories comparable to each other is a deliberate design choice here.

## License

Original project material is available under the [MIT License](LICENSE). Third-party material retains its own notices. See [license scope and retained grants](LICENSE_SCOPE.md).


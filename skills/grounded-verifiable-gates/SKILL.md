---
name: grounded-verifiable-gates
description: Use when an LLM or agent output decides what happens next (approve, flag, route, act), when building an eval harness or thresholds for such output, or when a gate's deny path has no test.
---

# Model Output Proposes; Deterministic Code Decides

A model's self-assessment is never the decision. Each claim cites source text that matches literally, a pure tested function computes the outcome from the grounded claims only, and an eval harness on the production code path fails CI on regression.

## When to use

- A judge approves or flags, an extractor fills a record, a classifier routes, an agent decides to act.
- An eval harness or its thresholds are being built.
- A gate or guard has tests for the allowed case only.

## Red flags

- "The model rated it 0.9, so it passes."
- "It cited a source, so it is grounded."
- "We will evaluate a simplified copy of the prompt."
- "The thresholds feel about right."
- "Precision looks high." (The same model graded itself.)

## The rule

1. **Each claim carries a verifiable quote.** The quote must be a literal substring of its cited source after both pass through one shared normalization (Unicode form, whitespace, case). A quote that does not match is marked `ungrounded`.
2. **Ungrounded claims are dropped before the decision.** The decision function reads grounded findings only, so a hallucinated quote has no path to the outcome.
3. **The verdict is a pure function** of the grounded findings and pinned thresholds, unit-tested in isolation.
4. **Production routing and human review call the same gate.** Reviewers see the signal that routed the run.
5. **The eval harness invokes the production code path** — the same use-case function, the same gate, the same text pipeline — in the harness's own environment. The code is production's; the data, accounts, and side effects are the test's.
6. **Metrics become a CI pass or fail.** Thresholds live in version control as config; a breach exits non-zero. Prefer metrics independent of the judge: recall, grounding rate, over-flag rate on good inputs. Starting values to calibrate from: `min_recall 0.70`, `min_grounding 0.80`, `max_over_flag 1.0`.
7. **Calibrate, then show discrimination.** Set thresholds from a real run with recorded provenance (model, inputs, date). A strong model passes; a deliberately weaker one fails. A gate that everything passes measures nothing.
8. **Lead with judge-independent metrics; report judge-dependent ones as bounds.** When the model grades its own output (precision, for example), disclose that.
9. **Verify an agent's "done" from the world:** the file's new content, the record's existence, the exit code. When the check cannot confirm, the result is "nothing happened".
10. **Test the deny path and mutation-check the fail-closed default.** Drive the guard to deny and assert the deny signal itself. Then, in a copy of the code under test, flip the fail-closed return and re-run; if the suite still passes, the guarantee is untested. Before writing any mutant file, create its directory in the harness scratch directory or under the repository, outside `.git/` (for example `.mutants/`, listed in `.git/info/exclude`), never in `/tmp` or a deployed control. Remove it in the same step; if removal is blocked, name the leftover paths in the hand-off. A claimed "fails closed" property is tested on every path, not stated in a comment.

## Enforcement

- A CI job running the deterministic gate over the fixed corpus on every change.
- Grounding invariants as assertions: every cited id exists, every span matches its source.
- An empty corpus or a skipped eval job is a failure.
- The deny branch has its own regression test, mutation-checked as in rule 10.

## Related

- [measured-claims-over-overclaiming](../measured-claims-over-overclaiming/SKILL.md)
- [battle-testing-on-real-infra](../battle-testing-on-real-infra/SKILL.md)
- [reversible-by-default-confirm-consequential](../reversible-by-default-confirm-consequential/SKILL.md)
- [autonomous-self-improvement-loop-safety](../autonomous-self-improvement-loop-safety/SKILL.md)

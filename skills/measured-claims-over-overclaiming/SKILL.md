---
name: measured-claims-over-overclaiming
description: Use when a live result, benchmark, or eval contradicts the claim the design or spec makes, when a fixture, label, or threshold is about to change so that a metric passes, when choosing which number to report, or when writing a results section, launch note, headline, or summary from eval or benchmark numbers.
---

# Change the Claim to Match the Measurement

When a result contradicts the intended claim, the claim changes and carries the exact numbers. Tests, fixtures, and ground truth do not change to make a metric pass.

## When to use

- A live run, benchmark, or eval disagrees with the design or spec.
- A corpus, threshold, or label is about to be adjusted to make a metric pass.
- Something is about to be called "proven", "working", or "validated".
- Several numbers are available and one must lead the report.

## Red flags

- "I will adjust the fixture so it passes."
- "This case is mislabeled; I will relabel it and move on."
- "The focused slice looks good; I will report that."
- "It worked once, so it works."
- "I fixed the client-facing doc; the original spec does not matter."
- "Close enough; I will note the caveat later."

## The rule

1. **Rewrite the claim, not the corpus.** State the measured result with its numbers: "ranked third", not "ranks first". Cite only ranks and rates that were measured. The gap is a reason for a stronger fix, not something to conceal.
2. **Propagate the correction** to every artifact that carried the claim — the client-facing doc and the original design spec — and cross-link them.
3. **Ground truth changes only by explicit agreement.** If changing a fixture, label, or expected value would make a failing metric pass, stop and ask first.
4. **Keep the corpus balanced:** true negatives, over-flag stressors, and planted positives. A detector that flags everything must fail the suite.
5. **Record label debt.** A real but unlabeled finding is logged and grows the golden set. It is not scored as a false positive or a pass.
6. **Defer explicitly.** Mark unfinished work "deferred" with the exact missing precondition. In a written report or doc, give limitations their own section. State the scope of "proven": one passing case is an existence proof, not a robustness result.
7. **Measurement overrides intuition.** When the harness shows an idea regresses, yours or the user's, drop it.
8. **Pin a known gap as a test that passes by design.** The test asserts the documented limitation still holds, so a change to that property fails the suite. It checks the pinned technical fact, not the prose around it: a stale sentence still passes, so the claim is still propagated by hand (rule 2).
9. **The overall figure comes first, before any favorable slice.** The first result figure in a headline, summary, or results section is the whole-corpus figure; a slice follows it and is labelled as a slice. Name the specific failing cases as tuning targets.

## Enforcement

- Ground-truth fixtures behind required review (CODEOWNERS or a protected path).
- A corpus-balance check that fails when the good or the bad case count reaches zero.
- Numbers in shipped claims traced to generated artifacts, not hand-typed.

The wording of the reframed claim is judgment. The machine makes the path that edits ground truth visible.

## Related

- [grounded-verifiable-gates](../grounded-verifiable-gates/SKILL.md)
- [battle-testing-on-real-infra](../battle-testing-on-real-infra/SKILL.md)
- [docs-as-deliverable](../docs-as-deliverable/SKILL.md)
- [evidence-over-deference](../evidence-over-deference/SKILL.md)

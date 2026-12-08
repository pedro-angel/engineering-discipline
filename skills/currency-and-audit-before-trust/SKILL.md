---
name: currency-and-audit-before-trust
description: Use when calling, wrapping, copying in, or modifying vendored, copied, or contractor-written code or scripts whose origin or tests are unknown; when code or config contains curl piped to a shell, a permission-bypass flag, a wildcard grant, eval, or unbounded egress; or when an irreversible or security-relevant step relies on a remembered fact.
---

# Recalled Facts Are Hypotheses; Inherited Code Is Untrusted Until Observed

A fact not just observed from the current primary source is a hypothesis. It does not drive an irreversible, load-bearing, or security action until it is re-grounded against the live artifact at its real version. Inherited code is untrusted until its behavior is observed. A dangerous construct is a finding until a machine check shows it is inert.

## When to use

- A load-bearing, security-relevant, or irreversible step depends on memory, a document, a prior note, or another agent's report.
- Inherited code is about to be reused or changed.
- A dangerous construct is found: a privilege-bypass flag, a wildcard grant, an `eval`, unbounded network egress.

## Red flags

- "I remember this API does X."
- "It is probably a comment / probably dead code."
- "I will verify that later."
- "The suite passes and the code is here, so it is trustworthy."
- "I only call the vendored helper; I am not changing it."

## Currency

1. **Read the bytes at use time.** For a claim about code or config, open the file at the current checkout and cite `path:line@commit`.
2. **Observation outranks documents and memory.** When behavior matters, run the smallest real experiment at the real version and record what happened. When it contradicts a document, the document is a defect to fix.
3. **A load-bearing claim carries its provenance:** `path:line@commit`, `endpoint + status + date`, or `command + exit status`. A claim without provenance is unverified and does not ship.

## Dangerous constructs

1. **Presence is the finding.** Reachability does not matter; one later edit can make a dead construct reachable again.
2. **Parse; do not string-match.** Whether a line is a comment, a string, or executed is a parse question. A pattern-match verdict is defense in depth that fails toward asking; it is never the safety boundary.
3. **Resolve on discovery.** Prove it inert with a machine check, record a disposition with its reason, or remove it through a normal reviewed change. A live grant, rule, or config owned by someone else goes to its owner; it is not changed on the finder's authority.

## Inherited code

1. **Reading the source does not establish trust.** Trust comes from observed behavior under controlled execution, plus provenance. Calling or wrapping inherited code is reuse, not only copying or editing it: before new code depends on a unit, read it and state what it catches, retries, or discards. A call needs that statement; a characterization test is required before modifying inherited code, not before calling it.
2. **Characterize before changing.** Write the test against the unmodified code and run it green before the first edit; a test written after the edit pins the new behavior, not the old. Use the test framework the existing tests use and a runner the environment already has. If the repository has no tests or no runner, use the language's standard-library test module and say so.
3. **Every inherited unit carries provenance:** where it came from, when, and what shows it still holds. Before modifying or copying in a unit with no provenance and no behavioral test, treat it as untrusted: record a disposition or delete it through a reviewed change.

## Enforcement

- A check that rejects a change leaving a dangerous construct without an inline recorded disposition.
- A provenance field that the definition of done requires on load-bearing claims.
- A drift guard that fails when a pinned artifact changes without its record updated in the same change.
- Characterization tests on inherited code.

Whether a construct is inert, and whether a disposition's reason is sound, remain judgment. The machine check forces an acknowledgement; it does not grant trust.

## Related

- [grounded-verifiable-gates](../grounded-verifiable-gates/SKILL.md)
- [structural-security-boundary](../structural-security-boundary/SKILL.md)
- [battle-testing-on-real-infra](../battle-testing-on-real-infra/SKILL.md)
- [measured-claims-over-overclaiming](../measured-claims-over-overclaiming/SKILL.md)

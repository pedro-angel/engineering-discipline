---
name: seams-over-speculation
description: Use when a design, a request, or a diff carries behavior no present requirement exercises, or when deciding how much of an anticipated future need to build now — "make it generic", "make it pluggable", "so we can add more later", a plugin system or registry, an unused parameter, flag, or config key.
---

# The Future Belongs in the Design, Not the Diff

Design looks ahead; code does not. In design, name where change is likely and shape the boundary so that change stays cheap — a seam. In implementation, build only what the present requirement exercises. A seam costs one boundary and adds no behavior. A speculative feature costs code, tests, docs, and review for its whole life, and the requirement it anticipated usually differs from the one that later arrives.

## When to use

- Scoping any design.
- Reviewing a diff: does it carry behavior no present requirement exercises?
- The human asks to "make it generic", "support every X", or "add a plugin system".

Not a reason to refuse a present requirement because it is large. The test is whether today's requirement exercises the code.

## Red flags

- "We will need it later."
- "It is only one extra parameter."
- "While I am here, I will make it generic."
- "A registry or strategy layer will make this extensible."
- "This abstraction is cleaner." (One caller.)
- "The human asked for the general version, so that is the requirement."

## The rule

1. **Design with the future in view.** Name the axes where change is plausible — a second format, a second provider, a larger scale — and say which are real enough to shape the design.
2. **Shape seams, not features.** A seam is the one interface where a second implementation would attach, the one point where a policy would go, a hard-coded default in the single place a parameter would later live. It adds no behavior and needs no new tests.
3. **Implement only what the present requirement exercises.** A branch, parameter, flag, or config key that no current caller, test, or requirement reaches does not ship. A default-off flag guards a capability that exists ([additive-default-off-feature-flags](../additive-default-off-feature-flags/SKILL.md)); it is not a place for an imagined one.
4. **Generalize on the second concrete need.** An imagined case does not count. The second real case shows which axis varies.
5. **Park the future as a note with its trigger** — in the design doc, an issue, or the harness memory. The insight is kept; no code ships for it.
6. **Challenge speculative generality once; the decision wins.** When the human proposes generality beyond the present need, name the carrying cost and offer the present-only version plus the seam ([evidence-over-deference](../evidence-over-deference/SKILL.md)). If they still want it, build it well. Building the speculative ask silently and dropping it silently both skip the challenge. A name, an ordering, or a two-line helper is below the bar: say nothing.

## Example

Request: "Export the report as CSV, and make the exporter pluggable so we can add formats later."

- Present requirement: one format.
- Seam: a single `render(report) -> bytes` function that the CSV writer sits behind.
- Speculation: a format registry, an abstract base class, a second format.

Ship the function, record "more formats — trigger: a second real format request", and say so in one sentence.

## Enforcement

The judgment is in the design conversation. A machine holds the after-effects:

- Dead-surface linters: unused parameter, unused export, unreachable branch.
- Coverage on new code: behavior no test reaches is untested or unneeded, and both are findings.
- Diff size against the stated requirement.

## Related

- [surgical-changes-with-checkpoints](../surgical-changes-with-checkpoints/SKILL.md)
- [additive-default-off-feature-flags](../additive-default-off-feature-flags/SKILL.md)
- [evidence-over-deference](../evidence-over-deference/SKILL.md)
- [hexagonal-with-enforced-contracts](../hexagonal-with-enforced-contracts/SKILL.md)

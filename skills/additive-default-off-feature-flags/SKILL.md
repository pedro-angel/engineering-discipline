---
name: additive-default-off-feature-flags
description: Use when adding a capability, collaborator, or infrastructure component to a system that already has users or dependents, or when a behavior change has not yet been measured against the current baseline.
---

# Add Capabilities Behind Default-Off Seams

A new capability enters a working system behind a switch whose default reproduces the existing behavior exactly. The proven path stays untouched. The new path is opt-in, removable, and costs nothing until someone turns it on.

## When to use

- A new collaborator (cache, verifier, retriever, telemetry sink) joins an existing flow.
- A new infrastructure component (database, queue, service) joins a running deployment.
- A change is believed to be an improvement but has not been measured against the baseline.

Not for greenfield code with no dependents, and not for a capability that no present requirement asks for — see [seams-over-speculation](../seams-over-speculation/SKILL.md).

## Red flags

- "It is in the plan, so I will turn it on."
- "I will update the existing tests to match the new behavior."
- "It is obviously better; the old path can go."
- "I will rewrite the call sites to use the new thing."

## The rule

1. **Add a seam, not a rewrite.** Introduce the feature as an optional parameter, an injected collaborator, or an environment or infrastructure selector. Existing call sites stay as they are.
2. **The default reproduces today's behavior exactly.** `cache=None`, `verify=False`, `RAG_ENABLED=false`, `enable_cloud_sql=false`. If the default changes any observable behavior, it is not default-off.
3. **The default carries no standing cost.** No idle instance, no always-on sampling, no provisioned resource for a feature nobody enabled.
4. **Every existing test passes unmodified.** Editing an existing test means the default changed. New tests cover the new path.
5. **Gate twice when risk is high.** Require two independent conditions, for example the flag AND the prerequisite artifact (an index file, a migrated table, a reachable endpoint). A missing prerequisite falls back to the baseline; it does not crash.
6. **State the safety property.** Write "the default preserves current behavior and tests" in the spec, pull request, or changelog, so reviewers know what to verify.
7. **Removal restores the baseline.** Deleting the flag or collaborator needs no further code changes. If it does, the seam was not clean.
8. **Measurement decides the default.** When an eval shows the new path regresses, it ships off. Being planned is not evidence.

## Enforcement

- A golden-default regression test, pinned before the feature lands: with every new flag unset, observable behavior equals the prior release.
- A config lint that requires every new knob to declare an explicit default.
- One test line asserting the default is off, so a flipped default fails.

Whether a capability should be additive is design judgment. Whether the default path changed is a test result.

## Related

- [hexagonal-with-enforced-contracts](../hexagonal-with-enforced-contracts/SKILL.md)
- [grounded-verifiable-gates](../grounded-verifiable-gates/SKILL.md)
- [configuration-single-source-of-truth](../configuration-single-source-of-truth/SKILL.md)
- [surgical-changes-with-checkpoints](../surgical-changes-with-checkpoints/SKILL.md)

---
name: battle-testing-on-real-infra
description: Use when writing a PR description, release note, ticket-closing comment, or status update that says an integration, migration, or deployment works; when the only evidence is mocked, in-memory, or dry-run tests; when a durability, idempotency, resume, or failover guarantee is about to be claimed; or when a live test is about to be skipped for lack of infrastructure.
---

# Done Means Validated Live, End to End

Work that involves an external system, a deployment, or a durability guarantee is done when it has run end to end against real infrastructure and the run is captured as evidence. Mocks encode the author's assumptions, so they can only confirm them.

"Real infrastructure" means genuine instances provisioned for the test. It never means the production estate.

## When to use

- An integration with a third-party API or provider is about to be marked complete.
- A deployment to a real environment is about to be marked complete.
- A claim of durability, idempotency, cross-process resume, exactly-once, or failover is about to be made.
- A live suite exists and no required gate runs it.
- A path is about to be marked skipped because its infrastructure is missing.

For a systematic characterization of a dependency before design, extended-superpowers' `environment-research` skill goes further when it is installed; rule 5 applies in every case.

## Red flags

- "The mocks pass, so it works."
- "The design guarantees it survives a restart."
- "It is nearly the same as the path we already tested."
- "CI passes." (Does CI run the live suite, or does no gate run it?)
- "Skipped — needs infrastructure we do not have."
- "The evidence is more credible with the real hostname in it."

## The rule

1. **Provision, exercise, destroy what was provisioned.** Stand up the real services for this test, run the real code path through them, and tear the same services down. Treat the three as one act.
2. **The live suite is a separate, required gate.** A `test-live` target or a tagged CI stage keeps the unit run fast. When the live gate cannot run in CI, it becomes a mandatory release step with its evidence on the claiming commit. A gate that is optional is not a gate.
3. **The hardest guarantee gets its own live test.** For cross-process resume: pause on one instance and resume on a new one over the same real store. For idempotency: replay the same request live and assert one effect.
4. **Each live run leaves a machine-readable evidence file.** It records the exact command, the backends, the deployed revision and artifact digest, and a pass or fail per resource. Record the machine's properties (architecture, OS, tool versions), not its identity (hostname, username, home path, private IP). Test: if the file proves the same claim with the identifier replaced by a role name, the identifier is a leak.
5. **Probe the real endpoint before trusting its documentation.** Call it once and record the actual HTTP status, the real licensing or feature flag, the true model or API id, and the real default limits. Where the server and its spec disagree, implement what the server does and record the divergence in the calling code, where the next caller reads it.
6. **Live findings change the plan.** Reject the SDK that misbehaves, raise the budget the provider silently consumes (reasoning tokens can count against an output-token limit), replace the backend that fails the durability test.
7. **Tested equals shipped.** Assert that the artifact digest that passed the live gate is the one that deploys. A source revision is not enough when a build cache can serve different bytes for the same revision; it suffices only when deploying from a fresh checkout with no build cache. Re-check the digest at the deploy edge.
8. **No infrastructure for the success path: drive the real route and assert its exact rejection.** Assert the specific error condition, not only a status code, so a routing or payload bug still fails. Rank every path: success proven live; route proven live through its semantic error; unit-only with the missing precondition named. Only the third tier counts as untested. A skipped path that names no missing precondition is uncovered, whatever the report says.
9. **A model-backed feature is tested against a real model.** A small local model behind a standard HTTP API gives real serialization, streaming, and tool-call shapes with no cloud spend.

## Enforcement

- A named, required checkpoint: a `test-live` target distinct from the unit run, or a release-checklist step.
- An `Evidence:` trailer required on commits that touch live-surface paths (`check-evidence-trailer` in [git-controls-starter](https://github.com/pedro-angel/git-controls-starter)).
- Evidence files committed where a reviewer can open them; `check-no-private-identifiers` blocks the machine's hostname and registered private names at commit time.

## Related

- [grounded-verifiable-gates](../grounded-verifiable-gates/SKILL.md)
- [measured-claims-over-overclaiming](../measured-claims-over-overclaiming/SKILL.md)
- [secrets-and-teardown-discipline](../secrets-and-teardown-discipline/SKILL.md)
- [parallel-agent-fan-out](../parallel-agent-fan-out/SKILL.md)

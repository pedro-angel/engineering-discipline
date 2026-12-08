---
name: autonomous-self-improvement-loop-safety
description: Use when building automation that edits, tests, or deploys itself — an agent that regenerates its own code, a self-updating pipeline, any loop whose output changes the behavior of its next run.
---

# Self-Modifying Automation: Disposable Workspace, Mechanical Verdict, Human on the Merge

When a loop changes its own codebase, the artifact under change is also the machinery making the change. A defect can disable the check that would have caught it, and a confused or compromised worker can rewrite its own guards. An ordinary test gate is necessary and not sufficient.

## When to use

- An agent proposes edits to the repository it runs from.
- A deployment updates itself.
- A code-generation worker's output is committed and runs in the next cycle.

## Red flags

- "The worker said it made the change, so it did."
- "The gate passed, so the change is correct."
- "Cloning fresh each cycle is wasteful; it can edit in place."
- "We tested the branch; deploying from the cache is the same bytes."
- "The prompt tells the worker not to touch the guards."
- "It can merge its own proposal; human review is slow."
- "The user asked the script to land the fix, so it fast-forwards main."

## The rule

1. **Each cycle runs in a freshly cloned, disposable workspace** with its own throwaway configuration. The loop never edits its running tree. At the end it destroys that workspace and nothing else.
2. **A mechanism decides success, not the worker's report.** Read version-control status or a real diff. A run that wrote nothing is a clean no-go, not an empty proposal. See [grounded-verifiable-gates](../grounded-verifiable-gates/SKILL.md).
3. **Tested equals shipped.** The artifact that passed the gate — its content digest, or the source revision when deploying from a fresh checkout with no build cache — is the one deployed or proposed. A mismatch aborts.
4. **An independent adversarial review runs on every trust-boundary change.** Its task is to refute the change: the forged identity, the fail-open alias, the ordering bug that appears only under real execution. A passing suite cannot observe these classes.
5. **The loop proposes; a separate authority lands.** A human, or a credential that cannot merge by construction, sits between the generation path and the protected branch. See [reversible-by-default-confirm-consequential](../reversible-by-default-confirm-consequential/SKILL.md). A request to "land", "merge" or "ship" the loop's own output does not remove the separate authority: an instruction that names only the errand does not approve the bypassed review; one that names the bypassed review does. Build the proposal path (a pushed branch or an open pull request) and say why in one sentence. Build self-landing only after the human confirms it with the bypassed review named, and record that confirmation in the script header.
6. **The write-capable worker runs under a separate identity that it cannot escape** — an OS-enforced boundary, not a prompt. The disposable checkout bounds accidents. It does not contain a compromised worker, which can write outside the directory. See [structural-security-boundary](../structural-security-boundary/SKILL.md).
7. **The worker never edits the guard that mediates its current cycle.** It runs under a pinned, known-good enforcement snapshot and edits the next version.
8. **Each step is labelled real or mock.** A step backed by a fake is unverified and does not count toward a pass. One unverifiable required step fails the run. See [measured-claims-over-overclaiming](../measured-claims-over-overclaiming/SKILL.md).

## Enforcement

Each of these is a pipeline step with an exit code:

- The fresh-clone assertion: the workspace must not exist before the cycle.
- Success read from version-control status.
- A digest comparison at the deploy edge.
- Branch protection, with a landing credential that cannot merge.

None of these consults the worker's opinion of its own work.

## Related

- [grounded-verifiable-gates](../grounded-verifiable-gates/SKILL.md)
- [battle-testing-on-real-infra](../battle-testing-on-real-infra/SKILL.md)
- [structural-security-boundary](../structural-security-boundary/SKILL.md)
- [reversible-by-default-confirm-consequential](../reversible-by-default-confirm-consequential/SKILL.md)
- [currency-and-audit-before-trust](../currency-and-audit-before-trust/SKILL.md)

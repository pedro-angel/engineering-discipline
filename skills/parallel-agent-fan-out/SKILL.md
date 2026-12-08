---
name: parallel-agent-fan-out
description: Use when about to dispatch two or more write-capable subagents against one repository or one shared backend — implementing N modules, migrating N call sites, covering N endpoints.
---

# Fan Out on Real Independence; Re-Run Every Gate Yourself

Parallel write-capable agents collide in three places: shared files, shared backend state, and the merged result. The coordinator designs the independence before dispatch and verifies each unit mechanically after it. An agent's final report is model output, not a result.

## When to use

The coordinator is about to dispatch two or more write-capable agents against one repository or one shared backend provisioned for the build (a dev database, a containerized live server) — never the production estate. For read-only research agents, or for how to brief a single agent, the harness guidance and (when installed) `superpowers:dispatching-parallel-agents` are sufficient.

## What the harness covers, and what it does not

Worktree isolation — in Claude Code, the Agent tool's `isolation: "worktree"` — gives each agent its own working tree. That removes collisions on files and in-flight edits. It does not:

- isolate a shared database, live server, or cloud project;
- isolate anything installed outside the tree (a global toolchain, a shared virtualenv);
- make the merged result correct.

The rules below cover that remainder.

## Red flags

- "Each agent can wire itself into the registry."
- "They all use the same dev database; it will be fine."
- "The agent said its tests pass."
- "Ten independent units" — two of them edit the same file.
- "Every unit's review was clean, so the merge is clean."

## The rule

1. **Pre-wire the shared seams before dispatch.** The coordinator creates the registry, the stubs each unit replaces, and the shared fixtures and config, and commits them: a worktree is created from a commit, so uncommitted seams are absent from every agent's tree. Each agent fills a leaf.
2. **Each agent gets a disjoint ownership manifest:** the exact files it may create or modify. A file another unit imports is a shared seam even inside an owned directory; cut ownership along the import graph.
3. **Isolate the environment where units can collide.** Give each agent its own working tree, and its own virtualenv or container where the stack has one, when units can touch the same file or write shared build output. When the manifests are disjoint files and nothing installs into the tree, one shared tree plus the join-time manifest check is enough. In a shared tree, agents do not stage or commit; the coordinator attributes changes by manifest and commits at the join. State this in each agent's brief; it overrides commit-as-you-work. In any environment the agents share — one tree, one virtualenv, one global toolchain — only the coordinator installs or uninstalls packages or edits global config. Nothing is installed unless the human requested or approved it; name what is missing.
4. **Resources on a shared live backend are namespaced.** The backend is one provisioned for the build, never production. Each agent prefixes what it creates (`<unit>-…`), touches nothing it did not create, and cleans up in a finalizer that always runs, including on failure.
5. **The coordinator re-runs each unit's gate** — tests, type check, lint, live run — against the merged tree and reads the exit code.
6. **The join is serial.** The coordinator merges each agent's branch where agents have their own trees, integrates the content agents return for shared seams, and runs the whole suite once at the point of integration. A merge conflict on a shared file is a process failure to prevent, not something to resolve afterwards.
7. **Cut along real independence.** Two units that must edit the same file or coordinate mid-run are one unit. Fewer, larger, disjoint units are better than more units that overlap.
8. **One whole-scope adversarial review follows the join.** Per-unit gates cannot observe residue between units: unit A deletes a file that unit B's docs still reference, and both gates pass. The review looks for dangling references to artifacts another unit removed, seams two units touched, and claims one unit made that another invalidated.

## Enforcement

- Ownership manifests as data, with a join-time manifest check; violations are reverted. With separate trees, each agent's branch diff touches only its manifest. In a shared tree, every file in the diff against the dispatch commit belongs to exactly one manifest.
- A finalizer that queries the shared backend for un-prefixed leftovers.
- Each unit's gate re-run by the coordinator on the merged tree.
- The whole-scope review as a required final stage.

## Related

- [grounded-verifiable-gates](../grounded-verifiable-gates/SKILL.md)
- [surgical-changes-with-checkpoints](../surgical-changes-with-checkpoints/SKILL.md)
- [battle-testing-on-real-infra](../battle-testing-on-real-infra/SKILL.md)
- [secrets-and-teardown-discipline](../secrets-and-teardown-discipline/SKILL.md)

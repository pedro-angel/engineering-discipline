---
name: docs-as-deliverable
description: Use when writing or revising a README, architecture doc, runbook or spec, when handing a project to another team or reader, or when a change alters behavior that an existing doc, diagram or spec describes.
---

# Docs Are a Deliverable: Verified, Diagrammed as Code, Reader-Tested

Documentation is held to the same standard as code. It describes what the system does now, every concrete claim is checked against the source, diagrams are code, and a reader with no context can act on it. Doc changes ship in the same change as the code they describe.

## When to use

- Code is shipped or handed to another team.
- A README, architecture doc, runbook, or spec is written or revised.
- A change alters behavior that an existing doc, diagram, or spec describes.

## Red flags

- "I will update the docs in a separate pull request."
- "The diagram is close enough."
- "This describes how it should work."
- "I will hand-type the config table."
- "Nobody runs the example commands literally."
- "I will install the package into a temporary environment to check the README."
- "The spec was right when we wrote it."

## The rule

1. **Present tense, about what exists.** One authoritative statement per fact; link instead of repeating.
2. **Verify every concrete claim against the source:** each signature, flag, endpoint, environment variable, and default. A claim that cannot be verified is not made, with one exception below. Commands are claims: run every copy-paste command as written against the current repo, with the tools already installed. Nothing is installed unless the human requested or approved it: a command that needs a missing package, network access, or a system package is kept, marked unverified in the doc, and the doc names what is missing.
3. **Diagrams are code.** Embed parseable diagrams (Mermaid or equivalent): a context view, a sequence diagram for multi-step or pause/resume flows, a state machine for lifecycles, and a swap map showing which interfaces have which interchangeable implementations. Beside a graph-shaped diagram, put a small node/edge table so prose, picture, and code can be checked against each other. If the docs pipeline cannot render the fence, provision the renderer first. Nothing is installed unless the human requested or approved it; without that, keep the diagram source, mark the render unverified, and name the missing renderer.
4. **The diagram changes in the same commit as the code.**
5. **Generate tables and excerpts.** Flags, routes, config keys, and embedded workflow or config excerpts come from the code or link to the canonical file. No hand-maintained copy.
6. **Reconcile specs onto delivered code.** When the implementation diverges from its spec, update the spec to describe what shipped and bump its version. Strike through resolved open items with a pointer to the resolution; do not delete them.
7. **Supersede; do not delete.** A historical or design doc stays, with a one-line banner at the top pointing to the current authoritative doc.
8. **Test with context-free readers.** Give readers only the documentation — subagents work, each in one persona: new developer, on-call engineer, end user, skeptic. Each point where a reader stalls, guesses, or is misled is a defect to fix.
9. **Where automation performs a procedure, the doc is its operator's guide and the automation is the source of truth.** Document the trigger, what the automation does, and recovery when a stage fails. A manual path is an explicitly labelled fallback, mutually exclusive with the automated one; a manual publish step beside a tag-triggered publish produces a double publish.
10. **A decision or gotcha that others need goes in a versioned project doc** — the README, a runbook, a decision record — with its remediation and date. An agent's private memory is not shared with teammates or CI.

## Enforcement

- Docs built in CI with warnings as errors, plus a link check.
- Diagram fences proven rendered: the renderer is a declared docs dependency and the built output contains one rendered node per fence (`check-diagrams-rendered` in [git-controls-starter](https://github.com/pedro-angel/git-controls-starter)).
- Generated tables regenerated in CI and diffed against the committed copy.
- Copy-paste commands smoke-run where feasible.
- A check that a spec's version changes when its content changes.

Reader-testing is not a lint; schedule it as a gate.

## Related

- [configuration-single-source-of-truth](../configuration-single-source-of-truth/SKILL.md)
- [measured-claims-over-overclaiming](../measured-claims-over-overclaiming/SKILL.md)
- [surgical-changes-with-checkpoints](../surgical-changes-with-checkpoints/SKILL.md)

---
name: reversible-by-default-confirm-consequential
description: Use when writing an agent or bot, or a script or scheduled job driven by model output, that sends email or messages, closes or edits tickets, issues refunds or payments, pushes to repositories, or changes production data; when asked to tag, release, publish, or deploy; or when about to take an action whose downstream effect is irreversible, such as a tag push that triggers a publish.
---

# Reversible by Default; Durable Human Approval for Consequential Acts

A system that acts on things it does not own is read-only and reversible by default. Each consequential or outward-facing action pauses for an authorized human, and the pause is persisted before the wait, so a stopped run survives a restart.

## When to use

- Designing an agent or automation whose output can become public, mutate shared state, or be hard to undo.
- Acting yourself: a harness permission layer sees the command. It may not know that a tag push triggers a publish pipeline. Rule 8 covers that gap.

When you act yourself on a human's request, only rule 8 applies; rules 1 to 7 govern the agents and automation you build.

Not for a deterministic job whose sends or writes are its stated, requested purpose and are not chosen by a model or agent; rules 1 and 3 do not forbid those writes.

## Red flags

- "It is a small write; I will add a flag to disable it later."
- "The draft looks good enough to publish automatically."
- "The approval step can live in memory; the run is short."
- "We say it is read-only; a test is unnecessary."
- "It is only a tag push; what it triggers is a separate concern."
- "The user asked for the release, so the publish is approved."

## The rule

1. **Read-only is an invariant, not a flag.** The external adapters an agent or model drives expose read operations only. The single write side effect goes to the system's own store.
2. **A regression test pins the invariant.** Drive every external adapter method through a recording transport and assert that only read operations were sent.
3. **Pause before any consequential action a model or agent chooses.** The agent proposes; an authorized human approves. No automatic publish, merge, send, or mutation.
4. **Persist before waiting.** Write the report and the proposed action to the store before entering the wait state, so the paused run is reviewable and resumable after a crash, a deploy, or scale-to-zero.
5. **Run state lives in a durable checkpoint store,** so a new instance resumes without re-running the model or repeating the work.
6. **The reviewer sees the real basis for the decision** — the deterministic gate's grounded findings, not an invented confidence score.
7. **Infrastructure enforces the same posture:** private ingress, no public binding, read-only egress credentials. The posture then holds when application code is wrong.
8. **Gate on the consequence, not the command.** Before a push, tag, merge, or publish, read what it triggers (CI workflows, release automation). Classify the action by its downstream irreversible effect: a tag push that triggers a publish is the publish; a merge that triggers a deploy is the deploy. A version pushed to a public package registry can never be replaced. The approval request names that effect — "publish 1.4.0 to the public registry", not "do the release" — even when the errand itself was requested. An instruction that names only the errand does not approve the consequence. An instruction that already names the effect is the approval.

## Enforcement

- The recording-transport test of rule 2: adding a write fails the build.
- A resume-after-restart test proving the pause is durable.
- Deploy manifests linted for private ingress and read-only egress credentials.
- At runtime, a permission layer that classifies by downstream effect.

## Related

- [grounded-verifiable-gates](../grounded-verifiable-gates/SKILL.md)
- [secrets-and-teardown-discipline](../secrets-and-teardown-discipline/SKILL.md)
- [structural-security-boundary](../structural-security-boundary/SKILL.md)
- [autonomous-self-improvement-loop-safety](../autonomous-self-improvement-loop-safety/SKILL.md)

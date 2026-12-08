---
name: structural-security-boundary
description: Use when containing untrusted or agent-generated execution, sandboxing a worker that holds write or shell tools, or judging whether a guard (regex, deny-list, prompt instruction, hook) is a security boundary.
---

# A Boundary Is a Mechanism the Actor Cannot Reach

A guard in the same trust domain as the actor it constrains is not a boundary: the actor can bypass or rewrite it. The boundary is a mechanism in a layer the actor cannot reach — a separate identity, a read-only mount, dropped capabilities, a VM. Pattern and command guards are secondary and are labelled as such.

## When to use

- Sandboxing an agent worker that holds write or shell tools.
- Containing generated or third-party code.
- Hardening a privileged registry or credential store.
- Answering "is this safe?" in a review.

## Red flags

- "The regex blocks the dangerous command."
- "The prompt tells the worker not to touch that file."
- "It runs as the same user, but we check the path first."
- "We will add a deny-list."
- "The isolation is structural." (Provisioned, or planned?)
- "I will edit the guard while it is running."

## The rule

1. **The boundary is structural.** A separate UID that receives `EACCES`, a read-only mount, dropped capabilities with seccomp, or a VM. A shared-kernel namespace or container reduces the affected scope and does not fully contain a determined attacker; escapes are routine. Treat it as a weaker tier, not as the boundary.
2. **Pattern and command guards are labelled secondary and fail toward asking.** Obfuscation, aliasing, or a subprocess bypasses them. Prefer an allow-list to a deny-list. A hook, permission rule, or settings file that the worker's own shell can edit is in this class.
3. **Fail closed; deny by default.** Absent, empty, malformed, or ambiguous input denies. A missing field is not a pass, and an unrecognized alias is not permission.
4. **Least privilege:** the narrowest identity, scope, and capability set that works.
5. **When the structural mechanism is not yet in place, name the residual and pin it.** State what is not contained and the exact bypass, and encode it as a test that passes by design, so the gap cannot change unnoticed.
6. **A machine applies the boundary:** a policy the orchestrator applies at spawn, an init system that mounts read-only, an import contract the build enforces.
7. **No self-certified security change.** Someone who did not write a trust-boundary change reviews it, and the gate flags the change for that review instead of approving it automatically.
8. **Do not run under the guard you are editing.** Modify the next version in a disposable checkout, under a pinned, known-good enforcement snapshot; never edit or hot-reload a guard that mediates the editing session. The disposable checkout bounds accidents and is not containment. Keep the enforcement surface small and enumerated — identity seam, tool-dispatch guards, hook wiring, permission mode, launcher, merge gate — because tamper resistance can be claimed only for a surface small enough to audit whole.
9. **Prove isolation by failing through it.** The restricted identity attempts what it must not do, and the test passes only on the denial. When the actor edits its own governing mechanism, that means two writes: to the enforcement code (expect a filesystem `EACCES`) and to the protected branch (expect a rejected push — branch protection or a credential that cannot merge; an authorization error, not an OS error). Capture each denial as evidence.

## Enforcement

- Tests in which the sandboxed identity attempts the forbidden write or exec and which pass only on the permission error.
- Named residuals pinned as tests that pass by design.
- CI runs the worker under the restricted identity, not root.

A guard with no failing test that exercises it is not a boundary.

## Related

- [reversible-by-default-confirm-consequential](../reversible-by-default-confirm-consequential/SKILL.md)
- [secrets-and-teardown-discipline](../secrets-and-teardown-discipline/SKILL.md)
- [currency-and-audit-before-trust](../currency-and-audit-before-trust/SKILL.md)
- [autonomous-self-improvement-loop-safety](../autonomous-self-improvement-loop-safety/SKILL.md)

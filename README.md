# engineering-discipline

[![checks](https://github.com/pedro-angel/engineering-discipline/actions/workflows/checks.yml/badge.svg)](https://github.com/pedro-angel/engineering-discipline/actions/workflows/checks.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Engineering discipline for Claude Code agents: 18 skills that load when a task matches, and a short set of always-on rules for every reply. Distributed as a Claude Code plugin.

## What's in the repo

```text
skills/                 One directory per skill: SKILL.md with triggers, red flags, rules, enforcement.
rules/always-on.md      The rules that bind every turn, loaded at session start by the plugin's hook.
hooks/hooks.json        The SessionStart hook that loads rules/always-on.md.
scripts/checks/         The validators CI runs on this repo.
INSTALL.md              Install, rules, verification, updates.
```

## Install

```sh
claude plugin marketplace add pedro-angel/claude-plugins
claude plugin install engineering-discipline@pedro-angel
```

Every commit on `main` is a new version. The always-on rules load with the plugin; verification and updates are in **[INSTALL.md](INSTALL.md)**.

## Scope

Each skill states a rule set for one engineering situation. The plugin leaves these to Claude Code itself and to the superpowers and extended-superpowers plugins, and does not repeat them:

- Session memory and notes — Claude Code's built-in memory.
- The design chain (research, brainstorming, spec, plan) — superpowers and extended-superpowers.
- Probing a dependency before design, adversarial review, acceptance tests, the definition-of-done gate — extended-superpowers.
- Briefing a single subagent, worktree isolation — Claude Code and superpowers.

The skills work without those plugins.

## The skills

### Scoping the design

| Skill | Use it when |
| --- | --- |
| [seams-over-speculation](skills/seams-over-speculation/SKILL.md) | A design or request carries behavior no present requirement exercises |
| [hexagonal-with-enforced-contracts](skills/hexagonal-with-enforced-contracts/SKILL.md) | Adding code that calls an LLM API, a database, a cloud SDK, or an HTTP API |
| [configuration-single-source-of-truth](skills/configuration-single-source-of-truth/SKILL.md) | A new file repeats a value declared elsewhere, or two copies of a value disagree |
| [dev-environment-facade](skills/dev-environment-facade/SKILL.md) | Adding a Makefile, naming targets, or wiring tests to a local stack |

### Changing code

| Skill | Use it when |
| --- | --- |
| [surgical-changes-with-checkpoints](skills/surgical-changes-with-checkpoints/SKILL.md) | Asked to upgrade, migrate, or refactor; a change grows beyond the request; writing a commit message or preparing a release |
| [additive-default-off-feature-flags](skills/additive-default-off-feature-flags/SKILL.md) | Adding a capability to a system that already has dependents |
| [currency-and-audit-before-trust](skills/currency-and-audit-before-trust/SKILL.md) | Calling or changing code of unknown origin, finding a dangerous construct, or acting on a remembered fact |

### Proving it works

| Skill | Use it when |
| --- | --- |
| [battle-testing-on-real-infra](skills/battle-testing-on-real-infra/SKILL.md) | Claiming an integration, migration, or deployment works, or skipping a live test |
| [grounded-verifiable-gates](skills/grounded-verifiable-gates/SKILL.md) | An LLM's output decides what happens next |
| [measured-claims-over-overclaiming](skills/measured-claims-over-overclaiming/SKILL.md) | A result contradicts the claim, a fixture is about to change so a metric passes, or results are being summarized |
| [docs-as-deliverable](skills/docs-as-deliverable/SKILL.md) | Writing a README, runbook, or spec, handing a project over, or changing documented behavior |

### Working with humans and other agents

| Skill | Use it when |
| --- | --- |
| [evidence-over-deference](skills/evidence-over-deference/SKILL.md) | An instruction states a checkable fact, contradicts evidence, or picks an un-weighed direction |
| [root-cause-before-fix](skills/root-cause-before-fix/SKILL.md) | Something went wrong outside code (a missed event, a stale record, a skipped step), or the user says the agent missed something |
| [parallel-agent-fan-out](skills/parallel-agent-fan-out/SKILL.md) | Dispatching several write-capable subagents on one build |
| [reversible-by-default-confirm-consequential](skills/reversible-by-default-confirm-consequential/SKILL.md) | Writing automation that sends, edits, pays, or pushes, or asked to tag, release, publish, or deploy |
| [autonomous-self-improvement-loop-safety](skills/autonomous-self-improvement-loop-safety/SKILL.md) | Building automation that edits, tests, or deploys itself |

### Security

| Skill | Use it when |
| --- | --- |
| [structural-security-boundary](skills/structural-security-boundary/SKILL.md) | Containing untrusted or agent-generated execution |
| [secrets-and-teardown-discipline](skills/secrets-and-teardown-discipline/SKILL.md) | A request holds a credential, infrastructure-as-code grants roles, or temporary cloud is stood up |

Two phrases have one meaning in every skill:

- "Real infrastructure" or "live system" means a genuine instance provisioned for the purpose, never the production estate.
- Destructive verbs apply only to resources the current process, test, or change created.

## Principles

- **A machine enforces the rule.** A linter, a gate, or a hook holds a rule when no one remembers it. Each skill has an Enforcement section saying what a machine can check.
- **A live run is the proof.** Mocks show wiring. A claim without an observation is unverified.
- **Reversible by default.** Undoable work proceeds; an irreversible act waits for a human who has been told its effect.
- **Design ahead, build for the present requirement.**

## License

[MIT](LICENSE) — copy it into your own projects, proprietary ones included, with no obligation beyond keeping the copyright notice.

*Claude is a trademark of Anthropic, PBC; this project is independent and not affiliated with or endorsed by Anthropic. superpowers and extended-superpowers are third-party plugins by their respective authors.*

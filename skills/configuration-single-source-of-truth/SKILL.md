---
name: configuration-single-source-of-truth
description: Use when adding a Dockerfile, CI job, README section, script, or test that repeats a version, dependency pin, model name, threshold, port, or project id already declared elsewhere in the repository, or when two copies of such a value disagree.
---

# One Canonical Source per Fact; Everything Else Derives

Each fact lives in one place, and every consumer reads or derives it. Two hand-typed copies start identical, pass review, and diverge later without any signal.

## When to use

- A value must be known by more than one consumer: build scripts, runtime code, docs, CI.
- A doc table, a version string, or a dependency pin repeats something declared elsewhere.

## Red flags

- "I will paste the project id into the README example too."
- "I will hardcode the threshold here and remember to change both."
- "These two enums happen to match."
- "I will pass `PROJECT=<id>` on the command line each time."
- "It is only tuning; a constant in the code is fine."
- "I will re-list those dependencies in this extra; same versions anyway."

## The rule

1. **Name one canonical location per fact** — an environment variable, one YAML key, one constant module.
2. **Consumers derive; they do not re-declare.** Build scripts, code, and CI parse the file, import the constant, or read the variable.
3. **Fail fast on a missing value.** When the canonical value is unset or still a placeholder, exit non-zero with the remedy ("CLOUD_PROJECT is unset; set it in .env"). No silent default.
4. **Separate tuning from extension.** Weights, prompts, thresholds, and rubrics go in one config file, so recalibration is a config diff. Document which changes are config and which need code.
5. **Docs and release metadata derive too.** Generate tables from code or config where feasible; where not, point the doc at the canonical source and say it is authoritative. A version string, a coverage count, or a support matrix has one authoritative source; the rest are derived or checked.
6. **Commit a non-secret template** (`.env.example`) as the documented config surface, with one inline comment of rationale per knob.
7. **Resolve environment-over-file once, at startup.** The process environment wins; the file is the fallback.
8. **Guard an unavoidable duplicate.** When a fact must live in two places, a check validates one against the other (the code enum equals the YAML keys), so divergence fails the build. Where no check is feasible yet, document the coupling where an editor of either copy will see it.
9. **Each dependency and tool version is declared once.** Aggregate groups reference feature groups instead of re-listing pins. Satellite requirements files that shadow the canonical manifest are deleted in the same reviewed change that consolidates them. Whoever executes a tool owns its version: if the hook runner pins the linter, remove the linter from the dev manifest and drop the CI step that ran it at another version. Update automation watches every surface that declares a version; a bot that bumps one of two copies creates a second version.

## Enforcement

- A duplicate-declaration check that fails when the same dependency or value appears on two surfaces.
- The rule 8 coupling guards, run as tests.
- Entry-point preflights that validate against the canonical source and exit non-zero with the remedy.

## Related

- [dev-environment-facade](../dev-environment-facade/SKILL.md)
- [secrets-and-teardown-discipline](../secrets-and-teardown-discipline/SKILL.md)
- [docs-as-deliverable](../docs-as-deliverable/SKILL.md)
- [additive-default-off-feature-flags](../additive-default-off-feature-flags/SKILL.md)

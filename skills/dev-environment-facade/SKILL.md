---
name: dev-environment-facade
description: Use when adding or changing a Makefile or task runner, naming make targets in a repo that has sibling repos, or designing how tests obtain credentials and URLs from a local stack.
---

# One Entry Point; Env Files Split by Owner

A project's dev workflow has one discoverable surface: a thin Makefile facade whose `make help` lists everything and whose recipes delegate to real scripts. Environment files are split by owner, so no target rewrites what a human maintains. Target names come from one vocabulary shared across sibling repos.

## When to use

- Adding a Makefile or task runner, or adding targets to one.
- Designing how test suites obtain credentials from a local stack.
- Naming a target in a repo whose siblings already have a facade.

## Red flags

- "I will put the logic in the Makefile."
- "The test target can regenerate the env file."
- "I will preserve the user's lines while rewriting the file."
- "The recipe can `source` the env file."
- "The suite skipped, and skipped passes."
- "Any 200 from the service proves the credential works."
- "The script calls it `up`, so the target is `stack-up`."

## The rule

1. **Recipes delegate.** Each recipe is one line invoking a script or a tool; procedures live in `scripts/`. `.DEFAULT_GOAL := help`, every target has a `## description`, and help is a grep/awk over `$(MAKEFILE_LIST)` whose character class includes digits (otherwise `test-e2e` disappears from help). Every target is `.PHONY`; `build`, `docs`, and `test` are also common directory names.
2. **Gate commands are mirrored byte-identically, and the mirror is checked.** Where the facade and a certifying gate run the same command, a `grep -F` loop verifies the string in both files.
3. **Env files are split by owner.** Machine-generated values (URLs, minted credentials) live in a file only the provisioning script writes, by temp file plus rename. Keep a still-valid credential instead of minting each run, and validate it against an endpoint that discriminates — some status endpoints return 200 to an invalid key (an `/api/status` route did), so probe first. User-owned values live in a separate file no script writes or deletes. Foreign lines in the machine file abort with instructions.
4. **Consumers load env in-process, at fixture time.** Test suites read the files with a small loader. Not at conftest import: test runners import deselected suites' conftests during collection, and a broken stack would then fail unrelated runs. Merge with explicit-environment-wins (`setdefault`), and warn when a shell export shadows a different file value.
5. **Absent and broken are different states.** No machine env file: skip the dependent suites. File present with a required key missing, empty, or shadowed by an empty shell export: fail with a message that names the cause. A gate that passes on zero executed tests is a defect.
6. **Destructive targets never touch user-owned files,** and the target's `## help` line states what it deletes.
7. **One vocabulary across sibling repos.** A name used in more than one repo is a contract: same name, same promise. Names come from the vocabulary, not from the wrapped tool's verbs. A borrowed verb is acceptable only when the target delivers at least what the verb means in its home tool and destroys nothing that meaning leaves intact.

## Vocabulary summary

| Tier | Names | Constraint |
| --- | --- | --- |
| Universal | `help`, `setup`, `test`, `check`, `clean`, `dod` | Every facade; identical promise. `test` is the unit suite only. |
| Family | `stack-start` / `stack-stop` / `stack-status` / `stack-destroy`, `test-<tier>`, `build`, `lint`, `fix`, `audit`, `sast`, `hooks`, `docs`, `docs-serve`, `clean-all` | Never present without its capability. Required when the capability exists, unless the manifest role is `optional` or `mutating`. |
| Project-specific | free | Never rebinds a universal or family name or a reserved prefix (`test-`, `stack-`, `build-`); no aliases. |

`check` runs at minimum every read-only quality target whose capability exists, plus the unit suite and, where docs exist, the strict docs build. Promises are minimums: a repo may hold a target to more, never to less.

Read [references/vocabulary.md](references/vocabulary.md) before naming or composing targets. Read [references/conformance.md](references/conformance.md) before wiring the checker or interpreting its output.

## Enforcement

- Bare `make` exits 0 and lists every target, diffed against an enumerated list.
- The `grep -F` mirror loop of rule 2.
- A grep proving no recipe or gate line writes the env files.
- The certifying gate asserts `passed ≥ 1` and `skipped = 0` in suite logs.
- Acceptance provokes the broken state: env file present without its key fails; file absent skips.
- The vocabulary is checked by the pinned `vocabulary-conformance` pre-commit hook from [git-controls-starter](https://github.com/pedro-angel/git-controls-starter); the manifest travels inside the hook, so a consuming repo adds a `rev`, not a copy.

## Related

- [configuration-single-source-of-truth](../configuration-single-source-of-truth/SKILL.md)
- [grounded-verifiable-gates](../grounded-verifiable-gates/SKILL.md)
- [battle-testing-on-real-infra](../battle-testing-on-real-infra/SKILL.md)
- [secrets-and-teardown-discipline](../secrets-and-teardown-discipline/SKILL.md)

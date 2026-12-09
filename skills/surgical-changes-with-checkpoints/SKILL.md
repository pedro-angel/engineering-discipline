---
name: surgical-changes-with-checkpoints
description: Use when asked to upgrade, migrate, refactor, or restructure code, merge or split modules, or bump a dependency; when a change is about to grow beyond what was asked; or when writing a commit message or preparing a release.
---

# Smallest Correct Diff, Checkpoint Commits, Commits as Decision Records

Change what the task requires and nothing else. Commit a known-good state before an edit that can break it. Write each commit so a reader with no context sees what changed, why, and what showed it correct.

## When to use

- An edit is tempting that the stated goal does not require.
- A migration, dependency bump, refactor, infrastructure change, or an edit to code not yet understood is about to start.
- A commit message is being written.

## Red flags

- "While I am in here, I will also rename / reformat this."
- "I will commit everything together; it is all related."
- "This change is small; no checkpoint needed."
- "The commit message is obvious from the diff."
- "I should wait to be asked before committing."
- "The release commit is on the work branch; I will tag it there."

## The rule

1. **Bound the change to the stated intent.** Restate the goal in one sentence and touch only what it requires. Note unrelated improvements separately. State the scope where it helps review: "no content edits; no code touched".
2. **Match existing conventions:** style, naming, error handling, file layout.
3. **Commit without being asked.** If the current branch is the default branch, create a work branch first. On it, commit a checkpoint before risky work ("checkpoint: working X before Y") and commit each finished unit. Committing is local and reversible. Pushing, tagging, and merging follow the project's delivery rule and the human's instructions. A requested release is the exception. Where the project merges through pull requests, put the bump on a work branch, open the pull request, and tag the merge commit. Otherwise commit the bump on the release branch, push it, and tag the pushed commit. Never tag a commit the remote release branch does not contain.
4. **Hold the commit when the human asks to inspect first.** Leave the change uncommitted and hand it over for review.
5. **One reason per commit,** with a conventionally typed prefix (`fix:`, `feat:`, `refactor:`, `docs:`, `test:`, `chore:`), mapped to the project's convention where it differs.
6. **Commits are decision records.** State what changed and why. When the body spans concerns, group it by dimension: Code / Tests / Docs / Fixtures / Infra. Cite the evidence that validates the claim: test output, a results file, a reproduced bug, a live run. List defects found and fixed on the way.
7. **Restore and copy verbatim, and name the source** ("restored verbatim from `<SHA>^`"). No reconstruction from memory.
8. **Carry provenance trailers:** co-author lines, a session or ticket link, the reviewer.

## Enforcement

- `commit-msg` hooks for the conventional prefix and the provenance trailer (`conventional-pre-commit`, and `check-commit-trailer` from [git-controls-starter](https://github.com/pedro-angel/git-controls-starter)).
- The opt-in `Evidence:` trailer on live-surface paths.
- Branch protection, so checkpoints land on a work branch.

Diff minimality is judgment, and it is reviewable: the message states the one motivation the diff must match.

## Related

- [seams-over-speculation](../seams-over-speculation/SKILL.md)
- [battle-testing-on-real-infra](../battle-testing-on-real-infra/SKILL.md)
- [additive-default-off-feature-flags](../additive-default-off-feature-flags/SKILL.md)
- [parallel-agent-fan-out](../parallel-agent-fan-out/SKILL.md)
- [reversible-by-default-confirm-consequential](../reversible-by-default-confirm-consequential/SKILL.md)

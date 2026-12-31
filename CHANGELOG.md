# Changelog

All notable changes to the plugin. Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/);
up to v0.3.1 versions are git tags; after it the plugin declares no version and each commit on
`main` is one.

## [Unreleased]

### Added

- `rules/always-on.md` gains a rule: understand a failure before fixing it.
- `root-cause-before-fix` (removed again, see Removed): for failures outside code (a missed event, a
  stale record, a skipped step, a failed handoff), rebuild the timeline from records, compare it
  with the operating model, name the contributing causes, and only then offer fixes as options tied
  to those causes.
- A `SessionStart` hook (`hooks/hooks.json`) loads `rules/always-on.md` into every session, so the
  rules reach cloud sessions and other hosts where nothing is appended to `~/.claude/CLAUDE.md`.
  INSTALL.md step 2 no longer appends them: a machine that did should remove that section, or the
  rules load twice.

### Changed

- Every skill is rewritten to a shorter form: a description that states triggers only, a short
  principle, red flags, numbered rules, enforcement. The narratives about the source projects are
  removed. Median SKILL.md size drops from 8.6 KB to 3.9 KB.
- `honest-reframing-over-overclaiming` is renamed `measured-claims-over-overclaiming`.
- `surgical-changes-with-checkpoints` and the always-on rules state that the agent commits
  checkpoints and finished units on a work branch without being asked; pushing, tagging and
  merging follow the project's delivery rule.
- `parallel-agent-fan-out` assumes worktree isolation from the harness and covers what it does not
  isolate: shared backends, tooling outside the tree, the merged result.
- `dev-environment-facade` keeps its rules in SKILL.md and moves the vocabulary and the checker
  detail to `references/`. Its hook pin example moves to git-controls-starter v1.6.1.
- `docs-as-deliverable` gains the rule to reconcile a spec onto delivered code.
- `rules/always-on.md` gains four rules: few lines, no consequence-free missing capability,
  scientific register, commit as you work. "Prove completion" drops the word "honestly". An
  existing install updates by hand — see INSTALL.md.
- The README section "Deliberate non-duplication" becomes "Scope", and the manifest description
  is rewritten.
- `check-readme-index.sh` also checks the skill count stated in README.md and plugin.json.
- The plugin and the repository are renamed from `claude-agent-methodology` to
  `engineering-discipline`. Claude Code reserves plugin names that start with `claude-`, so the
  old name failed catalog validation. GitHub redirects the old repository address. The catalog
  `pedro-angel/claude-plugins` carries a `renames` entry, so plugin installs migrate on update.
- Nine skills and `rules/always-on.md` close gaps found in behavior tests that compared agents with
  and without the plugin. `rules/always-on.md` gains the rules "Gate on the consequence" and "Leave the machine as you found
  it", and its
  "Commit as you work" rule gains the exception for a requested release. An existing install
  copies these rules by hand — see INSTALL.md.
- Nine skill descriptions are rewritten to name the tasks and artifacts that trigger them, and
  the README skill table follows the current descriptions.

### Removed

- `root-cause-before-fix`: in a comparison of replies with and without the skill, ten past failures
  with three runs each, the differences were small enough to be chance: 3.8 against 3.6 causes found
  of 4.8, usefulness 7.8 against 7.5 of 10. The always-on rule "Understand a failure before fixing
  it" was loaded on both sides. It stays and no longer names the skill. It takes over three
  parts: state what happened from the records, call a quick repair a repair and not the fix, and
  correct a mere slip without an analysis.
- `decision-memory`: Claude Code's built-in memory defines the note store.
- `spec-driven-development`: the superpowers and extended-superpowers plugins define the design
  chain. Its spec-reconciliation rule moved to `docs-as-deliverable`.
- Pinned consumption: `tools/consume/` (materialize, bump, boot check, provisioner and their
  tests), the overlap guard `tools/claude/overlap-check.sh`, and the checks that gated them. The
  owner retired the requirement that every update be a reviewed pin; the plugin from the catalog
  `pedro-angel/claude-plugins` is the only supported way to consume the skills. A machine
  provisioned the old way: remove the symlink in `~/.claude/skills/`, the consumer store
  `~/.methodology-consumer/` and its `SessionStart` entries in `~/.claude/settings.json`, then
  install the plugin as INSTALL.md describes.

## [v0.3.1] — 2026-08-30

### Removed

- The reply judge (`tools/claude/reply-judge.sh`, `tools/claude/reply-rubric.txt`) and its
  INSTALL.md step. It graded each finished reply with a headless model call and bounced violations
  back once, so the consumer read every corrected reply twice, paid one extra model call per
  substantial reply, and gained no learning across sessions — the rules it enforced are already in
  the always-on context. Consumers that installed it by hand: remove the `Stop` entry pointing at
  `~/.methodology-consumer/reply-judge.sh` from `~/.claude/settings.json` and delete the two files.

## [v0.3.0] — 2026-08-25

### Added

- `seams-over-speculation` skill and its always-on line ("Design for tomorrow, build for today").

## [v0.2.0]

### Added

- The pack as first consumed by a pinned tag: 18 skills, always-on rules, pinned consumption
  tooling, machine guards.

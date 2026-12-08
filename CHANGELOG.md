# Changelog

All notable changes to the pack. Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/);
up to v0.3.1 versions are git tags; after it the plugin declares no version and each commit on
`main` is one.

## [Unreleased]

### Changed

- The plugin and the repository are renamed from `claude-agent-methodology` to
  `engineering-discipline`. Claude Code reserves plugin names that start with `claude-`, so the
  old name failed catalog validation. GitHub redirects the old repository address. The catalog
  `pedro-angel/claude-plugins` carries a `renames` entry, so plugin installs migrate on update.

### Removed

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

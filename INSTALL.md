# INSTALL

The skills are installed as a Claude Code plugin from the catalog `pedro-angel/claude-plugins`.
There is no other supported way to consume them.

## Step 1 — install the plugin

```sh
claude plugin marketplace add pedro-angel/claude-plugins
claude plugin install engineering-discipline@pedro-angel
```

On a machine where the catalog is already registered, replace the first command with
`claude plugin marketplace update pedro-angel`.

## Step 2 — always-on rules

The rules that bind every turn, `rules/always-on.md`, load with the plugin: a `SessionStart` hook
prints them into the context at startup, after `/clear` and after compaction. They reach every host
where the plugin is enabled and hooks run (Claude Code in a terminal or IDE, cloud sessions,
Cowork). claude.ai chat runs no plugin hooks, so it gets the skills without these rules.

A machine that appended the rules to `~/.claude/CLAUDE.md` before the hook existed now loads them
twice. Remove that section, from its heading `# Global rules — every session, every project` to
the end of the appended block, and keep your own additions.

## Step 3 — verify

```sh
claude plugin list | grep -A3 engineering-discipline      # Status: enabled
claude -p "Do not use tools. Does your context contain a section titled 'Reader-first communication'? Answer INHERITED or NOT PRESENT."
```

The skills appear in a session as `engineering-discipline:<skill>`.

## Updating

The plugin declares no version, so every commit on `main` is a new version:

```sh
claude plugin marketplace update pedro-angel
claude plugin update engineering-discipline@pedro-angel
```

To update without running these commands, turn on auto-update for the marketplace in `/plugin` >
Marketplaces.

The always-on rules update with the plugin.

## Uninstalling

```sh
claude plugin uninstall engineering-discipline@pedro-angel
```

The always-on rules go with it.

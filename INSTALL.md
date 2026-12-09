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

The rules that bind every turn live in user memory, not in a skill. This block appends them once
and is safe to re-run:

```sh
RULES=$(ls -t "$HOME"/.claude/plugins/cache/pedro-angel/engineering-discipline/*/rules/always-on.md | head -1)
grep -q 'Reader-first communication' "$HOME/.claude/CLAUDE.md" 2>/dev/null \
  || cat "$RULES" >> "$HOME/.claude/CLAUDE.md"
```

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

Step 2 appends the always-on rules once and does not update them. When CHANGELOG.md reports a
change to `rules/always-on.md`, update the section in `~/.claude/CLAUDE.md` by hand and keep your own additions. This shows the
difference from the section's heading to the end of the file:

```sh
RULES=$(ls -t "$HOME"/.claude/plugins/cache/pedro-angel/engineering-discipline/*/rules/always-on.md | head -1)
sed -n '/^# Global rules — every session, every project/,$p' "$HOME/.claude/CLAUDE.md" | diff "$RULES" -
```

## Uninstalling

```sh
claude plugin uninstall engineering-discipline@pedro-angel
```

Then remove the every-turn section from `~/.claude/CLAUDE.md` if you no longer want the rules.

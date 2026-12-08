# Conformance checks

Reference for [dev-environment-facade](../SKILL.md): what a machine checks for the facade and the vocabulary, and how the checker is distributed. Rule numbers refer to that file.

What a machine can check: bare `make` exits 0 and its (ANSI-stripped) output
lists every target, diffed against an enumerated list; a `grep -F` loop over
the mirrored command strings passes against both the Makefile and the gate
script; a grep proves no recipe or gate line writes the env files (the
provisioning script is the only writer); the certifying gate's suite runs
assert `passed ≥ 1` and `skipped = 0` in their logs; and the broken-state
path is provoked in acceptance — env file present but keyless must yield a
hard failure, file absent must yield the skip. For the vocabulary, the
machine checks names and composition — whether two repos' same-named
targets keep the same *promise* is review's job, which the checker does
not attempt. The canonical list is the `vocabulary.txt` that
ships inside the conformance hook (tiers universal/family/prefix/banned,
plus per-name capability and role columns); checkers consume that file,
never a hand-copied list. Name checks run against the Makefile's real target
namespace (`make -qp`'s database — parse the output and ignore the exit
status, nonzero by design under a phony default goal), not the help text
— an unannotated compatibility alias hides from help but not from the
database — matched anchored on exact names: every universal name
present *and expanding to at least one command* (a `.PHONY` name whose
rule was deleted passes on nothing, which rule 5 forbids), no banned name
present, `test-integration` never satisfying a check for `test`, and for every target under a manifest `prefix` row the
bare remainder (`python-matrix` from `test-python-matrix`) derived and
asserted absent — that derivation is all a checker does with prefix
rows; rebinding judgments stay with review. The help check stays for
legibility (rule 1: every target listed and annotated). Family
names are required exactly when their capability marker fires, unless
the manifest role says `optional` or `mutating` (then allowed, never
required); the manifest's tokens mean: stack = a compose file or a
committed stack-managing script (a non-compose stack a checker cannot
detect falls to review); suite = the tier's suite registered in the
repo's test config (a directory or marker); ship = a packaging manifest
declaring a shippable artifact (a pyproject `[project]` table, a
package.json, a Dockerfile); analyzers = static-analyzer config outside
the hook config (when `hooks` certifies the full set, `lint` may be
absent); autofix = any analyzer or hook config that offers auto-fixes;
deps = a dependency manifest; source = first-party code; hookcfg = a
hook-manager config; docs = a docs build config; env = `setup` creates
a toolchain directory (a venv or equivalent). `check`'s floor
derives from the manifest's `floor` role: for each such name whose
capability fires, every command `make -n <name>` prints must appear in
`make -n check`'s output — both sides expanded, so leaf recipes may use
make variables, *except* the strings rule 2 mirrors into a certifying
gate: those stay literal, because that mirror is byte-level and greps
the *leaf* recipes, where each command string lives once. A repo
has adopted the vocabulary when the conformance check passes in its
own CI. The checker is distributed as a **pinned pre-commit hook** —
`vocabulary-conformance` from the git-controls-starter repo — and the manifest
travels inside it, so a consuming repo adds a `rev`, never a copy:

```yaml
  - repo: https://github.com/pedro-angel/git-controls-starter
    rev: v1.6.1            # bump via autoupdate: a reviewable diff, not silent drift
    hooks: [{id: vocabulary-conformance}]
```

Vendoring it is the anti-pattern, not the instruction: a copy freezes its
parser off the sync path, and the pinned `rev` is what makes a gate change
arrive as a reviewable bump with provenance. The checker matches names
literally, reads the real target database, and fails closed — a malformed
manifest row is a hard error, never a silent skip. It normalizes its
input and hard-fails on unknown tiers, roles, and capability tokens.
Its limits are deliberate and stated: GNU make with the Makefile at the
repo root; no target the checker expands may invoke make or carry `+`
recipes (`$(MAKE)` and `+` lines execute under `-n`; a literal make
defeats the filter for make's directory messages — the guard covers every expanded target and
one level into `check`, deeper recursion is the adopter's to prevent,
and `-qp` already runs `$(shell)` at parse time); and rule 2's
facade↔gate mirror loop is not its job — that stays a per-repo
acceptance check. Capability detection is heuristic and deliberately
incomplete: a stack the checker cannot see — no compose file, no compose
template, no stack script — still falls to review rather than being
declared absent.

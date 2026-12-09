# Target vocabulary

Reference for [dev-environment-facade](../SKILL.md), rule 7. Rule numbers refer to that file.

Promises are minimums — a repo may hold its target to more (a coverage
floor on `test`, a linkcheck inside `docs`), never to less: a pass must
never mean less than the name promises. Three tiers, by how strongly a
name is standardized (machine-readable list: the `vocabulary.txt` that
travels with the conformance hook — see [conformance.md](conformance.md)):

1. **Universal — every facade, identical promise.** `help` (default goal;
   lists every target), `setup` (bare clone → working toolchain:
   dependencies plus hooks; the stack is `stack-start`'s job), `test` (the
   unit suite: fast, no external dependencies; unit's target *is* `test` —
   there is no `test-unit`, and `test` never runs other tiers), `check`
   (the local PR gate — its floor below), `clean` (generated caches and
   artifacts only), `dod` (the Definition-of-Done gate, GO/NO-GO; a repo
   with no gate yet fails here with instructions — a stub that exits 0 is the
   failure rule 5 forbids; the same ruling covers a `test` with
   no unit suite behind it). "Every" is scoped: every repo that
   ships this facade — a repo with no dev workflow gets no facade, not a
   facade of stubs.
2. **Family verbs — none present without its capability; required
   exactly when it fires unless the manifest role says `optional` or
   `mutating` (see [conformance.md](conformance.md)); absence always beats rebinding.** Local stack:
   `stack-start` / `stack-stop` (non-destructive; data survives) /
   `stack-status` / `stack-destroy` (destructive — rule 6's help-line
   warning applies). Test tiers: `test-<tier>`, an open family
   (`test-integration`, `test-contract`, `test-e2e`, `test-benchmark`, a
   project's `test-python-matrix`) — the prefix is reserved for
   test-running targets, a tier target provisions the stack state it
   needs through the stack verbs, and a bare tier name (`e2e`,
   `contract`, `benchmark`) is never a target. Ship: `build` produces
   *and validates* everything the repo ships — wheel plus twine check,
   image plus smoke test; finer-grained targets join the prefix
   (`build-wheel`, `build-image`) with `build` composing them, and
   multi-step recipes delegate to a script per rule 1. Quality leaves,
   each with its own promise: `lint` (the repo's static analyzers in one
   shot — style, types, architecture contracts; security stays out, and
   analyzers `hooks` already certifies need not re-run: jointly the two
   leaves cover the set),
   `fix` (apply every auto-fix the analyzers or the hook manager offer;
   mutates the tree; never part of `check`), `audit` (dependency vulnerability scan), `sast` (static
   security scan of first-party code), `hooks` (run every configured
   commit hook against all files — named for the capability, not for
   whichever hook manager currently provides it). Docs: `docs` (strict
   build; warnings fail), `docs-serve` (live reload). `clean-all`:
   `clean` plus the toolchain `setup` created (the venv or equivalent) —
   never `.git/hooks`, which may hold user-authored hooks, and never the
   stack or its volumes (that is `stack-destroy`) — destructive, so rule
   6's help-line warning applies to it too.
3. **Project-specific — free naming, two constraints.** Never bind a
   universal or family name — or a reserved prefix (`test-`, `stack-`,
   `build-`; the manifest's `prefix` tier) — to different semantics, and
   no alias targets: a promise answers to one name.
   Extensions may join a family prefix as tier-3 names (`stack-seed`,
   `stack-env`); a concept a second repo needs gets promoted to family
   tier in git-controls-starter's `vocabulary.txt` and in this file, not standardized ad hoc between
   repos.

**`check`'s floor.** `check` runs, at minimum, every *read-only* quality
leaf whose capability fires — `lint`, `audit`, `sast`, `hooks`, never the
mutating `fix` — plus the unit suite and, where docs exist, the strict
docs build. The floor keys to capability markers, not to the target list:
deleting the `audit` target does not shrink the floor, only losing the
capability does. It is deliberately *not* defined as "everything my CI
runs": a repo whose CI skips security scans would then compliantly skip
them too, and the sibling divergence this vocabulary exists to prevent
would survive full compliance. CI may gate more than `check`, never less
— though comparing CI against the floor is review's job, alongside
promise-sameness. Compose `check` from the leaf targets — the command
strings then live once, in the leaf recipes, which is also where rule 2's
gate mirror greps them.

Verb overlap with a backend is not the defect; a borrowed word that warns
of less than the target destroys is. `stack-stop` coincides with
compose's `stop` exactly; `stack-start` promises *more* than compose's
`start` (which only restarts, never creates) — excess in the
non-destructive direction, which is safe. Compose's own `down`, though,
leaves volumes intact, so a volume-deleting `stack-down` destroys what
its borrowed word promises to spare; that pair is why the stack family
says `destroy`, which needs no glossary. Borrow a backend's word only
when the target delivers at least what the word means at home *and*
destroys nothing the word's home meaning leaves intact.

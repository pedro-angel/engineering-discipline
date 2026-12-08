---
name: hexagonal-with-enforced-contracts
description: Use when adding code that calls an LLM API, a database or ORM, a cloud SDK, or a third-party HTTP API; when starting or restructuring a service that does; when replacing an in-memory or stub data layer with a real one; or when an SDK import is about to enter business logic.
---

# Hexagonal Boundaries Enforced by an Import Checker

Business logic lives in a core that imports no framework or SDK. Every external system is reached through a port. An automated import checker fails the build when an inner layer imports an outer one; reviewer attention is not the mechanism.

## When to use

- An application integrates externals that may change: LLM providers, databases, cloud SDKs, queues, third-party HTTP APIs.
- An existing codebase is being restructured so those choices become swappable and testable.

Not for a script or a one-file tool with no domain logic to protect.

## Red flags

- "I will import the SDK here in the logic; it is one call."
- "The SDK import is lazy, inside the default factory, so the core stays clean."
- "We will all remember to keep the cloud client out of the core."
- "I will inject it as `Any` for now and type it later."
- "The real cloud adapter comes first; the local stub can wait."
- "The config module can import from the adapter; it is only a helper."

## The rule

1. **Name and order the layers:** driving (CLI, HTTP, jobs) → adapters → application (use cases) → domain (pure logic and models). Dependencies point inward. The domain imports nothing but itself and the standard library.
2. **Every external collaborator is a port** — an interface or Protocol for storage, LLM, retrieval, clock, mailer. The application depends on the port's signature. The default adapter does not live in the core module: no SDK import in a use-case file, including a lazy import inside a default factory. When asked to put a feature next to core code, put the use case there and the SDK call in an adapter module that the caller injects or a factory selects.
3. **An untyped seam is a defect.** A collaborator injected as `Any`, `object`, or `interface{}` hides a dependency on the implementation. Give it a port type and pin each adapter with a conformance test: instantiate the adapter and assert it satisfies the port.
4. **Machine-checked contracts encode the boundary.** Configure an import checker (Python: import-linter; Java: ArchUnit; TypeScript: dependency-cruiser or eslint-plugin-boundaries; Go: go-arch-lint) with a layers contract and a forbidden-imports contract naming every external library banned from the domain — the agent framework, the HTTP client, and also the validation and serialization libraries. The change that introduces the first port adds the import contract when the import checker is already installed in the repository. Nothing is installed unless the human requested or approved it; otherwise the hand-off names the missing checker and contract.
5. **Cross-cutting modules get edge contracts.** Config and telemetry are imported everywhere; forbid them from importing driving, adapters, and application.
6. **The check runs in the standard gate** — the one command every developer and CI run (`make check`, a pre-merge job) — beside lint and tests.
7. **Develop against a local twin behind the production port** — a local model server, an in-memory store, a fake API — selected by an environment-driven factory, so moving to production is a config change.

## Enforcement

The import contract runs in CI and fails closed: a missing, empty, or skipped contract is a failure. The same pattern applies to non-code artifacts — required frontmatter, an index that lists exactly the files on disk, links that resolve — checked by commit hooks. This repository's `scripts/checks/` is a working example.

## Related

- [configuration-single-source-of-truth](../configuration-single-source-of-truth/SKILL.md)
- [additive-default-off-feature-flags](../additive-default-off-feature-flags/SKILL.md)
- [seams-over-speculation](../seams-over-speculation/SKILL.md)
- [structural-security-boundary](../structural-security-boundary/SKILL.md)

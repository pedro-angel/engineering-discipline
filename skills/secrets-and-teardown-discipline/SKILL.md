---
name: secrets-and-teardown-discipline
description: Use when a request contains or asks to store an API key, token, password, or connection string (in code, config, .env, or infrastructure-as-code), when writing infrastructure-as-code that grants roles or creates secrets, when standing up temporary cloud resources, or when provisioning in a project or account someone else owns.
---

# Secrets, Least Privilege, Teardown, and Scope Ownership

Secrets and identifying details cannot enter a commit by construction. Each grant is the narrowest that works. Ephemeral infrastructure is torn down and verified at zero. Provisioning stays inside the lifecycle you own.

## When to use

- Credentials, API keys, tokens, connection strings, `.env` files.
- Identifying details of private infrastructure: hostnames, usernames, home paths, internal domains, private IPs. They unlock nothing and still aid reconnaissance.
- Infrastructure-as-code, especially grants and secret containers.
- Ephemeral environments for a demo, test, or review.
- Resources created inside a project, account, or namespace someone else owns.

## Red flags

- "I will paste the real value for now and rotate it later."
- "The reviewer will notice a secret in the diff."
- "Project-wide access is simpler than scoping to one resource."
- "`destroy` ran without errors, so everything is gone."
- "I am already in here, so I will manage the whole project lifecycle."
- "It is only a quick test environment."

## The rule

1. **Ignore secrets by pattern; allow only the template.** `.env`, `.env.*`, `*.tfvars`, `*.tfstate*` are ignored by glob, and `!.env.example` is re-allowed. Identifying details get a pre-commit check that derives the authoring machine's identity at runtime and reads a per-user deny registry stored outside any repo, because the list of private names is itself private.
2. **Provision the container; inject the value out of band.** Infrastructure code creates the secret container with a placeholder. The real value enters through a CLI write (`gcloud secrets versions add`, `aws secretsmanager put-secret-value`), a CI secret store, or a console step. It never appears in code or in state.
3. **Grant per resource.** Secret access to that secret, storage access to that bucket — not the project or account: no broad `Editor`, no project-wide `secretAccessor`; in AWS, a policy scoped to one resource ARN; in Azure, a role assignment scoped to one resource. Optional grants exist only when their feature flag is on. Build and runtime use separate identities.
4. **Deploy private by default:** internal ingress, no public-invoker binding.
5. **One-command teardown, then verify zero, scoped to this cycle.** On resources this cycle's code created, set the flags that let destroy complete (`force_destroy`, `deletion_protection = false`); never change them on a resource you only touched. After destroy, verify independently: the state list is empty (`terraform state list`) AND a provider-side query shows no survivors (`gcloud asset search-all-resources`, `aws resourcegroupstaggingapi get-resources`, or a cost report). For a throwaway project you created, delete the project afterward to remove untracked residue.
6. **Own only your scope.** Inside an externally owned project, declare no project or account resource that your code could later destroy, and state the boundary in the docs. On any doubt about ownership, this rule overrides rule 5.

## Enforcement

- At commit time, fail-closed: gitignore globs, `detect-private-key`, and `check-no-tracked-secrets` and `check-no-private-identifiers` from [git-controls-starter](https://github.com/pedro-angel/git-controls-starter).
- Infrastructure code linted for resource-scoped grants; no broad roles.
- A verify-zero script — state list empty AND provider-side query empty — that fails on any survivor.

## Related

- [reversible-by-default-confirm-consequential](../reversible-by-default-confirm-consequential/SKILL.md)
- [configuration-single-source-of-truth](../configuration-single-source-of-truth/SKILL.md)
- [battle-testing-on-real-infra](../battle-testing-on-real-infra/SKILL.md)
- [structural-security-boundary](../structural-security-boundary/SKILL.md)

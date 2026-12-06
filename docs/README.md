# Git template documentation

Start with the [new repository checklist](../README.md#new-repository-checklist).
This guide covers the stock Git foundation. If you replace a tool, workflow,
or branch policy in a derived repository, update the relevant guide along
with the change.

| Guide | What it covers |
| --- | --- |
| [Development setup and checks](development.md) | Requirements, choosing the Git format, hooks, Make targets, CI, and troubleshooting. |
| [Branch reconciliation](branch-reconciliation.md) | Initialize newly generated branches, understand what can change on the remote, and recover from a failed setup. |
| [Branch policies](branch-policies.md) | The roles of `develop` and `main`, required checks, merge settings, and ruleset operations. |
| [Integration, acceptance, and release](integration-release.md) | What ships today, how to keep developing, and what each release phase must prove. |
| [Security and dependency baseline](security-baseline.md) | Secrets, Actions dependency locking, dependency review, and project-specific security checks. |

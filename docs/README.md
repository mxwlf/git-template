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

## Agent skills

In a client that supports repository skills, open the checkout and try one of
these prompts. You can also follow the linked instructions by hand.

| Skill | Example prompt |
| --- | --- |
| [Setup and recovery](../.agents/skills/git-template-setup/SKILL.md) | `$git-template-setup Diagnose why make init stopped, without changing origin.` |
| [Policy and checks](../.agents/skills/git-template-audit/SKILL.md) | `$git-template-audit Check the rulesets and scans, then explain what blocks PR #12.` |
| [Sync changes](../.agents/skills/git-template-sync/SKILL.md) | `$git-template-sync Compare the latest setup changes with our SHA-1 checkout and list what is missing.` |

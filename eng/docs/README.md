# Git template documentation

Start with the [new repository checklist](#new-repository-checklist).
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

## New repository checklist

- [ ] Install [the prerequisites](development.md#requirements). If you want
  SHA-256, choose it explicitly in GitHub's web form and verify the format after
  cloning with `git rev-parse --show-object-format`.
- [ ] Leave **Include all branches** unchecked when creating the repository.
  Clone it and run `make setup` before adding commits. Setup creates
  `main` from the initial `develop` commit.
  For GitHub setup, configure [Git push access and an authenticated GitHub CLI
  with repository admin access](branch-reconciliation.md#github-authentication).
  Verify that `main` and `develop` share history, set `develop` as the default,
  and enable merge commits. [Setup and branch recovery](branch-reconciliation.md)
- [ ] Configure the CI provider and security prerequisites. Confirm that the
  shipped checks report on a pull request to each protected branch, and verify
  the live policy with `make rulesets-diff`. [Branch policies](branch-policies.md)
  and [security setup](security-baseline.md)
- [ ] Replace the [starter README](../../README.md) with project information.
  Review [the license](../../LICENSE) and add setup, build, and test commands
  to the [project documentation](../../docs/README.md). Add those checks to the [Make entry points](development.md#extend-the-checks).
- [ ] Decide whether the project ships an artifact. If it does, record the
  versioning, candidate, security evidence, and promotion work still needed.
  Keep release and publishing triggers disabled until the required stages work.
  [Develop while release is disabled](integration-release.md#develop-while-release-is-disabled)

## Agent skills

In a client that supports repository skills, open the checkout and try one of
these prompts. You can also follow the linked instructions by hand.

| Skill | Example prompt |
| --- | --- |
| [Setup and recovery](../../.agents/skills/git-template-setup/SKILL.md) | `$git-template-setup Diagnose why make init stopped, without changing origin.` |
| [Policy and checks](../../.agents/skills/git-template-audit/SKILL.md) | `$git-template-audit Check the rulesets and scans, then explain what blocks PR #12.` |
| [Sync changes](../../.agents/skills/git-template-sync/SKILL.md) | `$git-template-sync Compare the latest setup changes with our SHA-1 checkout and list what is missing.` |

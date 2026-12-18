# Branch policies

## How changes move

Branch from `develop` and open a pull request back to `develop`. Merge only
after review and the required checks pass. The resulting push starts acceptance
on the integrated commit. Reserve `main` for recording the source of a
successfully promoted release. Until a project implements promotion, keep
integrating changes on `develop` and leave `main` at its initialized commit.
See [integration and release](integration-release.md) for the handoff.

| Policy | `develop` | `main` |
| --- | --- | --- |
| Role | Integration and default branch | Record the promoted source commit |
| Definition | [`develop-protection.json`](../../.github/rulesets/develop-protection.json) | [`main-protection.json`](../../.github/rulesets/main-protection.json) |
| Required checks | `ci`, `actions-lock`, `gitleaks` | `ci`, `actions-lock`, `gitleaks` |
| Pull request requirements | One approving review, resolved conversations, a branch up to date with its base, and the merge commit method. New pushes can dismiss stale approvals. | Same |
| Other protections | Branch deletion and force pushes blocked | Branch creation, deletion, and force pushes blocked. Commits must have verified signatures. |

The expected status source is GitHub Actions for all three required checks.
The policies also enable GitHub's extra approval for unattributed changes.
Repository administrators have a pull request bypass in both shipped rulesets.
That permission can bypass more than review, including failing checks. Use it
only with explicit approval and evidence appropriate to the change. The
shipped policy has no release automation bypass. Give a trusted promotion
identity only the access it needs after the release gates are implemented.

## Initialize the policy

1. Make sure the initial branches exist and share history. On a fresh
   GitHub.com repository, [`make setup`](branch-reconciliation.md) reconciles
   them before applying the committed rulesets with admin access. If you need
   to inspect or customize protection first, use `make setup-local` and
   `make reconcile-branches`, then apply it explicitly.
2. In **Settings → General**, choose `develop` as the default branch and
   enable **Allow merge commits**. This repository setting is separate from
   the rulesets. `make rulesets-apply` does not enable it. For example:

   ```sh
   gh api --method PATCH repos/OWNER/REPO -F allow_merge_commit=true
   ```

3. Enable Actions, configure the [security prerequisites](security-baseline.md),
   and open a small PR to each protected branch to check that all three jobs
   report. The test PR into `main` can be closed after verification. For a
   private repository, confirm that the hosting plan supports rulesets.
4. Run `make rulesets-diff` to confirm the live definitions and automatic
   branch deletion match the committed policy. If migrating from another
   provider, configure corresponding policies there.

## Manage rulesets

Run these from the repository root with an authenticated GitHub CLI account
that can inspect and manage protection on the target repository.

| Command | Effect |
| --- | --- |
| `make rulesets-apply` | Create or update the rulesets by name and enable deletion of eligible merged head branches. |
| `make rulesets-diff` | Compare live policy with the committed definitions and report drift, including disabled automatic deletion. |
| `make rulesets-export` | Write the live definitions into the local ruleset directory. Review the resulting Git diff before committing. |

Set `REPO=OWNER/REPO` to explicitly pick a repository for the manual targets.
Confirm the destination before running a write. Set `RULESET=main-protection`
or `RULESET=develop-protection` to limit apply or diff to one definition. A
limited run leaves the repository-wide branch deletion setting alone. Export
writes definitions for all live rulesets and does not export that setting.

A hosted repository assigns its own ruleset IDs. The script
[reconciles by name](../scripts/github-rulesets.sh), so a file rename alone does
not change the ruleset and a change to its `name` creates a new one. Apply only
creates or updates the names in the committed files. Any live ruleset that is
no longer wanted must be retired separately after reviewing its coverage.
Other rulesets can still apply even when the committed definitions are in sync.

The GitHub Actions app ID and the repository admin role in the shipped JSON
are portable across GitHub.com repositories. Team, user, and app installation
identities can be specific to an account. Look them up for the destination
before adding a bypass. Keep explanations here. JSON has no portable comments
and the exporter can replace the entire file. The exporter normalizes JSON,
so configure project formatters to preserve that output for ruleset files.
The ruleset commands are kept
outside `make ci` because policy writes need higher privileges.

When auto-deletion is enabled, GitHub can delete a same-repository PR's head
branch once merged, unless protection prevents it. For forks, the head
repository's setting and the merger's permissions apply. Check the base of
any follow-up PR and change it if it still points to the merged branch.
[GitHub's branch deletion rules](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-the-automatic-deletion-of-branches)

## Unblock a pull request

| Blocker | Recovery |
| --- | --- |
| A required check never appears or stays pending | Check that Actions is enabled, the trigger covers the PR's target branch, filters let the workflow run, and the job name and check source match the ruleset. Use a test PR before making a new job required. |
| A job shows as skipped | Inspect the workflow condition. A skipped job may satisfy a status rule without running the check, while a skipped workflow can leave the requirement pending. Make required jobs run on the protected PR before relying on them. |
| The PR is behind or its approval is stale | Update the PR with its base, rerun the relevant checks, and get a fresh approval. Resolve review conversations before merging. |
| GitHub refuses the merge method | Enable merge commits at repository level. The ruleset permits that method only. |
| `main` rejects the update | Verify the PR route and commit signatures. If this is release work, follow the [promotion and recording contract](integration-release.md#phase-inputs-outputs-and-gates) before updating `main`. |
| A downstream tool or release phase is missing | Keep the shipped checks active and use the development targets. Keep publishing disabled while implementing the [missing release phases](integration-release.md#develop-while-release-is-disabled). |

See GitHub's [required check troubleshooting](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/troubleshooting-required-status-checks)
for platform-specific reporting and merge queue triggers.

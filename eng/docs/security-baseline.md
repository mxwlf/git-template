# Security and dependency baseline

## What runs today

| Check | Where it runs | What it covers |
| --- | --- | --- |
| Local private-key and Gitleaks hooks | Commit hooks and `make ci` | Secrets in files being checked. This does not replace the hosted scan or a response to an exposed credential. |
| `actions-lock` | PRs to `develop` or `main`, and on a schedule | Verifies the workflow dependency lock. Required on both branches. |
| `gitleaks` | PRs to `develop` or `main`, pushes to `develop`, and on a schedule | Runs the Gitleaks action with a full-history checkout. Required on both branches. |
| `dependency-review` | Public PRs. Private PRs only after opt-in. | Fails for newly introduced high and critical findings reported by dependency review. The shipped rulesets do not require it. |
| Dependabot | Weekly version updates on the default branch | Updates GitHub Actions references. The version update configuration groups minor and patch changes. |

The hosted jobs are defined in [`actions-lock.yml`](../../.github/workflows/actions-lock.yml)
and [`security.yml`](../../.github/workflows/security.yml). The portable
`make ci` suite does not run those separate GitHub jobs. It validates the
exception file even when hosted dependency review is unavailable.

## Configure a derived repository

- Enable Actions and confirm the required jobs actually run. The wrappers use
  read-only repository permissions. Keep promotion credentials and write
  permissions in trusted jobs with an explicit publishing or deployment trigger.
- For an organization-owned repository, the shipped Gitleaks action requires
  a license. Put it in a repository or organization secret and pass
  `GITLEAKS_LICENSE: ${{ secrets.GITLEAKS_LICENSE }}` in the action step's
  environment. Verify that the required scan works for the PR types you
  accept, including forks when applicable. If the chosen setup cannot scan a
  type of PR, configure a real alternative before imposing the gate.
  [Gitleaks action requirements](https://github.com/gitleaks/gitleaks-action#environment-variables)
- Enable the GitHub dependency graph as required by dependency review. On
  private repositories, confirm the feature is available to your plan and
  set the repository Actions variable `ENABLE_DEPENDENCY_REVIEW` to `true`
  to opt in. Leave the job out of required contexts until its trigger,
  permissions, and results are verified for every protected PR.
- Add ecosystem-specific dependency updates, vulnerability scanning, and
  code scanning when the project has the corresponding inputs. Scan the
  resolved dependencies appropriate to the deliverable, including on a
  schedule if you need to catch advisories published after a merge.
  Dependency review by itself does not scan the entire resolved inventory
  for existing vulnerabilities.

If Gitleaks detects a real secret, investigate and revoke or rotate the
credential. Removing it from a later commit does not make it safe. Use the
verified release gates in [the release guide](integration-release.md) for
artifact scanning, signing, and evidence storage.

## GitHub-native scanning

After applying rulesets to a GitHub.com remote, `make setup` and `make init`
try to enable GitHub secret scanning alerts and CodeQL default setup. GitHub
evaluates each scan separately. Public repositories can use both. A private
or internal repository needs the relevant product already enabled for that
repository. Setup checks for Secret Protection or legacy Advanced Security
before enabling private secret scanning and asks the CodeQL API whether
default setup is available. It never enables a paid security product.

CodeQL setup needs GitHub Actions enabled and enough token access to read
existing code scanning analyses. Setup preserves configured CodeQL default
setup, existing analyses, and CodeQL or `SARIF` upload workflows it finds in
the checked-out commit. Check the validation run in **Actions** and confirm
both settings under **Settings → Advanced Security**. GitHub can accept a
CodeQL setup request before validating the configuration.

Unavailable scans or policy restrictions do not block setup. Gitleaks
continues to provide the shared PR check. Run `make setup-local` for just the
checkout or apply rulesets directly with `make rulesets-apply` to manage
branch rules separately from native scanning.

[CodeQL default setup](https://docs.github.com/en/code-security/how-tos/find-and-fix-code-vulnerabilities/configure-code-scanning/configure-code-scanning)
and [GitHub secret scanning eligibility](https://docs.github.com/en/code-security/how-tos/secure-your-secrets/detect-secret-leaks/enable-secret-scanning)

## Update the workflow lock

Workflow dependencies are recorded in
[`.github/workflows/actions.lock`](../../.github/workflows/actions.lock).
Install the same extension version used by
[the verifier workflow](../../.github/workflows/actions-lock.yml), then regenerate
and verify the lock after changing an Actions reference:

```sh
gh extension install github/gh-actions-lock --pin v0.4.1
gh actions-lock --no-interactive
gh actions-lock --verify --no-interactive
```

Commit the lock with the workflow change. Use `gh actions-lock --verify-local`
to check local coverage without resolving upstream references. Check what the
lock supports before relying on it. For reusable workflow calls outside that
coverage, use an immutable commit pin. Review both the source reference and
the resolved commit when dependencies change.

## Review dependency exceptions

[`.github/security-exceptions.json`](../../.github/security-exceptions.json)
starts empty. Each reviewed exception has a GHSA `id`, a nonempty `reason`,
and an `expires` date in `YYYY-MM-DD` format. The validator rejects invalid,
duplicate, or expired entries. Expiry uses UTC and the entry stays valid
through its stated date. Use the narrowest practical exception, give it a
reviewable reason and deadline, and remove it once the finding is fixed.
An exception applies to the advisory in dependency review and does not
configure any other scanner.

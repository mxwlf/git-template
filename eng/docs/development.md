# Development setup and checks

## Requirements

- Git, GNU Make, and a shell with Bash available for the hooks. On Windows, use
  Git Bash or WSL and install the tools in the environment where you run Make.
- Python 3.10 or later with `venv` and pip. Setup uses `python3` by default.
  Run `make check-python` to validate it or use `make setup-local PYTHON=python3.12`.
- Network access to the Git host, PyPI, the GitHub hook repositories, and the
  Node.js, npm, and Go distribution and package services or approved mirrors.
  The hook installer provisions Node.js and Go as needed.
- For GitHub.com setup, configure Git credentials with fetch and push access.
  Install and authenticate `gh` with repository admin access to apply
  rulesets. [GitHub authentication](branch-reconciliation.md#github-authentication)

GitHub's [SHA-256 repository support](https://docs.github.com/en/repositories/creating-and-managing-repositories/about-repositories#about-sha-256-repositories)
is in public preview. When creating a repository from this template on GitHub,
choose **SHA-256** explicitly in the web form if you want that format.
Use Git 2.30 or later for SHA-256 and Git 2.41 or later to clone an empty
SHA-256 repository. The template's files also work in SHA-1 repositories.
Verify the selected format after cloning:

```sh
git rev-parse --show-object-format
```

## Choose the setup target

| Situation | Command | Effect |
| --- | --- | --- |
| First setup of a new GitHub.com repository | `make setup` | Install local tools, reconcile `main` and `develop`, then apply GitHub rulesets and configure eligible native scans when authenticated as an admin. |
| Existing clone, additional linked checkout, or local hook repair | `make setup-local` | Install local tools and activate hooks without configuring the project's remote repository. Installing dependencies may still use the network. |
| Alias for setup | `make init` | Run `make setup` with the same behavior. |
| First setup with a non-GitHub remote | `make setup-local`, then `make reconcile-branches` | Install local tools and explicitly reconcile branches on `origin`. |
| Inspect or retry only branch initialization | `make reconcile-branches` | Fetch and reconcile `origin` using the [branch safeguards](branch-reconciliation.md). |

With no supported GitHub.com `origin`, `make setup` stops after local
configuration. With a supported origin, it can create or update remote
branches and overwrite live rulesets with matching names. Use the local target
if you are only preparing a checkout or if you need to inspect policies before
applying them. A failed reconciliation stops setup before ruleset writes.
Missing authentication or admin rights skips the ruleset step and prints a
message. An API failure while applying rulesets fails the command. After
applying rulesets, setup attempts to enable
[eligible GitHub-native scans](security-baseline.md#github-native-scanning).

## What local setup installs

1. `make venv` creates `.venv/` and installs pinned `pre-commit` from
   [`eng/requirements-dev.txt`](../requirements-dev.txt).
2. Setup installs the hook environments declared in
   [`.pre-commit-config.yaml`](../../.pre-commit-config.yaml). The hook tool
   caches them separately from `.venv/`. Set `PRE_COMMIT_HOME` to use a
   different cache directory.
3. After installation succeeds, setup includes the committed
   [`.gitconfig`](../../.gitconfig) in local Git configuration. That file points
   Git at [`.githooks/`](../../.githooks). The scripts use the checkout's
   virtual environment directly, so the shell does not need to activate it.

The pre-commit hooks check file hygiene, YAML, large files, filename
compatibility, merge markers, Markdown spelling, and secrets. The
commit-message hook validates Conventional Commits with Commitizen. For
example, `feat: add export command` and `fix(api): handle empty response`.
The configuration also checks dependency declarations shared between the
hook environments. See the [security baseline](security-baseline.md) for the
difference between local secret checks and the hosted scan.

Review [`.gitattributes`](../../.gitattributes) and [`.gitignore`](../../.gitignore)
once the project has a toolchain. Attributes control text normalization,
line endings, and diff behavior. Ignore rules cover local tools and common
generated output. Add project-specific outputs to the ignore rules and check
that any new rule leaves required source and lock files tracked.

### Spelling and formatting

Codespell scans Markdown for common typos, including in code examples.
CSpell uses an English dictionary for prose. [`cspell.json`](../../cspell.json)
controls the language, exceptions, and excluded regions such as code fences,
inline code, link destinations, and comments. Put identifiers in backticks
and add genuine domain words to the dictionary. Use a line-scoped
`codespell:ignore` comment for a deliberate example that would otherwise
flag a typo. If you add project linters, exclude generated directories such
as `.venv/` from their file discovery.

## Make target reference

| Targets | Use |
| --- | --- |
| `make`, `make help` | List the public targets. This template has no default build artifact. |
| `make setup`, `make setup-local`, `make init`, `make reconcile-branches` | Select the setup scopes above. |
| `make venv`, `make check-python` | Install the pinned local tool or validate the selected interpreter. |
| `make clean`, `make clean-venv` | Remove `.venv/`. Recreate it with `make setup-local`. |
| `make test` | Run the branch reconciliation and security exception tests. The component targets are `branch-reconciliation-test` and `security-exceptions-check`. |
| `make lint`, `make check` | Run non-fixing hooks. `check` also runs the tests. |
| `make pre-commit`, `make ci` | Run the full pre-commit suite against tracked files. `ci` also runs the tests. Some hooks can change files and fail to request review of their fixes. |
| `make acceptance` | Run post-integration checks. It depends on `ci` until a project extends it. |
| `make rulesets-apply`, `make rulesets-diff`, `make rulesets-export` | Manage [GitHub branch policy](branch-policies.md#manage-rulesets). |
| `make candidate`, `make candidate-acceptance`, `make release`, `make publish`, `make record-release` | [Release placeholders](integration-release.md#develop-while-release-is-disabled). Each exits with status 2 until implemented. |

## CI providers

| Configuration | When it runs | What it runs |
| --- | --- | --- |
| [GitHub CI](../../.github/workflows/ci.yml) | PR to `develop` or `main` | `make ci`, reported as `ci`. |
| [GitHub acceptance](../../.github/workflows/acceptance.yml) | Push to `develop` | `make acceptance` for the integrated commit. |
| [GitHub Actions lock](../../.github/workflows/actions-lock.yml) and [security](../../.github/workflows/security.yml) | Protected PRs and their configured push or scheduled events | Separate jobs. They do not run inside `make ci`; see the [security guide](security-baseline.md). |
| [Azure Pipelines](../../azure-pipelines.yml) | PR validation and pushes to `develop` | `make ci` for PR builds and `make acceptance` for other runs. |

The GitHub CI and acceptance wrappers and the Azure wrapper pin Ubuntu 24.04
and Python 3.14. They cache hook environments by OS and hook configuration.
The local tool version and hook revisions come from the same committed files.
Keep provider setup and credentials in the wrapper, and keep portable builds
and tests in Make. For Azure Repos Git, configure a
[build validation policy](https://learn.microsoft.com/en-us/azure/devops/pipelines/repos/azure-repos-git#pr-triggers)
on each target branch. The YAML `pr` trigger alone does not cover it.
Check repository format and Git client support before selecting SHA-256 on a provider
other than GitHub.

### Extend the checks

Add your project's build and test commands to the Makefile. A prerequisite of
`test` will run through both `check` and `ci`. Keep commands deterministic
and make them fail when the check fails. For example, in a derived .NET project:

```make
.PHONY: test-dotnet
test: test-dotnet
test-dotnet:
	dotnet test
```

Install the project's SDK in any provider that runs that target. Extend
`acceptance` with broader checks when they are ready. Keep the release
targets out of portable development checks until a trusted release workflow
explicitly calls them.

## Troubleshooting

| Symptom | What to do |
| --- | --- |
| `pre-commit` is missing from `.venv/` | Run `make setup-local` at the repository root. Confirm that `git config --get core.hooksPath` returns `.githooks/` and the scripts are executable. |
| Python is too old or cannot create `.venv/` | Use `make check-python`, install Python with `venv` and pip, and pass `PYTHON=...` if needed. Some distributions package `python3-venv` separately. |
| The Python installation moved or was upgraded | Run `make clean-venv` then `make setup-local` with the desired interpreter. Changing `PYTHON` alone does not replace an existing environment. |
| A dependency download fails | Check the named host, proxy, and certificate error. Restore access or configure the approved mirror or trust store for that tool, then retry. |
| The wrong hook runs | Inspect `git config --show-origin --get core.hooksPath` before changing it. If another Git configuration overrides it, restore this checkout's local include with `make setup-local` and resolve the overriding setting. |
| A hosted requirement is pending or blocks merge | See [unblocking a pull request](branch-policies.md#unblock-a-pull-request). A passing local `make ci` does not post the separate GitHub job results. |

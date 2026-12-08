# git-template

A Git foundation with repository-local hooks, pull request checks, and branch
protection as code. It validates changes and integrated commits while you build
the project's release pipeline. See the [documentation](docs/README.md) for the
commands, policies, release contracts, and [agent skills](docs/README.md#agent-skills).

## New repository checklist

- [ ] Install [the prerequisites](docs/development.md#requirements). If you want
  SHA-256, choose it explicitly in GitHub's web form and verify the format after
  cloning with `git rev-parse --show-object-format`.
- [ ] Leave **Include all branches** unchecked when creating the repository.
  Clone it and run `make setup` before adding commits. Setup creates
  `main` from the initial `develop` commit.
  For GitHub setup, configure [Git push access and an authenticated GitHub CLI
  with repository admin access](docs/branch-reconciliation.md#github-authentication).
  Verify that `main` and `develop` share history, set `develop` as the default,
  and enable merge commits. [Setup and branch recovery](docs/branch-reconciliation.md)
- [ ] Configure the CI provider and security prerequisites. Confirm that the
  shipped checks report on a pull request to each protected branch, and verify
  the live policy with `make rulesets-diff`. [Branch policies](docs/branch-policies.md)
  and [security setup](docs/security-baseline.md)
- [ ] Replace the starter description and checklist with project information.
  Review [the license](LICENSE) and document the project's own setup, build, and
  test commands. Add those checks to the [Make entry points](docs/development.md#extend-the-checks).
- [ ] Decide whether the project ships an artifact. If it does, record the
  versioning, candidate, security evidence, and promotion work still needed.
  Keep release and publishing triggers disabled until the required stages work.
  [Develop while release is disabled](docs/integration-release.md#develop-while-release-is-disabled)

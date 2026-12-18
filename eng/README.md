# Engineering operations

The [operations guide](docs/README.md) covers setup, checks, branch policies,
security, and releases. Run Make targets from the repository root.

Keep automation in `eng/scripts/`, its tests in `eng/tests/`, and its guides
in `eng/docs/`. The development tools are pinned in [eng/requirements-dev.txt](requirements-dev.txt).
Keep platform entry points such as GitHub workflows in their expected locations.

Reserve the top-level [docs/](../docs/README.md) and `tests/` directories
for the project's documentation and tests.

# Python setup

Copy the examples into `.github/workflows/ci.yml` and `.github/dependabot.yml`. This CI example targets a standard-library project with tests under `tests/`. Keep the GitHub Actions Dependabot entry. Add the pip entry shown in comments only where a supported Python manifest exists. Select the manager matching the actual manifest, including uv where applicable.

For dependency-bearing projects, install the committed lock or fully pinned requirements and audit the resolution with `pip-audit` from a separate trusted tool environment. Use `python` in CodeQL where available. Use the common secret scan and dependency review where the dependency graph has coverage.

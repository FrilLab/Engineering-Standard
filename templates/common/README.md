# Common repository setup

Keep the repository's adopted LICENSE and all existing notices. After the owners approve licensing for newly published material, add the complete approved license text with the correct rights holders. A repository license does not clear third-party assets. Add a local CHANGELOG using the example in this directory, or preserve your existing history.

Copy `secret-scan.yml` into `.github/workflows/`. It scans tracked files from the proposed tree and protected main. Enable GitHub secret scanning and push protection for history and server-side coverage. Copy `dependency-review.yml` for projects with an available dependency graph. GitHub Dependabot alerts and a scheduled lockfile audit cover existing dependencies.

For public projects with CodeQL, enable GitHub default setup or adapt `codeql.yml` in `.github/workflows/`. Keep only the languages present in the project. Use one setup mode. The advanced example runs on protected main and on a schedule and does not need deployment secrets. For repository-wide workflow inspection with no runtime setup, run `zizmor --offline .github/workflows` and triage findings. Jobs to require only after observed validation are `secret-scan`, `dependency-review` and the stack's CI job.

For public repositories, optionally copy `scorecard.yml`. It runs only on main with read-only permissions, saves a public Actions artifact, and does not publish to the external Scorecard API or request a PAT. The upstream action pin resolves to the signed v2.5.0 tag; its implementation references a version-tagged container, which is a residual upstream supply-chain risk. Treat results as informational, inspect the actual run before wider adoption, and do not require this check on PRs.

# Continuous integration and delivery

Follow the [root policy](../README.md) and the stack-specific templates. Keep test commands aligned with the actual project and lockfile.

1. On pull requests run unprivileged validation, including formatting, type checks, tests, build and relevant consumer tests. Use GitHub-hosted runners, explicit read-only permissions, no deployment secrets, and non-persistent checkout credentials.
2. Verify action and reusable workflow pins against full upstream commit SHAs. Review dependency updates with tests; never execute untrusted PR input as shell code. Pin tool downloads and verify checksums.
3. Require a stable check on every PR. Do not require a path-filtered job that can remain pending; use an always-reporting aggregate gate when necessary. Test a fork PR before making newly introduced checks required.
4. Require protected main, PRs, strict up-to-date checks, conversation resolution and no deletion, force pushes or routine bypass. Use an independent human reviewer when staffed. A single-maintainer exception requires written owner approval, a manual review record and a restoration trigger.
5. Deployment jobs consume a trusted, reviewed commit and restricted environment; do not reuse untrusted PR artifacts or caches. Serialize production deployment, verify public behavior and record the exact commit and run.
6. Do not change production settings, publish packages, or merge a security PR until its evidence and remaining risks have been reviewed. Follow [settings rollout](../operations/settings-rollout.md).

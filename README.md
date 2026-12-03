# FrilLab Engineering Standard

This repository is the canonical engineering policy for FrilLab. [FrilLab/.github](https://github.com/FrilLab/.github) supplies shared community health files. Repository-specific policies can impose stricter controls and retain their own support, release and admission rules.

## Open-source baseline

- Keep the approved license and notices in each repository and preserve third-party attribution. Verify rights and provenance for bundled assets, generated content and copied source. Record the approved SPDX identifier and scope before the first publication. GitHub does not inherit a license from `.github`.
- Keep a repository-owned `CHANGELOG.md` with an Unreleased section and append released versions and dates. Preserve published entries, tags and release notes. Keep repository-specific instructions in place when they override shared defaults.
- Maintain SECURITY, CONTRIBUTING, CODE_OF_CONDUCT, SUPPORT, issue forms and a pull request template locally or through `.github`. Document supported versions, project-specific verification and any contribution restrictions. Check that the private vulnerability reporting route works.
- Use the stack templates for [Rust](templates/rust), [TypeScript](templates/typescript), [Python](templates/python) and [Cloudflare](templates/cloudflare). Apply [common templates](templates/common) to the relevant files. Stack instructions require the repository's actual lockfile, scripts, runtime and directories.

## Protected main and CI

Require PRs, conversation resolution, required checks from the expected GitHub App evaluated against the current base (strict up-to-date checks or a verified merge queue), and one independent approval. Dismiss stale approvals, require approval of the latest reviewable push and require code-owner approval for workflows, release configuration and policy files where maintainers can staff review. Block direct pushes, force pushes and deletion, including for administrators. Apply equivalent controls to any other default branch. Keep automatic approval and merge off for security changes.

For a single-maintainer exception, document who authorized it, the exact scope, remaining risks, manual evidence required and the restoration trigger. Preserve FrilRegistry's [official admission policy](https://github.com/FrilLab/frilregistry/blob/main/ADMISSION-POLICY.md). CI cannot approve providers. Restore independent review as soon as a second authorized maintainer is available.

Require the stable build/test, dependency review and secret-scan job names after confirming their results on a representative PR, including fork PR behavior. Required jobs must report for every PR. Use explicit job-level gates for optional expensive checks and test the required job after workflow changes. Prefer a repository-level merge queue where supported and verified. Include `merge_group` for every required workflow, preserve equivalent validation of the actual queue commit, and verify check names and first queue execution before enforcement. Keep strict up-to-date checks where queue support is unavailable or not yet proven. Do not enable a queue for FrilRegistry until its protected-base human approval check is queue-aware.

## Workflow and dependency security

- Run untrusted PR checks on GitHub-hosted runners with a read-only token, checkout credential persistence disabled and no repository or environment secrets. Never check out or execute PR code under `pull_request_target` or a privileged `workflow_run`. Keep deployment, registry publishing and PR-writing jobs separate from untrusted runs and their artifacts or caches.
- Declare permissions explicitly. Grant write permissions or OIDC only to jobs that need them. Keep workflow approvals by GitHub Actions disabled. Keep expression values derived from PRs or user inputs out of inline shell source. Pass values through environment variables and validate them.
- Verify and pin Actions and reusable workflows to full SHAs from their upstream repository. Record the release tag or source ref beside each pin. Review updates to the action implementation, including transitive tooling and credential access. Verify downloadable tools against a pinned checksum or digest.
- Enable GitHub's dependency graph, Dependabot alerts and security updates, and configure weekly Dependabot version updates for real manifests and GitHub Actions. Group compatible routine updates per ecosystem (npm/Actions minor and patch; Cargo patch), preserve existing coordinated groups and ignore/cooldown policies, and normally limit version-update PRs to two per package ecosystem/directory and one for Actions. Keep security updates enabled and review breaking or sensitive changes separately. Review each change with required CI. Use Dependency Review for public repos with the graph enabled. Run full-lockfile ecosystem audits periodically because dependency review only evaluates changes.
- Enable GitHub secret scanning and push protection where available. Use a redacted Gitleaks scan as a CI check. Scope review findings and allowlists to a specific rule, file and documented reason. Triage historic results privately.
- Use CodeQL on supported code and workflow languages. Where unavailable, use the repository's static checks and an open-source scanner appropriate to the language. Keep SARIF upload or other write scope separate from untrusted execution. Record runner, scanned revision, check coverage and findings. A disabled scan, API error or skipped check supplies no passing evidence.

## Release and deployment

- Restrict creation of release tags and block tag updates and deletion. Build from the exact reviewed tag commit reachable from protected main. Verify version metadata, test the packaged artifact, and publish only after human approval. Preserve existing release assets and history.
- Publish SHA-256 checksums and provide verifiable provenance. Prefer GitHub immutable releases, with all artifacts attached to a draft before publication. Enable artifact attestation where available and document consumer verification. Prefer registry trusted publishing with OIDC. Record the source SHA, CI run, artifact digest, publisher and approval.
- Use a production environment restricted to the intended protected branch or release tags. Use required reviewers, prevent self-review, and disable administrator bypass when available and staffed. Keep credentials scoped to the environment and account or application. Prefer short-lived identity and separate build, publication and rollback roles. Serialize production deploys and verify the external endpoint after publishing.
- Document hosting or plan limitations and equivalent controls before launch. For a private GitHub Free repository, use an independently reviewed external deployment path with scoped credentials if GitHub environment controls are unavailable.

See the [Security Operations runbook](operations/security.md) and GitHub's documentation on [security and analysis settings](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/enabling-features-for-your-repository/managing-security-and-analysis-settings-for-your-repository), [deployment environments](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments), and [immutable releases](https://docs.github.com/en/code-security/concepts/supply-chain-security/immutable-releases).

## Detailed standards

- [Security](standards/SECURITY.md)
- [CI/CD](standards/CI-CD.md)
- [Release](standards/RELEASE.md)
- [Open source](standards/OPEN-SOURCE.md)
- [Owner-operated settings rollout](operations/settings-rollout.md)

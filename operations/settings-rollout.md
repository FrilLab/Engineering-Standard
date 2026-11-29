# Repository settings rollout

This is an owner-operated checklist, not an automation that changes repository settings. Verify each setting from GitHub before marking it complete. Use only free public-repository features unless the owner approves a paid plan.

## Organization and repository security

1. In FrilLab organization Settings, review **Code security / Configurations** (or the current Security and analysis menu). Apply a free public-repository configuration to public repositories only; inspect the exact target list and avoid private-repository billing changes.
2. For each repository, open Settings → Security / Advanced Security or Code security and analysis. Enable Dependency graph, Dependabot alerts, Dependabot security updates, secret scanning, push protection, and private vulnerability reporting where available. Confirm dependency graph coverage from the Insights dependency graph and verify the actual private reporting route. Check the Security tab and triage existing alerts privately.
3. Re-run failed Dependency Review jobs only after the graph is enabled. The reported error "Dependency review is not supported on this repository" is not a clean result. See [GitHub Dependency Review](https://docs.github.com/en/code-security/concepts/supply-chain-security/dependency-review).
4. Check Actions → General: default read-only workflow token, no Actions-generated PR approvals. Review fork-run policy and restrict production environments to the exact protected branch or intended tags. Restrict credentials to the repository/environment and rotate them privately. Review organization 2FA and recovery before enforcement; do not lock out legitimate maintainers.

## Core repository Rulesets

Observed on 2026-11-30: FrilRegistry already has strict required validate and conversation resolution; do not alter its admission policy. FrilCraft has a PR rule and validate check but is not strict. FrilRemotion has a PR rule but no required status checks. FrilAssets only blocks deletion and non-fast-forward. FrilAdd has a PR rule with no required checks and repository-role bypass. Inspect current effective rules before changing them.

- [FrilAdd rules](https://github.com/FrilLab/friladd/rules/26830563): require rust-checks, rust-msrv, npm-package, all four native-builds and all four npm-platform-smoke matrix checks (or a verified always-reporting aggregate); remove routine bypass after owner review.
- [FrilRegistry rules](https://github.com/FrilLab/frilregistry/rules/28246593): retain validate and existing protected-base approval mechanism.
- [FrilAssets rules](https://github.com/FrilLab/frilassets/rules/28145382): add PR requirement and catalog check.
- [FrilCraft rules](https://github.com/FrilLab/frilcraft/rules/28340259): retain validate; make source-install-consumer always report or keep its path-filtered check optional until an aggregate exists.
- [FrilRemotion rules](https://github.com/FrilLab/frilremotion/rules/28340288): require checks.

For all, enable strict up-to-date checks, conversation resolution, and no bypass/force push/deletion; require independent approval when staffed. Do not set an impossible review count for one maintainer; document the owner-approved exception and restoration trigger. Add secret-scan and dependency-review as required only after observing successful checks on representative PRs including fork behavior. Select actual GitHub Actions check contexts in the UI, not guessed strings.

## Evidence and remaining work

Record a link to the active ruleset, settings verification date, required check names, exact PR run, security alert triage (no sensitive details), environment restrictions, and the reviewer. Verify main CI after merging. CodeQL, history secret scanning, Scorecard and production deployment must be recorded independently; skipped or missing runs are not passing evidence. For FrilRegistry preserve the provider pin, directory digest and explicit human approval. FrilAdd releases and npm publication remain separate approvals.

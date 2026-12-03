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

For all, require validation against the current base using strict up-to-date checks or a verified merge queue, conversation resolution, and no bypass/force push/deletion; require independent approval when staffed. Do not set an impossible review count for one maintainer; document the owner-approved exception and restoration trigger. Add secret-scan and dependency-review as required only after observing successful checks on representative PRs including fork behavior. Select actual GitHub Actions check contexts in the UI, not guessed strings.

## Evidence and remaining work

Record a link to the active ruleset, settings verification date, required check names, exact PR run, security alert triage (no sensitive details), environment restrictions, and the reviewer. Verify main CI after merging. CodeQL, history secret scanning, Scorecard and production deployment must be recorded independently; skipped or missing runs are not passing evidence. For FrilRegistry preserve the provider pin, directory digest and explicit human approval. FrilAdd releases and npm publication remain separate approvals.

## Merge queue rollout

1. Merge each repository's maintenance PR and verify main CI before activating the queue. Do not enable the queue on its own prerequisite PR if required workflows are missing merge_group support.
2. Use the existing repository-level main ruleset with Include default branch, and enable Require merge queue where supported. Organization rulesets do not provide the merge queue rule. Public organization repositories are eligible; private organization repositories require GitHub Enterprise Cloud. Do not purchase a plan without approval.
3. Keep existing required review, security, conversation and bypass restrictions. Enable auto-merge only as an optional convenience after review; it does not replace review or CI. Do not enable automatic approval or auto-merge for security changes.
4. Start with one queue build and one entry per merge group; use a supported merge method and a check timeout longer than the actual slowest required workflow. Verify the first merge-group check contexts. Preserve existing strict up-to-date checks until the queue works, then rely on its current-base validation where equivalent; do not weaken other inherited rules.
5. Preserve scheduled/main-only scans as such unless a required merge-time policy explicitly requires additional triggers. Verify CodeQL advanced setup, third-party checks, and organization-required workflows separately. Keep FrilRegistry's existing validate gate and strict update rule; do not enable its queue until the protected-base provider approval implementation is securely adapted and tested.

See [GitHub merge queue documentation](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-a-merge-queue).

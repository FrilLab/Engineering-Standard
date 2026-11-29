# Security baseline

The [root policy](../README.md) is normative; this guide defines the implementation and evidence.

- Public repositories: enable Dependency graph, Dependabot alerts and security updates, secret scanning, push protection and private vulnerability reporting. Configure weekly version updates for existing manifests and Actions. Never buy a paid feature or enable it on private repositories without owner approval.
- Run a redacted secret scan for changes and an initial history scan privately. Revoke exposed credentials before considering history cleanup. Never include secret values in issues or CI output.
- Review dependency changes on every PR; audit the full lockfile on a schedule. Triage findings, including transitive dependencies. Keep CodeQL on supported languages and workflows; use an appropriate alternative for unsupported languages. Do not suppress a failed scanner or claim success from a skipped scan.
- Treat OpenSSF Scorecard as informational supply-chain evidence, not a certification or a merge gate. See the common template and avoid publishing results automatically.
- Report vulnerabilities privately and follow the [incident response runbook](../operations/security.md).
- Project contracts: FrilAdd must preserve safe paths, no-clobber writes, hashes and atomic transactions; FrilRegistry must preserve exact human-approved pins, trust boundaries and verified deployments; FrilAssets must validate payloads and redistribution rights before release; FrilCraft and FrilRemotion must test consumer execution and reject unsafe untrusted content. Web deployments must limit external origins and browser privileges.

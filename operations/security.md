# Security operations

## Reporting and triage

Enable private vulnerability reporting in each public repository. Set a verified, monitored private fallback and designate who owns the inbox and who can act in their absence. Provide the affected revision, impact, sanitized evidence and a safe reproduction privately. Record an incident owner, first report time in UTC, affected revisions, severity and next update. Acknowledge reports when practical and coordinate a fix, advisory and disclosure date with the reporter. Keep reporter identity and sensitive evidence in the restricted incident record.

## Response

1. Assess affected dependencies, artifacts, production environments and credentials. Preserve the timeline, relevant logs, deploy and release identifiers and access records in restricted storage. Capture evidence before it expires.
2. Contain the issue by stopping publication/deployment, narrowing access or suspending a compromised provider under its admission policy. Coordinate with the hosting or package-registry account owner. Keep public updates free of credentials, private URLs and sensitive incident evidence.
3. Fix through a reviewed PR. Validate the exact resulting revision, scan it, and verify the rebuilt artifact or external deployment. Publish the advisory and remediation instructions when users can act. Track follow-up owners and due dates in the post-incident review.

## Secret rotation

Identify the issuing service, affected grants, every consumer and the credential owner. For active exposure, revoke immediately when containment requires it. Otherwise stage a narrower replacement in the approved secret store, test consumers, switch them over, revoke the old credential and verify its rejection and any dependent sessions. Audit usage since exposure and record timestamps and credential identifiers only. Avoid committing secret values or printing them in logs. Keep bootstrap and emergency credentials outside routine CI.

## Rollback and recovery

Identify the last known-good artifact or deployment and verify its origin, digest and compatibility with current data and security state. Redeploy its immutable version or create a reviewed revert on protected main. For a published package, issue a new corrected version and use supported deprecation mechanisms for affected releases. Preserve published tags, approvals and assets. Verify the external service, record the run and time, and monitor for recurrence.

For FrilRegistry, use the [repository deployment runbook](https://github.com/FrilLab/frilregistry/blob/main/DEPLOYMENT.md) for reviewed suspension, cache purge, exact-pin rollback and public byte verification. Preserve the approval history and existing consumer files.

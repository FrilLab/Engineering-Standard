# Release standard

Each project has an independent product version; schema versions and provider revisions are separate contracts.

- Keep a repository-owned changelog and one canonical version source, aligning package metadata and lockfiles as appropriate. Use SemVer for public interfaces.
- Record the exact reviewed commit, required CI, supported platforms and consumer tests. Build from an annotated, protected release tag reachable from main.
- Verify artifact contents, SHA-256 checksums and provenance before publication. Use trusted publishing (OIDC) when available; bind the exact repository, workflow and environment. Keep release credentials scoped and separate from PR checks.
- Prepare release notes including breaking changes, known limitations, upgrade instructions and verification links. Require maintainer authorization before publishing. Verify the public registry or deployment independently after publishing.
- Never overwrite an existing release or move a published tag. Issue a corrected version, or use the project's reviewed rollback process. Preserve licensing and source evidence.
- Static sites may release with a GitHub tag and release notes only; do not publish an npm package merely to version a website.

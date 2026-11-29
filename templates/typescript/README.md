# TypeScript setup

Copy the examples into `.github/workflows/ci.yml` and `.github/dependabot.yml`. This example assumes Node 22, npm, a committed package-lock.json, and typecheck, test and build scripts. Use the repository's actual versions, lockfile and scripts. For a workspace lockfile, run resolution from its root. Change the ecosystem for pnpm or Yarn according to Dependabot's npm ecosystem support, or use the bun ecosystem for Bun.

Use the common dependency review and secret scan. Use `javascript-typescript` in CodeQL where available. Audit the full workspace lockfile, including build tools, and record the scope of any exception.

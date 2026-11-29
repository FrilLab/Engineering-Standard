# Cloudflare setup

Use the TypeScript template for an npm/Wrangler project and keep the real Wrangler version in the committed lockfile. Start with an unprivileged PR CI job. Adapt the separate deploy example to the reviewed build command, Worker and external verification. Add a repository-owned `npm run verify:deployment` check before enabling deployment. It should verify HTTPS, service or asset identity and the expected revision or digest.

Provision the production environment, branch restriction, reviewer and scoped credentials before enabling the workflow. Perform initial DNS and route configuration independently. Keep DNS, route and global account changes outside routine deployment. If the provider cannot scope a token to one Worker, record the available account scope and limit the credentials to the deployment account.

For a new website, record project ownership, authorized license and asset provenance, chosen stack, hostname, Cloudflare account, preview isolation and rollback target before opening the first deployment PR. Use GitHub review for the code and a reviewed hosting control for private-plan gaps. Use the previous known-good Cloudflare version for emergency rollback, verify the public endpoint and follow with a reviewed source correction.

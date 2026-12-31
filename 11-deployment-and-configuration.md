# 11 — Deployment and Configuration Management

Separate development, test/staging and production environments, with separate credentials and data stores. Do not copy production data into development without approval and suitable masking.

Keep environment-specific settings outside source code. Validate required configuration at startup. Store secrets in an appropriate secret manager or protected platform environment. Never expose privileged server credentials in browser/mobile bundles.

## Release procedure
1. Identify exact commit and release scope.
2. Confirm tests, approvals, migrations and operational readiness.
3. Back up data before risky schema/data changes.
4. Deploy through a repeatable process.
5. Run smoke tests and verify critical journeys.
6. Monitor errors, latency and business outcomes.
7. Roll back or apply a documented forward fix if checks fail.

Prefer backward-compatible database migrations: add, migrate, verify, then remove obsolete structures in a later release. Do not combine irreversible destructive changes with an untested deployment.

Review changes to access policies, CORS, redirects, webhooks, authentication, storage permissions and firewall rules as security-sensitive.

Record version/commit, date, deployer, changes, migration status, test evidence, known issues and rollback/forward-fix instructions.

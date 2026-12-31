# 02 — Security Standard

## Objective
Reduce unauthorised access, data exposure, fraud, service disruption and software compromise throughout the lifecycle.

## Mandatory baseline
- Create a project-specific threat model: assets, actors, trust boundaries, attack paths, impact, likelihood, mitigations and residual risk.
- Authenticate and authorise every protected server-side operation. UI visibility is not access control.
- Apply least privilege to users, services, database roles, API keys and deployment identities.
- Validate untrusted input on the server; use parameterised queries and context-aware output encoding.
- Protect sessions and recovery flows; rate-limit login, recovery and sensitive endpoints.
- Encrypt traffic in transit and use platform-supported encryption at rest for sensitive production data.
- Keep secrets out of source, client bundles, logs, screenshots and error messages.
- Audit privileged and business-critical actions; ordinary users must not alter audit history.
- Patch dependencies and runtimes; remove unused packages, endpoints, accounts and permissions.
- Test authorisation, tenant isolation, input validation, abuse limits and recovery paths.

## Design review questions
Can a user change an ID and read another user's record? Can one tenant access another tenant's data? Can a staff member approve their own high-risk transaction? Can retries create duplicate payments? Can a leaked frontend key access the database broadly? What sensitive data appears in logs?

## Release gate
Record threat-model findings, dependency checks, access-control tests, secret handling, backup status and unresolved vulnerabilities. High/critical residual risks require explicit owner acceptance and mitigation. Do not knowingly release exploitable critical vulnerabilities.

This baseline is not a penetration test or a guarantee against compromise.

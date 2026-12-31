# 09 — Testing and Quality Assurance

## Test levels
- Unit: isolated business rules and transformations.
- Integration: database, API, identity, storage and provider boundaries.
- End-to-end: critical user journeys.
- Security: authorisation, tenant isolation, validation, abuse limits and secret exposure.
- Performance: realistic latency, concurrency and data volumes.
- Recovery: backup restoration and failover where relevant.

Derive tests from requirements, risks and failure modes. Include normal, boundary, invalid, duplicate, missing, expired and unauthorised cases. Use synthetic data and repeatable tests independent of production records.

## Release quality gates
- Acceptance criteria pass.
- Relevant automated tests pass.
- High-risk changes receive peer review.
- No known exploitable critical vulnerability remains.
- Migrations and rollback/forward-fix plans are reviewed.
- Logging, monitoring, backup and support procedures are ready for the release risk.
- Known limitations and residual risks are documented and accepted.

Record reproduction steps, expected/actual behaviour, impact, severity, environment, evidence and owner for defects. Prioritise security, data loss, financial integrity and access-control defects above cosmetic issues.

Keep test results linked to the release. A test not run or with an unknown result must not be reported as passed.

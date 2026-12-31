# Engineering instructions for AI coding agents

## Authority and scope

This repository is the engineering standards library. The standards are vendor-neutral and apply to Codex, Claude Code, Gemini, Copilot, human developers, and other tools working in a repository that adopts them.

Before planning or changing code, inspect the target repository and identify which standards apply. The standards are the authority. This file defines how to use them; it does not replace them.

Apply the standards proportionately to the system's risk, data, users, integrations and change impact. Do not claim that a system is secure, compliant, production-ready or standards-compliant merely because the standards were read.

## Required reading

Always read:

- `00-governance.md`
- `01-engineering-principles.md`
- `04-coding-standards.md`
- `09-testing-and-quality.md`
- `10-ci-cd-and-source-control.md`

Read the relevant standards before making a change:

- Security, authorization, secrets, threat modelling or sensitive data: `02-security.md`, `07-privacy-and-data-protection.md`, `08-identity-and-access.md`, `16-integrations-and-secrets.md`
- SACCO, lending, savings, investment, payment or member-finance systems: `SACCO-Digital-Platform-Security-Architecture-and-Development-Requirements.md` in addition to the relevant standards above
- Architecture, data flows or major design decisions: `03-architecture.md`
- Database, schema, migrations, queries or data integrity: `05-database-standards.md`
- APIs, webhooks, integrations or service communication: `06-api-standards.md`, `16-integrations-and-secrets.md`
- Deployment, environment configuration or release changes: `11-deployment-and-configuration.md`
- Logging, alerts, operations or supportability: `12-operations-and-monitoring.md`
- Backups, restore or continuity: `13-backup-and-disaster-recovery.md`
- Incidents or security defects: `14-incident-response.md`
- AI, LLMs, prompts, tools or automated decisions: `15-ai-system-standards.md`
- User journeys or inclusive design: `17-accessibility-and-user-experience.md`

For financial or member-finance systems, use the SACCO-specific requirements and record evidence for authorization, segregation of duties, transaction integrity, reconciliation, sensitive-data handling and recovery.

Use the templates in `18-templates.md` when creating project artefacts. Read repository-local instruction files and project documentation as well. More specific instructions apply to their scope, but they must not weaken a higher-level security or governance requirement without a recorded exception.

## Work sequence

For every task:

1. Inspect the repository, local instructions, existing architecture and relevant tests.
2. State the requested outcome, affected areas, assumptions, risks and applicable standards.
3. Plan the smallest coherent change. Identify migrations, security boundaries, data handling, integrations and rollback needs before editing.
4. Implement the change in the repository's existing conventions. Keep business rules in trusted server-side layers and do not put secrets in source, client bundles, logs or examples.
5. Run relevant tests, linters, type checks, builds, scans and configuration checks. Include unauthorized, boundary, invalid, duplicate, failure and recovery cases when applicable.
6. Review the diff for correctness, security, privacy, data integrity, maintainability, unintended scope and accidental secrets.
7. Report the files changed, checks run and results, evidence produced, assumptions, unresolved risks, exceptions and recommended follow-up.

Do not skip a required check silently. If a check cannot run, say why and mark its result as not run or unknown. A failed or unknown check is not a pass.

## Evidence and compliance

For each material requirement, record evidence such as a test result, review, configuration inspection, migration check, scan result, restore exercise or approval. Link evidence to a commit, file, command output or issue where possible.

Report compliance status using:

- **Verified:** the requirement was checked and evidence is available.
- **Implemented, evidence pending:** the change appears implemented but the required evidence was not produced.
- **Not implemented:** the requirement is not met.
- **Not applicable:** explain the reason.
- **Blocked:** identify the dependency or decision needed.

Reading a standard is not evidence of compliance. Do not hide gaps in summaries or describe untested work as complete.

## Exceptions and high-risk changes

Do not create a silent exception. Record the standard, reason, risk, compensating control, accountable approver, start date, expiry or review date, and closure evidence. Escalate high-impact changes, authentication and authorization changes, financial workflows, migrations, production configuration, secrets, privacy-sensitive processing and AI decisions for appropriate review.

Never commit secrets, private keys, production data, customer exports or unreviewed destructive changes. Do not claim a penetration test, compliance certification or security guarantee unless it actually occurred and the claim is defined and evidenced.

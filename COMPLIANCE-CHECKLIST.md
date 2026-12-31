# Master Software Standards compliance checklist

Use this checklist for a project review, material change, release or handover. Mark each applicable item with one status:

- `[x] Verified` — checked and supported by evidence.
- `[~] Implemented, evidence pending` — appears implemented but evidence is missing.
- `[ ] Not implemented` — requirement is not met.
- `[N/A]` — not applicable; record the reason.
- `[B]` — blocked; record the dependency or decision.

A checked box without evidence is not compliance. Link each material result to a test, review, configuration, scan, restore exercise, approval, commit or issue.

## Project record

- Project/system:
- Repository and commit:
- Owner:
- Technical lead:
- Reviewer:
- Review type: discovery / material change / release / handover / incident follow-up
- Risk classification and rationale:
- Environment reviewed:
- Review date:
- Review trigger or expiry:

## Governance and evidence

- [ ] `00-governance.md` was read and applicable standards were selected.
- [ ] Requirements and acceptance criteria are recorded.
- [ ] Architecture notes and significant decisions are recorded.
- [ ] Data inventory, data flows and owners are recorded.
- [ ] Threat model is recorded for material or high-risk systems.
- [ ] Access-control matrix is recorded.
- [ ] Test plan and test evidence are linked.
- [ ] Deployment, rollback and recovery instructions are current.
- [ ] Exceptions include reason, risk, compensating control, approver, dates and closure evidence.
- [ ] Unresolved risks have owners and due dates.

## Architecture and engineering

- [ ] System context, components, trust boundaries and external dependencies are documented.
- [ ] Responsibilities and authoritative data sources are clear.
- [ ] Critical business rules are enforced in trusted server-side or database layers.
- [ ] Failure, timeout, retry, duplicate and provider-outage behaviour is defined.
- [ ] Material architecture decisions record alternatives and security/privacy consequences.
- [ ] Code follows repository conventions and avoids unnecessary scope.
- [ ] Errors are handled without false success or sensitive disclosure.
- [ ] Dependencies are maintained, reviewed and locked where practical.

## Security and identity

- [ ] Every protected server-side operation authenticates and authorizes the caller.
- [ ] Authorization is resource-aware and cannot be bypassed by changing an identifier.
- [ ] Tenant or ownership boundaries are enforced server-side and tested.
- [ ] Least privilege is applied to users, services, roles, API keys and CI identities.
- [ ] Privileged actions and business-critical state changes are audited.
- [ ] Ordinary users cannot alter or delete audit history.
- [ ] Authentication, session, recovery and MFA controls are appropriate to risk.
- [ ] Access is provisioned, changed and revoked through an approved lifecycle.
- [ ] Rate limits and abuse controls protect public and sensitive operations.
- [ ] Inputs, outputs, uploads, webhooks and model outputs are validated.
- [ ] TLS, encryption at rest and key management are appropriate to the data.
- [ ] Secrets are absent from source, client bundles, logs, prompts, fixtures and examples.
- [ ] Dependency, secret and relevant security scans have been run.

## Data, database and privacy

- [ ] Entities, ownership, lifecycle, constraints and relationships are documented.
- [ ] Stable identifiers, timestamps and money types are used correctly.
- [ ] Transactions protect changes that must succeed or fail together.
- [ ] Retryable operations are idempotent.
- [ ] Financial history or other sensitive history is immutable or corrected through controlled entries.
- [ ] Migrations are versioned, reviewed and tested against representative data.
- [ ] Data is classified, minimized, retained, exported, archived and disposed of appropriately.
- [ ] Sensitive data is masked in logs, analytics, support tools and test data.
- [ ] Privacy notices, consent and processor/data-transfer reviews are complete where required.
- [ ] Production data is not used in development without approval and suitable masking.

## APIs and integrations

- [ ] API schemas, size limits, pagination, filtering and error contracts are defined.
- [ ] Responses expose only the fields the caller needs.
- [ ] Webhooks verify authenticity, timestamps and replay protection.
- [ ] External calls use timeouts, bounded retries and clear failure handling.
- [ ] Integration credentials use minimum scopes and separate environments.
- [ ] Payment or financial callbacks are verified server-side.
- [ ] Internal records reconcile with provider references and settlement records.
- [ ] Duplicate processing and partial failure are tested.
- [ ] Critical integrations have a safe disable path and manual fallback.

## SACCO and financial-platform controls

- [ ] The SACCO-specific requirements were read for member, lending, savings, investment, payment or KYC functionality.
- [ ] Roles and segregation of duties cover request, review, approval, disbursement and reconciliation.
- [ ] Member, staff, tenant and ownership boundaries are enforced across APIs, RPCs, database, Realtime and storage.
- [ ] Loan, investment, withdrawal, payout and payment operations validate state, actor, amounts and limits atomically.
- [ ] Retry, duplicate, replay, idempotency and provider-reconciliation controls are evidenced.
- [ ] Financial history is immutable or corrected through controlled reversal or correction entries.
- [ ] KYC and member documents use private storage and authorized, short-lived access.
- [ ] High-risk actions, approval conflicts, unusual activity and exports are audited and monitored.
- [ ] Development-open RLS, passwordless selectors, localStorage authority and broad public grants are absent from production or covered by an approved expiring exception.

## Testing and release

- [ ] Relevant automated tests pass.
- [ ] Normal, boundary, invalid, missing, expired, duplicate and unauthorized cases are tested.
- [ ] Authorization, privilege escalation, tenant switching and object-ID manipulation are tested.
- [ ] Migrations and rollback or forward-fix plans are reviewed.
- [ ] Build, lint, type, dependency and secret checks pass or exceptions are recorded.
- [ ] Production configuration is separate from development and test configuration.
- [ ] Deployment smoke tests cover critical journeys.
- [ ] The deployed commit can be identified.
- [ ] Release evidence includes tests, approvals, migration status, known issues and rollback instructions.

## Operations, recovery and incidents

- [ ] Structured logs contain safe diagnostic context and correlation IDs.
- [ ] Security events and important state transitions are monitored.
- [ ] Alerts, runbooks, escalation contacts and customer communications are current.
- [ ] Backup encryption, access and retention are defined.
- [ ] Restore testing verifies records, relationships, permissions, application behaviour and consistency.
- [ ] Recovery targets reflect business impact.
- [ ] Incident roles, evidence preservation and communications are defined.
- [ ] Incident lessons update threats, tests, monitoring, runbooks and standards.

## AI features

- [ ] AI purpose, users, provider, data, tools, autonomy, limitations and accountable owner are recorded.
- [ ] Sensitive data is minimized or redacted before provider submission.
- [ ] Tool permissions and prompt-injection boundaries are defined.
- [ ] Human review exists for high-impact decisions.
- [ ] Accuracy, robustness, bias, privacy leakage, misuse and recovery are evaluated.
- [ ] Model, provider, prompt, configuration, evaluation, cost and incident records are maintained.

## Final decision

- Decision: pass / pass with recorded exceptions / blocked / fail
- Verified controls:
- Evidence links:
- Exceptions and residual risks:
- Required actions, owners and due dates:
- Approver:
- Approval date:

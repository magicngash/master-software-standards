# SACCO Digital Platform – Security Architecture and Development Requirements

## Purpose and status

This document adds SACCO-specific requirements to the Master Software Standards. It applies to digital platforms that manage members, savings, loans, investments, withdrawals, payouts, payments, nominees, KYC data or staff operations.

The general standards remain authoritative. This document defines the additional controls, design decisions and evidence expected for a SACCO platform. It is an engineering requirement set, not a legal certification or a substitute for applicable financial, privacy or cooperative-society obligations.

## Risk classification

A SACCO platform is a high-impact system because it processes personal, identity and financial data and can create or change financial obligations. Production release requires explicit business-owner and technical-lead approval, security review, tested recovery and evidence for the controls in this document.

Development-only shortcuts must be isolated from production, labelled clearly, expire or be removed before release, and have an accountable owner.

## Required platform boundaries

Document the system context, users, services, databases, storage, payment providers, messaging providers, identity provider, administrators and trust boundaries.

Separate development, test or staging and production environments. Use separate projects, credentials and data stores. Do not expose development-open policies, test users, browser-only identity or local mock state in production.

Treat the browser or mobile client as untrusted. The client may display state and submit requests, but it must not be the authority for permissions, balances, approvals, disbursements, payouts, audit history or transaction success.

## Roles and segregation of duties

Define an access-control matrix for at least the following roles where they exist:

- Member or borrower
- Investor or depositor
- Loan or credit officer
- Approver
- Disbursement officer
- Finance or reconciliation officer
- SACCO administrator
- Auditor
- Operations or system operator

Separate request, review, approval, disbursement and reconciliation duties for high-risk actions. A user must not approve their own loan, withdrawal, payout, role change or other transaction where separation is required. Require additional confirmation for high-impact actions and record the approving actor and reason.

Provision access only after approval. Revoke access promptly when a staff member leaves or changes role. Review dormant accounts, privileged membership and third-party access.

## Authentication and authorization

Use an established identity provider or maintained authentication library. Require MFA for privileged staff and administrators where supported. Protect recovery, session renewal and high-risk actions against takeover.

Authenticate every protected server-side operation. Authorize every action against the current actor, role, resource ownership, workflow state and applicable limit. Do not trust member IDs, staff IDs, tenant IDs, roles or approval state supplied by a client.

Use deny-by-default access policies. Test direct table access, RPC or function access, API access, Realtime subscriptions and document-storage access. Test horizontal access, vertical privilege escalation, object-ID manipulation, tenant switching, revoked sessions and unauthorized exports.

## Database, RLS and transaction integrity

Give every tenant- or member-owned record an explicit ownership relationship. Enforce ownership and staff scope in trusted server-side code and database policies. Test reads, inserts, updates, deletes, exports, background jobs, Realtime events and storage access across ownership boundaries.

Enforce critical workflow rules in database constraints, trusted server-side functions or transaction boundaries. State-changing operations such as submission, approval, structuring, disbursement, investment, withdrawal and payout must validate current state, actor authority, amounts, limits and related records atomically.

Use stable identifiers, UTC timestamps and fixed-point decimal types for money. Use foreign keys, unique constraints, not-null constraints and check constraints for enforceable rules.

Make retryable operations idempotent. Prevent duplicate applications, disbursements, investments, withdrawals, payouts and webhook processing. Do not mark a financial action successful solely because a browser redirect or client callback completed.

Preserve financial history through immutable ledger or event records, or through controlled reversal and correction entries. Do not silently overwrite balances, approvals, transaction history or audit records.

## Sensitive data and document security

Maintain a data inventory for identity details, KYC documents, financial history, loan records, nominees, bank or mobile-money details, staff records, audit events and provider references.

Collect only what the platform needs. Classify data, define retention and deletion rules, mask sensitive values in logs and test data, and restrict exports. Keep KYC and other private documents in private storage. Use short-lived signed URLs and verify authorization before issuing them.

Do not place service-role keys, private keys or other privileged credentials in browser or mobile bundles. Public client keys are acceptable only when authorization policies and exposed operations are deliberately restricted and tested.

## APIs, RPCs and integrations

Use explicit request schemas, size limits, bounded pagination and allowlisted filters and sort fields. Return only fields the caller needs. Do not expose stack traces, SQL errors, tokens, internal hostnames or private records.

Give RPCs and API operations least-privilege execute permissions. Enforce authorization inside the operation rather than relying only on route or UI visibility. Review function search paths, elevated privileges and exposed schemas.

For payment, banking, messaging and identity integrations, document the data shared, permissions, provider references, retention, failure impact and disable procedure. Verify webhook signatures, timestamps and replay protection. Use timeouts, bounded retries and idempotency. Reconcile internal records with provider settlement records.

## Audit, monitoring and fraud controls

Audit authentication events, role changes, permission changes, member-data access, approvals, disbursements, investments, withdrawals, payouts, reversals, exports, configuration changes and integration callbacks.

Each material audit event should identify the actor, action, target, timestamp, outcome, reason where applicable, source or correlation identifier and relevant before-and-after values. Protect audit history from ordinary-user modification and deletion.

Monitor repeated failures, unusual access, privilege changes, high-value or high-velocity transactions, approval conflicts, duplicate attempts, webhook anomalies and unexpected data exports. Define alert ownership, response steps and escalation.

## Testing and release gates

Before production, provide evidence for:

- Authentication, authorization, role and ownership tests
- RLS and direct-access tests
- Object-ID and privilege-escalation tests
- Approval segregation and high-risk action tests
- Duplicate, retry, replay and idempotency tests
- Amount, limit, balance and state-transition tests
- Webhook authenticity and reconciliation tests
- Secret, dependency and configuration scans
- KYC, document-storage and signed-URL access tests
- Backup restoration and permission verification
- Migration rollback or forward-fix review
- Critical journey smoke tests in the production-like environment

A development configuration with open RLS, shared test users, no-password selectors, localStorage authority or broad public grants is not production evidence. Record it as a development exception and remove or replace it before release.

## Operational resilience and incidents

Define recovery targets from the impact of unavailable member, loan and transaction services. Encrypt backups, restrict access and test restoration. Verify record counts, relationships, permissions, application behaviour and financial consistency after restore.

Prepare runbooks for suspected account takeover, unauthorized data access, payment-provider failure, duplicate transaction, incorrect disbursement, data corruption, credential exposure and service outage. Preserve logs and transaction evidence. Reconcile affected records before resuming risky workflows.

## Required project artefacts

A SACCO project must maintain, as applicable:

- System context and data-flow diagrams
- Threat model and residual-risk register
- Role and access-control matrix
- Data inventory and retention schedule
- Architecture decisions
- Workflow and state-transition definitions
- Financial transaction and reconciliation design
- API and integration records
- Test plan and evidence
- Deployment and rollback plan
- Backup and restore evidence
- Incident and fraud response runbooks
- Approved exception records

## Agent instructions

When an AI coding agent detects a SACCO, cooperative-finance, lending, savings, investment, payment or member-finance system, it must read this document in addition to the relevant general standards.

The agent must identify which requirements the change affects, implement the smallest safe change, run relevant authorization, integrity and failure tests, and report evidence and gaps. It must not claim SACCO security compliance because it read this document or because a local test passed.

If a requested change affects money movement, privileged access, member data, production configuration, migrations or an external financial provider, the agent must call out the risk and request the required review when the project process does not already define it.

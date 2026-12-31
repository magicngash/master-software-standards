# 00 — Governance and How to Apply These Standards

## Purpose and scope
Establish a repeatable minimum for discovering, designing, building, securing, testing, releasing and operating software. Applies to internal tools, client systems, web/mobile apps, APIs, automations, data pipelines and AI-enabled products.

## Risk classification
- **Low:** prototype, synthetic data, no external users.
- **Moderate:** ordinary business application and authenticated users.
- **High:** financial records, money movement, sensitive personal data, privileged administration or critical operations.
- **Critical:** failure could cause severe financial, safety, legal or widespread operational harm.

The business owner and technical lead document the classification and rationale. High/critical systems require explicit security review, tested recovery and recorded approval before production.

## Responsibilities
- Business owner: outcomes, rules, acceptable risk and operational ownership.
- Technical lead: architecture, technical decisions, quality gates and exceptions.
- Developer: implementation, tests, secure handling and documentation.
- Reviewer: independent review of correctness, security and maintainability.
- Operator: access, monitoring, backups, incident escalation and handover.

Small teams may combine roles, but seek independent review for high-impact changes.

## Minimum project artefacts
Project brief; requirements and acceptance criteria; architecture notes; data inventory and flows; threat model; test plan; deployment/rollback instructions; backup/recovery plan; user/admin guidance; ownership and handover record.

## Exceptions
Record the standard, reason, risk, compensating control, accountable approver, date and expiry/review date. An exception is not permanent merely because it is convenient.

## Evidence and definition of done
A control is implemented only when supported by evidence such as a test, review, configuration or recovery exercise. A feature is not done simply because it works locally: it must meet acceptance criteria, pass relevant tests, protect data, be deployable/reversible and be supportable.

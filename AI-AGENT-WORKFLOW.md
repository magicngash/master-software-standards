# AI coding agent workflow

This workflow defines how an AI coding agent uses the Master Software Standards when inspecting, modifying, reviewing or releasing software. It is vendor-neutral. A tool may implement the workflow through its own commands, but the required reasoning, evidence and reporting remain the same.

## 1. Establish context

Inspect the repository before proposing a change.

- Find repository and directory-level instruction files.
- Read the README, build and test instructions, package or dependency manifests, deployment configuration and relevant project documentation.
- Identify the application type, users, data, environments, external services and authoritative data stores.
- Check the current branch, working-tree state and recent relevant changes.
- Do not overwrite unrelated work or assume that an empty test suite means the change is safe.

Classify the change using `00-governance.md`. Identify whether it affects authentication, authorization, personal or financial data, money movement, migrations, public interfaces, deployment, secrets, availability or AI behaviour.

If the project manages members, savings, loans, investments, withdrawals, payouts, payments or KYC data, also read `SACCO-Digital-Platform-Security-Architecture-and-Development-Requirements.md`. Treat it as a high-impact system and identify the affected roles, approval separation, ownership boundaries, transaction integrity and reconciliation controls.

## 2. Select standards and define the plan

Read `00-governance.md`, `01-engineering-principles.md`, `04-coding-standards.md`, `09-testing-and-quality.md` and `10-ci-cd-and-source-control.md`. Add every relevant standard from the library.

Write a short plan containing:

- requested outcome and acceptance criteria;
- files, components, data and interfaces likely to change;
- security, privacy, reliability and compatibility risks;
- required artefacts such as an architecture decision, threat model, data inventory or access-control matrix;
- tests and evidence required for completion;
- migration, rollback or forward-fix needs;
- assumptions, open questions and any proposed exception.

For a high-impact or ambiguous change, pause for the owner or technical lead to resolve the open decision rather than inventing a requirement.

## 3. Inspect before editing

Trace the existing behaviour from entry point to trusted business rule, data store and external side effect. Identify authorization checks, validation, transaction boundaries, error handling, logging, retry behaviour, secrets and tests.

Search for duplicate implementations and existing conventions before adding a new helper, endpoint, table, permission, configuration key or dependency. Check whether the requested behaviour already exists under another name.

## 4. Implement narrowly

Make the smallest coherent change that satisfies the acceptance criteria. Preserve existing conventions unless they conflict with a standard or create a documented risk.

Enforce important rules in trusted server-side code, database constraints or transaction boundaries. Treat client input, browser state, redirect results, webhook payloads and model output as untrusted. Use least privilege, explicit schemas, bounded retries, idempotency and safe error handling where relevant.

Keep secrets and sensitive data out of source, prompts, logs, test fixtures, screenshots and client bundles. Use synthetic data for tests and examples.

Update documentation, migrations, tests, configuration examples and runbooks when the change makes them inaccurate. Do not make unrelated cleanup changes.

## 5. Verify the change

Run the narrowest relevant checks first, then the project’s full required checks where practical. The check set may include:

- formatting, linting, type checking and static analysis;
- unit, integration, end-to-end and contract tests;
- build and migration validation;
- dependency, secret and security scans;
- authorization, tenant-isolation and object-ID tests;
- for SACCO or financial changes: role separation, amount and state-transition, idempotency, replay, reconciliation, document-access and financial-history tests;
- invalid, boundary, duplicate, replay, timeout and provider-failure cases;
- backup, restore, rollback or forward-fix verification for relevant changes;
- accessibility and representative user-flow tests;
- AI evaluation, prompt-injection, tool-permission and privacy tests for AI features.

Never report a check as passed if it was not run or returned an unknown result. Capture commands, environment, result, failure details and links to durable evidence.

## 6. Review the final diff

Review the complete diff and changed-file list. Check for:

- unintended scope or overwritten user work;
- missing authorization at every protected operation;
- data leakage in responses, errors, logs, analytics or test output;
- missing constraints, transaction boundaries, idempotency or reconciliation;
- insecure defaults, exposed credentials or excessive permissions;
- migration and rollback hazards;
- untested failure and recovery paths;
- documentation that claims more than the evidence supports.

For high-risk changes, request independent human review where the repository process requires it. An agent's self-review is not independent review.

## 7. Report evidence and deviations

The final report must include:

1. Summary of the change and acceptance criteria addressed.
2. Standards read and controls applied.
3. Files changed and any migration or deployment impact.
4. Checks run, exact results and links to evidence.
5. Compliance status for material requirements: Verified, Implemented/evidence pending, Not implemented, Not applicable with reason, or Blocked.
6. Assumptions, unresolved risks and proposed exceptions.
7. Follow-up actions, owners and review dates where needed.

The report must distinguish implementation from evidence. Do not use a generic statement such as “all standards followed” without showing how that conclusion was reached.

## 8. Stop conditions

Stop and request a decision when the task requires an unapproved destructive migration, access to production data, a secret or privileged credential, a material security exception, a high-impact automated decision, a payment or financial side effect, or a change whose acceptance criteria are missing.

If the environment prevents a check, continue only when the owner accepts the limitation and the final report records the missing evidence and resulting risk. For SACCO changes, stop for a required review when the change affects money movement, privileged access, member or KYC data, production RLS, migrations or a financial-provider integration.

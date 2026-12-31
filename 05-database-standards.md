# 05 — Database and Data Integrity Standard

## Modelling
Define entities, relationships, ownership, cardinality and lifecycle before implementation. Use stable primary keys; do not use mutable names, phone numbers or emails as permanent identifiers. Add foreign keys, unique, not-null and check constraints for enforceable rules. Store timestamps consistently in UTC. Use decimal/fixed-point types for money, never floating-point arithmetic.

## Integrity
Enforce critical rules in the database or trusted server-side transaction boundary. Use transactions for changes that must succeed or fail together. For financial history, prefer immutable ledger/event records or controlled reversal/correction entries; do not silently overwrite history. Record actor, timestamp, source and reason for sensitive changes. Make retryable operations idempotent.

## Multi-tenancy
Every tenant-owned record must have an explicit tenant relationship. Enforce tenant boundaries server-side and, where available, with database row-level security. Test cross-tenant reads, writes, updates, deletes, exports, background jobs and storage access. Never trust a tenant ID supplied by a client without verifying membership.

## Operations and lifecycle
Version migrations and test against representative data. Back up before risky changes. Avoid destructive production migrations without an approved recovery plan. Restrict production database access and audit privileged operations.

Classify data and define retention, deletion, export, archival and disposal. Test restores and ensure deleted data is not unintentionally reintroduced without an approved process.

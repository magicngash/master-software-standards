# 06 — API Design and Service Communication

Document each API's purpose, authentication, authorisation, request/response schema, validation, errors, rate limits, pagination, versioning and ownership. Use consistent naming and predictable status codes.

## Security
Authenticate requests and authorise each action against the requested resource. Validate payloads server-side using explicit schemas and size limits. Rate-limit public and sensitive endpoints. Use TLS. Return only fields the caller needs. Never expose stack traces, secrets, SQL errors or infrastructure details. Verify webhook signatures and timestamps where supported; reject invalid or replayed events.

## Reliability
Set timeouts. Retry only transient failures with bounded exponential backoff and jitter. Use idempotency keys for payment initiation, order creation and other duplicate-sensitive operations. Design webhook consumers for duplicate and out-of-order delivery. Propagate correlation IDs.

## Compatibility
Version breaking changes. Prefer additive changes. Publish deprecation dates and migration guidance. Maintain contract tests for critical integrations.

Use bounded pagination and server-side filtering. Allowlist sort fields and filter expressions; never turn user input into raw query syntax.

Document example requests/responses with synthetic data, authentication requirements, common errors and operational limits. Never publish live credentials in examples.

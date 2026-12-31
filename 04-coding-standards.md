# 04 — Coding Standards and Maintainability

- Follow established language conventions and configure formatters/linters.
- Use descriptive names and focused functions/modules.
- Prefer explicit control flow and simple abstractions over cleverness.
- Centralise business rules that must remain consistent.
- Remove dead code, debug output, commented-out alternatives and unused dependencies.
- Handle errors deliberately; never swallow exceptions or report success after failure.
- Keep environment configuration outside source code.
- Comment non-obvious reasoning and hazards, not obvious syntax.

Treat browser input, API payloads, uploaded files, webhooks, database values and provider responses as untrusted. Validate type, length, format, range and business meaning. Encode output for its destination. Avoid unsafe dynamic execution and unsafe deserialisation.

Use maintained dependencies from trusted sources. Lock versions where practical. Review package permissions, transitive dependencies, licences, update history and known vulnerabilities.

Return useful, non-sensitive user messages. Log correlation IDs and safe diagnostic context. Never expose stack traces, tokens, credentials, internal hostnames or private records to unauthorised users.

**Review questions:** Can another developer understand this? Are rules enforced in trusted layers? Are edge cases handled? Are errors observable? Are secrets absent? Are tests meaningful? Is the change within scope?

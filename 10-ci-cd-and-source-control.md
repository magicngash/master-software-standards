# 10 — Source Control, Code Review and CI

Keep source, configuration templates, migrations, tests and documentation in version control. Never commit secrets, private keys, production data or customer exports.

Use meaningful commits and descriptive branches. Protect the main branch where available; require review and passing checks for material production changes. Tag or otherwise identify production releases.

## Code review
Review correctness, security, privacy, maintainability, test coverage, performance and unintended scope. Reviewers must understand the change; approval is not a rubber stamp. Seek independent review for high-risk changes.

## Continuous integration
Automate formatting/linting, unit/integration tests, build checks, dependency scanning and secret scanning where practical. Fail required checks when they fail. Protect CI credentials and limit workflow permissions.

Use trusted registries and pinned/locked dependencies. Review dependency changes and generated code. Restrict who can publish packages and modify release workflows.

Keep changes small enough to review. Emergency fixes must be documented and reviewed retrospectively. Ensure the deployed commit can be identified.

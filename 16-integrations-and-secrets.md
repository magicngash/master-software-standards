# 16 — Third-Party Integrations and Secrets Management

Before integrating a provider, document business need, data shared, permissions, security posture, availability, support, pricing/quotas, data location, retention, subprocessors, exit options and failure impact. Review terms and privacy implications.

Store credentials in a secret manager or protected environment variables. Use separate credentials per environment/service. Grant minimum scopes. Rotate credentials when exposure is suspected or personnel change. Never put privileged credentials in client code, repositories, issue trackers or logs. Revoke unused/compromised credentials promptly.

Use timeouts, bounded retries, idempotency, signature verification, schema validation and clear error handling. Assume providers can be unavailable, slow, compromised or return malformed data. Do not trust webhooks until authenticity and replay protections are checked.

## Payments and financial providers
Verify callbacks server-side. Reconcile internal state with provider references and settlement records. Never mark a transaction successful solely from a browser redirect. Prevent duplicate processing and preserve an auditable transaction history.

Review integration permissions periodically. Monitor API changes/deprecations. Maintain fallback/manual procedures for critical dependencies. Document how to disable an integration safely.

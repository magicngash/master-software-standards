# 08 — Identity and Access Management

## Authentication
Use established identity providers or maintained authentication libraries. Do not invent password cryptography. If managing passwords, use modern adaptive password hashing. Require MFA for privileged accounts where supported. Design recovery so it does not become an account-takeover shortcut.

## Authorisation
Define roles from real responsibilities. Enforce authorisation server-side for every request and resource. Deny by default. Check ownership and tenant membership on every object access—not merely at login.

## Sessions
Use secure, HTTP-only, appropriately same-site cookies where applicable; protect against session fixation and CSRF. Rotate sessions after authentication or privilege changes. Expire idle and long-lived sessions according to risk. Revoke sessions after password reset, account disablement or suspected compromise.

## Privileged access
Separate routine and administrative accounts where practical. Restrict admin functions, log their use and review privileged membership. Protect emergency access credentials. Require additional confirmation for high-impact actions.

## Lifecycle and testing
Provision only after approval. Change access when roles change and revoke promptly when engagement ends. Review dormant accounts and third-party access.

Test horizontal/vertical privilege escalation, object-ID manipulation, tenant switching, revoked sessions, recovery flows and unauthorised exports.

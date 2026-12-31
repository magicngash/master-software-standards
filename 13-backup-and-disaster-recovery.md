# 13 — Backup and Disaster Recovery

Each project defines:
- **RPO:** maximum acceptable data loss measured in time.
- **RTO:** target time to restore service.
- Backup frequency and retention.
- Recovery owner, access requirements and escalation path.

Set targets based on business impact; do not copy arbitrary numbers.

Back up databases and critical configuration using supported mechanisms. Protect backups with encryption and access controls. Keep backup credentials separate from ordinary application credentials. Consider an isolated copy for high-impact systems. Include files, object storage and critical integration settings. Monitor backup success/failure.

A backup is not proven until restored. Test restoration on a risk-appropriate schedule and after material platform changes. Verify record counts, relationships, permissions, application behaviour and consistency.

Document failure scenarios, decision authority, communications, restore sequence, infrastructure dependencies, validation and return-to-normal steps. Identify dependencies that backups alone cannot recover.

For financial systems, reconcile recovered records against authoritative external statements/references, preserve audit history and prevent duplicate processing after recovery.

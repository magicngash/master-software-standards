# 01 — Engineering Principles and Quality Attributes

1. Solve a defined user or business problem; connect features to measurable acceptance criteria.
2. Prefer proven, understandable technology. Add complexity only to meet a real constraint.
3. Build security and privacy into design, not as last-minute polish.
4. Apply least privilege to users, services, developers and deployment identities.
5. Fail safely: errors must not leak secrets, corrupt records or falsely report success.
6. Make important actions traceable: who, what, when and which record.
7. Design for change and recovery; keep components understandable and releases reversible.
8. Automate repeatable checks and operational work where reliable.
9. State assumptions, uncertainty and limitations honestly.
10. Measure before optimising.

For each project, define relevant targets for security, reliability, performance, scalability, maintainability, usability, accessibility and portability. Use measurable targets where possible.

Record material architecture decisions and rejected alternatives. Do not claim a system is “enterprise-grade”, “secure”, “compliant” or “scalable” without defining the claim and providing evidence.

**Practical default:** a simple modular application, managed database, separate environments, automated backups and meaningful tests. Add microservices, queues or complex infrastructure only when justified by measurable needs.

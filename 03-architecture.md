# 03 — Architecture and Design Standard

## Design process
1. Define users, outcomes, functional and non-functional requirements, constraints and dependencies.
2. Map system context: people, applications, services, data stores, third parties and trust boundaries.
3. Define components, responsibilities, data ownership, interfaces and failure behaviour.
4. Evaluate security, privacy, availability, performance, cost, operability and vendor lock-in.
5. Record significant decisions and revisit them when assumptions change.

## Expectations
- Separate presentation, business rules, data access and integrations.
- Enforce critical rules in trusted server-side components or database constraints, not only in UI code.
- Give components clear responsibilities and owners.
- Identify authoritative sources for important data.
- Define explicit contracts and version interfaces deliberately.
- Design for timeouts, retries, partial failures, duplicate messages and provider outages.
- Use idempotency where retries could cause harmful duplicate effects.
- Avoid unnecessary microservices and distributed transactions in small products.
- Document data flows, trust boundaries, sensitive data and external processors.

## Architecture decision record
Capture title, date, status, context, decision, alternatives, consequences, security/privacy implications and review trigger.

Use a context diagram for every non-trivial system. Add component, deployment and data-flow diagrams where they clarify responsibilities or risks. Keep diagrams aligned with the deployed system.

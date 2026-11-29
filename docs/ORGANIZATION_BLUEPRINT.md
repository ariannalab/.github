# Organization & Governance Blueprint

Version 0.1 — founding proposal.

## Mission and structure

Arianna Lab originates from Pyragogy and explores patient-centred health continuity. Separate responsibilities and research questions before separating runtime services.

```mermaid
graph TD
 P[Pyragogy] --> L[Arianna Lab]
 L --> C[Core Platform]
 L --> M[Memory Architecture]
 L --> S[Privacy and Security]
 L --> R[Clinical Research]
 L --> I[Interoperability]
 L --> A[Local Intelligence]
 L --> H[Human Experience]
```

## Repository strategy

| Repository | Scope | Stage |
|---|---|---|
| .github | Foundation | Initial |
| arianna-memory | Memory tiers and provenance | Proposed next |
| arianna-privacy | De-identification and security | Proposed next |
| arianna-research | Protocols and evaluation | Proposed next |
| arianna-core | Existing application, eventual transfer | Deferred |
| arianna-vault | Custody and portability | Deferred |
| arianna-local-ai | Local inference | Deferred |
| arianna-interoperability | FSE and FHIR research | Deferred |
| arianna-design | UX and accessibility | Deferred |
| arianna-infrastructure | Deployment | Deferred |

Keep the existing application in pyragogy/Arianna.ai until a separate migration decision. Start with a modular monolith; extract services only for demonstrated needs. Define versioned contracts and ownership before integration.

## Standard repository structure

README, CHARTER, ROADMAP, CONTRIBUTING, SECURITY, LICENSE, CODEOWNERS when maintainers are assigned, docs/architecture, docs/research, docs/decisions, specifications, prototypes and tests as applicable.

## Research architecture

The proposed memory layer distinguishes source, working, episodic, semantic, reflective and shared memory. Shared memory may be an authorized view rather than a separate store. AI receives minimized, de-identified projections through a mandatory gateway; it must not own the memory. These are hypotheses, not validated implementation claims.

## Migration gate

Inventory dependencies, upstream licenses, deployment hooks, credentials and access. Establish backup and rollback; test in isolation. Obtain owner approval before changing production.

## Open questions

Group leadership, legal structure, research authorship, clinical review capacity, data governance and funding remain open.

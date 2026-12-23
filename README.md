# Luca Sepe

## Independent Software Engineer & Architect

*Technical Discovery · System Design · Architecture Reviews*

I help teams scope a first release, design APIs and review failure paths in distributed systems. I build Go libraries and backend services.

Each engagement includes **a bespoke engineering handbook**. I document the options we considered, why I recommend one approach and how your team can test it. We walk through the handbook together so you can use it during implementation and future reviews.

### Sample handbook · Industrial maintenance

[Designing a Knowledge Infrastructure for Industrial Maintenance (PDF, 15 pages)](industrial-maintenance.pdf)

A fictional maintenance team wants an AI assistant. Before recommending an investment, I design a pilot to check whether the search service can find an approved document for the right equipment revision. The handbook includes sequence diagrams, a withdrawal test and criteria for deciding whether to fund the next phase.

## Engineering experience

- I designed Kubernetes controller recovery logic that records an external write attempt before sending it, so the controller can detect an unresolved operation after a restart.
- I generated Go types and Kubernetes validation rules from JSON Schema, preserving the difference between an omitted field and an explicit zero.
- I designed and built a portal service that resolves dependent REST calls and uses `jq` to assemble widgets.
- I built shared Go packages for request context, event delivery, caching and code generation.

## System design and case studies

I write independent architecture case studies on idempotency, failure recovery,
API composition, schema evolution and knowledge retrieval.

Each study explains the constraints, compares design options and shows how
to test the assumptions behind the proposed solution.

[Technical books](https://leanpub.com/u/lucasepe) · [Consulting and case studies](https://lucasepe.dev) · luca.sepe@gmail.com

[How I work](https://lucasepe.github.io/lucasepe/) · [One-page profile (PDF)](professional-profile.pdf)

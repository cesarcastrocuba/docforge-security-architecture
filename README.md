# DocForge security architecture examples

Worked security architecture cases from the *Security Architecture Handbook*, each with the documents a security team writes
for it, built with [DocForge](https://github.com/cesarcastrocuba/docforge) and its
security and architecture packs.

Every case happens in the handbook's reference retailer, Quillmere Retail Group, the same
fictitious company as the
[enterprise](https://github.com/cesarcastrocuba/docforge-enterprise-architecture),
[solutions](https://github.com/cesarcastrocuba/docforge-solutions-architecture) and
[software architecture](https://github.com/cesarcastrocuba/docforge-software-architecture)
examples, so the documents of one case are the context of the next.

The library has a case site for each of its handbooks.
Architecture: [enterprise architecture](https://cesarcastrocuba.github.io/docforge-enterprise-architecture/), [solutions architecture](https://cesarcastrocuba.github.io/docforge-solutions-architecture/) and [software architecture](https://cesarcastrocuba.github.io/docforge-software-architecture/).
Security: security architecture (this site), [secure software delivery](https://cesarcastrocuba.github.io/docforge-secure-software-delivery/) and [detection and response](https://cesarcastrocuba.github.io/docforge-detection-response/).
AI: [AI governance](https://cesarcastrocuba.github.io/docforge-enterprise-ai-governance/), [AI systems architecture](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/) and [AI software engineering](https://cesarcastrocuba.github.io/docforge-ai-software-engineering/).
Data: [data governance](https://cesarcastrocuba.github.io/docforge-data-governance/), [data architecture](https://cesarcastrocuba.github.io/docforge-data-architecture/) and [data engineering](https://cesarcastrocuba.github.io/docforge-data-engineering/).
The [library](https://cesarcastrocuba.github.io/handbooks-hub/) lists the handbooks and their cases.

## Cases

Eight cases follow the same retailer from July 2024 to December 2026, and a decision in one can become a problem in another: the store gateways of the first case, for example, leave a gap in the recovery plan of the fifth.

| Case | The question | Documents |
| --- | --- | --- |
| [Zero trust access in stores](cases/store-zero-trust/case.md) | How can every store session be decided by person and device without stopping trading when the store link fails? | Reference architecture, ADR, migration plan, presentation |
| [Card data environment and payment page scripts](cases/payment-page-cde/case.md) | How can the acquired stores leave PCI DSS scope and the payment page run only approved scripts before the assessment? | Threat model, security requirements, architecture review, presentation |
| [Day-1 security for the acquired chain](cases/acquired-chain-day-one/case.md) | How can both estates be protected from closing day without joining them too early or too late? | Control matrix, gap analysis, roadmap, presentation |
| [Security guardrails for the second cloud migration wave](cases/cloud-wave-guardrails/case.md) | How can 31 applications move to the cloud on schedule without a review each and without arriving exposed? | ADR, principles, control matrix, readiness review, presentation |
| [Cyber recovery vault for important business services](cases/cyber-recovery-vault/case.md) | How can central systems recover within 24 hours when production identity, the cloud organization and the keys may all be lost? | Business case, cyber recovery plan, exercise plan, presentation |
| [Security of the customer service assistant](cases/customer-assistant/case.md) | How can an assistant act on a customer's orders and vouchers when any text it reads may be an instruction to do something else? | ADR, threat model, data architecture, presentation |
| [Delegated authority for the contact-centre agent](cases/contact-centre-agent/case.md) | Under whose authority should an agent act for a person, so that whatever the content it reads tells it, it can do no more than that person within limits the model cannot change? | ADR, threat model, reference architecture, control matrix, presentation |
| [AI agents on employee laptops](cases/agents-on-laptops/case.md) | How can employees use agents that work with their files, when any document may contain an instruction and personal agents already hold keys to company accounts? | ADR, threat model, technology standards, presentation |

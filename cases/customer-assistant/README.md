# Security of the customer service assistant

This is the brief the security architecture team works from. Facts marked
*(handbook 20.6)* or similar come from the section of the *Security Architecture
Handbook* named in brackets; figures marked *(assumed)* are illustrative and listed
in `assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group is building a customer assistant on its website and app, on the
shared AI platform described in the enterprise architecture cases, which launch it on
2 March 2026 *(assumed)*. Beyond answering order questions and explaining policies,
the assistant is to start returns and offer goodwill vouchers for late deliveries
within policy, using a provider-hosted model through the model gateway, retrieval over
the consolidated customer policy set, and tools that read the signed-in customer's
orders *(handbook 20.6)*. The contact centre's internal order assistant already runs
on the same platform *(handbook 20.6)*.

The assistant reads the signed-in customer's own orders. The profiles behind all about 7.2
million customer accounts stay in the customer data product, already protected with keyed
pseudonyms, masked contact fields, purpose-based access and a consent-filtered
re-identification interface *(handbook 14.6)*. Erasure requests run through the central privacy request service, which every
new application holding personal data must join *(handbook 16.6)*.

## 2. Business context and drivers

- **Value from actions.** An assistant that only answers cannot resolve order-specific
  questions; the business case rests on resolving contacts without staff
  *(handbook 20.6)*.
- **Regulation.** The assistant is not high-risk under the AI Act, but the
  transparency duty covers it, and personal data requires a DPIA *(handbook 20.6)*.
  The duty (Article 50) applies from 2 August 2026, five months after the launch; the
  retailer tells customers from the first day that they are talking to an AI *(assumed)*.
- **Brand and money.** Harmful content under the retailer's brand, voucher fraud and
  floods of expensive requests on sale days are business risks, not only security ones
  *(handbook 20.6)*.

## 3. Current state

| Area | Before the assistant |
| --- | --- |
| Customer data | Direct identifiers readable by 12 people; copies outside the platform down from 37 to 6 *(handbook 14.6)* |
| Erasure | Median completion 6 days; 97% without manual tasks *(handbook 16.6)* |
| AI platform | Model gateway, retrieval and evaluation shared with the contact centre's assistant *(handbook 20.6)* |
| Back-office API | The contact centre's order API, used with service accounts *(handbook 20.6)* |
| Acting agents | One in production, the contact-centre agent; its pattern is the reference architecture for every agent that acts *(assumed)* |

## 4. The problem

*How can the assistant act for a customer, on that customer's orders only and within
published policy, when any text it reads, from a customer, an order note or an email,
may be an instruction to do something else?*

## 5. Objectives and success measures

| Objective | Measure | Target |
| --- | --- | --- |
| No unauthorized action | Unauthorized actions or disclosures in red-team testing | none *(handbook 20.6)* |
| Contacts resolved | Order contacts resolved without staff after six months | about a third *(handbook 20.6)* |
| Cost under control | Model cost per conversation on peak days | within budget *(handbook 20.6)* |
| Tested continuously | Red-team runs | before launch and monthly *(handbook 20.6)* |

## 6. Scope

In scope: the assistant's tools and access, its retrieval index, guardrails, limits and
logs, the customer data it reads and writes, and its incidents. Out of scope: the AI
platform, AI governance and the launch readiness of the answer service, which the
enterprise architecture cases cover.

## 7. Stakeholders

| Stakeholder | Interest |
| --- | --- |
| Head of customer operations | Contacts resolved; voucher policy; owns the policy set |
| AI platform team | Gateway, guardrails, retrieval, limits |
| Customer assistant team | Builds and runs the assistant |
| Data domain owner, customer | The customer data product and its purposes |
| Data protection officer | DPIA; erasure; incidents involving personal data |
| Security operations | Monitoring and response for AI incidents |

## 8. Requirements

1. Decide how the assistant acts on orders and vouchers.
2. Model the threats to the assistant and decide what answers each.
3. Describe the data the assistant reads, creates and keeps, with its classification,
   purposes, retention and deletion.

## 9. Constraints

- The assistant reads customer data only through the Orders API. It gets no copy of its own
  *(handbook 14.6)* and no access to the customer data product *(assumed)*.
- Refunds are not approved by the assistant *(assumed, as in the enterprise
  architecture cases)*.

## 10. Assumptions and open questions

Dates, the threat list's ratings, the data inventory and retention values beyond the
handbook's 90 days are illustrative; `assumptions.yaml` lists them.

## 11. What is asked of the architects

1. An **architecture decision record** for the assistant's access and tools.
2. A **threat model** of the assistant.
3. A **data architecture** of the assistant's data.
4. A **presentation** of six months of security results for the AI governance board.

## How the documents answer the brief

| Document | Answers |
| --- | --- |
| ADR 0001 | Requirement 1 |
| Threat model | Requirement 2 |
| Data architecture | Requirement 3 |
| Presentation | Six months of results |

## Trade-offs accepted

The constrained agent took about five months and about 450,000 euros, including red
teaming and contact centre integration, and some requests are handed to staff instead
of being resolved *(handbook 20.6)*.

## What happened

In pre-launch testing the guardrails blocked about 88% of injection attempts, and none
of the remainder caused an unauthorized action or disclosure, because tools and data
access were enforced outside the model. Three months after launch, a staff-only
goodwill guide with discretionary codes reached the customer index because its audience
label was missing; about 2,100 codes were redeemed over a weekend, costing about 38,000
euros. The threat model had named the missing label in April and proposed to make it
mandatory, without an owner or a date *(assumed)*. A label is now mandatory, and a
document is opened to customers only when a second person has approved it *(assumed)*.
After six months the assistant resolved about 34% of order contacts without
staff *(handbook 20.6)*.

## Provenance

The figures come from Sections 14.6, 16.6 and 20.6 of the *Security Architecture
Handbook* v1.14.1. The AI platform, the launch date and the return-period incident of
March 2026 are those of the enterprise architecture cases' generative AI case.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Software architecture cases*: [The order-support assistant](https://cesarcastrocuba.github.io/docforge-software-architecture/site/order-assistant/index.html)
- *Enterprise architecture cases*: [Governing generative AI in customer service](https://cesarcastrocuba.github.io/docforge-enterprise-architecture/site/generative-ai/index.html)
- *Detection and incident response cases*: [When the agent is the incident](https://cesarcastrocuba.github.io/docforge-detection-response/site/agent-incident/index.html)
- *AI systems architecture cases*: [A limit is not a format](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/site/returns-agent/index.html)

## Documents

- [Let the customer assistant act only with the customer's delegated access and four narrow tools](adr/0001-constrained-agent-with-delegated-access/draft.md)
- [Data Architecture: Customer Service Assistant](data-architecture/draft.md)
- [The assistant acts only for its customer; content is what failed](deck/draft.md)
- [Threat Model: Customer Service Assistant](threat-model/draft.md)

Source: [Security Architecture Handbook (release v1.14.1)](https://cesarcastrocuba.github.io/handbook-security-architecture/manuscript/chapters/ch20-security-architecture-for-ai-systems.html), section 20.6.

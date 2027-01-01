# Data Architecture: Customer Service Assistant

*What the assistant reads, creates and keeps: ownership, purposes, content, logs and erasure*

2026-06-26
<a id="sec-scope"></a>

# Scope

This document describes the data of the customer assistant on Quillmere's website and app: what it reads, what it creates, who owns each part, for which purpose it is used, how long it is kept and how it is deleted. The assistant answers order questions, explains policies, starts returns and offers goodwill vouchers for late deliveries within policy [1]. Its access design is recorded in the decision record and its threats in the threat model; this document is the data view the data protection officer asked for as input to the DPIA, which personal data made necessary [1] and which was signed on 6 February 2026, before the launch [2].

The assistant brings no new source of customer data. It reads orders through the tool gateway and the Orders API with a token derived from the customer's own session. Name, address and contact details reach it only as they stand on those orders. It has no tool and no token for the customer data product, which holds the profiles of about 7.2 million customers behind keyed pseudonyms, masked contact fields and purpose-based access [3]. What it does create is new: conversations, tool call records and a customer-facing index of policy content. These are the subject of most of this document.

Out of scope: the customer data product's own design, the AI platform's shared components and the model provider's processing, which its contract governs.

This document follows DAMA-DMBOK, 2nd edition (revised 2024). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-data_domains_and_ownership"></a>

# Data Domains and Ownership

Four domains own the assistant's data. **Customer service** owns conversations, tool call records, case emails, policy documents and the customer index; the head of customer operations is accountable for them, and the customer assistant team and the customer service content team are their stewards. **Customer** owns the analytics pseudonym and the erasure receipts; the data domain owner decides which purposes may read which fields of the customer data product [3]. **Commerce** owns orders and order notes. **Security** owns the audit log that all acting agents share, in which the tool gateway records each call; the assistant can neither read nor change it. Goodwill vouchers sit with the voucher service, which applies the published policy; the assistant only requests them.

<a id="tbl-data-ownership"></a>**Table 1.** Entities per domain

| Domain | Entities | Owners | Stewards |
| :--- | ---: | :--- | :--- |
| Commerce | 2 | Head of customer operations, Head of e-commerce | Order platform team, Voucher service team |
| Customer | 1 | Data protection officer | Privacy team |
| Customer service | 6 | Head of customer operations | AI platform team, Contact centre operations, Customer assistant team, Customer service analytics, Customer service content team |
| Security | 1 | Security operations lead | AI platform team |
| **Total** | **10** |  |  |

Ownership of policy content matters more here than in most systems: what the assistant tells a customer about returns or vouchers is, in practice, binding. The owner of a policy document therefore decides its audience, and the index pipeline acts on that decision without interpreting it.

<a id="sec-conceptual_model"></a>

# Conceptual Model

A **conversation** belongs to one signed-in **customer** and one session. It contains the customer's **messages**, the assistant's **answers**, the **sources** each answer used and the **tool calls** made, each with its parameters and result. A tool call refers to an **order** or a **goodwill voucher** by identifier and never copies the order's content into the record beyond what the answer showed.

A **policy document** is a version of a published rule, such as the returns policy or the goodwill policy for late deliveries, with an owner, an effective date and an **audience**: customers, staff or both. A **customer index passage** is a section of a policy document whose audience includes customers, embedded for retrieval and linked to the document version it came from.

**Order notes** and **case emails** are text that customers, couriers and staff write about an order. They are personal data and third-party text at once: the tool gateway fetches them with the customer's token and sends them to the summarizer, which passes a structured summary forward; the orchestrator never holds the raw text [1].

<a id="sec-purposes"></a>

## Purposes

Each use of the data has one stated purpose, registered in the purpose catalogue that governs the customer data product [3].

<a id="tbl-purposes"></a>**Table 2.** Purposes of processing

| Purpose | Data | Legal basis (as recorded in the DPIA) |
| :--- | :--- | :--- |
| Serve the customer in the conversation | The customer's own orders with the contact details on them, order notes, case emails | Contract |
| Keep evidence of answers and actions | Conversations and tool call records, 90 days | Legitimate interest |
| Investigate abuse and incidents | The same records, by security operations; the tool gateway's audit records, 13 months for returns and vouchers | Legitimate interest |
| Improve answers | Conversations under a customer-service-analytics pseudonym, 13 months | Legitimate interest, with objection honoured |
| Keep voucher records | Vouchers issued, with the order | Legal obligation (financial records) |

The purposes and their bases are the case's own, set by the data protection officer in the DPIA [2]. The assistant never asks for special categories of personal data, but customers type them, such as a health reason for a late return. The DPIA treats them as incidental: they are not used for any purpose, they leave the analytics extract through the same screening that removes contact details, and they are deleted with the conversation.

<a id="sec-volumes"></a>

## Volumes

<a id="tbl-assistant-volumes"></a>**Table 3.** Volumes (illustrative)

| Flow or store | Volume | Peak |
| :--- | :--- | :--- |
| Conversations | About 60,000 a month, out of about 95,000 order contacts | About three times the daily average on sale days |
| Tool calls | About 1.5 per conversation | Return period after peak season |
| Conversations held at any time | About 180,000 (90 days) | After peak season |
| Policy documents in the customer index | About 45 of the authoritative set that replaced 140 scattered documents | Grows with services and countries |

<a id="tbl-data-catalog"></a>**Table 4.** Data entity catalog

| Entity | Domain | Owner | Steward |
| :--- | :--- | :--- | :--- |
| Agent audit record | Security | Security operations lead | AI platform team |
| Analytics extract | Customer service | Head of customer operations | Customer service analytics |
| Case email | Customer service | Head of customer operations | Contact centre operations |
| Conversation | Customer service | Head of customer operations | Customer assistant team |
| Customer index passage | Customer service | Head of customer operations | AI platform team |
| Erasure receipt | Customer | Data protection officer | Privacy team |
| Goodwill voucher | Commerce | Head of customer operations | Voucher service team |
| Order and order notes | Commerce | Head of e-commerce | Order platform team |
| Policy document | Customer service | Head of customer operations | Customer service content team |
| Tool call record | Customer service | Head of customer operations | Customer assistant team |

<a id="tbl-data-classification"></a>**Table 5.** Entity classification and lifecycle

| Entity | Classification | System of record | Retention | Quality dimensions |
| :--- | :--- | :--- | :--- | :--- |
| Agent audit record | Restricted | Agent audit log | 13 months for returns and vouchers; 90 days for reads | Completeness, Accuracy |
| Analytics extract | Confidential | Data platform | 13 months under a pseudonym | Completeness, Validity |
| Case email | Restricted | Customer service case system (read through the Orders API) | Case retention rules then deleted with the case | Completeness, Timeliness |
| Conversation | Restricted | Conversation log store | 90 days then deleted | Completeness, Timeliness |
| Customer index passage | Internal | Customer policy index | Rebuilt from approved documents | Consistency, Timeliness |
| Erasure receipt | Confidential | Privacy request service | As the privacy request service | Completeness, Timeliness |
| Goodwill voucher | Confidential | Voucher service | As financial records (legal obligation) | Accuracy, Uniqueness |
| Order and order notes | Confidential | Orders API | Order retention rules then personal fields anonymized | Accuracy, Completeness |
| Policy document | Internal | Content management system | Until replaced; versions 2 years | Validity, Completeness |
| Tool call record | Restricted | Conversation log store | 90 days with its conversation | Completeness, Accuracy |

<a id="sec-data_flows_and_lineage"></a>

# Data Flows and Lineage

[Figure 1](#fig-assistant-data) shows the flows. The customer assistant process stands for the orchestrator, the model gateway, the summarizer and the tool gateway, which the threat model separates; here they are one process because they share one store of record, the conversation log. The assistant writes to two systems of record, both through its tools and both after the customer confirms: a return request to the Orders API and a voucher request to the voucher service. The policy engine decides on both before the tool gateway sends them.

<a id="fig-assistant-data"></a>

![Content authors publish policy documents to the policy set. The index pipeline reads documents whose audience includes customers and writes passages to the customer policy index, which the customer assistant reads. The customer exchanges messages with the assistant. The assistant reads the customer's own orders with their notes and case emails from the Orders API with the customer's token, sends prompts to the model provider and writes conversations and tool calls to the conversation logs. The privacy request service sends a deletion event to the deletion handler, which deletes the customer's conversations.](draft_files/diagram-1.svg)

Figure 1. Data flow diagram: Customer assistant data flow

Lineage is kept at two points. Every answer records the passages it used, each linked to a policy document version, so a disputed answer can be traced to the text the assistant was given; this is how the return-period incident of March was traced to the acquired business's documents within a day [2]. Every tool call records the order or voucher identifier, the token's subject and the result, so a voucher can be traced to the conversation that requested it and the policy rule that allowed it.

<a id="sec-master_and_reference_data"></a>

# Master and Reference Data

The assistant reads order master data, with the contact details on it, and never changes it; its only writes are return and voucher requests, which the order platform and the voucher service record as their own data. Customer identity comes from the customer identity service; the token exchange puts the verified account identifier in every call, and that identifier, not an email address, keys the conversation logs. The choice follows the household-deletion failure of the privacy request service, where matching by shared email addresses deleted other customers' history [4].

Policy documents are the assistant's reference data. The customer service content team owns the policy set; each document version has an owner, an effective date, an expiry date and an audience. Since version 1.1, the index is built only from this set, and a document that is retired or superseded there leaves the index at the next build [2]. Since version 1.2, the audience is mandatory: the content management system will not publish a document without it, and the pipeline excludes any unlabelled document from every index, not only the customer one [1].

<a id="sec-data_quality"></a>

# Data Quality

For this assistant, quality of the policy content is a security property: a wrong passage gives away money, as the weekend of discretionary codes showed [1].

<a id="tbl-assistant-quality"></a>**Table 6.** Quality measures of the assistant's data

| Dimension | Measure | Threshold | Owner |
| :--- | :--- | :--- | :--- |
| Validity | Policy documents with an audience label | 100%; unlabelled documents are excluded | Customer service content team |
| Validity | Documents for customers with a second approval and no canary | 100%, checked at each build | Customer service content team |
| Timeliness | Time from retiring a document to its removal from the index | Next nightly build | AI platform team |
| Consistency | Index passages whose source version is current in the policy set | 100%, checked at each build | AI platform team |
| Completeness | Answers with their sources and tool calls logged | 100% | Customer assistant team |
| Accuracy | Vouchers issued that match a published policy amount | 100%, enforced by the policy engine | Voucher service team |

The thresholds are the case's own [2]. A failed consistency check stops the index build and keeps the previous index, so a broken source never reaches customers.

<a id="sec-metadata"></a>

# Metadata

Each entity above is registered in the data catalogue with its owner, steward, classification, purpose and retention. Policy documents carry their own business metadata in the content management system: owner, effective and expiry dates, audience and, since version 1.2, a canary phrase. The handbook's fix puts canary phrases in staff-only content [1]; here the content management system inserts one into every new document, whatever its label. The phrase comes out only when the owner has set the audience to customers and a second person from the customer service content team has read the text and approved that audience. Documents made from a staff template or kept in a staff folder never lose it.

The canary and the label catch different mistakes. An unlabelled document never enters an index, so its canary is not needed. A staff guide that its owner labels "customers" by mistake still carries the phrase, and the index pipeline refuses any document with one and tells its owner the same night. If a passage with a canary reaches a customer all the same, the output guardrail stops the answer and alerts security operations at any hour. Neither catches staff text pasted into a real customer document; the quarterly review of index sources looks for that [2].

<a id="sec-security_and_classification"></a>

# Security and Classification

Conversations, tool call records and case emails are **restricted**: they can hold anything a customer types, including details of other people, and they show what the customer bought and returned. Orders and vouchers are **confidential**. Policy documents and index passages are **internal**, although customer-facing passages are published to customers in answers; staff-only documents are internal and must never be indexed for customers.

<a id="tbl-assistant-access"></a>**Table 7.** Access by role

| Role | Conversations | Orders, notes, case emails | Customer index | Policy set | Audit log |
| :--- | :--- | :--- | :--- | :--- | :--- |
| The assistant, in a session | Write its own | Read the customer's own, by token | Read | — | — |
| Customer assistant team | Read for support cases, audited | — | Read | — | — |
| Security operations | Read for incidents, audited | — | Read | — | Read |
| Customer service analytics | Pseudonymized extract | — | — | — | — |
| Customer service content team | — | — | — | Own | — |
| AI platform team | — | — | Administer | Read | Operates the store; cannot change records |

Reads of conversations are audited, as reads of restricted columns are in the customer data product [3]. The pseudonymized extract for analytics uses a key specific to customer service analytics, so it cannot be joined to marketing or fraud outputs without authorization [3]. Payment card numbers typed into a conversation are masked by the input guardrail before any model call and before logging, so they reach neither the model provider nor the logs; the assistant has no tool that returns payment data.

Prompts sent to the model provider contain the signed-in customer's own data, the notes on their orders and their case emails, which couriers, staff or other people may have written and which can name them, and policy passages. The contract excludes training on prompts and requires processing in the EU; this document takes those terms as given [2].

<a id="sec-retention_and_lifecycle"></a>

# Retention and Lifecycle

Conversations and tool call records are kept for 90 days [1] and then deleted, not archived. Order notes and case emails stay in their own systems under their own retention; the assistant keeps no copy, and what an answer quotes from their summary falls under the 90 days. Vouchers and returns are recorded by the systems that issue them, under financial and order retention, so their evidence does not depend on the logs. The tool gateway also writes each call to the audit log all acting agents share: account and order identifiers, tool, parameters, policy decision and result, without conversation text. Returns and vouchers stay there for 13 months, reads for 90 days. A conversation that becomes evidence in an incident, a complaint or a legal claim is copied to the case under a recorded legal hold, which an erasure request does not override while the claim lasts; the copy is deleted when the hold ends.

Erasure requests reach the assistant through the deletion event of the privacy request service, which every new application holding personal data must support to pass architecture review [4]. The deletion handler removes the customer's conversations and tool call records by verified account identifier and returns a receipt as evidence; the privacy request service completes requests with a median of six days, and the assistant's handler acts within a day of the event [2]. The pseudonymized analytics extract, kept for 13 months, follows the same event: the handler deletes the customer's rows under the analytics pseudonym, which the customer data product resolves for it. The audit records of returns and vouchers stay until their 13 months end, because they are the evidence against voucher abuse; the DPIA records that decision and the customer is told in the receipt. Backups of the log store expire after 35 days, and the deletion log is reapplied after any restore, as the privacy request service requires [4].

Index passages have no retention of their own: they exist while their source version is current and are rebuilt, not edited.

<a id="sec-integration_and_interoperability"></a>

# Integration and Interoperability

The assistant integrates through existing contracts: the tool gateway with delegated tokens for the Orders API and the voucher service, the voucher service's policy engine and the privacy request service's deletion event. Outside its 90-day logs it keeps customer data in two places: the pseudonymized analytics extract, for 13 months, and the audit records of returns and vouchers, also for 13 months. Both are registered in the catalogue with an owner and a retention, so neither is one of the unofficial copies the customer data product spent nine months removing [3].

Two alternatives were rejected. Giving the assistant a nightly extract of orders would have made answers faster to build but created a new copy of personal data with its own deletion problem. Indexing the whole policy set and filtering at query time by audience would have kept one index, but a missing filter, like a missing label, would expose staff content; separate indexes by audience make the mistake visible at build time instead.

The two incidents since launch changed content controls, not this integration. In March, documents of the acquired business, outside the authoritative set, were still in the index; in June, a staff-only guide in the set had no audience label. Neither came from the assistant's access to customer or order data.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 20.6: Securing the customer service assistant*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch20-security-architecture-for-ai-systems.qmd
2. DocForge security architecture examples (2026). *Customer assistant case: illustrative assumptions*. https://github.com/cesarcastrocuba/docforge-security-architecture/blob/main/cases/customer-assistant/assumptions.yaml
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 14.6: Protecting the customer data product*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch14-data-security-architecture.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 16.6: Deletion across 150 applications*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch16-privacy-engineering-architecture.qmd

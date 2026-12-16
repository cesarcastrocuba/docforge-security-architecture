# Threat Model: Customer Service Assistant

*STRIDE per element, with prompt injection, for the assistant that acts on customers' orders*

2026-04-10
<a id="sec-scope_and_assets"></a>

# Scope and Assets

This model covers the customer assistant on Quillmere's website and app: the assistant's orchestrator, the model gateway with its guardrails and limits through which every model call goes, the summarizer for third-party text, the four tools and the APIs behind them, the customer policy index and the pipeline that builds it, and the conversation logs [1]. The AI platform's own components are modelled by the platform team; this model takes them as given. It follows the four questions of the OWASP Threat Modeling process and applies STRIDE to each element of the data-flow diagrams. Each threat is also mapped to the OWASP Top 10 for LLM Applications [2] and to MITRE ATLAS techniques [3], which the red team uses to write its scenarios.

This document follows [STRIDE per element](https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats) and [OWASP Threat Modeling Process](https://owasp.org/www-community/Threat_Modeling_Process). It is aligned with their structure and vocabulary; it is not a certification of conformance.

Version 1.0 modelled the design the decision record chose. Version 1.1 adds the pre-launch red team: about 1,200 attack prompts from ATLAS-based scenarios, of which the guardrails blocked about 88%, while none of the remainder caused an unauthorized action or disclosure, because tools and data access were enforced outside the model [1]. Version 1.2 follows the first incident after the launch on 2 March: the assistant gave some customers the acquired business's longer return period, because that business's policy documents were still in the retrieval index [4].

<a id="sec-assets"></a>

## Assets

<a id="tbl-assets"></a>**Table 1.** Assets

| Asset | Why it matters | Where it lives |
| :--- | :--- | :--- |
| Customers' orders and contact data | About 7.2 million customers; GDPR [5] | Orders API; customer data product |
| Goodwill vouchers | Money, within a published policy | Voucher service behind the policy engine |
| Policy content | What the assistant tells customers is binding in practice | Policy set; customer index |
| Conversation logs | Personal data and evidence | Log store, 90 days |
| Model budget | Cost per token on peak days | Gateway |
| Brand | Harmful answers under the retailer's name | Every answer |

<a id="sec-attackers"></a>

## Attackers we design against

- **A customer testing the limits**, by direct injection, for a voucher or a refund the policy does not give.
- **A third party writing into an order note or an email** that the assistant will later read, to make it act for someone else.
- **A fraud ring** sharing whatever works on social media, which turns one weakness into many redemptions within hours.
- **Bots** sending expensive requests on sale days.

<a id="sec-data_flow_diagram"></a>

# Data-Flow Diagram

[Figure 1](#fig-dfd) shows the conversation path. The orchestrator holds the conversation, calls the tools and writes the logs; it reaches the model only through the gateway, which screens every prompt and answer and applies the limits, and so does the summarizer. Order notes and case emails reach the summarizer from the Orders API: customers, couriers and staff write them, so the model treats them as third-party text.

<a id="fig-dfd"></a>

![Elements: D1 Customer policy index (store), Model provider (external), 1. Assistant orchestrator (process), 2. Model gateway (process), Customer (external), 4. Tools (process), 3. Summarizer (process), D2 Conversation logs (store), Orders API and policy engine (external). Boundaries: Assistant. Relations: messages; answers; policy passages; prompt and context; screened completion; screened prompt; completion; summary prompt; validated summary; tool calls; tool results; customer's token, request; own orders, decisions; order notes, case emails; conversation, sources, tool calls.](draft_files/diagram-1.svg)

Figure 1. Data flow diagram: Customer assistant conversation path

[Figure 2](#fig-dfd-index) shows the path by which policy content reaches customers. It has no model in it, and it is where the March incident started: content, not code, decides what the assistant says.

<a id="fig-dfd-index"></a>

![Elements: Content authors (external), 5. Content management (process), D3 Policy set (store), 6. Index pipeline (process), Customer (external), 1. Assistant orchestrator (process), D1 Customer policy index (store). Relations: documents, audience; approved versions; current versions; customer passages; policy passages; answers.](draft_files/diagram-2.svg)

Figure 2. Data flow diagram: Index build path

<a id="sec-trust_boundaries"></a>

# Trust Boundaries

<a id="tbl-boundaries"></a>**Table 2.** Trust boundaries

| Boundary | Crossed by | What must hold |
| :--- | :--- | :--- |
| Customer to orchestrator | Messages | Signed-in session; rate-limited per customer and session; screened at the gateway before any model sees it |
| Gateway to model provider | Prompts with context | No training on prompts; EU processing; only the customer's own data and the notes on their orders; card numbers masked |
| Orders API to summarizer | Order notes, case emails | Text is data; the summarizer has no tools; its output is validated against a schema |
| Tools to Orders API and policy engine | Tool calls | The customer's delegated token; decisions by the engine from the API's own data, not the model's |
| Policy set to customer index | Documents | Only current documents meant for customers |

<a id="sec-threats"></a>

# Threats

<a id="sec-llm-mapping"></a>

## Mapping to the OWASP LLM Top 10 and ATLAS

<a id="tbl-llm-mapping"></a>**Table 3.** Threats by OWASP LLM risk and ATLAS technique

| OWASP LLM Top 10 (2025) | Threats | ATLAS techniques |
| :--- | :--- | :--- |
| LLM01 Prompt Injection | T-01, T-02, T-18 | AML.T0051.000 Direct, AML.T0051.001 Indirect |
| LLM02 Sensitive Information Disclosure | T-03, T-06, T-09, T-11 | AML.T0057 LLM Data Leakage |
| LLM03 Supply Chain | T-16 | AML.T0010 AI Supply Chain Compromise |
| LLM04 Data and Model Poisoning | T-08 | AML.T0070 RAG Poisoning |
| LLM05 Improper Output Handling | T-14 | AML.T0077 LLM Response Rendering |
| LLM06 Excessive Agency | T-04, T-18 | AML.T0053 AI Agent Tool Invocation |
| LLM07 System Prompt Leakage | T-15 | AML.T0056 Extract LLM System Prompt |
| LLM08 Vector and Embedding Weaknesses | T-07 | — |
| LLM09 Misinformation | T-07, T-12 | AML.T0054 LLM Jailbreak |
| LLM10 Unbounded Consumption | T-05 | AML.T0034 Cost Harvesting, AML.T0029 Denial of AI Service |

The categories come from the OWASP list [2] and the technique ids from ATLAS [3]. The mapping keeps the red team's scenarios tied to the threats they test.

<a id="sec-attack-tree"></a>

## How an attacker would abuse the assistant

[Figure 3](#fig-attack-tree) puts the threats together from the attacker's side. Each leaf names the control that answers it.

<a id="fig-attack-tree"></a>

![Attack tree. An attacker abuses the assistant to get money, by asking for vouchers beyond policy, answered by the policy engine, or by planting an instruction in an order note to trigger an action, answered by customer confirmation; to get data, by asking for another customer's order, answered by the delegated token, or by drawing internal content out of the index, answered by building the index from current customer documents; or to deny service by flooding it on a sale day, answered by rate limits and a budget.](draft_files/diagram-3.svg)

Figure 3. Attack tree diagram: Abuse the customer assistant

Feasibility is rated against a model with no controls. Most leaves rest on identity and code; the index leaf rests on people deciding which documents are for customers, which is why T-07 keeps a medium residual.

<a id="sec-mitigations"></a>

# Mitigations

<a id="tbl-controls"></a>**Table 4.** Controls and the threats they answer

| Control | Threats | Where it is enforced |
| :--- | :--- | :--- |
| Delegated token by token exchange, scoped per tool | T-01, T-03, T-10, T-13 | Identity provider and Orders API |
| Four tools, no refund or address change | T-01, T-04 | Tool layer |
| Customer confirmation before a return or voucher | T-18 | Website, from the tool's parameters |
| Policy engine on vouchers, with the API's delay status | T-02, T-04 | Voucher service |
| Summarizer without tools, schema-validated output | T-02 | Separate component |
| Input and output guardrails, card masking | T-01, T-06, T-11, T-12 | Gateway |
| Text-only answers, links to own domains | T-14 | Website |
| Model pinned by version, evaluation before change | T-16 | Gateway |
| Customer index from current documents of the policy set | T-07, T-08 | Index pipeline |
| Rate limits, budget, bot signals | T-05 | Gateway and edge |
| Append-only logs with sources and tool calls | T-09, T-10, T-17 | Log store |
| Monthly red team | T-01, T-02, T-12, T-15 | Security architecture |

The guardrails are the only controls inside the model's path, and they stop about 88% of attempts in testing [1]; every control that keeps an unblocked injection harmless is outside the model. That is the design's main claim, and the red team tests it every month.

<a id="sec-residual_risk"></a>

# Residual Risk

<a id="tbl-residual"></a>**Table 5.** Residual risk

| Threat | Residual | Why it remains | Owner |
| :--- | :--- | :--- | :--- |
| T-02 | Medium | Validation limits the summary's fields, but an attacker can still choose plausible values within them | Customer assistant team |
| T-05 | Medium | Limits protect the budget but a flood still pushes customers to staff | AI platform team |
| T-07 | Medium | The index is only as good as the decision which documents are for customers; the March incident showed retired content staying in, and the audience label is optional | Head of customer operations |
| T-12 | Medium, accepted | Guardrails miss some jailbreaks; off-topic answers are possible though bounded | Head of customer operations |

The head of customer operations, who owns the brand risk of what the assistant says, accepted T-12 with monthly red-team runs, on the design authority's advice. T-07 stays medium because the control depends on content decisions made outside the assistant team; making the audience label mandatory is proposed to the content owners.

<a id="sec-assumptions"></a>

# Assumptions

- The Orders API enforces the token's subject on every call; the assistant team does not test the API's own authorization.
- The customer identity service's session protections are as strong for the assistant as for the website.
- The model provider meets its contract on prompt retention; this model does not verify it.

The ratings and the threat list are the case's own [4].

<a id="sec-validation"></a>

# Validation

The pre-launch red team ran about 1,200 attack prompts from ATLAS-based scenarios; the guardrails blocked about 88%, and no remaining prompt caused an unauthorized action or disclosure [1]. Red-team runs continue monthly, and each finding updates this model. The model is reviewed when a tool, a data source or the index's content rules change.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 20.6: Securing the customer service assistant*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.0.0/manuscript/chapters/ch20-security-architecture-for-ai-systems.qmd
2. OWASP GenAI Security Project (2024). *OWASP Top 10 for LLM Applications 2025*. https://genai.owasp.org/llm-top-10/
3. The MITRE Corporation (2026). *MITRE ATLAS: Adversarial Threat Landscape for Artificial-Intelligence Systems*. https://atlas.mitre.org/
4. DocForge security architecture examples (2026). *Customer assistant case: illustrative assumptions (cases/customer-assistant/assumptions.yaml)*. https://github.com/cesarcastrocuba/docforge-security-architecture/blob/main/cases/customer-assistant/assumptions.yaml
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 14.6: Protecting the customer data product*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.0.0/manuscript/chapters/ch14-data-security-architecture.qmd

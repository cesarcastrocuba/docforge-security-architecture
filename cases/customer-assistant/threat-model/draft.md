# Threat Model: Customer Service Assistant

*STRIDE per element, with prompt injection, for the assistant that acts on customers' orders*

2026-06-26
<a id="sec-scope_and_assets"></a>

# Scope and Assets

This model covers the customer assistant on Quillmere's website and app: the assistant's orchestrator, the model gateway with its guardrails and limits through which every model call goes, the summarizer for third-party text, the tool gateway with the four tools and the APIs behind them, the customer policy index and the pipeline that builds it, and the conversation logs [1]. The AI platform's own components are modelled by the platform team; this model takes them as given. It follows the four questions of the OWASP Threat Modeling process and applies STRIDE to each element of the data-flow diagrams. Threats that fall under a category of the OWASP Top 10 for LLM Applications [2] are mapped to it and, where one fits, to MITRE ATLAS techniques [3]; the red team uses both to write its scenarios.

This document follows [STRIDE per element](https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats) and [OWASP Threat Modeling Process](https://owasp.org/www-community/Threat_Modeling_Process). It is aligned with their structure and vocabulary; it is not a certification of conformance.

Version 1.0 modelled the design the decision record chose. Version 1.1 adds the pre-launch red team: about 1,200 attack prompts from ATLAS-based scenarios, of which the guardrails blocked about 88%, while none of the remainder caused an unauthorized action or disclosure, because tools and data access were enforced outside the model [1]. Version 1.2 follows the first incident after the launch on 2 March: the assistant gave some customers the acquired business's longer return period, because that business's policy documents were still in the retrieval index [4]. Version 1.3 follows the second. Over the weekend of 5 to 8 June a staff-only goodwill guide, published without an audience label, reached the customer index, and about 2,100 of its discretionary codes were redeemed at a cost of about 38,000 euros [1].

Version 1.2 had named that path. It rated T-07 as a medium residual, noted that the audience label was optional and proposed to make it mandatory; the proposal had no owner and no date, and the guide was published eight weeks later. Since version 1.3 every residual risk above low has both.

<a id="sec-assets"></a>

## Assets

<a id="tbl-assets"></a>**Table 1.** Assets

| Asset | Why it matters | Where it lives |
| :--- | :--- | :--- |
| Customers' orders and contact data | About 7.2 million customer accounts; GDPR [5] | Orders API; the customer data product, which the assistant cannot reach |
| Goodwill vouchers | Money, within a published policy | Voucher service behind the policy engine |
| Discretionary goodwill codes | Money outside the policy engine: whoever has a code can redeem it | Staff tool; until June 2026 also a guide in the policy set |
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

[Figure 1](#fig-dfd) shows the conversation path. The orchestrator holds the conversation, calls the tools and writes the logs; it reaches the model only through the gateway, which screens every prompt and answer and applies the limits, and so does the summarizer. The tool gateway fetches order notes and case emails with the customer's token, like any other order data, and hands them to the summarizer instead of the orchestrator. Customers, couriers and staff write them, so the model treats them as third-party text.

<a id="fig-dfd"></a>

![Elements: D1 Customer policy index (store), Model provider (external), 1. Assistant orchestrator (process), 2. Model gateway (process), Customer (external), 4. Tool gateway (process), 3. Summarizer (process), D2 Conversation logs (store), Orders API and policy engine (external). Boundaries: Assistant. Relations: messages; answers; policy passages; prompt and context; screened completion; screened prompt; completion; summary prompt; validated summary; tool calls; tool results; token for one API; own orders, decisions; order notes, case emails; conversation, sources, tool calls.](draft_files/diagram-1.svg)

Figure 1. Data flow diagram: Customer assistant conversation path

[Figure 2](#fig-dfd-index) shows the path by which policy content reaches customers. It has no model in it, and both incidents started there: in March with documents that should have been retired, in June with a document that nobody had labelled.

<a id="fig-dfd-index"></a>

![Elements: Content authors (external), 5. Content management (process), D3 Policy set (store), 6. Index pipeline (process), Customer (external), 1. Assistant orchestrator (process), D1 Customer policy index (store). Relations: documents, audience; approved versions; current versions; customer passages; policy passages; answers.](draft_files/diagram-2.svg)

Figure 2. Data flow diagram: Index build path

<a id="sec-trust_boundaries"></a>

# Trust Boundaries

<a id="tbl-boundaries"></a>**Table 2.** Trust boundaries

| Boundary | Crossed by | What must hold |
| :--- | :--- | :--- |
| Customer to orchestrator | Messages | Signed-in session; rate-limited per customer and session; screened at the gateway before any model sees it |
| Gateway to model provider | Prompts with context | No training on prompts; EU processing; only the customer's own data, the notes on their orders and their case emails; card numbers masked |
| Tool gateway to summarizer | Order notes, case emails | Fetched with the customer's token, so only from the customer's own orders; the raw text never goes to the orchestrator; the summarizer has no tools or credentials; its output is validated against a schema |
| Orchestrator to tool gateway | Tool calls | A token naming the customer and the assistant, with the gateway as audience; only the four tools of the registry entry |
| Tool gateway to Orders API and policy engine | Authorized calls | A second token for that one API, same customer and assistant; decisions by the engine from the API's own data, not the model's |
| Policy set to customer index | Documents | Only current documents labelled for customers and approved as such by a second person; no label, or a canary still in the text, no index |

<a id="sec-threats"></a>

# Threats

Ratings use the OWASP likelihood and impact scale on three levels, before and after the controls [4].

<a id="tbl-threats"></a>**Table 3.** Threats and computed risk

| ID | Element | STRIDE | Threat | Likelihood | Impact | Risk | Mitigation | Status | Residual |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| T-01 | 1. Assistant orchestrator | E | A customer's own message injects instructions that make the assistant call a tool the customer did not ask for | High | Medium | High | Input guardrail at the gateway; four tools only; every call passes the tool gateway with the customer's delegated token so the worst case is what the customer could do on the website | Mitigated | Low |
| T-02 | 3. Summarizer | T | An order note or a case email carries hidden instructions or attacker-chosen field values (indirect injection) | High | High | High | The tool gateway fetches third-party text with the customer's token and passes it only to a summarizer without tools or credentials; its output is validated against a schema with allow-listed values; decisions such as delay status come from the Orders API and never from the summary | Mitigated | Medium |
| T-03 | 4. Tool gateway | I | An injected request asks for another customer's order by number | Medium | High | High | Token exchange from the customer's session to the tool gateway and from there to the Orders API; the Orders API returns only orders of the token's subject; no service account in the assistant | Mitigated | Low |
| T-04 | 4. Tool gateway | E | A customer or an injection asks for vouchers beyond the goodwill policy or for orders that were not delayed | High | Medium | High | Policy engine limits amounts to the published policy and to one voucher per delayed order using the delay status of the Orders API; voucher redemptions monitored | Mitigated | Low |
| T-07 | D1 Customer policy index | I | Content not meant for customers reaches the customer index: retired policies or staff-only guides | Medium | High | High | Customer index built only from the authoritative policy set since the March incident; audience label mandatory since June 2026 and unlabelled documents excluded from every index; canary phrase removed only when a second person approves the audience customers and never from staff templates or folders; pipeline refuses a document that carries one | Mitigated | Medium |
| T-05 | 2. Model gateway | D | Floods of expensive requests on sale days exhaust the model budget or slow the service | Medium | Medium | Medium | Rate limits per customer and per session; daily budget at the gateway; bot signals from the edge; handover to staff when the budget is reached | Mitigated | Medium |
| T-06 | 1. Assistant orchestrator | I | An answer contains personal data of another person | Low | High | Medium | Output guardrail screens for other people's personal data; the index holds no personal data; tools return only the customer's own orders | Mitigated | Low |
| T-08 | D1 Customer policy index | T | A document in the policy set is altered to carry instructions or wrong amounts (retrieval poisoning) | Low | High | Medium | Changes to the policy set approved by policy owners in the content management system; index rebuilt from approved versions only | Mitigated | Low |
| T-09 | D2 Conversation logs | I | Conversation logs expose customers' personal data to staff or attackers | Medium | Medium | Medium | Logs kept 90 days; access limited to the assistant team and security operations with every read audited; payment card numbers masked by the input guardrail; deletion events applied | Mitigated | Low |
| T-11 | Model provider | I | The model provider keeps or reuses prompts that contain customer data | Low | High | Medium | Contract: no training on prompts and processing in the EU; input guardrail masks payment card numbers before any model call | Mitigated | Low |
| T-12 | 1. Assistant orchestrator | T | A jailbreak makes the assistant produce harmful or off-topic content under the retailer's brand | Medium | Medium | Medium | Output guardrail for off-topic and harmful content; monthly red-team runs; disclosure that customers talk to an AI | Accepted | Medium |
| T-14 | 1. Assistant orchestrator | I | An answer renders a link or image that sends conversation data to a site the attacker controls | Medium | Medium | Medium | Answers rendered as text; links allowed only to the retailer's own domains; no images or markup from model output | Mitigated | Low |
| T-15 | 1. Assistant orchestrator | I | The system prompt and tool definitions are extracted and used to craft attacks | High | Low | Medium | No secret or rule in the system prompt that is not enforced elsewhere; the prompt is treated as public | Mitigated | Low |
| T-16 | Model provider | T | The provider changes the model behind the gateway and guardrail behaviour changes with it | Medium | Medium | Medium | Model pinned by version at the gateway; the evaluation and red-team sets run before any model change | Mitigated | Low |
| T-18 | 4. Tool gateway | E | An injected order note makes the assistant start a return or claim a voucher the customer never asked for | Medium | Medium | Medium | The website shows a confirmation built from the tool's parameters and the tool runs only after the customer confirms it; returns can be cancelled by the customer | Mitigated | Low |
| T-19 | D1 Customer policy index | I | A staff document with discretionary goodwill codes is quoted to customers and the codes are redeemed outside the policy engine | Medium | Medium | Medium | Codes issued only in the staff tool and in no document; redemption alerts on call at any hour; codes can be revoked as a set | Mitigated | Low |
| T-10 | 1. Assistant orchestrator | R | A customer disputes what the assistant promised or did | Medium | Low | Low | Conversations logged with sources and tool calls for 90 days; the token's actor claim names the assistant on every API call | Mitigated | Low |
| T-13 | 4. Tool gateway | S | An attacker who stole a customer's session acts through the assistant | Low | Medium | Low | Delegated tokens are short-lived and bound to the session; customer identity protections apply as on the website | Mitigated | Low |
| T-17 | D2 Conversation logs | T | Logs are altered or deleted to hide abuse | Low | Medium | Low | Logs written only by the assistant's identity and append-only; deletion only through the deletion handler; tool calls also sent to security monitoring | Mitigated | Low |

<a id="sec-llm-mapping"></a>

## Mapping to the OWASP LLM Top 10 and ATLAS

<a id="tbl-llm-mapping"></a>**Table 4.** Threats by OWASP LLM risk and ATLAS technique

| OWASP LLM Top 10 (2025) | Threats | ATLAS techniques |
| :--- | :--- | :--- |
| LLM01 Prompt Injection | T-01, T-02, T-18 | AML.T0051.000 Direct, AML.T0051.001 Indirect |
| LLM02 Sensitive Information Disclosure | T-03, T-06, T-09, T-11, T-19 | AML.T0057 LLM Data Leakage |
| LLM03 Supply Chain | T-16 | AML.T0010 AI Supply Chain Compromise |
| LLM04 Data and Model Poisoning | T-08 | AML.T0070 RAG Poisoning |
| LLM05 Improper Output Handling | T-14 | AML.T0077 LLM Response Rendering |
| LLM06 Excessive Agency | T-04, T-18 | AML.T0053 AI Agent Tool Invocation |
| LLM07 System Prompt Leakage | T-15 | AML.T0056 Extract LLM System Prompt |
| LLM08 Vector and Embedding Weaknesses | T-07 | — |
| LLM09 Misinformation | T-07, T-12 | AML.T0054 LLM Jailbreak, for T-12 only |
| LLM10 Unbounded Consumption | T-05 | AML.T0034 Cost Harvesting, AML.T0029 Denial of AI Service |

The categories come from the OWASP list [2] and the technique ids from ATLAS [3]. No ATLAS technique is given for T-07: nobody attacks the index in it, the content arrives by a mistake. T-10 (a disputed action), T-13 (a stolen customer session) and T-17 (altered logs) are threats to any web application and have no LLM category.

<a id="sec-attack-tree"></a>

## How an attacker would abuse the assistant

[Figure 3](#fig-attack-tree) puts the threats together from the attacker's side. Each leaf names the control that answers it.

<a id="fig-attack-tree"></a>

![Attack tree. An attacker abuses the assistant to get money, by asking for vouchers beyond policy, answered by the policy engine, or by planting an instruction in an order note to trigger an action, answered by customer confirmation; to get data, by asking for another customer's order, answered by the delegated token, or by drawing internal content out of the index, answered by indexing only documents labelled for customers and approved by a second person; or to deny service by flooding it on a sale day, answered by rate limits and a budget.](draft_files/diagram-3.svg)

Figure 3. Attack tree diagram: Abuse the customer assistant

Feasibility is rated against a model with no controls. Most leaves rest on identity and code; the index leaf rests on people deciding which documents are for customers, which is why T-07 keeps a medium residual even with the label and the second approval.

<a id="sec-mitigations"></a>

# Mitigations

<a id="tbl-controls"></a>**Table 5.** Controls and the threats they answer

| Control | Threats | Where it is enforced |
| :--- | :--- | :--- |
| Delegated token by token exchange, then one token per API | T-01, T-03, T-10, T-13 | Customer identity provider, tool gateway and Orders API |
| Four tools in the registry entry, no refund or address change | T-01, T-04 | Tool gateway |
| Customer confirmation before a return or voucher | T-18 | Website, from the tool's parameters |
| Policy engine on returns and vouchers, with the delay status from the Orders API; both tools refuse when it is down | T-02, T-04 | Asked by the tool gateway before the call; runs in the voucher service |
| Summarizer without tools or credentials, schema-validated output | T-02 | Separate component; the tool gateway sends it the free-text fields |
| Input and output guardrails, card masking | T-01, T-06, T-11, T-12 | Gateway |
| Text-only answers, links to own domains | T-14 | Website |
| Model pinned by version, evaluation before change | T-16 | Gateway |
| Customer index from current documents of the policy set | T-07, T-08 | Index pipeline |
| Mandatory audience label; unlabelled documents in no index | T-07 | Content management system and index pipeline, each on its own |
| Second person approves the audience "customers" | T-07, T-19 | Content management system |
| Canary phrase in every document until that approval, and always in staff templates and folders | T-07, T-19 | Index pipeline refuses the document; output guardrail alerts at any hour |
| Discretionary codes kept in the staff tool, with redemption alerts | T-19 | Staff tool and voucher service |
| Rate limits, budget, bot signals | T-05 | Gateway and edge |
| Append-only logs with sources and tool calls | T-09, T-10, T-17 | Log store; the tool gateway's audit log |
| Monthly red team | T-01, T-02, T-07, T-12, T-15 | Security architecture |

The guardrails are the only controls inside the model's path, and they stop about 88% of attempts in testing [1]; every control that stops an unblocked injection from acting is outside the model. That is the design's main claim, and the red team tests it every month.

<a id="sec-residual_risk"></a>

# Residual Risk

<a id="tbl-residual"></a>**Table 6.** Residual risk

| Threat | Residual | Why it remains | Owner | Next step |
| :--- | :--- | :--- | :--- | :--- |
| T-02 | Medium | Validation limits the summary's fields, but an attacker can still choose plausible values within them | Customer assistant team | Allow-lists reviewed with each monthly red-team run, next in July 2026 |
| T-05 | Medium | Limits protect the budget but a flood still pushes customers to staff | AI platform team | Load test in October 2026, before the November sales |
| T-07 | Medium | A document wrongly marked for customers by one person keeps its canary and the pipeline refuses it. Two people can still agree on a wrong audience, and staff text copied into a customer document brings no canary with it | Head of customer operations | Index sources reviewed every quarter, first in September 2026; the reviewer reads the text, not the label |
| T-12 | Medium, accepted | Guardrails miss some jailbreaks; off-topic answers are possible though bounded | Head of customer operations | Acceptance reviewed in December 2026 |

The head of customer operations, who owns the brand risk of what the assistant says, accepted T-12 with monthly red-team runs, on the design authority's advice. T-07 stays medium because the control still depends on content decisions made outside the assistant team. The two controls answer different mistakes: the mandatory label catches the document nobody labelled, as in June, and the canary with its second approval catches the one somebody labelled wrongly. T-19 is low: codes no longer sit in any document, and a redemption spike raises an alert at any hour instead of waiting for Monday.

<a id="sec-assumptions"></a>

# Assumptions

- The Orders API enforces the token's subject on every call; the assistant team does not test the API's own authorization.
- The customer identity service's session protections are as strong for the assistant as for the website.
- The model provider meets its contract on prompt retention; this model does not verify it.

The ratings and the threat list are the case's own [4].

<a id="sec-validation"></a>

# Validation

The pre-launch red team ran about 1,200 attack prompts from ATLAS-based scenarios; the guardrails blocked about 88%, and no remaining prompt caused an unauthorized action or disclosure [1]. Red-team runs continue monthly, and each finding updates this model. The runs of March to May could not have found the June failure, because they attacked the model and the tools while the guide was not yet in the index. Since June each run also asks for staff-only content, and it runs against the index built the night before. The model is reviewed when a tool, a data source or the index's content rules change.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 20.6: Securing the customer service assistant*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch20-security-architecture-for-ai-systems.qmd
2. OWASP GenAI Security Project (2024). *OWASP Top 10 for LLM Applications 2025*. https://genai.owasp.org/llm-top-10/
3. The MITRE Corporation (2026). *MITRE ATLAS: Adversarial Threat Landscape for Artificial-Intelligence Systems*. https://atlas.mitre.org/
4. DocForge security architecture examples (2026). *Customer assistant case: illustrative assumptions*. https://github.com/cesarcastrocuba/docforge-security-architecture/blob/main/cases/customer-assistant/assumptions.yaml
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 14.6: Protecting the customer data product*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch14-data-security-architecture.qmd

---
title: "Threat Model: Customer Service Assistant"
subtitle: "STRIDE per element, with prompt injection, for the assistant that acts on customers' orders"
doc_type: "threat-model"
system: "Customer assistant on the website and app"
version: "1.3.0"
language: "en"
date: "2026-06-26"
data:
  threats: "data/threats.csv"
document_control:
  version: "1.3.0"
  status: "Reviewed"
  owner: "Security architecture"
  reviewers:
    - "Customer assistant team"
    - "AI platform team"
    - "Data protection officer"
  approvers:
    - "Design authority"
  history:
    - version: "1.0.0"
      date: "2025-12-05"
      author: "Security architecture"
      changes: "Model of the constrained agent for the architecture review"
    - version: "1.1.0"
      date: "2026-02-13"
      author: "Security architecture"
      changes: "Results of the pre-launch red team; T-12 accepted with monthly runs"
    - version: "1.2.0"
      date: "2026-04-10"
      author: "Security architecture"
      changes: "After the return-period incident of March: T-07 rewritten, index built from the authoritative policy set only; index build path added; T-14 to T-18 and the OWASP and ATLAS mapping added"
    - version: "1.3.0"
      date: "2026-06-26"
      author: "Security architecture"
      changes: "After the goodwill-code weekend of 5 to 8 June: audience label mandatory and enforced by the pipeline, second approval and canary phrases, T-07 re-rated, T-19 added for discretionary codes, content questions added to the monthly red team"
---

# Scope and Assets {#sec-scope_and_assets}

This model covers the customer assistant on Quillmere's website and app: the assistant's orchestrator, the model gateway with its guardrails and limits through which every model call goes, the summarizer for third-party text, the tool gateway with the four tools and the APIs behind them, the customer policy index and the pipeline that builds it, and the conversation logs [@asst-handbook-20-6]. The AI platform's own components are modelled by the platform team; this model takes them as given. It follows the four questions of the OWASP Threat Modeling process and applies STRIDE to each element of the data-flow diagrams. Threats that fall under a category of the OWASP Top 10 for LLM Applications [@asst-owasp-llm] are mapped to it and, where one fits, to MITRE ATLAS techniques [@asst-atlas]; the red team uses both to write its scenarios.

<!-- standards -->

Version 1.0 modelled the design the decision record chose. Version 1.1 adds the pre-launch red team: about 1,200 attack prompts from ATLAS-based scenarios, of which the guardrails blocked about 88%, while none of the remainder caused an unauthorized action or disclosure, because tools and data access were enforced outside the model [@asst-handbook-20-6]. Version 1.2 follows the first incident after the launch on 2 March: the assistant gave some customers the acquired business's longer return period, because that business's policy documents were still in the retrieval index [@asst-assumptions]. Version 1.3 follows the second. Over the weekend of 5 to 8 June a staff-only goodwill guide, published without an audience label, reached the customer index, and about 2,100 of its discretionary codes were redeemed at a cost of about 38,000 euros [@asst-handbook-20-6].

Version 1.2 had named that path. It rated T-07 as a medium residual, noted that the audience label was optional and proposed to make it mandatory; the proposal had no owner and no date, and the guide was published eight weeks later. Since version 1.3 every residual risk above low has both.

## Assets {#sec-assets}

| Asset | Why it matters | Where it lives |
| :--- | :--- | :--- |
| Customers' orders and contact data | About 7.2 million customer accounts; GDPR [@asst-handbook-14-6] | Orders API; the customer data product, which the assistant cannot reach |
| Goodwill vouchers | Money, within a published policy | Voucher service behind the policy engine |
| Discretionary goodwill codes | Money outside the policy engine: whoever has a code can redeem it | Staff tool; until June 2026 also a guide in the policy set |
| Policy content | What the assistant tells customers is binding in practice | Policy set; customer index |
| Conversation logs | Personal data and evidence | Log store, 90 days |
| Model budget | Cost per token on peak days | Gateway |
| Brand | Harmful answers under the retailer's name | Every answer |

: Assets {#tbl-assets}

## Attackers we design against {#sec-attackers}

- **A customer testing the limits**, by direct injection, for a voucher or a refund the policy does not give.
- **A third party writing into an order note or an email** that the assistant will later read, to make it act for someone else.
- **A fraud ring** sharing whatever works on social media, which turns one weakness into many redemptions within hours.
- **Bots** sending expensive requests on sale days.

# Data-Flow Diagram {#sec-data_flow_diagram}

@fig-dfd shows the conversation path. The orchestrator holds the conversation, calls the tools and writes the logs; it reaches the model only through the gateway, which screens every prompt and answer and applies the limits, and so does the summarizer. The tool gateway fetches order notes and case emails with the customer's token, like any other order data, and hands them to the summarizer instead of the orchestrator. Customers, couriers and staff write them, so the model treats them as third-party text.

```diagram
type: dataflow
id: fig-dfd
orientation: portrait
title: Customer assistant conversation path
elements:
  - {id: index, kind: store, label: D1 Customer policy index, at: [0, 1]}
  - {id: provider, kind: external, label: Model provider, at: [0, 2]}
  - {id: assistant, kind: process, label: 1. Assistant orchestrator, at: [1, 1]}
  - {id: gateway, kind: process, label: 2. Model gateway, at: [1, 2]}
  - {id: customer, kind: external, label: Customer, at: [1, 0]}
  - {id: tools, kind: process, label: 4. Tool gateway, at: [2, 1]}
  - {id: summarizer, kind: process, label: 3. Summarizer, at: [2, 2]}
  - {id: logs, kind: store, label: D2 Conversation logs, at: [2, 0]}
  - {id: orders, kind: external, label: Orders API and policy engine, at: [3, 1]}
boundaries:
  - {id: agent, label: Assistant, contains: [assistant, gateway, tools, summarizer]}
relations:
  - {from: customer, to: assistant, label: messages}
  - {from: assistant, to: customer, label: answers}
  - {from: index, to: assistant, label: policy passages}
  - {from: assistant, to: gateway, label: prompt and context}
  - {from: gateway, to: assistant, label: screened completion}
  - {from: gateway, to: provider, label: screened prompt}
  - {from: provider, to: gateway, label: completion}
  - {from: summarizer, to: gateway, label: summary prompt}
  - {from: summarizer, to: assistant, label: validated summary}
  - {from: assistant, to: tools, label: tool calls}
  - {from: tools, to: assistant, label: tool results}
  - {from: tools, to: orders, label: "token for one API"}
  - {from: orders, to: tools, label: "own orders, decisions"}
  - {from: tools, to: summarizer, label: "order notes, case emails"}
  - {from: assistant, to: logs, label: "conversation, sources, tool calls"}
```

@fig-dfd-index shows the path by which policy content reaches customers. It has no model in it, and both incidents started there: in March with documents that should have been retired, in June with a document that nobody had labelled.

```diagram
type: dataflow
id: fig-dfd-index
orientation: landscape
title: Index build path
elements:
  - {id: authors, kind: external, label: Content authors, at: [0, 0]}
  - {id: cms, kind: process, label: 5. Content management, at: [0, 1]}
  - {id: policyset, kind: store, label: D3 Policy set, at: [0, 2]}
  - {id: pipeline, kind: process, label: 6. Index pipeline, at: [0, 3]}
  - {id: customer2, kind: external, label: Customer, at: [1, 1]}
  - {id: assistant2, kind: process, label: 1. Assistant orchestrator, at: [1, 2]}
  - {id: index2, kind: store, label: D1 Customer policy index, at: [1, 3]}
relations:
  - {from: authors, to: cms, label: "documents, audience"}
  - {from: cms, to: policyset, label: approved versions}
  - {from: policyset, to: pipeline, label: current versions}
  - {from: pipeline, to: index2, label: customer passages}
  - {from: index2, to: assistant2, label: policy passages}
  - {from: assistant2, to: customer2, label: answers}
```

# Trust Boundaries {#sec-trust_boundaries}

| Boundary | Crossed by | What must hold |
| :--- | :--- | :--- |
| Customer to orchestrator | Messages | Signed-in session; rate-limited per customer and session; screened at the gateway before any model sees it |
| Gateway to model provider | Prompts with context | No training on prompts; EU processing; only the customer's own data, the notes on their orders and their case emails; card numbers masked |
| Tool gateway to summarizer | Order notes, case emails | Fetched with the customer's token, so only from the customer's own orders; the raw text never goes to the orchestrator; the summarizer has no tools or credentials; its output is validated against a schema |
| Orchestrator to tool gateway | Tool calls | A token naming the customer and the assistant, with the gateway as audience; only the four tools of the registry entry |
| Tool gateway to Orders API and policy engine | Authorized calls | A second token for that one API, same customer and assistant; decisions by the engine from the API's own data, not the model's |
| Policy set to customer index | Documents | Only current documents labelled for customers and approved as such by a second person; no label, or a canary still in the text, no index |

: Trust boundaries {#tbl-boundaries}

# Threats {#sec-threats}

Ratings use the OWASP likelihood and impact scale on three levels, before and after the controls [@asst-assumptions].

<!-- threat-table -->

## Mapping to the OWASP LLM Top 10 and ATLAS {#sec-llm-mapping}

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

: Threats by OWASP LLM risk and ATLAS technique {#tbl-llm-mapping}

The categories come from the OWASP list [@asst-owasp-llm] and the technique ids from ATLAS [@asst-atlas]. No ATLAS technique is given for T-07: nobody attacks the index in it, the content arrives by a mistake. T-10 (a disputed action), T-13 (a stolen customer session) and T-17 (altered logs) are threats to any web application and have no LLM category.

## How an attacker would abuse the assistant {#sec-attack-tree}

@fig-attack-tree puts the threats together from the attacker's side. Each leaf names the control that answers it.

```diagram
type: attack-tree
id: fig-attack-tree
title: "Abuse the customer assistant"
alt: "Attack tree. An attacker abuses the assistant to get money, by asking for vouchers beyond policy, answered by the policy engine, or by planting an instruction in an order note to trigger an action, answered by customer confirmation; to get data, by asking for another customer's order, answered by the delegated token, or by drawing internal content out of the index, answered by indexing only documents labelled for customers and approved by a second person; or to deny service by flooding it on a sale day, answered by rate limits and a budget."
nodes:
  - {id: goal, label: "Abuse the customer assistant"}
  - {id: money, label: "Get money", parent: goal}
  - {id: data, label: "Get data", parent: goal}
  - {id: voucher, label: "Ask for vouchers beyond policy", parent: money, feasibility: high, mitigations: ["Policy engine"]}
  - {id: note, label: "Plant an instruction in a note", parent: money, feasibility: medium, mitigations: ["Customer confirmation"]}
  - {id: other, label: "Ask for another customer's order", parent: data, feasibility: medium, mitigations: ["Delegated token"]}
  - {id: internal, label: "Draw internal content from the index", parent: data, feasibility: medium, mitigations: ["Label and second approval"]}
  - {id: flood, label: "Flood it on a sale day", parent: goal, feasibility: medium, mitigations: ["Rate limits and budget"]}
```

Feasibility is rated against a model with no controls. Most leaves rest on identity and code; the index leaf rests on people deciding which documents are for customers, which is why T-07 keeps a medium residual even with the label and the second approval.

# Mitigations {#sec-mitigations}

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

: Controls and the threats they answer {#tbl-controls}

The guardrails are the only controls inside the model's path, and they stop about 88% of attempts in testing [@asst-handbook-20-6]; every control that stops an unblocked injection from acting is outside the model. That is the design's main claim, and the red team tests it every month.

# Residual Risk {#sec-residual_risk}

| Threat | Residual | Why it remains | Owner | Next step |
| :--- | :--- | :--- | :--- | :--- |
| T-02 | Medium | Validation limits the summary's fields, but an attacker can still choose plausible values within them | Customer assistant team | Allow-lists reviewed with each monthly red-team run, next in July 2026 |
| T-05 | Medium | Limits protect the budget but a flood still pushes customers to staff | AI platform team | Load test in October 2026, before the November sales |
| T-07 | Medium | A document wrongly marked for customers by one person keeps its canary and the pipeline refuses it. Two people can still agree on a wrong audience, and staff text copied into a customer document brings no canary with it | Head of customer operations | Index sources reviewed every quarter, first in September 2026; the reviewer reads the text, not the label |
| T-12 | Medium, accepted | Guardrails miss some jailbreaks; off-topic answers are possible though bounded | Head of customer operations | Acceptance reviewed in December 2026 |

: Residual risk {#tbl-residual}

The head of customer operations, who owns the brand risk of what the assistant says, accepted T-12 with monthly red-team runs, on the design authority's advice. T-07 stays medium because the control still depends on content decisions made outside the assistant team. The two controls answer different mistakes: the mandatory label catches the document nobody labelled, as in June, and the canary with its second approval catches the one somebody labelled wrongly. T-19 is low: codes no longer sit in any document, and a redemption spike raises an alert at any hour instead of waiting for Monday.

# Assumptions {#sec-assumptions}

- The Orders API enforces the token's subject on every call; the assistant team does not test the API's own authorization.
- The customer identity service's session protections are as strong for the assistant as for the website.
- The model provider meets its contract on prompt retention; this model does not verify it.

The ratings and the threat list are the case's own [@asst-assumptions].

# Validation {#sec-validation}

The pre-launch red team ran about 1,200 attack prompts from ATLAS-based scenarios; the guardrails blocked about 88%, and no remaining prompt caused an unauthorized action or disclosure [@asst-handbook-20-6]. Red-team runs continue monthly, and each finding updates this model. The runs of March to May could not have found the June failure, because they attacked the model and the tools while the guide was not yet in the index. Since June each run also asks for staff-only content, and it runs against the index built the night before. The model is reviewed when a tool, a data source or the index's content rules change.

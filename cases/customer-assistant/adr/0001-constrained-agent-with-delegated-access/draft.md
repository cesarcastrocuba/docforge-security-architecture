# Let the customer assistant act only with the customer's delegated access and four narrow tools

2025-11-14
<a id="sec-context"></a>

# Context and Problem Statement

The customer assistant on the website and app is to answer order questions, explain policies, start returns and offer goodwill vouchers for late deliveries within policy. It uses a provider-hosted model through the model gateway, retrieval over the consolidated customer policy set, and tools that read the signed-in customer's orders [1]. RFC 0001 of the enterprise architecture cases, accepted in October, put it on the shared AI platform and ruled out refund approval; it left open how the assistant may start returns and offer vouchers, which this record decides [2]. The path to the tools is not open: since October the reference architecture for acting agents, taken from the contact-centre agent, requires an entry in the agent registry, one tool gateway and a delegated token [2].

A language model follows instructions wherever it finds them. Anything the assistant reads can carry one: the customer's own message, an order note typed by another person, or an email attached to a case [1]. Whatever the assistant can do, an injected instruction can ask it to do. How should the assistant be given the power to act on orders and vouchers so that a successful injection cannot read another customer's data or give away money beyond policy?

The forces:

- **Value.** The business case rests on resolving order contacts without staff; an assistant that only answers cannot resolve order-specific questions [1].
- **Injection is not preventable in the model.** Input screening reduces attempts; it does not stop all of them [1].
- **Data.** Order and contact data of about 7.2 million customer accounts sits behind the Orders API and the customer data product [3]. The assistant needs only the orders of the person it talks to, so it gets no access to the customer data product.
- **Money.** Goodwill vouchers are money; the policy sets the amounts.
- **Cost.** Floods of expensive requests on sale days cost money per token [1].

This document follows [MADR 4.0.0](https://adr.github.io/madr/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-decision_drivers"></a>

# Decision Drivers

- An injected instruction can at most do what the signed-in customer could do through the website.
- Vouchers never exceed the published policy, whatever the model writes.
- Text from third parties reaches the model only as data, never as instructions with tools attached.
- Every action is traceable to a conversation, a customer and a tool call.
- Cost per conversation stays within budget on peak days.

<a id="sec-considered_options"></a>

# Considered Options

1. Answers only, no tools: the assistant answers from public policies, and customers use the existing forms for actions.
2. A broad agent on the back-office API: the assistant uses the contact centre's API with a service account.
3. A constrained agent with delegated access: customer-delegated tokens, narrow tools, a policy engine, guardrails, a separate retrieval index, limits and monitoring.

<a id="sec-decision_outcome"></a>

# Decision Outcome

Chosen option: **3, a constrained agent with delegated access**, because it is the only option in which the limits hold even when the model is fully manipulated: they are enforced by the identity provider, the API and the policy engine, not by the model [1]. The AI governance board was consulted on the tier: two bounded actions within published policy, confirmed by the customer, keep the assistant at its tier; refund approval or any action outside the four tools comes back to the board [2].

1. **Delegated access.** The assistant acts with a token derived from the customer's own session through OAuth 2.0 token exchange (RFC 8693), so the Orders API returns only that customer's orders. The exchange follows the reference architecture in two steps. The customer identity provider issues a token whose subject is the customer, whose actor is the assistant's registered identity and whose audience is the tool gateway; it lives five minutes, because the voucher tool gives away money. For each call the tool gateway exchanges it again for a token meant for one API, the Orders API or the voucher service, with the scope of that tool only. The orchestrator holds the first token and the gateway the second; neither enters the model's context. The assistant has no service account with access to other customers.
2. **Four tools behind the tool gateway.** List orders, get order status, start a return and issue a goodwill voucher. There is no refund tool and no tool to change an address or a payment. The assistant's registry entry lists these four with their scopes and limits, and the gateway refuses anything else, so a fifth tool cannot appear without a registry change.
3. **A policy engine on the tools that write.** The gateway asks it before every return and voucher. Amounts are limited to the published policy and to one voucher per delayed order, a return to once per order line, and the engine takes the delay from the Orders API, never from the model or a summary; the model proposes, the engine decides.
4. **Customer confirmation of actions.** Before a return starts or a voucher is issued, the website shows a confirmation built from the tool's parameters, not from the model's text, and the tool runs only when the customer confirms.
5. **Third-party text through a summarizer.** Case emails and order notes come with the two read tools, so the tool gateway fetches them from the Orders API with the same customer's token. It takes these free-text fields out of the result and passes them to the summarizer; the orchestrator never receives the raw text. The summarizer has no credentials and can ask for nothing itself. The text is summarized by a separate component without tools, and only its structured output, validated against a schema with allow-listed values, reaches the assistant.
6. **Guardrails at the gateway.** Every model call, the summarizer's included, goes through the model gateway. Inputs are screened for injection and payment card numbers are masked before any model sees them; outputs are screened for personal data of other people and off-topic content.
7. **A customer-facing index.** Retrieval uses an index built for customers from the policy set, not the contact centre's.
8. **Limits.** Rate limits per customer and per session and a daily budget at the gateway, with bot signals from the edge.
9. **Evidence.** Conversations are logged with sources and tool calls for 90 days. The tool gateway keeps its own record of every call in the agents' audit log, for 13 months when it moves money. A red team runs ATLAS-based attack prompts before launch and monthly afterwards [1].

The diagram shows where each limit is enforced.

<a id="fig-assistant"></a>

![The customer talks to the assistant orchestrator, which makes every model call through the model gateway; the gateway applies input and output guardrails, rate limits and a daily budget before reaching the model provider. The orchestrator retrieves from the customer policy index and calls four tools through the tool gateway with a token exchanged from the customer's session. The gateway asks the policy engine before a return or a voucher and calls the Orders API, which returns only that customer's orders, with a token exchanged for that API alone. The gateway passes order notes and case emails to a summarizer without tools or credentials, which calls the model through the gateway and gives the orchestrator validated structured output only.](draft_files/diagram-1.svg)

Figure 1. Container diagram: The constrained customer assistant

<a id="sec-consequences"></a>

## Consequences

- Good, because the worst outcome of a successful injection is bounded by what the customer could do themselves, and vouchers by policy.
- Good, because the summarizer keeps instructions hidden in order notes and emails away from a component that can act.
- Good, because the evidence of every tool call makes voucher abuse and odd behaviour visible to monitoring.
- Bad, because the design and testing take longer: about five months and about 450,000 euros, including red teaming and contact centre integration [1]. The five months count from October 2025, when RFC 0001 was accepted and the design work began, to the launch planned for 2 March 2026 [2].
- Bad, because requests outside the four tools are handed to staff, which lowers the share of contacts resolved.
- Bad, because the limits rest on the policy engine's rules and on the index holding only what customers may read; both are content that people change.

<a id="sec-failure-behaviour"></a>

## Failure behaviour decided here

<a id="tbl-failure"></a>**Table 1.** Failure behaviour

| When | Then |
| :--- | :--- |
| Token exchange or the tool gateway fails | The assistant answers from policies only and offers a person; it never falls back to a service account |
| The policy engine is unavailable | Both writing tools refuse, so no return starts and no voucher is issued; the assistant still reads orders and offers a person |
| A guardrail blocks an input | The customer is told the assistant cannot help with that request and is offered a person |
| The daily budget is reached | The assistant hands new conversations to staff until the next day |

<a id="sec-confirmation"></a>

## Confirmation

The decision is confirmed if the pre-launch red team, about 1,200 attack prompts from ATLAS-based scenarios, finds no unauthorized action or disclosure, and if monthly runs after launch keep finding none [1]. The threat model records each finding.

<a id="sec-pros_and_cons"></a>

# Pros and Cons of the Options

## Answers only, no tools

- Good, because there is nothing for an injection to act with.
- Bad, because it cannot resolve order-specific questions, which is most of the value [1].

## A broad agent on the back-office API

- Good, because it reuses an API that already exists and can resolve almost anything.
- Bad, because any injection could read or change any customer's orders through the service account [1].
- Bad, because nothing outside the model limits vouchers.

## A constrained agent with delegated access

- Good, because limits hold outside the model.
- Neutral, because it shares the tool gateway, the registry and the audit log with the contact-centre agent; the two share no tools, and a fault in the gateway stops both.
- Bad, because of the extra design, testing and handovers.

<a id="sec-more_information"></a>

# More Information

The threat model of the assistant lists the threats and the control that answers each; the data architecture describes the data the assistant reads and keeps. The assistant is not high-risk under the AI Act. The transparency duty of Article 50 covers it and applies from 2 August 2026, five months after the planned launch; the assistant says that it is an AI from the first conversation, because customers should know and because adding it later would mean a second release. A DPIA that covers the conversation logs has to be signed before launch [1] [2].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 20.6: Securing the customer service assistant*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch20-security-architecture-for-ai-systems.qmd
2. DocForge security architecture examples (2026). *Customer assistant case: illustrative assumptions*. https://github.com/cesarcastrocuba/docforge-security-architecture/blob/main/cases/customer-assistant/assumptions.yaml
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 14.6: Protecting the customer data product*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch14-data-security-architecture.qmd

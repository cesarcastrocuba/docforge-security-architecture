# Let the contact-centre agent act for each staff member through token exchange, never with its own privileges

2025-05-23
<a id="sec-context"></a>

# Context and Problem Statement

The contact centre wants an agent that reads a customer's orders and case history, drafts replies and proposes refunds, so that its staff stop switching between six screens for every contact. It will be the retailer's first production agent: an AI system that calls tools which change things, here refunds [1]. Two prototypes built in the spring call the order service with the order service's own service account [2].

In April the review of the 12 AI systems with access to customer or employee data found 5 whose service accounts could read far more than any user, and 3 whose system prompts held internal rules or credentials [3]. The two prototypes are among the five. An agent reads customer emails and order notes that anyone can write, and a language model follows instructions wherever it finds them, so whatever authority the agent holds, a stranger's email can try to use [3].

Under whose authority should the agent act, so that an injected instruction can do no more than the staff member could, and every action can be traced to a person, an agent and a decision?

This document follows [MADR 4.0.0](https://adr.github.io/madr/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-decision_drivers"></a>

# Decision Drivers

- An injected instruction can at most do what the staff member handling the contact may do, and within the agent's own narrower limits.
- Refunds above 20 euros are never executed by the agent [1].
- Every tool call is attributable to the agent, the staff member and the case.
- The decision sets the pattern for later agents; it must use the identity and authorization services the retailer already runs, not a new stack.
- Contact handling must not stop when the agent fails.

<a id="sec-considered_options"></a>

# Considered Options

1. The agent uses the staff member's full session, calling the same APIs with the staff member's own token.
2. Narrow delegation from the staff member through token exchange, with the agent as actor.
3. The agent's own workload identity with fixed permissions, as the prototypes do with the order service's account.

<a id="sec-decision_outcome"></a>

# Decision Outcome

Chosen option: **2, narrow delegation through token exchange**, because it is the only option in which the agent can never exceed the staff member and every request carries both identities. The handbook advises against using the staff member's full session for any production agent, and keeps the agent's fixed identity for system tasks without a user [1].

1. **The agent's own identity.** The agent runs under its own workload identity issued by the platform, registered in the agent registry with its owner, the head of contact centre, its model version, its tools and its limits [1]. That identity alone can call nothing but the identity provider's token endpoint.
2. **Delegation per contact.** When a staff member opens the agent on a case, the orchestrator exchanges at the identity provider (RFC 8693) the staff member's session token, presented as the subject token, and the agent's workload credential, presented as the actor token, for a token whose subject is the staff member and whose actor claim names the agent [4] [5]. The token's audience is the tool gateway; it carries only the scopes of the six tools; it lives 5 minutes, as payment tokens do, and is exchanged again as needed [2]. The tool gateway exchanges it once more for each call, for a token whose audience is the one API it calls, with the same subject and the agent still in the actor claim, so that each API accepts only tokens meant for it [5].
3. **The token stays out of the model.** The orchestrator holds the token and attaches it to tool calls; it never enters the model's context, so the model cannot be talked into revealing or reusing it.
4. **Six narrow tools.** Read order, list the customer's orders, read case history, draft a reply that the staff member sends, propose a refund, and issue a refund of up to 20 euros after the staff member confirms it [2]. No tool sends a message, changes an address or edits payment details.
5. **The refund decision outside the model.** The tool gateway sends every refund call to the refund policy decision point that already serves the refund service, with the agent and the staff member as subjects [6]. The policy refuses an executed refund above 20 euros; above that, the tool records a proposal that the staff member completes in their own refund screen under their own authority [1].
6. **Confirmation from parameters.** The staff member confirms each refund on a dialog built from the tool call's parameters (order, amount, reason), not from the model's text.
7. **Audit.** Every tool call is logged with the agent, the staff member, the case, the parameters, the policy decision and the result [1].

The diagram shows the path of one refund.

<a id="fig-delegation"></a>

![The staff member opens the agent on a case. The orchestrator exchanges the staff member's session token at the identity provider and receives a five-minute token with the staff member as subject and the agent as actor. The orchestrator calls the refund tool through the tool gateway with that token. The gateway asks the refund policy decision point, which decides from the order's data and the amount; the gateway then executes or records a proposal and logs the call.](draft_files/diagram-1.svg)

Figure 1. Sequence diagram: One agent refund, from session to decision

<a id="sec-consequences"></a>

## Consequences

- Good, because the worst outcome of an injection is bounded by the staff member's rights, the six tools and the refund policy, all enforced outside the model.
- Good, because the order service and the refund service see who acted for whom and can apply policy to both.
- Good, because the pattern uses the identity provider, token exchange and policy decision service the retailer already runs, so the next agents can follow it [5] [6].
- Bad, because the token exchange policy, scopes and tool gateway take longer than the prototypes' service account; the pilot moves from June to July [2].
- Bad, because refunds above 20 euros still need a person, which limits the time saved.
- Bad, because the limits are only as good as the policy rules, which the refund service team keeps for staff and agent alike.

<a id="sec-failure-behaviour"></a>

## Failure behaviour decided here

<a id="tbl-failure"></a>**Table 1.** Failure behaviour

| When | Then |
| :--- | :--- |
| Token exchange fails | The agent offers read-only help from what the staff member pastes in; it never falls back to a service account |
| The refund decision point is unavailable | The refund tools refuse; staff use their own refund screen |
| The model gateway is unavailable or the agent is switched off | Staff work as before the agent; no process depends on it |
| A tool call is refused by policy | The agent tells the staff member which rule refused it; the refusal is logged |

<a id="sec-confirmation"></a>

## Confirmation

The decision is confirmed if the pre-launch red team, including emails and order notes planted with instructions to refund, causes no executed refund above 20 euros and no action the staff member did not confirm, and if each attempt appears in the audit log with the agent, the staff member and the policy decision [1]. The two prototypes lose the order service's account before the pilot starts.

<a id="sec-pros_and_cons"></a>

# Pros and Cons of the Options

## The staff member's full session

- Good, because no new identity or token flow is needed.
- Bad, because the agent inherits everything the staff member can do, which is far more than drafting replies and proposing refunds, and an injection can use all of it [1].
- Bad, because logs cannot tell the staff member's own actions from the agent's.

## Narrow delegation through token exchange

- Good, because the agent can do only the intersection of the staff member's rights and its own tools.
- Good, because the actor claim makes every action attributable.
- Bad, because of the integration work on the identity provider, the tool gateway and the APIs.

## The agent's own workload identity with fixed permissions

- Good, because it is simple and is what the prototypes already do.
- Bad, because the agent then acts with the order service's privileges for every customer, the over-broad access the April review found in five systems [3].
- Bad, because nothing ties an action to the staff member who asked for it.

<a id="sec-more_information"></a>

# More Information

The threat model of the agent lists the threats and the control that answers each. The AI governance board was consulted on the agent's tier: a staff-facing agent with one executed money action, bounded by policy and confirmed by staff. Any new tool that writes comes back to the board.

<a id="sec-amendment"></a>

## Amendment of 27 February 2026

The decision stands; the rules behind item 5 changed after the split-refund finding of January. The policy checked each call against 20 euros and took the reason for the refund as given. Both were too weak for a caller that repeats a call as often as an email asks it to [2].

- **Total.** Since 23 January the 20 euros apply to all refunds on the order, the agent's and the staff member's together.
- **Entitlement.** Since 20 February a refund for a delayed delivery is refused unless the order's planned and actual delivery dates show a delay. The policy decision point reads them from the order service, never from the tool call. Reasons that no system can verify, such as a damaged item, still rest on the staff member's confirmation.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 9.5: Identity for AI agents*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch09-workload-and-machine-identity.qmd
2. DocForge security architecture examples (2026). *Contact-centre agent case: illustrative assumptions*. https://github.com/cesarcastrocuba/docforge-security-architecture/blob/main/cases/contact-centre-agent/assumptions.yaml
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 20.1: The AI threat landscape*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch20-security-architecture-for-ai-systems.qmd
4. IETF (2020). *RFC 8693: OAuth 2.0 Token Exchange*. https://www.rfc-editor.org/rfc/rfc8693
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 6.3: Federation architecture*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch06-identity-architecture.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 7.2: Externalized authorization and policy engines*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch07-authorization-and-access-governance.qmd

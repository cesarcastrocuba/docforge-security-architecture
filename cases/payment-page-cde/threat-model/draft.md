# Threat Model: Payment Page

*STRIDE per element for the page where customers enter their card*

2025-03-21
<a id="sec-scope_and_assets"></a>

# Scope and Assets

This model covers the payment page of Quillmere's online checkout: the page type served by the checkout backend for frontend, the scripts it loads, the payment provider's hosted fields and the 3-D Secure challenge, and the controls that watch the page [1]. It follows the four questions of the OWASP Threat Modeling process (what are we working on, what can go wrong, what are we going to do about it, did we do a good enough job) and applies STRIDE to each element of the data-flow diagram. Version 1.0 modelled the page as designed; version 1.1 adds what enforcement taught us.

The trigger was a card-skimming script found on a marketing page in the year the security programme started [2]. That script did not reach the payment page, but the payment page loaded 47 scripts, marketing could add more through the tag manager without a release, and nothing compared what customers actually received with what had been approved [1]. PCI DSS v4.0.1 made two answers mandatory from 31 March 2025: requirement 6.4.3 (inventory, authorization and integrity of every payment page script) and requirement 11.6.1 (detection of unauthorized changes to the page and its security headers, at least weekly) [3].

<a id="sec-assets"></a>

## Assets

<a id="tbl-assets"></a>**Table 1.** Assets of the payment page

| Asset | Why it matters | Where it lives |
| :--- | :--- | :--- |
| Card details | The skimmer's target; their theft is a reportable breach and a PCI DSS failure | Typed into the provider's hosted fields; tokenized by the provider and never sent to Quillmere [4] |
| The payment page | Every script on it runs with the page's privileges and can draw over the hosted fields | Built per request by the checkout backend for frontend |
| Security headers | The CSP is the control that limits scripts, frames and connections; a weakened header disarms it | Set by the backend for frontend, checked by the synthetic browser |
| Customer and order data | Name, address, basket and amount, visible to any script on the page | Rendered into the page |
| Script inventory and baseline | Say what the page may contain; tampering with them hides an attack | Inventory store, changed only through the design authority |

<a id="sec-attackers"></a>

## Attackers we design against

- **Skimming groups** who inject a script that copies what customers type and sends it to a collection domain. They reach a page through a third-party script, a compromised library or a tag manager account, not through the retailer's servers.
- **A compromised supplier.** A supplier whose script the page loads changes it at its own origin, deliberately or because the supplier itself was breached. The page cannot tell the new script from the old one unless the version is pinned or its hash is compared.
- **A well-meaning insider.** A marketing user adds a tag to a checkout page to measure a campaign. Until the other checkout pages adopt the same pattern, the tag manager can still reach the pages before the payment step.

The model does not cover attacks on the provider's environment, which the provider evidences, nor attacks on customers' devices, which no page control can stop.

This document follows [STRIDE per element](https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats) and [OWASP Threat Modeling Process](https://owasp.org/www-community/Threat_Modeling_Process). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-data_flow_diagram"></a>

# Data-Flow Diagram

[Figure 1](#fig-dfd) shows the payment page and the provider's hosted fields in the customer's browser, the payment provider that receives the card details and returns a token, the issuer's 3-D Secure challenge framed by the page, the third-party scripts the page still loads, and the checkout platform: the backend for frontend, the synthetic browser, the CSP report collector and the script inventory.

<a id="fig-dfd"></a>

![Elements: Customer (external), 1. Payment page (process), 4. Hosted fields (process), Issuer 3-D Secure (external), Payment provider (external), Third-party scripts (external), 2. Checkout BFF (process), D1 CSP reports (store), Security operations (external), D2 Script inventory (store), 3. Synthetic browser (process). Boundaries: Customer browser, Checkout platform. Relations: basket and address; card details; card details; token; token, order; page, nonce, headers; fraud and consent scripts; challenge frame; CSP violations; alerts; approved baseline; loads page every 15 min; differences.](draft_files/diagram-1.svg)

Figure 1. Data flow diagram: Payment page data flow

The nine scripts the page may load are the retailer's checkout bundle, the provider's hosted-fields and 3-D Secure scripts, fraud device fingerprinting and consent management, each in one or more files [1]. Card details travel only from the customer to the hosted fields and on to the provider; the page and the checkout platform see only the token. The challenge frame is loaded by the payment page itself, which is why the page's frame directive decides whether a challenge can load.

<a id="sec-trust_boundaries"></a>

# Trust Boundaries

<a id="tbl-boundaries"></a>**Table 2.** Trust boundaries of the payment page

| Boundary | What crosses it | Why it is a boundary |
| :--- | :--- | :--- |
| Browser to checkout platform | Basket, address and the page with its nonce and headers | The browser is untrusted; the server builds each page with a fresh nonce, and everything the page may load is named in its CSP |
| Page to hosted fields | Messages between the page and the provider's iframes | Separate origins: the page cannot read card details, but a script on the page could draw a form over them [1] |
| Page to third-party scripts | Script code loaded from the supplier's origin | Fraud fingerprinting, consent management and the provider's scripts run with the page's privileges; each has an owner in the inventory |
| Provider to issuer | The 3-D Secure challenge | Loaded in a frame from the issuer's domain, which neither Quillmere nor the provider controls |
| Checkout platform to security operations | CSP reports and synthetic-browser differences | Alerts leave the team that owns the page; their quality decides how fast anyone reacts |

<a id="sec-threats"></a>

# Threats

Each threat is rated with the OWASP Risk Rating Methodology on three levels; the risk level is the product of likelihood and impact. Ratings are the team's judgement at version 1.1 [5].

<a id="tbl-threats"></a>**Table 3.** Threats and computed risk

| ID | Element | STRIDE | Threat | Likelihood | Impact | Risk | Mitigation | Status | Residual |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| T-01 | page | I | A script added through the tag manager or a compromised library reads what the customer types | High | High | High | No tag manager on the payment page; nine approved scripts; nonce-based CSP; script inventory with owner and approval | Mitigated | Low |
| T-02 | fields | S | A script draws a fake card form over the provider's hosted fields | Medium | High | High | Synthetic browser compares the page's DOM and frames with the baseline every 15 minutes; frame-src stops a look-alike frame from another origin but not an overlay drawn in the page | Mitigated | Medium |
| T-03 | thirdparty | T | A third-party supplier changes its script at its own origin | Medium | High | High | Versions pinned where the supplier allows it; hash comparison by the synthetic browser; documented decision for each unpinned script | Accepted | Medium |
| T-04 | page | I | Card or personal data is sent to an attacker's domain from the page | Medium | High | High | CSP connect-src allowlist; violation reports to security operations | Mitigated | Low |
| T-13 | page | S | A tag on an earlier checkout page sends customers to a fake payment page | Medium | High | High | Planned: the same inventory and change detection on the other checkout pages; until then tag manager changes on checkout pages need design authority approval | Open | Medium |
| T-05 | bff | T | The checkout bundle or the page's security headers are changed in a release or on the server | Low | High | Medium | Subresource Integrity on first-party bundles; header baseline checked by the synthetic browser; releases through the pipeline only | Mitigated | Low |
| T-06 | page | D | The page's CSP blocks an issuer's 3-D Secure challenge frame and payments fail | Medium | Medium | Medium | Frame sources from the provider's documented 3-D Secure configuration; synthetic challenge tests with several issuers; report-only period for any new or tightened directive | Mitigated | Low |
| T-07 | inventory | R | Nobody can say who approved a script on the page | Medium | Medium | Medium | Inventory entries created only through a design authority change with owner purpose and approval | Mitigated | Low |
| T-08 | reports | D | A flood of CSP reports hides a real violation | Medium | Medium | Medium | Reports grouped by directive and source before alerting; alert on any new script source | Mitigated | Low |
| T-09 | monitor | S | The synthetic browser is served a clean page while customers get a changed one | Low | High | Medium | Monitor runs from several networks and browser profiles; CSP reports from real customers cover the gap | Accepted | Medium |
| T-10 | page | E | A message from another frame is trusted by the payment page script | Low | High | Medium | postMessage handlers check origin and message syntax; tested in the checkout bundle | Mitigated | Low |
| T-11 | bff | I | A cached copy of the page reuses one nonce so an injected script can carry it | Low | High | Medium | Payment page marked no-store and never cached; nonce generated per response; header test in the pipeline | Mitigated | Low |
| T-12 | page | T | A script changes the form target so the payment step submits to another site | Low | High | Medium | CSP form-action limited to the page and the provider's 3-D Secure sources; synthetic browser compares the page with the baseline | Mitigated | Low |

<a id="sec-attack-tree"></a>

## How an attacker would get the card details

[Figure 2](#fig-attack-tree) puts the threats together from the skimmer's side. An attacker needs a script that runs on the page, a way to capture what the customer types and a way to get the data out; every leaf names the control that answers it.

<a id="fig-attack-tree"></a>

![Attack tree. To capture card details the attacker needs all three: a script running on the payment page, a way to capture what the customer types, and a way to get the data out. A script can run through the tag manager, which the payment page no longer loads, or through a changed supplier script, answered by hash comparison every 15 minutes. The hosted fields cannot be read across origins, so capture needs a fake card form drawn over them or a redirect to a fake payment page, both caught by comparing the page with its baseline. Data can leave through a connection to the attacker's domain, blocked by the connect-src allowlist, or through a form submitted elsewhere, blocked by form-action.](draft_files/diagram-2.svg)

Figure 2. Attack tree diagram: Capture card details on the payment page

A changed first-party bundle (T-05) and a cached page that reuses one nonce (T-11) are left out of the tree because Subresource Integrity and the no-store rule close them. The tree has two consequences for the design. First, a single control is not enough: CSP limits where data can go, but an overlay drawn inside the page's own origin is invisible to CSP and needs the baseline comparison to be noticed. Second, the cheapest branch left to an attacker is a supplier script that cannot be pinned, which is why it is the main residual risk below.

<a id="sec-mitigations"></a>

# Mitigations

- **Fewer scripts (T-01, T-04, T-13).** The payment step became its own page type, with no tag manager and only the scripts payment needs, nine in total, down from 47 [1]. Every script that is not on the page is one less supplier whose compromise reaches card entry.
- **Content Security Policy (T-01, T-02, T-04, T-11, T-12).** A nonce-based CSP restricts scripts, frames, connections and form targets. It ran in report-only mode for four weeks before enforcement [1]. [Table 4](#tbl-csp) lists the directives and the threats each one answers.
- **Integrity (T-03, T-05).** First-party bundles use Subresource Integrity; third-party scripts are pinned to reviewed versions where the provider allows it [1].
- **Inventory and approval (T-07).** Each script has an owner, a purpose and an approval; adding one is a change through the design authority [1].
- **Change detection (T-02, T-05, T-08, T-09).** CSP violation reports and a synthetic browser that loads the page every 15 minutes, compares scripts and headers with the approved baseline and alerts security operations [1].
- **3-D Secure (T-06).** Frame sources follow the provider's documented 3-D Secure configuration, synthetic tests run challenge flows with test cards from several issuers, and any new or tightened directive starts in report-only mode [1].

<a id="tbl-csp"></a>**Table 4.** Content Security Policy of the payment page

| Directive | Value | Answers |
| :--- | :--- | :--- |
| `script-src` | A fresh nonce per response and the origins of the approved scripts | T-01, T-11 |
| `frame-src` | The provider's hosted-fields origin and the 3-D Secure sources from the provider's documented configuration | T-02, T-06 |
| `connect-src` | The checkout platform, the provider's API and the fraud supplier's collector | T-04 |
| `form-action` | `'self'` and the 3-D Secure sources from the provider's documented configuration; added in report-only mode first | T-12, T-06 |
| `object-src`, `base-uri` | `'none'` | T-01 |
| `frame-ancestors` | `'none'` | Framing of the page by another site |
| `report-to` | The CSP report collector | T-08, change detection |

The directive values are the case's design, built from the controls the handbook names [5].

<a id="sec-exposure"></a>

## Exposure window

Detection is not prevention, so the model states how long a missed threat could run. A changed first-party bundle fails its Subresource Integrity check in the browser and never runs. Pinning a supplier script to a reviewed version URL is not an integrity check: if the supplier changes the file behind that URL, it runs. A changed supplier script, pinned or not, runs until the synthetic browser's next load notices the new hash, at most 15 minutes, plus the time security operations takes to triage and the supplier or the checkout team takes to remove it [1]. CSP reports from real customers usually arrive sooner, but only when the changed script tries something the policy forbids. A script that stays within the policy and only reads the page is visible only to the baseline comparison.

<a id="sec-residual_risk"></a>

# Residual Risk

<a id="tbl-risk-matrix"></a>**Table 5.** Likelihood x impact matrix

| Likelihood \ Impact | Low | Medium | High |
| :--- | :--- | :--- | :--- |
| High | — | — | T-01 |
| Medium | — | T-06, T-07, T-08 | T-02, T-03, T-04, T-13 |
| Low | — | — | T-05, T-09, T-10, T-11, T-12 |

Three residual risks remain medium and are accepted by the design authority, and one stays open.

- **An overlay drawn in the page (T-02).** CSP cannot see a fake form drawn inside the page's own origin; only the baseline comparison does, every 15 minutes. The design accepts that window because an overlay first needs a script on the page, which the inventory, the absent tag manager and the supplier hash checks make hard to get.

- **Unpinned supplier scripts (T-03).** Some suppliers do not allow their script to be pinned. Each such script has a recorded decision in the inventory, and the synthetic browser compares its hash every 15 minutes, but a change still reaches customers before it is noticed. The acceptance is reviewed when a supplier changes its delivery model, and pinning is a selection criterion for any new supplier.
- **A page changed only for customers (T-09).** A server-side change that serves customers a different page carries a valid nonce and its own integrity attributes, so neither CSP reports nor Subresource Integrity see it, and the synthetic browser sees it only if it is served the same page. What holds this risk is that the change is hard to make: the page is built only by the backend for frontend and released only through the pipeline, and the monitor runs from several networks and browser profiles so that it cannot easily be singled out. The residual risk stays medium.

- **A fake payment page reached from an earlier checkout page (T-13).** Open until the other checkout pages adopt the same inventory and change detection; until then, tag manager changes on checkout pages need the design authority's approval.

Accepted risks are re-rated when a threat-intelligence report names a technique against one of the nine scripts, and at every version of this model.

<a id="sec-assumptions"></a>

# Assumptions

- Card details are entered only in the provider's hosted fields; the provider tokenizes them [4].
- The checkout backend for frontend is the only server that serves the payment page, and the page is never cached by a content delivery network.
- Security operations triages change-detection alerts in hours, not days [5].
- The provider's 3-D Secure configuration lists every issuer domain its challenge flow can frame.

<a id="sec-validation"></a>

# Validation

The model was reviewed with the checkout team before the redesign and again two weeks after CSP enforcement. On a weekday evening that week, customers of one card issuer could not complete 3-D Secure challenges, because the issuer's challenge page was loaded in a frame from a domain the frame directive did not allow; about 1.5% of card payments failed for two hours before CSP reports were correlated with the payment failures and the policy was adjusted [1].

The lesson for the model was that version 1.0 treated the CSP only as a security control and never as a source of availability failures. T-06 was added as a denial-of-service threat against the issuer's element, with three answers: frame sources taken from the provider's documented configuration, synthetic challenge flows with test cards from several issuers, and a report-only period for any new or tightened directive [1]. The case also adds an alert that joins frame-src violations with the payment failure rate by issuer, so that the correlation that took two hours is made by a rule [5].

The model is reviewed again when a script is added to the page, when a supplier changes how it serves its script, when the provider changes its 3-D Secure configuration, and before the other checkout pages adopt the pattern.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 17.6: Controlling payment-page scripts*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.0.0/manuscript/chapters/ch17-application-and-api-security.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Appendix A.1: The reference organization*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.0.0/manuscript/appendices/appendix-a-worked-security-cases.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 5.6: A common control set for PCI DSS, NIS2 and ISO 27001*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.0.0/manuscript/chapters/ch05-security-requirements-and-control-design.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 11.6: Segmenting the cardholder data environment*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.0.0/manuscript/chapters/ch11-network-security-architecture.qmd
5. DocForge security architecture examples (2026). *Payment page case: illustrative assumptions (cases/payment-page-cde/assumptions.yaml)*.

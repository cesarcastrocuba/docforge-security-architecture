---
title: "Threat Model: Payment Page"
subtitle: "STRIDE per element for the page where customers enter their card"
doc_type: "threat-model"
system: "Online checkout payment page"
version: "1.1.0"
language: "en"
date: "2025-03-21"
data:
  threats: "data/threats.csv"
document_control:
  version: "1.1.0"
  status: "Reviewed"
  owner: "Security architecture"
  reviewers:
    - "Checkout team"
    - "Security operations"
    - "Payments lead"
  approvers:
    - "Design authority"
  history:
    - version: "1.0.0"
      date: "2024-11-15"
      author: "Security architecture"
      changes: "Model of the isolated payment page before the redesign"
    - version: "1.1.0"
      date: "2025-03-21"
      author: "Security architecture"
      changes: "After CSP enforcement: 3-D Secure frame threat T-06 and its synthetic tests"
---

# Scope and Assets {#sec-scope_and_assets}

This model covers the payment page of Quillmere's online checkout: the page type served by the checkout backend for frontend, the scripts it loads, the payment provider's hosted fields and the 3-D Secure challenge, and the controls that watch the page [@pay-handbook-17-6]. It follows the four questions of the OWASP Threat Modeling process (what are we working on, what can go wrong, what are we going to do about it, did we do a good enough job) and applies STRIDE to each element of the data-flow diagram. Version 1.0 modelled the page as designed; version 1.1 adds what enforcement taught us.

The trigger was a card-skimming script found on a marketing page in the year the security programme started [@pay-handbook-a1]. That script did not reach the payment page, but the payment page loaded 47 scripts, marketing could add more through the tag manager without a release, and nothing compared what customers actually received with what had been approved [@pay-handbook-17-6]. PCI DSS v4.0.1 made two answers mandatory from 31 March 2025: requirement 6.4.3 (inventory, authorization and integrity of every payment page script) and requirement 11.6.1 (detection of unauthorized changes to the page and its security headers, at least weekly) [@pay-handbook-5-6].

## Assets {#sec-assets}

| Asset | Why it matters | Where it lives |
| :--- | :--- | :--- |
| Card details | The skimmer's target; their theft is a reportable breach and a PCI DSS failure | Typed into the provider's hosted fields; tokenized by the provider and never sent to Quillmere [@pay-handbook-11-6] |
| The payment page | Every script on it runs with the page's privileges and can draw over the hosted fields | Built per request by the checkout backend for frontend |
| Security headers | The CSP is the control that limits scripts, frames and connections; a weakened header disarms it | Set by the backend for frontend, checked by the synthetic browser |
| Customer and order data | Name, address, basket and amount, visible to any script on the page | Rendered into the page |
| Script inventory and baseline | Say what the page may contain; tampering with them hides an attack | Inventory store, changed only through the design authority |

: Assets of the payment page {#tbl-assets}

## Attackers we design against {#sec-attackers}

- **Skimming groups** who inject a script that copies what customers type and sends it to a collection domain. They reach a page through a third-party script, a compromised library or a tag manager account, not through the retailer's servers.
- **A compromised supplier.** A supplier whose script the page loads changes it at its own origin, deliberately or because the supplier itself was breached. The browser refuses the new script only if the page carries the hash of the reviewed version; otherwise somebody has to compare hashes after the fact.
- **A well-meaning insider.** A marketing user adds a tag to a checkout page to measure a campaign. Until the other checkout pages adopt the same pattern, the tag manager can still reach the pages before the payment step.

The model does not cover attacks on the provider's environment, which the provider evidences, nor attacks on customers' devices, which no page control can stop.

<!-- standards -->

# Data-Flow Diagram {#sec-data_flow_diagram}

@fig-dfd shows the payment page and the provider's hosted fields in the customer's browser, the payment provider that receives the card details and returns a token, the issuer's 3-D Secure challenge framed by the page, the third-party scripts the page still loads, and the checkout platform: the backend for frontend, the synthetic browser, the CSP report collector and the script inventory.

```diagram
type: dataflow
id: fig-dfd
orientation: landscape
title: Payment page data flow
elements:
  - {id: customer, kind: external, label: Customer, at: [1, 0]}
  - {id: page, kind: process, label: 1. Payment page, at: [1, 1]}
  - {id: fields, kind: process, label: 4. Hosted fields (provider), at: [2, 1]}
  - {id: acs, kind: external, label: Issuer 3-D Secure, at: [2, 0]}
  - {id: provider, kind: external, label: Payment provider, at: [2, 2]}
  - {id: thirdparty, kind: external, label: Third-party scripts, at: [0, 1]}
  - {id: bff, kind: process, label: 2. Checkout BFF, at: [0, 2]}
  - {id: reports, kind: store, label: D1 CSP reports, at: [1, 2]}
  - {id: soc, kind: external, label: Security operations, at: [2, 3]}
  - {id: inventory, kind: store, label: D2 Script inventory, at: [0, 3]}
  - {id: monitor, kind: process, label: 3. Synthetic browser, at: [1, 3]}
boundaries:
  - {id: browser, label: Customer browser, contains: [page, fields]}
  - {id: platform, label: Checkout platform, contains: [bff, reports, inventory, monitor]}
relations:
  - {from: customer, to: page, label: basket and address}
  - {from: customer, to: fields, label: card details}
  - {from: fields, to: provider, label: card details}
  - {from: provider, to: page, label: token}
  - {from: page, to: bff, label: "token, order"}
  - {from: bff, to: page, label: "page, nonce, headers"}
  - {from: thirdparty, to: page, label: "fraud and consent scripts"}
  - {from: acs, to: page, label: challenge frame}
  - {from: page, to: reports, label: CSP violations}
  - {from: reports, to: soc, label: alerts}
  - {from: inventory, to: monitor, label: approved baseline}
  - {from: monitor, to: bff, label: loads page every 15 min}
  - {from: monitor, to: soc, label: differences}
```

Card details travel only from the customer to the hosted fields and on to the provider; the page and the checkout platform see only the token. The challenge frame is loaded by the payment page itself, which is why the page's frame directive decides whether a challenge can load.

## The nine approved scripts {#sec-inventory}

The scripts are the retailer's checkout bundle, the provider's hosted-fields and 3-D Secure scripts, fraud device fingerprinting and consent management [@pay-handbook-17-6]. This is the inventory (D2) as approved by the design authority; the split into nine files, the owners and the dates are the case's [@pay-assumptions].

| Script | Purpose | Owner | Approved | Integrity | Loads further files |
| :--- | :--- | :--- | :--- | :--- | :--- |
| S-1 Checkout bundle, page logic | Basket, address and page logic | Checkout team | 2025-01-17 | SRI | No |
| S-2 Checkout bundle, payment step | Messages with the hosted fields; submits the token | Checkout team | 2025-01-17 | SRI | No |
| S-3 Checkout bundle, error reports | Failed payments and load errors to the checkout platform | Checkout team | 2025-01-17 | SRI | No |
| S-4 Hosted-fields loader | Places the provider's card fields | Payments lead | 2025-01-17 | Pinned, SRI | S-5 only |
| S-5 Hosted-fields client | Talks to the fields and returns the token | Payments lead | 2025-01-17 | Pinned, SRI | No |
| S-6 3-D Secure device check | Data the issuer needs before a challenge | Payments lead | 2025-02-21 | Hash compared | Yes, 2 files |
| S-7 3-D Secure challenge | Opens the issuer's challenge frame | Payments lead | 2025-02-21 | Hash compared | No |
| S-8 Fraud fingerprinting | Device signals for the fraud score | Fraud team | 2025-02-21 | Hash compared | Yes, 3 files |
| S-9 Consent manager | Applies the customer's cookie choices on this page | Data protection officer | 2025-01-17 | Pinned, SRI | No |

: Script inventory of the payment page {#tbl-inventory}

The last column matters as much as the first. Requirement 6.4.3 covers every script that runs in the customer's browser, whoever loaded it, so the inventory also names the five files that S-6 and S-8 fetch for themselves. S-6, S-7 and S-8 were approved later than the others because each needed a recorded decision to run without a pinned version.

# Trust Boundaries {#sec-trust_boundaries}

| Boundary | What crosses it | Why it is a boundary |
| :--- | :--- | :--- |
| Browser to checkout platform | Basket, address and the page with its nonce and headers | The browser is untrusted; the server builds each page with a fresh nonce, and everything the page may load is named in its CSP |
| Page to hosted fields | Messages between the page and the provider's iframes | Separate origins: the page cannot read card details, but a script on the page could draw a form over them [@pay-handbook-17-6] |
| Page to third-party scripts | Script code loaded from the supplier's origin | Fraud fingerprinting, consent management and the provider's scripts run with the page's privileges; each has an owner in the inventory |
| Provider to issuer | The 3-D Secure challenge | Loaded in a frame from the issuer's domain, which neither Quillmere nor the provider controls |
| Checkout platform to security operations | CSP reports and synthetic-browser differences | Alerts leave the team that owns the page; their quality decides how fast anyone reacts |

: Trust boundaries of the payment page {#tbl-boundaries}

# Threats {#sec-threats}

Each threat is rated with the OWASP Risk Rating Methodology on three levels; the risk level is the product of likelihood and impact. Ratings are the team's judgement at version 1.1 [@pay-assumptions].

<!-- threat-table -->

## How an attacker would get the card details {#sec-attack-tree}

@fig-attack-tree puts the threats together from the skimmer's side. An attacker needs a script that runs on the page, a way to capture what the customer types and a way to get the data out; every leaf names the control that answers it.

```diagram
type: attack-tree
id: fig-attack-tree
title: "Capture card details on the payment page"
alt: "Attack tree. To capture card details the attacker needs all three: a script running on the payment page, a way to capture what the customer types, and a way to get the data out. A script can run through the tag manager, which the payment page no longer loads, or through a changed supplier script that has no fixed version, answered by hash comparison every 15 minutes. The hosted fields cannot be read across origins, so capture needs a fake card form drawn over them or a redirect to a fake payment page, both caught by comparing the page with its baseline. Data can leave through a connection to the attacker's domain, blocked by the connect-src allowlist, or through a form submitted elsewhere, blocked by form-action."
nodes:
  - {id: goal, label: Capture card details on the payment page, gate: and}
  - {id: run, label: Run a script on the page, parent: goal}
  - {id: tag, label: Add a tag through the tag manager, parent: run, feasibility: low, mitigations: [No tag manager on the payment page]}
  - {id: supplier, label: Change an unpinned supplier script, parent: run, feasibility: medium, mitigations: [Hash compared every 15 minutes]}
  - {id: capture, label: Capture what the customer types, parent: goal}
  - {id: overlay, label: Draw a fake card form over the fields, parent: capture, feasibility: medium, mitigations: [Baseline comparison of the page]}
  - {id: redirect, label: Send customers to a fake payment page, parent: capture, feasibility: low, mitigations: [Navigation targets in the baseline]}
  - {id: exfil, label: Get the data out, parent: goal}
  - {id: connect, label: Send data to a collection domain, parent: exfil, feasibility: low, mitigations: [connect-src allowlist]}
  - {id: submit, label: Submit a form to another site, parent: exfil, feasibility: low, mitigations: [form-action allowlist]}
```

A changed first-party bundle (T-05), a changed file of a pinned supplier and a cached page that reuses one nonce (T-11) are left out of the tree because Subresource Integrity (SRI) and the no-store rule close them. The tree has two consequences for the design. First, a single control is not enough: CSP limits where data can go, but an overlay drawn inside the page's own origin is invisible to CSP and needs the baseline comparison to be noticed. Second, the cheapest branch left to an attacker is a supplier script that cannot be pinned, which is why it is the main residual risk below.

# Mitigations {#sec-mitigations}

- **Fewer scripts (T-01, T-04, T-13).** The payment step became its own page type, with no tag manager and only the scripts payment needs, nine in total, down from 47 [@pay-handbook-17-6]. Every script that is not on the page is one less supplier whose compromise reaches card entry.
- **Content Security Policy (T-01, T-02, T-04, T-11, T-12).** A nonce-based CSP restricts scripts, frames, connections and form targets. It ran in report-only mode for four weeks before enforcement [@pay-handbook-17-6]. @tbl-csp lists the directives and the threats each one answers.
- **Integrity (T-03, T-05).** First-party bundles use SRI; third-party scripts are pinned to reviewed versions where the provider allows it [@pay-handbook-17-6]. Pinned means two things together: the supplier serves the file at a versioned address, and the page carries its hash in the `integrity` attribute. The provider's two hosted-fields scripts (S-4, S-5) and the consent manager (S-9) are pinned. The 3-D Secure scripts and fraud fingerprinting (S-6 to S-8) are not, because their suppliers change the file behind a fixed address [@pay-assumptions].
- **Inventory and approval (T-07).** Each script has an owner, a purpose and an approval; adding one is a change through the design authority [@pay-handbook-17-6].
- **Change detection (T-02, T-05, T-08, T-09).** CSP violation reports and a synthetic browser that loads the page every 15 minutes, compares scripts and headers with the approved baseline and alerts security operations [@pay-handbook-17-6].
- **3-D Secure (T-06).** Frame sources follow the provider's documented 3-D Secure configuration, synthetic tests run challenge flows with test cards from several issuers, and any new or tightened directive starts in report-only mode [@pay-handbook-17-6].

| Directive | Value | Answers |
| :--- | :--- | :--- |
| `default-src` | `'none'`, so that anything not named below is refused | T-01, T-04 |
| `script-src` | A fresh nonce per response, with `'strict-dynamic'`: a script tag without the nonce does not run, and an approved script may load its own further files | T-01, T-11 |
| `style-src`, `img-src`, `font-src` | The checkout platform only; an open `img-src` would let a script send data out in an image address | T-04 |
| `frame-src` | The provider's hosted-fields origin and the 3-D Secure sources from the provider's documented configuration | T-02, T-06 |
| `connect-src` | The checkout platform, the provider's API and the fraud supplier's collector | T-04 |
| `form-action` | `'self'` and the 3-D Secure sources from the provider's documented configuration; added in report-only mode first | T-12, T-06 |
| `object-src`, `base-uri` | `'none'`; `base-uri` does not fall back to `default-src` | T-01 |
| `frame-ancestors` | `'none'` | Framing of the page by another site |
| `report-to` and `report-uri` | The same CSP report collector in both; a browser that supports `report-to` ignores `report-uri` | T-08, T-09, change detection |

: Content Security Policy of the payment page {#tbl-csp}

The directive values are the case's design, built from the controls the handbook names [@pay-assumptions]. `report-uri` is deprecated and still needed: in March 2025 Firefox does not act on `report-to`, and without the older directive its customers would send no reports.

`'strict-dynamic'` has a price. A file that an approved script loads inherits its trust: the browser runs it without a nonce or a hash, and no violation report is sent, whatever its address. The team compared it with listing the suppliers' hosts instead. A host list would report a file from a new address, but it also lets any file on a listed host run, which gives away most of what the nonce buys, and it breaks payments whenever the 3-D Secure provider moves a file to another host. The design keeps `'strict-dynamic'` and accepts that CSP reports are blind to these files. Only the synthetic browser sees them: its baseline holds the address and hash of all fourteen files the page may run, the nine scripts and the five they load, and any other file is an alert. What such a file can do with the data it reads is still limited by `connect-src`, `img-src` and `form-action`, which apply to every script on the page.

## Exposure window {#sec-exposure}

Detection is not prevention, so the model states how long a missed threat could run. A changed first-party bundle or pinned supplier file fails its SRI check in the browser and never runs; the page then has to work without it, which the tests with blocked scripts cover. A changed file behind one of the three unpinned scripts, or a new file that one of them loads, does run. It runs until the synthetic browser's next load notices the new hash, at most 15 minutes, plus the time security operations takes to triage and the checkout team takes to remove the script [@pay-handbook-17-6]. With triage in hours, the honest estimate is hours, not 15 minutes. CSP reports from real customers usually arrive sooner, but only when the changed script tries something the policy forbids. A script that stays within the policy and only reads the page is visible only to the baseline comparison.

# Residual Risk {#sec-residual_risk}

<!-- risk-matrix -->

Four residual risks remain medium and are accepted by the design authority, and one stays open.

- **An overlay drawn in the page (T-02).** CSP cannot see a fake form drawn inside the page's own origin; only the baseline comparison does, every 15 minutes. The design accepts that window because an overlay first needs a script on the page, which the inventory, the absent tag manager and SRI make hard to get.

- **Unpinned supplier scripts (T-03).** Some suppliers do not allow their script to be pinned, and two of those scripts load further files. Each such script has a recorded decision in the inventory, and the synthetic browser compares its hash and those of the files it loads every 15 minutes, but a change still reaches customers before it is noticed. The acceptance is reviewed when a supplier changes its delivery model, and pinning is a selection criterion for any new supplier.
- **An issuer's new challenge domain (T-06).** Issuers change the domain of their challenge page without telling the retailer, and the provider's documentation can lag behind. That is how the payments failed in March, and it can happen again. The alert on refused frames and payment failures by issuer shortens the failure; it does not prevent it. The payments lead can add the domain through the fast path for policy changes.
- **A page changed only for customers (T-09).** A server-side change that serves customers a different page carries a valid nonce and its own integrity attributes, so neither CSP reports nor Subresource Integrity see it, and the synthetic browser sees it only if it is served the same page. What holds this risk is that the change is hard to make: the page is built only by the backend for frontend and released only through the pipeline, and the monitor runs from several networks and browser profiles so that it cannot easily be singled out. The residual risk stays medium.
- **A fake payment page reached from an earlier checkout page (T-13).** Open until the other checkout pages adopt the same inventory and change detection; until then, tag manager changes on checkout pages need the design authority's approval.

Accepted risks are re-rated when a threat-intelligence report names a technique against one of the nine scripts or the files they load, and at every version of this model. If a real change to an unpinned script ever takes longer than four hours to remove, the acceptance of T-03 lapses and the script leaves the page until its supplier offers a fixed version [@pay-assumptions].

# Assumptions {#sec-assumptions}

- Card details are entered only in the provider's hosted fields; the provider tokenizes them [@pay-handbook-11-6].
- The checkout backend for frontend is the only server that serves the payment page, and the page is never cached by a content delivery network.
- Security operations triages change-detection alerts in hours, not days [@pay-assumptions].
- The provider corrects its documented 3-D Secure configuration when an issuer's domain is missing from it. The model does not assume that the list is complete; T-06 carries that risk.

# Validation {#sec-validation}

The model was reviewed with the checkout team before the redesign and again two weeks after CSP enforcement. On a weekday evening that week, customers of one card issuer could not complete 3-D Secure challenges, because the issuer's challenge page was loaded in a frame from a domain the frame directive did not allow; about 1.5% of card payments failed for two hours before CSP reports were correlated with the payment failures and the policy was adjusted [@pay-handbook-17-6].

The lesson for the model was that version 1.0 treated the CSP only as a security control and never as a source of availability failures. T-06 was added as a denial-of-service threat against the issuer's element, with three answers: frame sources taken from the provider's documented configuration, synthetic challenge flows with test cards from several issuers, and a report-only period for any new or tightened directive [@pay-handbook-17-6]. The case also adds an alert that joins frame-src violations with the payment failure rate by issuer, so that the correlation that took two hours is made by a rule [@pay-assumptions].

The model is reviewed again when a script is added to the page, when a supplier changes how it serves its script, when the provider changes its 3-D Secure configuration, and before the other checkout pages adopt the pattern.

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

This model covers the payment page of Quillmere's online checkout: the page type served by the checkout backend for frontend, the scripts it loads, the payment provider's hosted fields and the 3-D Secure challenge, and the controls that watch the page [@pay-handbook-17-6]. It follows the four questions of the OWASP Threat Modeling process and applies STRIDE to each element of the data-flow diagram.

The assets are:

- **Card details**, typed by the customer into the provider's hosted fields; they never reach Quillmere's servers because the provider tokenizes them [@pay-handbook-11-6].
- **The payment page itself**: the scripts it runs and its security headers, which PCI DSS requirements 6.4.3 and 11.6.1 protect [@pay-handbook-17-6].
- **Customer and order data** shown on the page: name, address, basket and amount.
- **The script inventory and baseline** that say what the page may contain.

The trigger for the model was a card-skimming script found on a marketing page in the year the security programme started [@pay-handbook-a1].

<!-- standards -->

# Data-Flow Diagram {#sec-data_flow_diagram}

The diagram shows the payment page in the customer's browser, the provider's hosted fields and the issuer's 3-D Secure challenge, the third-party scripts the page still loads, and the checkout platform: the backend for frontend, the synthetic browser, the CSP report collector and the script inventory.

```diagram
type: dataflow
id: fig-dfd
orientation: landscape
title: Payment page data flow
elements:
  - {id: customer, kind: external, label: Customer, at: [0, 1]}
  - {id: page, kind: process, label: 1. Payment page, at: [1, 1]}
  - {id: fields, kind: process, label: 4. Hosted fields (provider), at: [1, 2]}
  - {id: acs, kind: external, label: Issuer 3-D Secure, at: [1, 3]}
  - {id: thirdparty, kind: external, label: Third-party scripts, at: [1, 0]}
  - {id: bff, kind: process, label: 2. Checkout BFF, at: [2, 1]}
  - {id: reports, kind: store, label: D1 CSP reports, at: [2, 2]}
  - {id: soc, kind: external, label: Security operations, at: [2, 3]}
  - {id: inventory, kind: store, label: D2 Script inventory, at: [3, 1]}
  - {id: monitor, kind: process, label: 3. Synthetic browser, at: [3, 2]}
boundaries:
  - {id: platform, label: Checkout platform, contains: [bff, reports, inventory, monitor]}
relations:
  - {from: customer, to: page, label: basket and address}
  - {from: customer, to: fields, label: card details}
  - {from: bff, to: page, label: "page, nonce, headers"}
  - {from: thirdparty, to: page, label: "fraud and consent scripts"}
  - {from: fields, to: acs, label: challenge}
  - {from: page, to: reports, label: CSP violations}
  - {from: reports, to: soc, label: alerts}
  - {from: inventory, to: monitor, label: approved baseline}
  - {from: monitor, to: bff, label: loads page every 15 min}
  - {from: monitor, to: soc, label: differences}
```

# Trust Boundaries {#sec-trust_boundaries}

- **Browser to checkout platform.** The browser is untrusted. The page is built on the server with a fresh nonce per response, and everything it may load is named in its CSP.
- **Page to hosted fields.** The provider's iframes are a separate origin. The page cannot read card details, but a script on the page could draw a form over them [@pay-handbook-17-6].
- **Page to third-party scripts.** Fraud fingerprinting, consent management and the provider's scripts run with the page's privileges; each is an approved supplier with an owner in the inventory.
- **Provider to issuer.** The 3-D Secure challenge is loaded in a frame from the issuer's domain, which Quillmere does not control.

# Threats {#sec-threats}

Each threat is rated with the OWASP Risk Rating Methodology on three levels; the risk level is the product of likelihood and impact.

<!-- threat-table -->

# Mitigations {#sec-mitigations}

- **Fewer scripts (T-01, T-04).** The payment step became its own page type, with no tag manager and only the scripts payment needs: the checkout bundle, the provider's hosted fields and 3-D Secure scripts, fraud fingerprinting and consent management, nine in total, down from 47 [@pay-handbook-17-6].
- **Content Security Policy (T-01, T-02, T-04).** A nonce-based CSP restricts scripts, frames and connections. It ran in report-only mode for four weeks before enforcement.
- **Integrity (T-03, T-05).** First-party bundles use Subresource Integrity; third-party scripts are pinned to reviewed versions where the provider allows it.
- **Inventory and approval (T-07).** Each script has an owner, a purpose and an approval; adding one is a change through the design authority.
- **Change detection (T-02, T-05, T-08, T-09).** CSP violation reports and a synthetic browser that loads the page every 15 minutes, compares scripts and headers with the approved baseline and alerts security operations [@pay-handbook-17-6].
- **3-D Secure (T-06).** Frame sources follow the provider's documented 3-D Secure configuration, synthetic tests run challenge flows with test cards from several issuers, and a new or tightened directive starts in report-only mode.

# Residual Risk {#sec-residual_risk}

<!-- risk-matrix -->

Two residual risks remain medium and are accepted by the design authority. Some suppliers do not allow their script to be pinned (T-03); the synthetic browser detects a change within 15 minutes, but not before customers load it. A changed page served only to customers (T-09) is seen by CSP reports, not by the synthetic browser. Both are reviewed when a supplier changes its delivery model.

# Assumptions {#sec-assumptions}

- Card details are entered only in the provider's hosted fields; the provider tokenizes them [@pay-handbook-11-6].
- The checkout backend for frontend is the only server that serves the payment page.
- Security operations triages change-detection alerts in hours, not days [@pay-assumptions].

# Validation {#sec-validation}

The model was reviewed with the checkout team before the redesign and again two weeks after CSP enforcement, when customers of one card issuer could not complete 3-D Secure challenges: about 1.5% of card payments failed for two hours on a weekday evening before CSP reports were correlated with the payment failures [@pay-handbook-17-6]. T-06 was added then. The model is reviewed again when a script is added to the page or the provider changes its 3-D Secure configuration.

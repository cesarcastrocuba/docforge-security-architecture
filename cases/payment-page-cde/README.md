# Card data environment and payment page scripts

This is the brief the security architecture team works from. Facts marked
*(handbook 17.6)* or similar come from the section of the *Security Architecture
Handbook* named in brackets; figures marked *(assumed)* are illustrative and listed
in `assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group, the retailer of the architecture cases, takes card payments
in its stores on about 1,600 payment terminals *(handbook 11.6)* and online through a payment
provider's hosted fields *(handbook 17.6)*. In the year that started
its security programme it found a card-skimming script on a marketing page
*(handbook Appendix A.1)*. Card data is tokenized at the provider, which keeps the
order services out of most of the PCI DSS scope *(handbook 11.6)*.

## 2. Business context and drivers

- **PCI DSS v4.0.1.** Requirement 6.4.3 asks for an inventory, an authorization and
  an integrity check of every script on a payment page; requirement 11.6.1 asks for
  detection of unauthorized changes to the page and its security headers at least
  weekly. Both became mandatory on 31 March 2025 *(handbook 5.6, 17.6)*.
- **The acquisition.** In the 40 acquired Vantmoor stores, terminals share a flat
  network with tills, back-office PCs, cameras and guest Wi-Fi controllers, which
  brings about 2,300 more devices into scope *(handbook 11.6)*.
- **One evidence store.** The common control framework already serves ISO/IEC 27001
  and NIS2; the PCI DSS team still keeps its own spreadsheets *(handbook 5.6)*.

## 3. Current state

| Area | Today |
| --- | --- |
| Payment page | 47 scripts on the checkout and payment pages: analytics, A/B testing, chat, consent, the tag manager, fraud fingerprinting and the provider's scripts *(handbook 17.6)* |
| Script changes | Marketing adds scripts through the tag manager without a release *(handbook 17.6)* |
| Card entry | Provider hosted fields in iframes; scripts on the page can still overlay or replace them *(handbook 17.6)* |
| Original stores | Terminals on a dedicated segment *(handbook 11.6)*, held by the store firewall until the store zero trust programme installs the gateway pair *(assumed)* |
| Acquired stores | Flat network; terminals managed locally *(handbook 11.6)* |
| Controls | 171 common controls, 68% with automated evidence *(handbook 5.6)* |

## 4. The problem

The next PCI DSS assessment is eight months away *(handbook 11.6)*. Two questions:
*how can the acquired stores leave most of their devices out of scope without
closing for network work, and how can the payment page be shown to run only approved
scripts, weekly or better, without hurting conversion in the peak season?*

## 5. Objectives and success measures

| Objective | Measure | Target |
| --- | --- | --- |
| Smaller scope | Devices in PCI DSS scope in acquired stores | about 2,300 fewer *(handbook 11.6)* |
| Isolated segments | Paths from other segments to the terminal segment in segmentation tests | none *(handbook 11.6)* |
| Fewer scripts | Scripts on the payment page | 47 to 9 *(handbook 17.6)* |
| Change detection | Payment page checked against the approved baseline | every 15 minutes *(handbook 17.6)* |
| Conversion | Conversion on the payment step | no measurable change *(handbook 17.6)* |
| Evidence | 6.4.3 and 11.6.1 at the assessment | in place with automated evidence *(handbook 17.6)* |

## 6. Scope

In scope: the payment page and its scripts, the checkout backend for frontend that
serves it, the payment provider's hosted fields and 3-D Secure flow, the terminal
segment and the terminal management segment in all stores, and the controls and
evidence for PCI DSS requirements 6.4.3, 11.6.1 and 10.4.

Out of scope: the provider's own environment, customer sign-in, and the other
checkout pages, which receive the same pattern afterwards. The acquired Vantmoor webshop is
also out of scope: it sends customers to its own provider's page and Vantmoor attests for it
separately, as the merchant, until it is switched off in January 2026 *(assumed)*.

## 7. Stakeholders

| Stakeholder | Interest |
| --- | --- |
| Chief information security officer | Sponsor; owns the assessment |
| Head of digital commerce | Conversion on the payment step |
| Marketing | Tags on the other pages; no tags on the payment page |
| Network team | Site template and network access control in acquired stores |
| Payment provider | Hosted fields, 3-D Secure, validated point-to-point encryption terminals |
| Security operations | Alerts from change detection and CSP reports |
| Design authority | Approves every new script on the payment page *(handbook 17.6)* |

## 8. Requirements

1. Model the threats to the payment page, including those that come through
   third-party scripts and the 3-D Secure flow.
2. State the application security requirements of the payment page against OWASP
   ASVS 5.0.0 level 2, with evidence for each.
3. Review the card data environment design before the assessment: segmentation,
   terminal management, monitoring scope and the payment page.

## 9. Constraints

- Stores cannot close for network work; store sales tolerate 2 hours offline
  *(handbook 11.6)*.
- No change to card entry: the provider's hosted fields stay *(handbook 17.6)*.
- The peak season sits inside the eight months.

## 10. Assumptions and open questions

Dates, review participants and the requirement statuses at the time of the review
are illustrative; `assumptions.yaml` lists them. Open question: which suppliers serve
their script at a fixed version, so that the browser can check its hash?

## 11. What is asked of the architects

1. A **threat model** of the payment page.
2. **Security requirements** for the payment page, traced to ASVS 5.0.0.
3. An **architecture review** of the card data environment before the assessment.
4. A **presentation** for the steering group.

## How the documents answer the brief

| Document | Answers |
| --- | --- |
| Threat model | Requirement 1: what can go wrong on the payment page |
| Security requirements | Requirement 2: what the page must do and the evidence |
| Architecture review | Requirement 3: findings before the assessment |
| Presentation | Scope, scripts and evidence for the steering group |

## Trade-offs accepted

The payment page loses the tag manager and every script that payment does not need;
adding one goes through the design authority. The acquired stores' terminals are
replaced with validated point-to-point encryption models, at a cost of about
1.1 million euros with the network equipment *(handbook 11.6)*.

## What happened

Scripts fell from 47 to 9 and conversion did not change; the assessment found 6.4.3
and 11.6.1 in place with automated evidence *(handbook 17.6)*. Two weeks after the
CSP was enforced, customers of one card issuer could not complete 3-D Secure
challenges because the CSP did not allow the issuer's frame; about 1.5% of card
payments failed for two hours *(handbook 17.6)*. At the end of July 2025 the assessor
rejected the log review evidence, because collection excluded the terminal management
segment *(handbook 5.6)*; the rules were corrected within two weeks. A month later, two
months after the last store migrated, the semi-annual segmentation test found a digital
signage player on a terminal port excluded from network access control *(handbook 11.6)*.
The network team removed 14 more static exceptions by 26 September *(date assumed)*.

## Principles the design is reviewed against

- Keep card data out of reach rather than protect it everywhere.
- Only scripts the payment needs, each with an owner and an approval.
- Evidence scope must match the obligation's scope.

## Provenance

The figures come from Sections 5.6, 11.6 and 17.6 and Appendix A of the *Security
Architecture Handbook* v1.14.1.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Software architecture cases*: [Extracting Payment from the core](https://cesarcastrocuba.github.io/docforge-software-architecture/site/payment-extraction/index.html)
- *Cloud and network architecture cases*: [A network for the order platform in two regions, private paths to models and an entry that moves checkout in steps](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/two-region-network/index.html)

## Documents

- [Architecture Review: Cardholder Data Environment](arch-review/draft.md)
- [Card data out of reach, scripts under control](deck/draft.md)
- [Security Requirements: Payment Page](security-requirements/draft.md)
- [Threat Model: Payment Page](threat-model/draft.md)

Source: [Security Architecture Handbook (release v1.14.1)](https://cesarcastrocuba.github.io/handbook-security-architecture/manuscript/chapters/ch17-application-and-api-security.html), section 17.6.

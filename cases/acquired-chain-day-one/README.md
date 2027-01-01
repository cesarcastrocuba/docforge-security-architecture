# Day-1 security for the acquired chain

This is the brief the security architecture team works from. Facts marked
*(handbook 19.6)* or similar come from the section of the *Security Architecture
Handbook* named in brackets; figures marked *(assumed)* are illustrative and listed
in `assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group signs the acquisition of Vantmoor Stores, a regional
competitor, four months before closing. Vantmoor has 40 stores, about 46
applications, one directory, a webshop with 1.4 million customer accounts, a
supplier portal, flat store networks, endpoint detection on about 61% of its devices
and a security team of three *(handbook 19.6)*. The integration runs over 24 months
in three tranches *(handbook 2.6)*.

## 2. Business context and drivers

- **Trading continues.** Stores and the webshop must trade without interruption
  through closing *(handbook 19.6)*.
- **Working together from week one.** Email, collaboration and finance reporting
  must work across both organizations in the first week *(handbook 19.6)*.
- **No access before closing.** Due diligence is limited to the data room,
  interviews and an external assessment *(handbook 19.6)*.

## 3. Current state

| Area | Before closing |
| --- | --- |
| Internet exposure | 14 exposed services, 2 of them remote desktop; leaked credentials for 9 accounts *(handbook 19.6)* |
| Endpoints | Detection on about 61% of devices *(handbook 19.6)* |
| Networks | Flat store networks; terminals share them with tills, PCs and cameras *(handbook 11.6)* |
| Identity | One directory; customer passwords with a fast, outdated hash *(handbook 8.6)* |
| Webshop | Run by a partner on a platform out of vendor support *(assumed, as in the enterprise architecture cases)*; customers pay on the page of Vantmoor's own payment provider *(assumed)* |
| Security team | Three people, no architects *(handbook 2.6)* |

## 4. The problem

*How can both estates be protected from the day of closing, without connecting them
so early that a compromise spreads, or so late that the business cannot work together?*
And then: *what must change in the acquired estate, in which order, to reach the
acquirer's architecture within the tranches?*

## 5. Objectives and success measures

| Objective | Measure | Target |
| --- | --- | --- |
| Visibility | Endpoint detection coverage of the acquired estate | 61% to 99% in three weeks *(handbook 19.6)* |
| Exposure | Services exposed to the internet that should not be | none before closing *(handbook 19.6)* |
| Containment | Security incidents crossing between the estates in the first year | none *(handbook 19.6)* |
| A plan | Gaps against the 18 critical standards with dates in the tranches | within 30 days *(handbook 2.6)* |

## 6. Scope

In scope: the acquired estate and the connection zone, the Day-1 controls, the
30-day gap assessment and the security work packages of the tranches. Out of scope:
the integration's business and application roadmap, which the enterprise architecture
cases cover.

## 7. Stakeholders

| Stakeholder | Interest |
| --- | --- |
| Chief information security officer | Sponsor; approves each widening of the connection zone |
| Integration programme director | Tranche dates; email, collaboration and reporting from week one |
| Vantmoor security team | Day-1 runbook under the clean-team rules; their roles after closing |
| Security operations | Monitoring the acquired estate from Day 1 |
| Card-acquiring bank | PCI DSS attestation of the webshop, which Vantmoor signs as the merchant |
| Store operations | No store closes for security work |

## 8. Requirements

1. State which ISO/IEC 27001 Annex A controls apply to the acquired estate and how
   far each is in place after Day 1.
2. Compare the acquired estate with the acquirer's target, block by block, and
   record what was bridged on Day 1.
3. Place the security work in the three integration tranches.

## 9. Constraints

- No access to the target's systems before closing *(handbook 19.6)*.
- The two-hour offline tolerance of store sales applies throughout *(handbook 6.6)*.

## 10. Assumptions and open questions

Dates, the names of the work packages and the control statuses are illustrative;
`assumptions.yaml` lists them.

## 11. What is asked of the architects

1. A **control matrix** of the acquired estate after Day 1.
2. A **gap analysis** against the acquirer's critical standards.
3. A **security roadmap** in the integration tranches.
4. A **presentation** for the integration board.

## How the documents answer the brief

| Document | Answers |
| --- | --- |
| Control matrix | Requirement 1 |
| Gap analysis | Requirement 2 |
| Security roadmap | Requirement 3 |
| Presentation | The Day-1 approach for the integration board |

## Trade-offs accepted

The Day-1 programme costs about 1.3 million euros in its first six months, with a
temporary team of eight *(handbook 19.6)*. The connection zone slows some
integrations, which wait for their flow to be allowed. The webshop runs until
January 2026 on a platform that its vendor no longer patches, scanned every month and, from the
end of January 2025, behind a web application firewall; replacing the platform for so short a
time was rejected *(assumed)*. The shop takes no card data, but PCI DSS asks for patches on the server
that sends customers to the payment page, so the card-acquiring bank had to accept a compensating
control *(assumed)*.

## What happened

Endpoint detection reached 99% in three weeks, exposed services fell to none, and no
incident crossed between the estates in the first year; detection found a dormant
remote access tool left by a former supplier *(handbook 19.6)*. On the third day, the
second batch of credential resets broke the service account that sent nightly prices to the 40
stores, which opened with the previous day's prices *(handbook 19.6)*. All 40 stores were on the
site template by the end of June 2025 *(date assumed)*, before the PCI DSS assessment. The
card-acquiring bank accepted the compensating control for the webshop on 21 February 2025, until
the end of January 2026 *(assumed)*. To
ease the first application moves the integration used two two-way directory trusts, which
it had refused for closing day; they were removed by month 9, and the acquired directory
was switched off in month 23, on 28 September 2026, once the last acquired store tills
had stopped signing in to it *(handbook 6.6)*. The roadmap was reviewed after one year
and records both.

## Principles the design is reviewed against

- Detection first, connection later.
- Widen flows only when checks pass.
- No credential reset without knowing what depends on it.

## Provenance

The figures come from Sections 2.6, 6.6, 7.6, 8.6, 11.6 and 19.6 of the *Security
Architecture Handbook* v1.14.1. The business integration is the enterprise
architecture cases' acquisition integration.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Enterprise architecture cases*: [Integrating an acquired retailer](https://cesarcastrocuba.github.io/docforge-enterprise-architecture/site/acquisition-integration/index.html)
- *Data governance cases*: [One customer behind two accounts](https://cesarcastrocuba.github.io/docforge-data-governance/site/one-customer/index.html)
- *Data architecture cases*: [Keys for the lakehouse and a Monday of ransomware](https://cesarcastrocuba.github.io/docforge-data-architecture/site/lakehouse-keys-ransomware/index.html)
- *Enterprise cloud strategy cases*: [A new WAN for 220 stores, two colocation hubs and addresses that no longer overlap](https://cesarcastrocuba.github.io/docforge-enterprise-cloud-strategy/site/store-network/index.html)

## Documents

- [Control Matrix: The Acquired Chain After Day 1](control-matrix/draft.md)
- [Protected from Day 1, connected step by step](deck/draft.md)
- [Gap Analysis: Security of the Acquired Chain](gap-analysis/draft.md)
- [Security Roadmap: Integrating the Acquired Chain](roadmap/draft.md)

Source: [Security Architecture Handbook (release v1.14.1)](https://cesarcastrocuba.github.io/handbook-security-architecture/manuscript/chapters/ch19-third-party-and-ecosystem-security.html), section 19.6.

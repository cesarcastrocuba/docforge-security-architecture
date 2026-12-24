---
title: "Card data out of reach, scripts under control"
subtitle: "The cardholder data environment before the PCI DSS assessment"
author: "Security architecture"
doc_type: "presentation"
language: "en"
template: "modern"
date: "2024-11-29"
topic: "Cardholder data environment"
variants: [full, condensed]
---

<!-- layout: title -->
Kicker: Security steering group
# Card data out of reach, scripts under control
The cardholder data environment before the PCI DSS assessment

Note:
The assessment is eight months away [@pay-handbook, Section 11.6]. Two changes decide it: the acquired stores' networks and the payment page. We ask the group to approve both and their cost. Everything about results in this deck is a target.

---

<!-- layout: section -->
# The acquired stores
Tills, cameras and PCs in scope that need not be

---

<!-- layout: comparison -->
Kicker: Three ways to handle the acquired stores
# Only template and P2PE terminals take the devices out of scope

| Option | Devices in scope | Main drawback |
| :--- | :--- | :--- |
| Accept the larger scope | About 2,300 more | Costly controls on thousands of devices |
| Standard site template only | Fewer | Network work in 40 stores in eight months |
| Template and P2PE terminals {.highlight} | Terminals, management segment, tokenization interface | Terminal cost; dependence on the provider |

Source: [@pay-handbook, Section 11.6]

Note:
With validated point-to-point encryption, card data is encrypted at the terminal and unreadable to anything on the store network. The provider's solution is the one the original stores already use, so we add no new supplier.

---

<!-- layout: cards -->
Kicker: How the stores change
# Overnight, store by store, no store closes

## Network
- Standard seven-segment template
- Network access control by device certificate

## Terminals
- P2PE models already used in original stores
- Managed from the central segment

## Proof
- Segmentation test in all 40 acquired stores
- And in 20 sampled original stores

Source: [@pay-handbook, Section 11.6]

Note:
Stores tolerate two hours offline, so every cutover fits a night. Allowed flows from the terminal segment go only to the provider's endpoints and the management segment. The segmentation tests are what the assessor will read.

---

<!-- layout: section -->
# The payment page
Only the scripts payment needs

---

<!-- layout: comparison -->
<!-- condensed: keep -->
Kicker: Three ways to protect the payment page
# Isolating the page cuts the attack surface and keeps the checkout

| Option | Reduces scripts | Main drawback |
| :--- | :--- | :--- |
| Redirect to the provider's hosted page | Yes | Loss of checkout experience; conversion risk |
| Monitoring only | No | Detects changes, leaves 47 scripts in place |
| Isolate and control the page {.highlight} | Yes, to 9 | Checkout redesign; scripts governed for good |

Source: [@pay-handbook, Section 17.6]

Note:
Monitoring alone would meet the letter of requirement 11.6.1 but leave every script that could skim a card on the page. Redirecting moves card entry to the provider, leaves us responsible for the page that redirects, and takes the checkout out of our hands in the peak season.

---

<!-- layout: cards -->
Kicker: What changes on the payment page
# The page runs only what payment needs, and we know when it changes

## Isolate
- Own page type, no tag manager
- 9 scripts, each with an owner

## Restrict
- Nonce-based CSP
- Report-only for four weeks first

## Detect
- Synthetic browser every 15 minutes
- CSP reports to security operations

Source: [@pay-handbook, Section 17.6]

Note:
This answers PCI DSS requirements 6.4.3 and 11.6.1, mandatory from 31 March 2025, and the card-skimming script of the trigger year. Adding a script to the page becomes a change through the design authority.

---

<!-- layout: content -->
<!-- condensed: keep -->
Kicker: What a skimmer would need
# A script, a fake form and a way out: we answer all three

```diagram
type: attack-tree
id: fig-deck-skim
title: "Capture card details on the payment page"
alt: "Attack tree. To capture card details an attacker needs all three: a script on the payment page, a way to capture what the customer types and a way to get the data out. A script can arrive through the tag manager, removed from the page, or through a changed supplier script, answered by a hash check every 15 minutes. The hosted fields cannot be read across origins, so the script must draw a fake form over them, caught by the baseline comparison. The data then has to reach a collection domain, blocked by the CSP allowlist."
nodes:
  - {id: goal, label: Capture card details on the payment page, gate: and}
  - {id: run, label: Run a script on the page, parent: goal}
  - {id: tag, label: Add a tag through the tag manager, parent: run, feasibility: low, mitigations: [No tag manager on the page]}
  - {id: supplier, label: Change a supplier script, parent: run, feasibility: medium, mitigations: [Hash check every 15 min]}
  - {id: overlay, label: Draw a fake form over the fields, parent: goal, feasibility: medium, mitigations: [Baseline compared every 15 min]}
  - {id: connect, label: Send data to a collection domain, parent: goal, feasibility: low, mitigations: [CSP connect allowlist]}
```

Source: [@pay-handbook, Section 17.6]

Note:
The medium branches are the ones we keep watching: supplier scripts that cannot be pinned, with the files they load for themselves, and an overlay that stays inside the policy. Both are seen by the synthetic browser within 15 minutes, not prevented; the threat model records them as accepted residual risk.

---

<!-- layout: cards -->
Kicker: What could go wrong in the change itself
# Three risks we manage from the start

## Blocking real payments
- CSP report-only for four weeks
- Policy rolled back in one release

## Supplier scripts we cannot pin
- A recorded decision for each one
- Hash compared every 15 minutes

## Evidence the assessor rejects
- One common control set
- Each PCI DSS mapping reviewed

Source: [@pay-handbook, Section 17.6]

Note:
The page change is planned for about three months and the store programme for about seven; both finish before the assessment with time for the segmentation tests. Requests for evidence move to the common control set, which already serves ISO 27001 and NIS2.

---

<!-- layout: content -->
<!-- condensed: keep -->
Kicker: Targets we will report against
# Six targets decide whether we are ready

- Acquired-store devices in PCI DSS scope: about 2,300 fewer
- Paths to terminals in segmentation tests: none
- Scripts on the payment page: from 47 to 9
- Page checked against its baseline: every 15 minutes
- Conversion on the payment step: no measurable change
- Requirements 6.4.3 and 11.6.1: in place with automated evidence

Source: [@pay-handbook, Section 17.6]

Note:
The scope and segmentation targets come from the store design in handbook Section 11.6. We report against them to this group monthly until the assessment.

---

<!-- layout: cards -->
Kicker: What we ask you to approve
# Two changes, about 1.3 million euros, one evidence store

## Acquired stores
- Site template and P2PE terminals
- About 1.1 million euros, seven months

## Payment page
- Isolation, CSP and detection
- About 180,000 euros, three months

## Evidence
- From the common control set
- Shared with ISO 27001 and NIS2

Source: [@pay-handbook, Sections 5.6, 11.6 and 17.6]

---

<!-- layout: closing -->
# Card data out of reach, every script approved, every change seen
Next: the first acquired stores on the template, the payment page in report-only mode

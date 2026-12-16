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
The assessment is eight months away [@pay-handbook, Section 11.6]. Two changes decide it: the acquired stores' networks and the payment page. We ask the group to approve both and their cost.

---

<!-- layout: section -->
# The acquired stores
About 2,300 devices in scope that need not be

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
With validated point-to-point encryption, card data is encrypted at the terminal and unreadable to anything on the store network. The work runs overnight, store by store, so no store closes.

---

<!-- layout: section -->
# The payment page
From 47 scripts to the 9 payment needs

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
This answers PCI DSS requirements 6.4.3 and 11.6.1, mandatory since 31 March 2025, and the card-skimming script of the trigger year [@pay-handbook, Section 5.6].

---

<!-- layout: cards -->
Kicker: What we ask you to approve
# Two changes, about 1.3 million euros, one evidence store

## Acquired stores
- Site template and P2PE terminals
- About 1.1 million euros

## Payment page
- Isolation, CSP and detection
- About 180,000 euros

## Evidence
- From the common control set
- Shared with ISO 27001 and NIS2

Source: [@pay-handbook, Sections 5.6, 11.6 and 17.6]

---

<!-- layout: closing -->
# Card data out of reach, every script approved, every change seen
Next: the first acquired stores on the template, the payment page in report-only mode

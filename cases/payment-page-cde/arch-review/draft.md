---
title: "Architecture Review: Cardholder Data Environment"
subtitle: "The acquired stores, terminal management and the payment page, before the PCI DSS assessment"
doc_type: "arch-review"
system: "Cardholder data environment"
review_date: "2025-01-31"
reviewers:
  - "Lead reviewer (security architect)"
  - "Network architect"
  - "Payments lead"
  - "Internal audit (observer)"
scope: "Terminal and terminal management segments in all stores, the site template in the 40 acquired stores, the payment page and the monitoring and evidence of the cardholder data environment"
method: "lightweight"
language: "en"
date: "2025-11-07"
data:
  findings: "data/findings.csv"
document_control:
  version: "1.1.0"
  status: "Reviewed"
  owner: "Security design authority"
  reviewers:
    - "Chief information security officer"
  approvers:
    - "Security design authority"
  history:
    - version: "1.0.0"
      date: "2025-01-31"
      author: "Lead reviewer"
      changes: "Review of the design before the assessment: five findings"
    - version: "1.1.0"
      date: "2025-11-07"
      author: "Lead reviewer"
      changes: "Two findings the review missed: AR-06 from the assessor, AR-07 from the semi-annual segmentation test; review method changed"
---

# Executive Summary {#sec-executive_summary}

Quillmere's cardholder data environment is small by design: card data is tokenized at the payment provider, terminals in the original stores sit on their own segment, and the payment page is being isolated with nine approved scripts [@pay-handbook-11-6] [@pay-handbook-17-6]. The review checked the two changes that the PCI DSS assessment at the end of July 2025 depends on: the standard site template with validated point-to-point encryption (P2PE) terminals in the 40 acquired stores, and the payment page.

**Verdict at version 1.0 (31 January 2025): ready for the assessment once AR-01 to AR-04 close.** All five findings of version 1.0 closed before the assessment, the last on 4 July 2025. Version 1.1 records two high findings the review did not find: at the end of July the assessor rejected the log review evidence because collection excluded the terminal management segment (AR-06) [@pay-handbook-5-6], and at the end of August the segmentation test found an unmanaged device on a terminal port (AR-07) [@pay-handbook-11-6]. Both are closed. Both had the same cause: the review compared designs, not the scope that controls and evidence actually covered. Version 1.1 changes the method so that the next review would have found both.

| Question | Answer at version 1.1 (7 November 2025) |
| :--- | :--- |
| Can a device on another segment reach a terminal? | No path in the segmentation tests of 40 acquired and 20 sampled original stores [@pay-handbook-11-6] |
| Can anything on the store network read card data? | No: P2PE encrypts card data from the terminal to the provider [@pay-handbook-11-6] |
| Can the payment page run a script nobody approved? | Not without failing the CSP or differing from the baseline the synthetic browser checks every 15 minutes [@pay-handbook-17-6] |
| Does the evidence cover the whole environment? | Yes since 15 August 2025; not when the assessor looked (AR-06) |
| Is every device on a terminal segment a managed terminal? | Yes since 26 September 2025, checked weekly; not when the test ran (AR-07) |

<!-- standards -->

# Scope and Method {#sec-scope_and_method}

A lightweight review by a panel of three, with internal audit as an observer so that its later independent audit is not compromised, over two days, against the PCI DSS v4.0.1 requirements in scope and the review checklists of the *Security Architecture Handbook* for network and application security. Severities, dates and participants are illustrative [@pay-assumptions].

The panel used the review checklists as its questions: is the regulated environment segmented, tested at the required frequency and monitored for drift [@pay-handbook-11-6]; do payment pages run a minimal, inventoried set of scripts under a strict, nonce-based CSP with change detection [@pay-handbook-17-6]; and are mappings to obligations reviewed for scope, strength and evidence [@pay-handbook-5-6]. Each finding is rated by its effect on the assessment: high blocks it, medium weakens the evidence, low is an improvement.

## Evidence read {#sec-evidence}

| Evidence | What the panel checked | What it did not check (version 1.0) |
| :--- | :--- | :--- |
| Site template and network access control design | Seven segments, allowed flows from the terminal segment, device certificates | Port exceptions made during each store's migration |
| Migration plan for the acquired stores | Overnight cutover store by store; segmentation test plan | — |
| Payment page design, threat model and security requirements | Nine scripts, CSP, inventory, change detection, ASVS traceability | — |
| Script inventory | Owner, purpose and approval per script; decisions for unpinned scripts | — |
| Control mapping in the common control framework | PCI DSS requirements mapped to 96 controls, 14 partial links [@pay-handbook-5-6] | Whether each control's evidence covered the current cardholder data environment |

: Evidence the panel read {#tbl-evidence}

Not reviewed: the provider's environment and the validation of its P2PE solution, which the provider evidences. The acquired chain's webshop is not part of this assessment either: Vantmoor attests for it separately to its own card-acquiring bank until the shop is switched off in January 2026 [@pay-assumptions].

# Business Drivers {#sec-business_drivers}

- Pass the PCI DSS assessment eight months after the programme started, with stores open throughout and the store sales service's two-hour offline tolerance respected [@pay-handbook-11-6].
- Remove about 2,300 devices of the acquired stores from scope.
- Keep conversion on the payment step stable through the peak season [@pay-handbook-17-6].
- Draw PCI DSS evidence from the same store as ISO/IEC 27001 and NIS2, instead of the PCI DSS team's spreadsheets [@pay-handbook-5-6].

# Architectural Approaches {#sec-architectural_approaches}

- **Keep card data out of reach.** Tokenization at the provider and P2PE at the terminal, so that the network and the order services never see card data.
- **One site template.** Seven segments and an enclave gateway pair in every acquired store, with network access control by device certificate; terminal management moves to a central segment [@pay-handbook-11-6]. In the original stores a store firewall holds the same terminal rules until the store zero trust programme brings the gateway pair there [@pay-assumptions].
- **Minimal payment page.** No tag manager, nine scripts, nonce-based CSP, an inventory and change detection [@pay-handbook-17-6].
- **Common controls.** PCI DSS mapped to existing controls, with evidence generated per obligation and filtered by scope [@pay-handbook-5-6].

## The store environment reviewed {#sec-environment}

@fig-cde shows an acquired store after its migration, as the panel reviewed it. The only flows out of the terminal segment go to the provider's endpoints and to the central terminal management segment; every other store segment reaches the network through the gateway without a route to the terminals [@pay-handbook-11-6]. The relation marked "Not collected" is the one the review did not check: logs from the terminal management segment, which the central log platform did not collect (AR-06).

```diagram
type: c4-container
id: fig-cde
title: "Cardholder data environment in an acquired store"
alt: "An acquired store after the site template. P2PE terminals sit on the terminal segment, admitted by network access control with device certificates. Their payment traffic passes the enclave gateway, which allows only the payment provider's endpoints. Other store segments with tills, PCs, cameras and guest Wi-Fi reach the network through the gateway with no route to the terminals. Terminals are managed from the central terminal management segment. The gateway sends logs to the central log platform; the terminal management segment's logs were not collected at version 1.0 of the review."
legend: auto
orientation: landscape
contrast: aa
boundaries:
  - {id: central, label: "Central services", contains: [tms, logs]}
  - {id: store, label: "Acquired store (site template)", contains: [terminals, gateway, nac, other]}
elements:
  - {id: tms, kind: container, label: "Terminal management segment", technology: "Central", description: "Manages every terminal", at: [0, 1]}
  - {id: logs, kind: container, label: "Central log platform", technology: "Collection rules per segment", description: "Evidence for log review", at: [0, 2]}
  - {id: terminals, kind: container, label: "Terminal segment", technology: "P2PE terminals", description: "Card data encrypted at the terminal", at: [1, 1]}
  - {id: gateway, kind: container, label: "Enclave gateway", technology: "Allowed flows", description: "Terminal traffic only to provider and management", at: [1, 2]}
  - {id: nac, kind: container, label: "Network access control", technology: "Device certificates", description: "Admits devices per port", at: [1, 0]}
  - {id: other, kind: container, label: "Other store segments", technology: "Tills, PCs, cameras, guest Wi-Fi", description: "No route to terminals", at: [1, 3]}
  - {id: provider, kind: system, external: true, label: "Payment provider", description: "P2PE decryption, tokenization", at: [0, 3]}
relations:
  - {from: terminals, to: gateway, label: "Payment traffic", technology: "P2PE over TLS"}
  - {from: gateway, to: provider, label: "To provider only", technology: "TLS"}
  - {from: tms, to: terminals, label: "Manages", technology: "Terminal management protocol"}
  - {from: nac, to: terminals, label: "Admits by certificate", technology: "802.1X"}
  - {from: other, to: gateway, label: "Other traffic", technology: "IP"}
  - {from: gateway, to: logs, label: "Logs", technology: "Syslog"}
  - {from: tms, to: logs, label: "Not collected", technology: "Syslog"}
```

# Findings {#sec-findings}

<!-- review-findings -->

<!-- review-summary -->

## Finding details {#sec-finding-details}

- **AR-01 (high).** Three supplier scripts on the payment page, the provider's two 3-D Secure scripts and fraud fingerprinting, cannot be pinned. The design accepted this but recorded no decision, which leaves requirement 6.4.3's integrity assurance unevidenced for those scripts. Closed by a recorded decision per script and hash comparison in the synthetic browser [@pay-handbook-17-6].
- **AR-02 (medium).** The CSP had been tested against the page's own scripts, not against a 3-D Secure challenge. The panel asked for one challenge run with the provider's test cards before enforcement, and it passed. It did not reveal that one issuer framed its challenge from a domain outside the policy: two weeks after enforcement, about 1.5% of card payments failed for two hours [@pay-handbook-17-6]. The finding was right and its recommendation too narrow; the response after the failure (frame sources from the provider's documented configuration, challenge tests with test cards from several issuers, report-only periods for every new or tightened directive) is recorded in the threat model as T-06.
- **AR-03 (medium).** The test plan covered only the acquired stores. An assessor samples the whole environment, so the panel added 20 original stores.
- **AR-04 (medium).** Terminals in acquired stores were still managed from the store, which would have kept the store's back-office segment in scope. Closed by moving management to the central segment [@pay-handbook-11-6].
- **AR-05 (low).** CSP reports reached security operations one by one; a noisy page would have buried a real violation.
- **AR-06 (high, version 1.1).** Found by the assessor at the end of July 2025, not by the review. The security monitoring control was mapped as fully meeting the log review requirement, but the store collection rules excluded the terminal management segment, added after the original mapping [@pay-handbook-5-6].
- **AR-07 (high, version 1.1).** Found by the semi-annual segmentation test at the end of August 2025, two months after the last store migrated: a digital signage player on a terminal port that had been configured statically during migration and excluded from network access control [@pay-handbook-11-6].

# Risks and Non-Risks {#sec-risks_and_non_risks}

**Non-risks.** P2PE makes an unmanaged device on a terminal segment unable to read card data; it is still a scope and management problem, which is why AR-07 is high, not critical. Tokenization keeps the order services out of scope. The payment page's change detection runs far more often than the weekly minimum of requirement 11.6.1.

**Risks.** A control mapped as fully meeting a requirement whose evidence scope is smaller than the requirement's scope (AR-06). A static exception made during a migration and never removed (AR-07). Both are drift between a design and what runs, and both grow with every store refit and every segment added.

## Why the review missed AR-06 and AR-07 {#sec-misses}

The panel read designs and mappings and asked whether they met the requirements. It did not compare populations: the segments the log platform collected with the segments in the cardholder data environment inventory, or the ports excluded from network access control with the ports of the template. Both comparisons are cheap once the inventory exists, and both would have found the gap before an assessor or a test did. The retailer's own lesson was the same: mappings had been reviewed against the control's design, not against its current scope [@pay-handbook-5-6].

# Recommendations {#sec-recommendations}

Version 1.0 made one recommendation, to close AR-01 to AR-04 before the assessment, because the assessor tests each of them. Version 1.1 adds four:

1. For every control mapped to a PCI DSS requirement, compare the control's evidence scope with the cardholder data environment inventory, not only its design (from AR-06) [@pay-handbook-5-6].
2. Treat any port exception made during a migration as a change with an end date (from AR-07).
3. Change the review method: each future review of the environment samples evidence and compares populations, devices and segments with the inventory.
4. Keep the segmentation test semi-annual and add a weekly automated comparison of devices seen on terminal segments with the terminal inventory [@pay-handbook-11-6].

# Action Plan {#sec-action_plan}

| Action | Owner | Due | Status |
| :--- | :--- | :--- | :--- |
| Fix store log collection rules for the terminal management segment | Security operations | 15 August 2025, two weeks after the assessment | Done [@pay-handbook-5-6] |
| Scope check in the security monitoring control test | Security architecture | 15 August 2025, with the new rules | Done |
| Audit static port exceptions in every store; 14 more removed | Network team | 26 September 2025, one month after the test | Done [@pay-handbook-11-6] |
| Network access control on all ports, with quarantine for unknown devices | Network team | 26 September 2025 | Done [@pay-handbook-11-6] |
| Weekly comparison of devices on terminal segments with the terminal inventory | Network team | 26 September 2025 | Done |

: Actions from version 1.1 {#tbl-actions}

# Follow-up {#sec-follow_up}

The assessment found requirements 6.4.3 and 11.6.1 in place with automated evidence, and assessment effort fell by about a third compared with the previous year [@pay-handbook-17-6] [@pay-handbook-11-6]. The next review of the environment runs before the following assessment, in the first quarter of 2026, with the population comparisons of recommendation 3 as its first step.

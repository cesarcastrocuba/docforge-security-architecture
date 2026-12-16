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
  - "Internal audit"
scope: "Terminal and terminal management segments in all stores, the site template in the 40 acquired stores, the payment page and the monitoring and evidence of the cardholder data environment"
method: "lightweight"
language: "en"
date: "2025-01-31"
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
      date: "2025-10-03"
      author: "Lead reviewer"
      changes: "Two findings the review missed: AR-06 from the assessor, AR-07 from the semi-annual segmentation test; review method changed"
---

# Executive Summary {#sec-executive_summary}

Quillmere's cardholder data environment is small by design: card data is tokenized at the payment provider, terminals in the original stores sit on their own segment behind the enclave gateway, and the payment page is being isolated with nine approved scripts [@pay-handbook-11-6] [@pay-handbook-17-6]. The review checked the two changes that bring the assessment within reach: the standard site template with validated point-to-point encryption terminals in the 40 acquired stores, and the payment page.

**Verdict: ready for the assessment once AR-01 to AR-04 close.** Version 1.0 found five findings, all closed before the assessment. Version 1.1 records two high findings the review did not find: the assessor rejected the log review evidence because collection excluded the terminal management segment (AR-06) [@pay-handbook-5-6], and the next segmentation test found an unmanaged device on a terminal port (AR-07) [@pay-handbook-11-6]. Both had the same cause: the review compared designs, not the scope that controls and evidence actually covered.

| Question | Answer |
| :--- | :--- |
| Can a device on another segment reach a terminal? | No path in the segmentation tests of 40 acquired and 20 original stores [@pay-handbook-11-6] |
| Can anything on the store network read card data? | No: point-to-point encryption from the terminal to the provider |
| Can the payment page run a script nobody approved? | Not without a CSP violation and an alert within 15 minutes [@pay-handbook-17-6] |
| Does the evidence cover the whole environment? | Not at version 1.0: AR-06 |

<!-- standards -->

# Scope and Method {#sec-scope_and_method}

A lightweight review by a panel of four, over two days, against the PCI DSS v4.0.1 requirements in scope and the review checklists of the *Security Architecture Handbook* for network and application security. Severities, dates and participants are illustrative [@pay-assumptions].

Evidence read: the site template and its network access control design, the migration plan for the acquired stores, the payment page design and its threat model, the security requirements of the page, the script inventory, and the control mapping of the common control framework [@pay-handbook-5-6].

Not reviewed: the provider's environment and the validation of its point-to-point encryption solution, which the provider evidences.

# Business Drivers {#sec-business_drivers}

- Pass the PCI DSS assessment eight months after the programme started [@pay-handbook-11-6].
- Remove about 2,300 devices of the acquired stores from scope.
- Keep conversion on the payment step stable through the peak season [@pay-handbook-17-6].
- Draw PCI DSS evidence from the same store as ISO/IEC 27001 and NIS2 [@pay-handbook-5-6].

# Architectural Approaches {#sec-architectural_approaches}

- **Keep card data out of reach.** Tokenization at the provider and point-to-point encryption at the terminal, so that the network and the order services never see card data.
- **One site template.** Seven segments and an enclave gateway in every store, with network access control by device certificate [@pay-handbook-11-6].
- **Minimal payment page.** No tag manager, nine scripts, nonce-based CSP, an inventory and change detection [@pay-handbook-17-6].
- **Common controls.** PCI DSS mapped to 96 existing controls, with evidence generated per obligation [@pay-handbook-5-6].

# Findings {#sec-findings}

<!-- review-findings -->

<!-- review-summary -->

# Risks and Non-Risks {#sec-risks_and_non_risks}

**Non-risks.** Point-to-point encryption makes an unmanaged device on a terminal segment unable to read card data; it is still a scope and management problem, which is why AR-07 is high, not critical. Tokenization keeps the order services out of scope.

**Risks.** A control mapped as fully meeting a requirement whose evidence scope is smaller than the requirement's scope (AR-06). A static exception made during a migration and never removed (AR-07).

# Recommendations {#sec-recommendations}

1. Close AR-01 to AR-04 before the assessment; each is a precondition the assessor will test.
2. For every control mapped to a PCI DSS requirement, compare the control's evidence scope with the cardholder data environment inventory, not only its design (from AR-06) [@pay-handbook-5-6].
3. Treat any port exception made during a migration as a change with an end date (from AR-07).
4. Change the review method: each future review of the environment samples evidence and compares populations, devices and segments with the inventory.

# Action Plan {#sec-action_plan}

| Action | Owner | Due | Status |
| :--- | :--- | :--- | :--- |
| Fix store log collection rules for the terminal management segment | Security operations | Two weeks after the assessment | Done [@pay-handbook-5-6] |
| Scope check in the security monitoring control test | Security architecture | Next control test cycle | Done |
| Audit static port exceptions in every store; 14 more removed | Network team | One month after the test | Done [@pay-handbook-11-6] |
| Weekly comparison of devices on terminal segments with the terminal inventory | Network team | One month after the test | Done |

: Actions from version 1.1 {#tbl-actions}

# Follow-up {#sec-follow_up}

The assessment found requirements 6.4.3 and 11.6.1 in place with automated evidence, and assessment effort fell by about a third compared with the previous year [@pay-handbook-17-6] [@pay-handbook-11-6]. The next review of the environment runs before the following assessment, with the sampling method of recommendation 4.

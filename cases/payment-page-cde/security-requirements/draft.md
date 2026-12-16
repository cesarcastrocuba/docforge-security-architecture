---
title: "Security Requirements: Payment Page"
subtitle: "ASVS 5.0.0 level 2 requirements for the page where customers enter their card"
doc_type: "security-requirements"
system: "Online checkout payment page"
target_level: 2
asvs_version: "5.0.0"
version: "1.1.0"
status: "Reviewed"
owner: "Security architecture"
language: "en"
date: "2025-04-25"
data:
  requirements: "data/requirements.csv"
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
      date: "2024-12-13"
      author: "Security architecture"
      changes: "First set for the isolated payment page, traced to ASVS 5.0.0"
    - version: "1.1.0"
      date: "2025-04-25"
      author: "Security architecture"
      changes: "Statuses after CSP enforcement; evidence for PCI DSS 6.4.3 and 11.6.1"
---

# Scope {#sec-scope}

These requirements apply to the payment page of Quillmere's online checkout: the page type served by the checkout backend for frontend, the nine scripts it may load and the headers it sends [@pay-handbook-17-6]. Card entry belongs to the payment provider's hosted fields and is out of scope, as are the other checkout pages, which adopt the same pattern later.

<!-- standards -->

The requirement texts are the team's own words; the ASVS column gives the requirement they trace to. The set is chosen from the threat model: it covers the browser-side threats to the page, which is where the card-skimming script of the trigger year ran [@pay-handbook-a1].

# Target Level {#sec-target_level}

The page handles payments and personal data, so it targets ASVS level 2. Two level 3 requirements are included because they answer PCI DSS directly: a CSP reporting location (V3.4.7) feeds the change detection of requirement 11.6.1, and Subresource Integrity for external scripts (V3.6.1) is part of assuring script integrity under requirement 6.4.3 [@pay-handbook-17-6].

<!-- requirements-summary -->

# Requirements {#sec-requirements}

<!-- requirements-table -->

# Gaps and Plan {#sec-gaps_and_plan}

<!-- requirements-gaps -->

PP-04 stays partial by design: the payment provider's 3-D Secure scripts and the fraud fingerprinting script are served by their suppliers without fixed versions. The decision for each is recorded in the script inventory, as ASVS allows, and the synthetic browser compares their hashes with the baseline every 15 minutes [@pay-handbook-17-6]. PP-16 closes when the two overdue supplier versions are reviewed; the owner reports at the next design authority [@pay-assumptions].

# Verification {#sec-verification}

"Test" means an automated test in the checkout pipeline or a synthetic browser check; "inspection" a recurring scan or dashboard; "review" a reviewed pull request or design review. Evidence for PCI DSS requirements 6.4.3 and 11.6.1 is drawn from PP-01, PP-02, PP-04, PP-05 and PP-14 and lands in the common control framework's evidence store, so the assessor, the ISO/IEC 27001 auditor and the NIS2 questionnaire read the same records [@pay-handbook-5-6].

# Exceptions {#sec-exceptions}

No exception is accepted. A supplier script without a fixed version is a documented security decision under PP-04, not an exception to it.

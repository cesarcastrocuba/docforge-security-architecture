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

These requirements apply to the payment page of Quillmere's online checkout: the page type served by the checkout backend for frontend, the nine scripts it may load, listed one by one in the threat model's inventory, and the headers it sends [@pay-handbook-17-6]. Card entry belongs to the payment provider's hosted fields and is out of scope, as are the other checkout pages, which adopt the same pattern later.

<!-- standards -->

The requirement texts are the team's own words; the ASVS column gives the requirement they trace to. The set is chosen from the threat model: it covers the browser-side threats to the page, which is where the card-skimming script of the trigger year ran [@pay-handbook-a1]. ASVS is the right standard here because it states what a web application must do in terms a test can check, and it names the browser controls (CSP, Subresource Integrity, frame protection) that PCI DSS requirement 6.4.3 leaves to the implementer [@pay-handbook-17-6]. The PCI Security Standards Council published guidance on 6.4.3 and 11.6.1 in March 2025; it explains the two requirements and adds none [@pay-pci-eskimming], so version 1.1 changes evidence, not the set.

## What the provider covers {#sec-inherited}

Card entry, tokenization and the 3-D Secure flow belong to the payment provider, which evidences them for its own environment. They are inherited, not re-specified: no requirement below asks the checkout team to protect card numbers, because no Quillmere component ever holds one [@pay-handbook-11-6]. What the page must still guarantee is that nothing on it can interfere with the provider's fields: that is the purpose of PP-01, PP-03, PP-04, PP-07 and PP-08.

## How the set was chosen {#sec-selection}

The team started from every ASVS 5.0.0 level 2 requirement that applies to a browser page, removed those already met by the checkout platform's shared components for all pages (authentication, session management and server-side input handling are inherited from the platform's service template), and kept those whose failure would let a script read, overlay or redirect card entry, or would leave the PCI DSS evidence incomplete. That left 19 requirements in five areas:

| Area | Requirements | Answers threats | PCI DSS |
| :--- | :--- | :--- | :--- |
| Scripts allowed on the page | PP-01, PP-04, PP-05, PP-16, PP-17 | T-01, T-03, T-05, T-07, T-11 | 6.4.3 |
| Where the page may send data or be framed | PP-03, PP-06, PP-07, PP-08, PP-19 | T-02, T-04, T-10, T-12 | 6.4.3 |
| Transport and browser state | PP-09, PP-10, PP-11, PP-12, PP-13 | T-04 | — |
| Detection and evidence | PP-02, PP-14, PP-15 | T-08, T-09 | 11.6.1, 10.4 |
| Failing safely | PP-18 | T-06 | — |

: Requirement areas, threats and obligations {#tbl-areas}

The threat ids refer to the threat model of the same page. T-13, a fake payment page reached from an earlier checkout page, is answered on those pages and not here; the PCI DSS column names the requirement whose evidence the area produces. The mapping to PCI DSS is the case's own reading [@pay-assumptions].

# Target Level {#sec-target_level}

The page handles payments and personal data, so it targets ASVS level 2. Two level 3 requirements are included because they answer PCI DSS directly: a CSP reporting location (V3.4.7) feeds the change detection of requirement 11.6.1, and Subresource Integrity for external scripts (V3.6.1) is part of assuring script integrity under requirement 6.4.3 [@pay-handbook-17-6].

<!-- requirements-summary -->

# Requirements {#sec-requirements}

<!-- requirements-table -->

# Gaps and Plan {#sec-gaps_and_plan}

<!-- requirements-gaps -->

One requirement is partial, PP-16, and it concerns supplier scripts, not Quillmere's own code.

PP-04 is met although three of the nine scripts cannot be pinned. Three supplier scripts from two suppliers, the provider's hosted-fields loader and client and the consent manager, are served at versioned addresses and carry an SRI hash; the provider's 3-D Secure scripts and fraud fingerprinting are served without fixed versions, so a hash in the page would break the payment at the supplier's next change. ASVS accepts a documented decision for such scripts; the decision for each is recorded in the script inventory, and the synthetic browser compares their hashes, and those of the five files they load, with the baseline every 15 minutes [@pay-handbook-17-6] [@pay-assumptions]. That comparison is the only control on the five files: the CSP trusts whatever an approved script loads and reports nothing, which is why PP-05 lists them and PP-14 does not rest on CSP reports alone. The threat model carries the remaining risk as T-03. PP-16 closes when the two overdue versions, hosted fields and consent manager, are reviewed; security architecture reports at the design authority of May 2025 [@pay-assumptions]. The review of a new supplier version is not a formality: the reviewer reads the change log, loads the version in the synthetic browser against the full CSP, runs the 3-D Secure challenge tests and only then updates the pinned version and its hash in the inventory. An overdue review is therefore a security debt with an owner and a date, not a reason to unpin.

No requirement is not-met. The version 1.0 set had three: the CSP reporting endpoint (PP-02), frame-ancestors (PP-03) and the browser-storage check (PP-12). All three were closed during the four weeks of report-only mode, before enforcement.

# Verification {#sec-verification}

"Test" means an automated test in the checkout pipeline or a synthetic browser check; "inspection" a recurring scan or dashboard; "review" a reviewed pull request or design review. Eight of the 19 requirements are verified by tests in the release pipeline, so a release that breaks one of them does not reach customers; two more (PP-12, PP-18) are verified by the synthetic browser.

The synthetic browser carries most of the run-time verification. Every 15 minutes it loads the page, compares the scripts and their hashes, the headers and the frames with the approved baseline, and completes a test payment that checks browser storage (PP-12) [@pay-handbook-17-6]. After the 3-D Secure failure two weeks after enforcement, it also runs challenge flows with test cards from several issuers, and a payment with each optional script blocked (PP-18). Evidence for PCI DSS requirements 6.4.3 and 11.6.1 is drawn from PP-01, PP-02, PP-04, PP-05 and PP-14 and lands in the common control framework's evidence store, so the assessor, the ISO/IEC 27001 auditor and the NIS2 questionnaire read the same records [@pay-handbook-5-6].

# Exceptions {#sec-exceptions}

No exception is accepted. An exception would need a named risk owner, an end date and an approval by the design authority, and it would appear in the PCI DSS evidence list as a compensating control. A supplier script without a fixed version is a documented security decision under PP-04, not an exception to it.

# Security Requirements: Payment Page

*ASVS 5.0.0 level 2 requirements for the page where customers enter their card*

2025-04-25
<a id="sec-scope"></a>

# Scope

These requirements apply to the payment page of Quillmere's online checkout: the page type served by the checkout backend for frontend, the nine scripts it may load, listed one by one in the threat model's inventory, and the headers it sends [1]. Card entry belongs to the payment provider's hosted fields and is out of scope, as are the other checkout pages, which adopt the same pattern later.

This document follows [OWASP Application Security Verification Standard (ASVS) 5.0.0](https://owasp.org/www-project-application-security-verification-standard/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

The requirement texts are the team's own words; the ASVS column gives the requirement they trace to. The set is chosen from the threat model: it covers the browser-side threats to the page, which is where the card-skimming script of the trigger year ran [2]. ASVS is the right standard here because it states what a web application must do in terms a test can check, and it names the browser controls (CSP, Subresource Integrity, frame protection) that PCI DSS requirement 6.4.3 leaves to the implementer [1]. The PCI Security Standards Council published guidance on 6.4.3 and 11.6.1 in March 2025; it explains the two requirements and adds none [3], so version 1.1 changes evidence, not the set.

<a id="sec-inherited"></a>

## What the provider covers

Card entry, tokenization and the 3-D Secure flow belong to the payment provider, which evidences them for its own environment. They are inherited, not re-specified: no requirement below asks the checkout team to protect card numbers, because no Quillmere component ever holds one [4]. What the page must still guarantee is that nothing on it can interfere with the provider's fields: that is the purpose of PP-01, PP-03, PP-04, PP-07 and PP-08.

<a id="sec-selection"></a>

## How the set was chosen

The team started from every ASVS 5.0.0 level 2 requirement that applies to a browser page, removed those already met by the checkout platform's shared components for all pages (authentication, session management and server-side input handling are inherited from the platform's service template), and kept those whose failure would let a script read, overlay or redirect card entry, or would leave the PCI DSS evidence incomplete. That left 19 requirements in five areas:

<a id="tbl-areas"></a>**Table 1.** Requirement areas, threats and obligations

| Area | Requirements | Answers threats | PCI DSS |
| :--- | :--- | :--- | :--- |
| Scripts allowed on the page | PP-01, PP-04, PP-05, PP-16, PP-17 | T-01, T-03, T-05, T-07, T-11 | 6.4.3 |
| Where the page may send data or be framed | PP-03, PP-06, PP-07, PP-08, PP-19 | T-02, T-04, T-10, T-12 | 6.4.3 |
| Transport and browser state | PP-09, PP-10, PP-11, PP-12, PP-13 | T-04 | — |
| Detection and evidence | PP-02, PP-14, PP-15 | T-08, T-09 | 11.6.1, 10.4 |
| Failing safely | PP-18 | T-06 | — |

The threat ids refer to the threat model of the same page. T-13, a fake payment page reached from an earlier checkout page, is answered on those pages and not here; the PCI DSS column names the requirement whose evidence the area produces. The mapping to PCI DSS is the case's own reading [5].

<a id="sec-target_level"></a>

# Target Level

The page handles payments and personal data, so it targets ASVS level 2. Two level 3 requirements are included because they answer PCI DSS directly: a CSP reporting location (V3.4.7) feeds the change detection of requirement 11.6.1, and Subresource Integrity for external scripts (V3.6.1) is part of assuring script integrity under requirement 6.4.3 [1].

<a id="tbl-requirements-summary"></a>**Table 2.** Requirements by ASVS chapter

| ASVS chapter | Requirements | Met | Partially met | Not met | Not applicable |
| :--- | ---: | ---: | ---: | ---: | ---: |
| V3 | 8 | 8 | 0 | 0 | 0 |
| V12 | 1 | 1 | 0 | 0 | 0 |
| V13 | 1 | 1 | 0 | 0 | 0 |
| V14 | 4 | 4 | 0 | 0 | 0 |
| V15 | 2 | 1 | 1 | 0 | 0 |
| V16 | 3 | 3 | 0 | 0 | 0 |

<a id="sec-requirements"></a>

# Requirements

<a id="tbl-requirements"></a>**Table 3.** Security requirements

| ID | ASVS | Requirement | Level | Status | Verification | Evidence |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| PP-01 | V3.4.3 | The payment page sends a Content-Security-Policy with a fresh nonce per response and object-src 'none' and base-uri 'none' | 2 | Met | Test | CSP header test in the checkout pipeline; enforced after four weeks in report-only mode |
| PP-02 | V3.4.7 | The CSP names a reporting endpoint and the reports reach security operations | 3 | Met | Inspection | CSP names the collector in report-to and in report-uri; collector dashboard and alert rule |
| PP-03 | V3.4.6 | The payment page sets frame-ancestors so that no other site can embed it | 2 | Met | Test | Header test in the checkout pipeline |
| PP-04 | V3.6.1 | Externally hosted scripts are pinned to reviewed versions with Subresource Integrity or have a documented decision in the inventory | 3 | Met | Code review | SRI hash on the three supplier scripts served at fixed versions by two suppliers: the provider's hosted-fields loader and client and the consent manager; decisions recorded for the provider 3-D Secure and fraud scripts with hash comparison every 15 minutes |
| PP-05 | V15.1.2 | The payment page has an inventory of every script with its owner purpose and approval and of every file those scripts load | 2 | Met | Inspection | Script inventory of nine scripts and five loaded files; additions only through a design authority change |
| PP-06 | V14.2.3 | No customer or order data from the payment page is sent to analytics or advertising trackers | 2 | Met | Test | No tag manager on the page; connect-src allowlist; synthetic browser baseline |
| PP-07 | V13.2.4 | The page may connect only to the checkout platform and the provider API and the fraud supplier collector; it may frame only the provider and the 3-D Secure sources | 2 | Met | Test | CSP connect-src and frame-src tested against the provider's documented configuration |
| PP-08 | V3.5.5 | Payment page scripts discard postMessage messages from untrusted origins or with invalid syntax | 2 | Met | Test | Unit tests of the message handlers in the checkout bundle |
| PP-09 | V3.4.1 | Every response sends HSTS for at least one year including subdomains | 2 | Met | Inspection | Edge configuration scan |
| PP-10 | V12.2.1 | The page and every call it makes use TLS with no fallback to plain HTTP | 1 | Met | Inspection | Edge configuration scan |
| PP-11 | V3.3.4 | The session cookie is HttpOnly and set only through Set-Cookie | 2 | Met | Test | Session middleware test |
| PP-12 | V14.3.3 | Browser storage on the payment page holds no personal or payment data | 2 | Met | Test | Synthetic browser checks local and session storage after a test payment |
| PP-13 | V14.2.1 | No personal data or token appears in a payment page URL or query string | 1 | Met | Code review | Code review of the checkout routes |
| PP-14 | V16.3.3 | Attempts to load an unapproved script or connect to an unapproved origin are logged as security events | 2 | Met | Inspection | CSP reports and synthetic browser differences forwarded to security operations |
| PP-15 | V16.4.3 | Change detection results and CSP reports are sent to a system separate from the checkout platform | 2 | Met | Inspection | Forwarding to the security operations platform |
| PP-16 | V15.2.1 | Scripts on the payment page are within the documented update time frames | 1 | Partially met | Inspection | Pinned scripts reviewed quarterly; two pinned supplier versions overdue at the review |
| PP-17 | V14.3.2 | The payment page is sent with Cache-Control no-store so no cache keeps a copy with its nonce | 2 | Met | Test | Header test in the checkout pipeline |
| PP-18 | V16.5.3 | If the fraud script or consent manager fails to load the payment fails safe and does not skip the provider's checks | 2 | Met | Test | Synthetic tests with each script blocked |
| PP-19 | V3.4.3 | The CSP limits form-action to the page and the provider's documented 3-D Secure sources | 2 | Met | Test | CSP header test; directive ran in report-only mode before enforcement |

<a id="sec-gaps_and_plan"></a>

# Gaps and Plan

<a id="tbl-requirements-gaps"></a>**Table 4.** Gaps at the target level

| ID | ASVS | Requirement | Status | Owner |
| :--- | :--- | :--- | :--- | :--- |
| PP-16 | V15.2.1 | Scripts on the payment page are within the documented update time frames | Partially met | Security architecture |

One requirement is partial, PP-16, and it concerns supplier scripts, not Quillmere's own code.

PP-04 is met although three of the nine scripts cannot be pinned. Three supplier scripts from two suppliers, the provider's hosted-fields loader and client and the consent manager, are served at versioned addresses and carry an SRI hash; the provider's 3-D Secure scripts and fraud fingerprinting are served without fixed versions, so a hash in the page would break the payment at the supplier's next change. ASVS accepts a documented decision for such scripts; the decision for each is recorded in the script inventory, and the synthetic browser compares their hashes, and those of the five files they load, with the baseline every 15 minutes [1] [5]. That comparison is the only control on the five files: the CSP trusts whatever an approved script loads and reports nothing, which is why PP-05 lists them and PP-14 does not rest on CSP reports alone. The threat model carries the remaining risk as T-03. PP-16 closes when the two overdue versions, hosted fields and consent manager, are reviewed; security architecture reports at the design authority of May 2025 [5]. The review of a new supplier version is not a formality: the reviewer reads the change log, loads the version in the synthetic browser against the full CSP, runs the 3-D Secure challenge tests and only then updates the pinned version and its hash in the inventory. An overdue review is therefore a security debt with an owner and a date, not a reason to unpin.

No requirement is not-met. The version 1.0 set had three: the CSP reporting endpoint (PP-02), frame-ancestors (PP-03) and the browser-storage check (PP-12). All three were closed during the four weeks of report-only mode, before enforcement.

<a id="sec-verification"></a>

# Verification

"Test" means an automated test in the checkout pipeline or a synthetic browser check; "inspection" a recurring scan or dashboard; "review" a reviewed pull request or design review. Eight of the 19 requirements are verified by tests in the release pipeline, so a release that breaks one of them does not reach customers; two more (PP-12, PP-18) are verified by the synthetic browser.

The synthetic browser carries most of the run-time verification. Every 15 minutes it loads the page, compares the scripts and their hashes, the headers and the frames with the approved baseline, and completes a test payment that checks browser storage (PP-12) [1]. After the 3-D Secure failure two weeks after enforcement, it also runs challenge flows with test cards from several issuers, and a payment with each optional script blocked (PP-18). Evidence for PCI DSS requirements 6.4.3 and 11.6.1 is drawn from PP-01, PP-02, PP-04, PP-05 and PP-14 and lands in the common control framework's evidence store, so the assessor, the ISO/IEC 27001 auditor and the NIS2 questionnaire read the same records [6].

<a id="sec-exceptions"></a>

# Exceptions

No exception is accepted. An exception would need a named risk owner, an end date and an approval by the design authority, and it would appear in the PCI DSS evidence list as a compensating control. A supplier script without a fixed version is a documented security decision under PP-04, not an exception to it.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 17.6: Controlling payment-page scripts*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch17-application-and-api-security.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Appendix A.1: The reference organization*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/appendices/appendix-a-worked-security-cases.qmd
3. PCI Security Standards Council (2025). *Payment Page Security and Preventing E-Skimming: Guidance for PCI DSS Requirements 6.4.3 and 11.6.1*. https://blog.pcisecuritystandards.org/new-information-supplement-payment-page-security-and-preventing-e-skimming
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 11.6: Segmenting the cardholder data environment*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch11-network-security-architecture.qmd
5. DocForge security architecture examples (2026). *Payment page case: illustrative assumptions*. https://github.com/cesarcastrocuba/docforge-security-architecture/blob/main/cases/payment-page-cde/assumptions.yaml
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 5.6: A common control set for PCI DSS, NIS2 and ISO 27001*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch05-security-requirements-and-control-design.qmd

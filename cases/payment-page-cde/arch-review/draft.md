# Architecture Review: Cardholder Data Environment

*The acquired stores, terminal management and the payment page, before the PCI DSS assessment*

2025-11-07
<a id="sec-executive_summary"></a>

# Executive Summary

Quillmere's cardholder data environment is small by design: card data is tokenized at the payment provider, terminals in the original stores sit on their own segment, and the payment page is being isolated with nine approved scripts [1] [2]. The review checked the two changes that the PCI DSS assessment at the end of July 2025 depends on: the standard site template with validated point-to-point encryption (P2PE) terminals in the 40 acquired stores, and the payment page.

**Verdict at version 1.0 (31 January 2025): ready for the assessment once AR-01 to AR-04 close.** All five findings of version 1.0 closed before the assessment, the last on 4 July 2025. Version 1.1 records two high findings the review did not find: at the end of July the assessor rejected the log review evidence because collection excluded the terminal management segment (AR-06) [3], and at the end of August the segmentation test found an unmanaged device on a terminal port (AR-07) [1]. Both are closed. Both had the same cause: the review compared designs, not the scope that controls and evidence actually covered. Version 1.1 changes the method so that the next review would have found both.

| Question | Answer at version 1.1 (7 November 2025) |
| :--- | :--- |
| Can a device on another segment reach a terminal? | No path in the segmentation tests of 40 acquired and 20 sampled original stores [1] |
| Can anything on the store network read card data? | No: P2PE encrypts card data from the terminal to the provider [1] |
| Can the payment page run a script nobody approved? | Not without failing the CSP or differing from the baseline the synthetic browser checks every 15 minutes [2] |
| Does the evidence cover the whole environment? | Yes since 15 August 2025; not when the assessor looked (AR-06) |
| Is every device on a terminal segment a managed terminal? | Yes since 26 September 2025, checked weekly; not when the test ran (AR-07) |

This document follows [SEI Architecture Tradeoff Analysis Method (ATAM)](https://www.sei.cmu.edu/library/atam-method-for-architecture-evaluation/), ISO/IEC/IEEE 42010:2022 and [ISO/IEC 25010:2023](https://www.iso.org/standard/78176.html). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-scope_and_method"></a>

# Scope and Method

A lightweight review by a panel of three, with internal audit as an observer so that its later independent audit is not compromised, over two days, against the PCI DSS v4.0.1 requirements in scope and the review checklists of the *Security Architecture Handbook* for network and application security. Severities, dates and participants are illustrative [4].

The panel used the review checklists as its questions: is the regulated environment segmented, tested at the required frequency and monitored for drift [1]; do payment pages run a minimal, inventoried set of scripts under a strict, nonce-based CSP with change detection [2]; and are mappings to obligations reviewed for scope, strength and evidence [3]. Each finding is rated by its effect on the assessment: high blocks it, medium weakens the evidence, low is an improvement.

<a id="sec-evidence"></a>

## Evidence read

<a id="tbl-evidence"></a>**Table 2.** Evidence the panel read

| Evidence | What the panel checked | What it did not check (version 1.0) |
| :--- | :--- | :--- |
| Site template and network access control design | Seven segments, allowed flows from the terminal segment, device certificates | Port exceptions made during each store's migration |
| Migration plan for the acquired stores | Overnight cutover store by store; segmentation test plan | — |
| Payment page design, threat model and security requirements | Nine scripts, CSP, inventory, change detection, ASVS traceability | — |
| Script inventory | Owner, purpose and approval per script; decisions for unpinned scripts | — |
| Control mapping in the common control framework | PCI DSS requirements mapped to 96 controls, 14 partial links [3] | Whether each control's evidence covered the current cardholder data environment |

Not reviewed: the provider's environment and the validation of its P2PE solution, which the provider evidences. The acquired chain's webshop is not part of this assessment either: Vantmoor attests for it separately to its own card-acquiring bank until the shop is switched off in January 2026 [4].

<a id="sec-business_drivers"></a>

# Business Drivers

- Pass the PCI DSS assessment eight months after the programme started, with stores open throughout and the store sales service's two-hour offline tolerance respected [1].
- Remove about 2,300 devices of the acquired stores from scope.
- Keep conversion on the payment step stable through the peak season [2].
- Draw PCI DSS evidence from the same store as ISO/IEC 27001 and NIS2, instead of the PCI DSS team's spreadsheets [3].

<a id="sec-architectural_approaches"></a>

# Architectural Approaches

- **Keep card data out of reach.** Tokenization at the provider and P2PE at the terminal, so that the network and the order services never see card data.
- **One site template.** Seven segments and an enclave gateway pair in every acquired store, with network access control by device certificate; terminal management moves to a central segment [1]. In the original stores a store firewall holds the same terminal rules until the store zero trust programme brings the gateway pair there [4].
- **Minimal payment page.** No tag manager, nine scripts, nonce-based CSP, an inventory and change detection [2].
- **Common controls.** PCI DSS mapped to existing controls, with evidence generated per obligation and filtered by scope [3].

<a id="sec-environment"></a>

## The store environment reviewed

[Figure 1](#fig-cde) shows an acquired store after its migration, as the panel reviewed it. The only flows out of the terminal segment go to the provider's endpoints and to the central terminal management segment; every other store segment reaches the network through the gateway without a route to the terminals [1]. The relation marked "Not collected" is the one the review did not check: logs from the terminal management segment, which the central log platform did not collect (AR-06).

<a id="fig-cde"></a>

![An acquired store after the site template. P2PE terminals sit on the terminal segment, admitted by network access control with device certificates. Their payment traffic passes the enclave gateway, which allows only the payment provider's endpoints. Other store segments with tills, PCs, cameras and guest Wi-Fi reach the network through the gateway with no route to the terminals. Terminals are managed from the central terminal management segment. The gateway sends logs to the central log platform; the terminal management segment's logs were not collected at version 1.0 of the review.](draft_files/diagram-1.svg)

Figure 1. Container diagram: Cardholder data environment in an acquired store

<a id="sec-findings"></a>

# Findings

<a id="tbl-review-findings"></a>**Table 3.** Architecture review findings

| ID | Title | Severity | Quality attribute | Status | Owner | Due | Recommendation |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AR-01 | Supplier scripts without fixed versions have no recorded decision | High | Security | Mitigated | Security architecture | 2025-02-28 | Record a security decision for each unpinned script in the inventory and compare its hash in the synthetic browser |
| AR-06 | Log collection for stores excludes the terminal management segment | High | Security | Mitigated | Security operations | 2025-08-15 | Fix the collection rules and add a control test that compares monitored segments with the cardholder data environment inventory |
| AR-07 | A terminal port configured statically during migration is excluded from network access control | High | Security | Mitigated | Network team | 2025-09-26 | Audit every store for static port exceptions; enforce network access control on all ports with quarantine; compare devices on terminal segments with the terminal inventory weekly |
| AR-02 | No test runs a 3-D Secure challenge through the new CSP before enforcement | Medium | Reliability | Mitigated | Checkout team | 2025-02-28 | Run a challenge flow with the provider's test cards against the report-only policy before enforcing it |
| AR-03 | Segmentation tests are planned only in the acquired stores | Medium | Security | Mitigated | Network team | 2025-07-04 | Test all 40 acquired stores and a sample of 20 original stores before the assessment |
| AR-04 | Terminals in acquired stores are still managed from the store | Medium | Maintainability | Mitigated | Payments lead | 2025-06-27 | Move terminal management to the central terminal management segment and allow flows only to the provider and that segment |
| AR-05 | CSP reports reach security operations ungrouped | Low | Security | Mitigated | Security operations | 2025-03-31 | Group reports by directive and source and alert on new sources |

<a id="tbl-review-summary"></a>**Table 4.** Findings by severity and status

| Severity | Open | Accepted | Mitigated | Closed | Total | Share |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| Critical | 0 | 0 | 0 | 0 | 0 | 0.0% |
| High | 0 | 0 | 3 | 0 | 3 | 42.9% |
| Medium | 0 | 0 | 3 | 0 | 3 | 42.9% |
| Low | 0 | 0 | 1 | 0 | 1 | 14.3% |
| **Total** | **0** | **0** | **7** | **0** | **7** | **100.0%** |

<a id="sec-finding-details"></a>

## Finding details

- **AR-01 (high).** Three supplier scripts on the payment page, the provider's two 3-D Secure scripts and fraud fingerprinting, cannot be pinned. The design accepted this but recorded no decision, which leaves requirement 6.4.3's integrity assurance unevidenced for those scripts. Closed by a recorded decision per script and hash comparison in the synthetic browser [2].
- **AR-02 (medium).** The CSP had been tested against the page's own scripts, not against a 3-D Secure challenge. The panel asked for one challenge run with the provider's test cards before enforcement, and it passed. It did not reveal that one issuer framed its challenge from a domain outside the policy: two weeks after enforcement, about 1.5% of card payments failed for two hours [2]. The finding was right and its recommendation too narrow; the response after the failure (frame sources from the provider's documented configuration, challenge tests with test cards from several issuers, report-only periods for every new or tightened directive) is recorded in the threat model as T-06.
- **AR-03 (medium).** The test plan covered only the acquired stores. An assessor samples the whole environment, so the panel added 20 original stores.
- **AR-04 (medium).** Terminals in acquired stores were still managed from the store, which would have kept the store's back-office segment in scope. Closed by moving management to the central segment [1].
- **AR-05 (low).** CSP reports reached security operations one by one; a noisy page would have buried a real violation.
- **AR-06 (high, version 1.1).** Found by the assessor at the end of July 2025, not by the review. The security monitoring control was mapped as fully meeting the log review requirement, but the store collection rules excluded the terminal management segment, added after the original mapping [3].
- **AR-07 (high, version 1.1).** Found by the semi-annual segmentation test at the end of August 2025, two months after the last store migrated: a digital signage player on a terminal port that had been configured statically during migration and excluded from network access control [1].

<a id="sec-risks_and_non_risks"></a>

# Risks and Non-Risks

**Non-risks.** P2PE makes an unmanaged device on a terminal segment unable to read card data; it is still a scope and management problem, which is why AR-07 is high, not critical. Tokenization keeps the order services out of scope. The payment page's change detection runs far more often than the weekly minimum of requirement 11.6.1.

**Risks.** A control mapped as fully meeting a requirement whose evidence scope is smaller than the requirement's scope (AR-06). A static exception made during a migration and never removed (AR-07). Both are drift between a design and what runs, and both grow with every store refit and every segment added.

<a id="sec-misses"></a>

## Why the review missed AR-06 and AR-07

The panel read designs and mappings and asked whether they met the requirements. It did not compare populations: the segments the log platform collected with the segments in the cardholder data environment inventory, or the ports excluded from network access control with the ports of the template. Both comparisons are cheap once the inventory exists, and both would have found the gap before an assessor or a test did. The retailer's own lesson was the same: mappings had been reviewed against the control's design, not against its current scope [3].

<a id="sec-recommendations"></a>

# Recommendations

Version 1.0 made one recommendation, to close AR-01 to AR-04 before the assessment, because the assessor tests each of them. Version 1.1 adds four:

1. For every control mapped to a PCI DSS requirement, compare the control's evidence scope with the cardholder data environment inventory, not only its design (from AR-06) [3].
2. Treat any port exception made during a migration as a change with an end date (from AR-07).
3. Change the review method: each future review of the environment samples evidence and compares populations, devices and segments with the inventory.
4. Keep the segmentation test semi-annual and add a weekly automated comparison of devices seen on terminal segments with the terminal inventory [1].

<a id="sec-action_plan"></a>

# Action Plan

<a id="tbl-actions"></a>**Table 5.** Actions from version 1.1

| Action | Owner | Due | Status |
| :--- | :--- | :--- | :--- |
| Fix store log collection rules for the terminal management segment | Security operations | 15 August 2025, two weeks after the assessment | Done [3] |
| Scope check in the security monitoring control test | Security architecture | 15 August 2025, with the new rules | Done |
| Audit static port exceptions in every store; 14 more removed | Network team | 26 September 2025, one month after the test | Done [1] |
| Network access control on all ports, with quarantine for unknown devices | Network team | 26 September 2025 | Done [1] |
| Weekly comparison of devices on terminal segments with the terminal inventory | Network team | 26 September 2025 | Done |

<a id="sec-follow_up"></a>

# Follow-up

The assessment found requirements 6.4.3 and 11.6.1 in place with automated evidence, and assessment effort fell by about a third compared with the previous year [2] [1]. The next review of the environment runs before the following assessment, in the first quarter of 2026, with the population comparisons of recommendation 3 as its first step.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 11.6: Segmenting the cardholder data environment*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch11-network-security-architecture.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 17.6: Controlling payment-page scripts*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch17-application-and-api-security.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 5.6: A common control set for PCI DSS, NIS2 and ISO 27001*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch05-security-requirements-and-control-design.qmd
4. DocForge security architecture examples (2026). *Payment page case: illustrative assumptions*. https://github.com/cesarcastrocuba/docforge-security-architecture/blob/main/cases/payment-page-cde/assumptions.yaml

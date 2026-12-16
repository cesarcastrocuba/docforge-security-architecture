---
title: "Control Matrix: The Acquired Chain After Day 1"
subtitle: "ISO/IEC 27001:2022 Annex A for the acquired estate, 30 days after closing"
doc_type: "control-matrix"
scope: "The acquired chain's 40 stores, about 46 applications, directory, webshop and the connection zone to the acquirer"
framework: "iso27001-2022"
version: "1.0.0"
status: "Approved"
owner: "Integration security lead"
review_date: "2025-04-30"
language: "en"
date: "2024-12-06"
data:
  controls: "data/controls.csv"
document_control:
  version: "1.0.0"
  status: "Approved"
  owner: "Integration security lead"
  reviewers:
    - "Chief security architect"
    - "Security operations"
  approvers:
    - "Chief information security officer"
  history:
    - version: "1.0.0"
      date: "2024-12-06"
      author: "Integration security lead"
      changes: "Annex A status of the acquired estate after the Day-1 baseline and the 30-day gap assessment"
---

# Scope and Context {#sec-scope_and_context}

This matrix states which ISO/IEC 27001:2022 Annex A controls apply to the acquired chain and how far each is in place 30 days after closing. It is the Statement of Applicability the acquired estate would need to join the acquirer's certified scope, which today covers online ordering and the shared platforms [@day1-handbook-a1]; until then it is the integration team's map of where the acquired estate stands. It covers the 40 stores, about 46 applications, the directory, the webshop with 1.4 million customer accounts and the connection zone to the acquirer [@day1-handbook-19-6].

The matrix answers two questions for the integration board. Which controls protect the acquirer from the acquired estate today, while the estates are joined only through the connection zone? And which controls must be built before a tranche may widen that connection?

<!-- standards -->

The control names are short labels; the full requirement of each control is in the standard.

# Method {#sec-method}

The Day-1 baseline set the first controls: endpoint detection, privileged credential resets, multi-factor authentication on remote access and email, log forwarding to the acquirer's security operations centre and the connection zone [@day1-handbook-19-6]. The gap assessment against the acquirer's 18 critical standards in the first 30 days then gave each Annex A control a status [@day1-handbook-2-6].

| Source | What it gave the matrix |
| :--- | :--- |
| Endpoint detection, from Day 1 | Device and software inventory, local administrator rights, removable media and screen lock settings |
| Directory export | Privileged accounts, group memberships, leavers still enabled, service accounts |
| Log collector | What the acquired estate logs and whether clocks agree |
| Visits to five stores | Physical controls, cabinets, terminals and cabling |
| Interviews with the acquired security and IT staff | Policies, procedures, suppliers and incidents |
| Pre-closing external assessment and due diligence | Exposure, leaked credentials, obligations and contracts |

: Evidence behind the statuses {#tbl-sources}

Statuses follow one rule: a control is **implemented** when the acquirer's own standard is met and evidenced; **partial** when the acquired organization runs the control by its own procedure, or the acquirer's standard is met for part of the estate; **planned** when the control is absent and a work package will build it; **not-implemented** when it is absent and no work package yet owns it. Where the acquirer reports against NIST CSF 2.0, the matrix names the subcategory.

The statuses, owners and evidence are the case's own; the handbook gives the Day-1 controls and the gap counts, not the matrix [@day1-assumptions].

# Statement of Applicability {#sec-statement_of_applicability}

<!-- control-summary -->

<!-- control-matrix -->

# Exclusions {#sec-exclusions}

Two controls are excluded because the acquired estate holds no source code and develops no software; the webshop is developed and hosted by a partner, which A.8.30 covers. Both exclusions end if the webshop code is brought in house, which the integration does not plan, because the webshop is retired in the third tranche.

<!-- control-exclusions -->

# Implementation Status {#sec-implementation_status}

The implemented controls are almost all the Day-1 baseline: detection and malware protection, logging and monitoring, incident management and evidence collection through the joint runbook and retainer, secure authentication and remote working [@day1-handbook-19-6]. They are the controls that protect the acquirer, which is what Day 1 was for.

<!-- control-coverage -->

Most of the rest are partial, and for three different reasons that call for different treatment:

- **Run by the acquired organization's procedure.** Organizational and people controls such as policies, screening, terms of employment and leavers exist but follow the acquired chain's procedures. They become implemented when the acquirer's procedure replaces them, mostly at the tranche 1 gate.
- **Met for part of the estate.** Endpoint controls are met on the 99% of devices with detection, web filtering only at head office, and cryptography of card data only where terminals already encrypt. They become implemented with the work package that reaches the rest.
- **Waiting for an elimination.** Access, privilege and network controls (A.5.15, A.5.18, A.8.2, A.8.3, A.8.20) are partial because the directory and the flat store networks they depend on are to be removed, not fixed. Spending on them now would be spending on assets with months to live; the connection zone and detection are the bridge until then [@day1-handbook-2-6].

The four not-implemented controls concern information handling in the webshop and its test environment: no classification or labelling, and live customer data used in tests (A.8.11, A.8.33). The webshop is retired in the third tranche, but 1.4 million customer accounts are too many to leave in a test environment for two years; masked test data is required from tranche 1, owned by the commerce domain.

# Gaps and Treatment {#sec-gaps_and_treatment}

| Controls | Gap | Treatment | Work package |
| :--- | :--- | :--- | :--- |
| A.8.22, A.8.9, A.8.24, A.7.3, A.7.8 | Flat store networks; terminals without point-to-point encryption | Site template with validated P2PE terminals, store by store, overnight [@day1-handbook-11-6] | SW-06 |
| A.5.16, A.5.18, A.6.5 | Separate directory; slow leaver deprovisioning | One workforce identity provider driven by human resources [@day1-handbook-6-6] | SW-03 |
| A.8.2, A.5.3, A.8.18, A.8.19 | Standing privilege and local administrators | Tiering and just-in-time elevation [@day1-handbook-7-6] | SW-05 |
| A.5.34, A.8.10 | Customer accounts with fast password hashes and unverified email | Wrapped hashes and merge after proof of control [@day1-handbook-8-6] | SW-04 |
| A.5.20, A.5.21, A.5.22 | Supplier contracts without security clauses | Clauses at renewal; critical suppliers monitored now | SW-01 |
| A.5.30, A.8.13, A.8.14 | ICT continuity of acquired applications untested | Restore and failover tests in tranche 2 | SW-07 |
| A.6.3 | Acquired staff outside the awareness programme | Join the acquirer programme in tranche 1 | SW-01 |
| A.8.11, A.8.33, A.5.12, A.5.13 | Live customer data in webshop tests; no classification | Masked test data from tranche 1; classification with each data migration | Not yet assigned |

: Gaps and treatment {#tbl-treatment}

The last row has no work package yet; the integration security lead brings it to the next integration board with a proposal to add it to SW-04, which already owns the customer data [@day1-assumptions].

# Approval {#sec-approval}

Approved by the chief information security officer on 6 December 2024. The matrix is reviewed at each tranche gate, when a work package closes and when the acquired estate joins the certified scope. A control moves to implemented only with evidence from the acquirer's own tools or procedures.

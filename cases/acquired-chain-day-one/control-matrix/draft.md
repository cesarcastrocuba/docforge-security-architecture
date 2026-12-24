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

Eight controls are implemented, and almost all of them come from the Day-1 baseline: logging, monitoring and synchronized clocks (A.8.15 to A.8.17), assessment of and response to events through the acquirer's security operations centre and the retainer (A.5.25, A.5.26), evidence collection (A.5.28) and remote working with multi-factor authentication (A.6.7) [@day1-handbook-19-6]. The eighth, protection during audit testing (A.8.34), came with the acquirer's audit accounts. Two parts of the Day-1 baseline are partial by the matrix's own rule: detection covers 99% of devices, not all of them (A.8.7), and the credential reset covered privileged workforce accounts, not customer passwords (A.5.17).

<!-- control-coverage -->

Of the other 83 applicable controls, 71 are partial, for four different reasons that call for different treatment:

- **Run by the acquired organization's procedure.** Organizational and people controls such as policies, screening, terms of employment and leavers exist but follow the acquired chain's procedures. They become implemented when the acquirer's procedure replaces them, mostly at the tranche 1 gate.
- **Met for part of the estate.** Endpoint controls are met on the 99% of devices with detection, and web filtering only at head office. They become implemented with the work package that reaches the rest.
- **Waiting for an elimination.** File-share access (A.8.3) and network security (A.8.20) are partial because the shares and the flat store networks they depend on are to be removed, not fixed; the connection zone and detection are the bridge until then [@day1-handbook-2-6]. Privilege (A.8.2) is the exception: the acquired directory lives about 19 months [@day1-handbook-6-6], too long to leave standing administrator rights in place, so standing privilege is removed there in the second tranche even though the directory goes later [@day1-handbook-7-6].
- **Bridged by a trust.** Access control (A.5.15) relies on a trust from the acquirer to the acquired directory. Anyone who controls that directory can reach the three trusted applications, which is why the trust uses selective authentication and SID filtering, sign-ins through it are monitored, and no widening of it happens without the chief information security officer's approval.

Eight controls are planned: nothing is in place, and a work package will build them. Three depend on the site template: segregated store networks (A.8.22), configuration baselines (A.8.9) and encryption of card data from the terminal, which no acquired terminal does today (A.8.24). The other five are supplier clauses and the ICT supply chain (A.5.20, A.5.21), continuity of the acquired applications (A.5.30), awareness (A.6.3) and data leakage prevention, which waits until files and mailboxes are under one directory (A.8.12).

The four not-implemented controls concern information handling: the acquired chain classifies and labels no information (A.5.12, A.5.13), and the webshop's test environment uses live customer data (A.8.11, A.8.33). The webshop is retired once its customers have moved, about 14 months after closing [@day1-handbook-8-6], but 1.4 million customer accounts are too many to leave in a test environment that long; masked test data is required from tranche 1.

# Gaps and Treatment {#sec-gaps_and_treatment}

| Controls | Gap | Treatment | Work package |
| :--- | :--- | :--- | :--- |
| A.8.22, A.8.9, A.8.24, A.7.3, A.7.8 | Flat store networks; terminals without point-to-point encryption | Site template with validated P2PE terminals, store by store, overnight [@day1-handbook-11-6] | SW-06 |
| A.5.16, A.5.18, A.6.5 | Separate directory; slow leaver deprovisioning | One workforce identity provider driven by human resources [@day1-handbook-6-6] | SW-03 |
| A.8.2, A.5.3, A.8.18, A.8.19, A.5.19 | Standing privilege, local administrators and unmanaged supplier access | Tiering and just-in-time elevation [@day1-handbook-7-6] | SW-05 |
| A.5.17, A.8.5, A.8.24, A.5.34 | Customer accounts with fast password hashes and unverified email | Wrapped hashes and merge after proof of control [@day1-handbook-8-6] | SW-04 |
| A.5.20, A.5.21, A.5.22 | Supplier contracts without security clauses | Clauses at renewal; critical suppliers monitored now | SW-01 |
| A.5.30, A.8.13, A.8.14 | ICT continuity of acquired applications untested | Restore and failover tests in tranche 2 | SW-07 |
| A.8.12, A.8.3 | No data leakage prevention; broad access to file shares | Shares move to the acquirer's platform with their owners; its leakage rules then apply | SW-03 |
| A.6.3 | Acquired staff outside the awareness programme | Join the acquirer programme in tranche 1 | SW-01 |
| A.8.11, A.8.33 | Live customer data in webshop tests | Masked test data from tranche 1 | Not yet assigned |
| A.5.12, A.5.13 | No classification or labelling | The acquirer scheme with each data migration | Not yet assigned |

: Gaps and treatment {#tbl-treatment}

The last two rows have no work package yet; the integration security lead brings them to the next integration board with a proposal to add the test data to SW-04, which already owns the customer data, and classification to SW-03, which moves the files [@day1-assumptions].

# Approval {#sec-approval}

Approved by the chief information security officer on 6 December 2024. The matrix is reviewed at each tranche gate, when a work package closes and when the acquired estate joins the certified scope. A control moves to implemented only with evidence from the acquirer's own tools or procedures.

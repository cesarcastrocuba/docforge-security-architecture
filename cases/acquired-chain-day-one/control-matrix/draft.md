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

This matrix states which ISO/IEC 27001:2022 Annex A controls apply to the acquired chain and how far each is in place 30 days after closing. The acquired estate is not yet in the acquirer's certified scope, which covers online ordering and the shared platforms [@day1-handbook-a1]; the matrix tracks it until it joins. It covers the 40 stores, about 46 applications, the directory, the webshop with 1.4 million customer accounts and the connection zone [@day1-handbook-19-6].

<!-- standards -->

The control names are short labels; the full requirement of each control is in the standard.

# Method {#sec-method}

The Day-1 baseline set the first controls: endpoint detection, credential resets, multi-factor authentication on remote access and email, log forwarding and the connection zone [@day1-handbook-19-6]. The gap assessment against the 18 critical standards in the first 30 days then gave each Annex A control a status [@day1-handbook-2-6]. A control the acquired organization ran by its own procedure, not yet checked against the acquirer's standard, is marked partial. Where the acquirer reports against NIST CSF 2.0, the matrix names the subcategory.

The statuses are illustrative; the handbook gives the Day-1 controls and the gap counts, not the matrix [@day1-assumptions].

# Statement of Applicability {#sec-statement_of_applicability}

<!-- control-summary -->

<!-- control-matrix -->

# Exclusions {#sec-exclusions}

Two controls are excluded because the acquired estate holds no source code and develops no software; the webshop is developed and hosted by a partner, which A.8.30 covers.

<!-- control-exclusions -->

# Implementation Status {#sec-implementation_status}

The implemented controls are the Day-1 baseline: detection, logging, monitoring, incident response, secure authentication and remote working. Most of the rest are partial because they still run on the acquired organization's procedures.

<!-- control-coverage -->

# Gaps and Treatment {#sec-gaps_and_treatment}

The planned controls follow the security roadmap: network segregation (A.8.22) and configuration baselines (A.8.9) with the site template; supplier agreements (A.5.20, A.5.21) at contract renewal; ICT continuity (A.5.30) in the second tranche. Privileged access (A.8.2) stays partial until standing privilege is removed [@day1-handbook-7-6].

# Approval {#sec-approval}

Approved by the chief information security officer on 6 December 2024. The matrix is reviewed at each tranche gate and when the acquired estate joins the certified scope.

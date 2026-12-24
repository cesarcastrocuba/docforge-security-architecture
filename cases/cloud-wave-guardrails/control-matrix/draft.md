---
title: "Control Matrix: The Migration Unit at the First Cut-Over"
subtitle: "ISO/IEC 27001:2022 Annex A for the organizational unit of migrated workloads"
doc_type: "control-matrix"
scope: "The organizational unit for migrated workloads, its three migration patterns, its guardrails and the exception path, at the start of wave 1"
framework: "iso27001-2022"
version: "1.0.0"
status: "Approved"
owner: "Chief security architect"
review_date: "2025-11-28"
language: "en"
date: "2025-03-21"
data:
  controls: "data/controls.csv"
document_control:
  version: "1.0.0"
  status: "Approved"
  owner: "Chief security architect"
  reviewers:
    - "Head of cloud platform"
    - "Security operations"
    - "Data protection officer"
  approvers:
    - "Chief information security officer"
  history:
    - version: "1.0.0"
      date: "2025-03-21"
      author: "Chief security architect"
      changes: "Annex A status of the migration unit before the first cut-over of wave 1"
---

# Scope and Context {#sec-scope_and_context}

This matrix states which ISO/IEC 27001:2022 Annex A controls the organizational unit for migrated workloads provides before the first cut-over of wave 1, and which controls each migrated application still owns. The unit was built in the eight weeks before the wave to secure 31 applications by guardrails and patterns rather than by a review per application [@cloud-handbook-12-6]. It inherits the landing zone's 21 preventive policies and adds three: no public IP addresses on virtual machines, no management ports reachable from outside the hub, and customer-managed keys for storage tagged as personal data [@cloud-handbook-12-6].

The matrix answers two questions. For the design authority: what does an application get from the unit simply by fitting a pattern? For each application owner: what is still theirs to do before and after cut-over? The readiness review of the unit uses it as evidence.

<!-- standards -->

The control names are short labels; the full requirement of each control is in the standard.

# Method {#sec-method}

This is not the retailer's Statement of Applicability, which covers the certified scope; it is the part of it that the unit answers for. Only the controls that the unit, its patterns or its exception path touch are listed: 41 of the 93; physical controls and people controls stay with the provider and with the enterprise programme and are left out rather than excluded. One control is listed as excluded because the unit could be expected to provide it and does not.

| Source | What it gave the matrix |
| :--- | :--- |
| Organization policies of the unit | The 24 preventive policies and their scope |
| CNAPP rule set | The 52 detective rules, the 18 that remediate, and their owners [@cloud-handbook-12-6] |
| Pattern templates | What each pattern deploys: identity, network, keys, logs, zones |
| Responsibility matrix | The customer-side controls of each cloud service the patterns use [@cloud-handbook-12-2] |
| Rehearsal migrations | Two test applications in non-production that cover the three patterns: one rehosted on virtual machines, one web application on the container platform with its database on the managed service |
| Exception register | The workloads not expected to fit a pattern |

: Evidence behind the statuses {#tbl-sources}

Statuses follow one rule: a control is **implemented** when the unit provides it to every workload that fits a pattern and the evidence is in the platform's own tools; **partial** when the unit provides it for some patterns or some of the control, and the application owner or another team provides the rest; **planned** when nobody provides it yet and the work is scheduled; **not-implemented** when nobody provides it and nothing is scheduled. Where the retailer reports against NIST CSF 2.0, the matrix names the subcategory. The data file behind the matrix gives, for each control, the reason it is included and what the unit does for it so far.

The statuses, owners and evidence are the case's own; the handbook gives the guardrails and their counts, not the matrix [@cloud-assumptions].

# Statement of Applicability {#sec-statement_of_applicability}

<!-- control-summary -->

<!-- control-matrix -->

# Exclusions {#sec-exclusions}

End-user devices (A.8.1) never enter the unit; they are managed by end-user computing. Secure coding (A.8.28) stays applicable although most migrations change only infrastructure and configuration: the replatformed web applications change their images and build, and the delivery teams' own life cycle covers their code.

<!-- control-exclusions -->

# Implementation Status {#sec-implementation_status}

Nineteen controls are implemented, all of them by policy or template: they hold for every workload that fits a pattern, whatever its team does. That is the point of the unit. Network exposure (A.8.20 to A.8.22), logging (A.8.15), privileged access (A.8.2) and configuration (A.8.9) are the controls whose absence produced the 14 critical findings per account in the accounts that predate the landing zone [@cloud-handbook-12-6].

<!-- control-coverage -->

@fig-guardrails shows how the unit answers the misconfiguration classes that a lift and shift brings with it. A **full** cell is denied before deployment, by a preventive policy or by admission control on the container platform; a **partial** cell is found after deployment by a detective rule, which remediates some of them automatically; a **none** cell is left to the workload's owner.

```diagram
type: coverage-matrix
id: fig-guardrails
title: "Misconfiguration classes and the guardrails that answer them"
alt: "Coverage matrix of misconfiguration classes in five groups. Exposure: public IP on a virtual machine and management port from outside the hub are denied by preventive policy; public storage and an open inbound rule are found by detective rules with remediation. Data: personal data under provider keys and personal data outside EU regions are denied; unencrypted storage is found and remediated; personal data in non-production is found by a detective rule. Identity: human access keys are denied; an over-privileged workload role is found by a detective rule; a static secret in configuration is left to the owner and secret scanning. Runtime: unsigned or root container images are denied at admission; an unpatched virtual machine is found by a detective rule. Logging: deletion of the log archive is denied; a missing flow log is found and remediated."
columns:
  - id: exposure
    label: Exposure
    items:
      - {label: Public IP on a VM, coverage: full}
      - {label: Management port outside the hub, coverage: full}
      - {label: Public storage, coverage: partial}
      - {label: Open inbound rule, coverage: partial}
  - id: data
    label: Data
    items:
      - {label: Personal data under provider keys, coverage: full}
      - {label: Personal data outside EU regions, coverage: full}
      - {label: Unencrypted storage, coverage: partial}
      - {label: Personal data in non-production, coverage: partial}
  - id: identity
    label: Identity
    items:
      - {label: Human access key, coverage: full}
      - {label: Over-privileged workload role, coverage: partial}
      - {label: Static secret in configuration, coverage: none}
  - id: runtime
    label: Runtime
    items:
      - {label: Unsigned or root container image, coverage: full}
      - {label: Unpatched virtual machine, coverage: partial}
  - id: logging
    label: Logging
    items:
      - {label: Log archive deletion, coverage: full}
      - {label: Missing flow log, coverage: partial}
```

Public storage is deliberately a detective rule with remediation rather than a preventive denial: a few migrated applications publish content, and a rule that acts within minutes was preferred to a policy that blocks a cut-over on the day. ADR 0001 records the window as an accepted risk. Static secrets are left to the owner because no policy can see inside an application's configuration; the patterns avoid them by design, and secret scanning in the pipeline finds those that remain [@cloud-handbook-9-6].

The twenty partial controls fall into four groups:

- **Shared with the application owner.** Classification (A.5.12), continuity (A.5.30), vulnerability management of rehosted virtual machines (A.8.8, to the known-exploited deadlines of 7 and 14 days [@cloud-handbook-13-1]), backup restores (A.8.13), masking and test data (A.8.11, A.8.33), source code (A.8.4), the development life cycle and secure coding (A.8.25, A.8.28) depend on each application. The unit gives the mechanism; the owner gives the schedule.
- **Weaker for rehosted virtual machines.** Software installation (A.8.19) is enforced on the container platform, where signed-image admission runs with the same policy as the pipeline [@cloud-handbook-13-6]. A rehosted virtual machine gets its malware agent from the template (A.8.7), but it still has local administrators, who can install software and stop the agent.
- **Detective rather than preventive.** Public storage (A.8.3) is removed by a remediation rule, not denied; egress (A.8.12), identity and credentials (A.5.16, A.5.17) hold for the patterns, while the workloads expected to need exceptions may differ until each exception expires.
- **Not finished before the first cut-over.** The runbook for a compromised workload identity (A.5.24), detection use cases for migrated workloads (A.8.16), the threat models of the two personal-data applications (A.8.26), the impact assessment of one of them (A.5.34) and the replacement of one load balancer type (A.8.24) are due before those applications move, not before the wave starts.

Deletion (A.8.10) is the one planned control: retention jobs exist in the retention schedule but are not built for the migrated stores.

# Gaps and Treatment {#sec-gaps_and_treatment}

| Controls | Gap | Treatment | Due |
| :--- | :--- | :--- | :--- |
| A.8.26, A.5.34 | Threat models and one impact assessment for the personal-data applications | Full threat models; impact assessment updated with the data protection officer | Before each application's cut-over |
| A.5.24, A.8.16 | Detection and response for migrated workloads | Runbook for workload identity compromise; use cases for the unit's accounts | Before the first personal-data application moves |
| A.8.24 | One load balancer type cannot move to hybrid key exchange | Replaced before its application migrates [@cloud-handbook-15-6] | With that application |
| A.8.7, A.8.19 | Local administrators on rehosted virtual machines | Agent from the template; administrator access through the hub's session gateway; replatform in a later wave | Wave 2 review |
| A.8.10 | Deletion jobs for migrated stores | Retention jobs per application from the retention schedule | Within three months of each cut-over |
| A.5.16, A.5.17 | Vaulted credentials in the workloads that need exceptions | Rotation and expiry under each exception | Each exception's expiry |

: Gaps and treatment {#tbl-treatment}

The due dates and treatments are the case's own [@cloud-assumptions].

# Approval {#sec-approval}

Approved by the chief information security officer on 21 March 2025. The matrix is reviewed after wave 1, when a pattern changes and before each later wave. A control moves to implemented only when the unit provides it by policy or template and its evidence comes from the platform's own tools.

# Control Matrix: The Migration Unit at the First Cut-Over

*ISO/IEC 27001:2022 Annex A for the organizational unit of migrated workloads*

2026-03-21
<a id="sec-scope_and_context"></a>

# Scope and Context

This matrix states which ISO/IEC 27001:2022 Annex A controls the organizational unit for migrated workloads provides before the first cut-over of wave 2, and which controls each migrated application still owns. The unit was built in the eight weeks before the wave to secure 31 applications by guardrails and patterns rather than by a review per application [1]. It inherits the landing zone's 21 preventive policies and adds three: no public IP addresses on virtual machines, no management ports reachable from outside the hub, and customer-managed keys for storage tagged as personal data [1].

The matrix answers two questions. For the design authority: what does an application get from the unit simply by fitting a pattern? For each application owner: what is still theirs to do before and after cut-over? The readiness review of the unit uses it as evidence.

This document follows [ISO/IEC 27001:2022 (clause 6.1.3 and Annex A)](https://www.iso.org/standard/27001) and [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework). It is aligned with their structure and vocabulary; it is not a certification of conformance.

The control names are short labels; the full requirement of each control is in the standard.

<a id="sec-method"></a>

# Method

This is not the retailer's Statement of Applicability, which covers the certified scope; it is the part of it that the unit answers for. Only the controls that the unit, its patterns or its exception path touch are listed: 41 of the 93; physical controls and people controls stay with the provider and with the enterprise programme and are left out rather than excluded. One control is listed as excluded because the unit could be expected to provide it and does not.

<a id="tbl-sources"></a>**Table 1.** Evidence behind the statuses

| Source | What it gave the matrix |
| :--- | :--- |
| Organization policies of the unit | The 24 preventive policies and their scope |
| CNAPP rule set | The 52 detective rules, the 18 that remediate, and their owners [1] |
| Pattern templates | What each pattern deploys: identity, network, keys, logs, zones |
| Responsibility matrix | The customer-side controls of each cloud service the patterns use [2] |
| Rehearsal migrations | Two test applications in non-production that cover the three patterns: one rehosted on virtual machines, one web application on the container platform with its database on the managed service |
| Exception register | The workloads not expected to fit a pattern |

Statuses follow one rule: a control is **implemented** when the unit provides it to every workload that fits a pattern and the evidence is in the platform's own tools; **partial** when the unit provides it for some patterns or some of the control, and the application owner or another team provides the rest; **planned** when nobody provides it yet and the work is scheduled; **not-implemented** when nobody provides it and nothing is scheduled. Where the retailer reports against NIST CSF 2.0, the matrix names the subcategory. The data file behind the matrix gives, for each control, the reason it is included and what the unit does for it so far.

The statuses, owners and evidence are the case's own; the handbook gives the guardrails and their counts, not the matrix [3].

<a id="sec-statement_of_applicability"></a>

# Statement of Applicability

<a id="tbl-control-summary"></a>**Table 2.** Controls by theme and implementation

| Theme | Controls | Excluded | Implemented | Partially implemented | Planned | Not implemented |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| Organizational | 11 | 0 | 5 | 6 | 0 | 0 |
| Technological | 30 | 1 | 14 | 14 | 1 | 0 |

<a id="tbl-control-matrix"></a>**Table 3.** Statement of Applicability

| ID | Control | Applicable | Implementation | Owner | NIST CSF 2.0 | Evidence |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| A.5.9 | Inventory of information and other associated assets | Yes | Implemented | Head of cloud platform | ID.AM-02 | Tag policy in the unit; log of refused deployments |
| A.5.12 | Classification of information | Yes | Partially implemented | Application owner | ID.AM-05 | Data-class tags; personal-data discovery rule in the CNAPP |
| A.5.15 | Access control | Yes | Implemented | Head of cloud platform | PR.AA-05 | Role assignments; pipeline-only write policy |
| A.5.16 | Identity management | Yes | Partially implemented | Head of cloud platform | PR.AA-01 | Pattern templates; exception register |
| A.5.17 | Authentication information | Yes | Partially implemented | Chief security architect | PR.AA-01 | Key policy denying user access keys; secret scanning in the pipeline |
| A.5.18 | Access rights | Yes | Implemented | Head of cloud platform | PR.AA-05 | Quarterly access review record |
| A.5.23 | Information security for use of cloud services | Yes | Implemented | Chief security architect | GV.SC-02 | Responsibility matrix for the three patterns |
| A.5.24 | Information security incident management planning and preparation | Yes | Partially implemented | Security operations | ID.IM-04 | Runbook index for the unit |
| A.5.30 | ICT readiness for business continuity | Yes | Partially implemented | Application owner | PR.IR-03 | Pattern templates; continuity plan per application |
| A.5.31 | Legal, statutory, regulatory and contractual requirements | Yes | Implemented | Data protection officer | GV.OC-03 | Region policy in the unit |
| A.5.34 | Privacy and protection of PII | Yes | Partially implemented | Data protection officer | GV.OC-03 | Key and region policies; impact assessment register |
| A.8.1 | User endpoint devices | No | — | — | — | — |
| A.8.2 | Privileged access rights | Yes | Implemented | Head of cloud platform | PR.AA-05 | Role definitions; break-glass use log |
| A.8.3 | Information access restriction | Yes | Partially implemented | Head of cloud platform | PR.AA-05 | Organization policy; access analyser results; remediation rule history |
| A.8.4 | Access to source code | Yes | Partially implemented | Head of cloud platform | PR.AA-05 | Branch protection on the template repositories |
| A.8.5 | Secure authentication | Yes | Implemented | Head of cloud platform | PR.AA-03 | Federation configuration; attestation policy |
| A.8.7 | Protection against malware | Yes | Partially implemented | Head of cloud platform | DE.CM-09 | Agent coverage report |
| A.8.8 | Management of technical vulnerabilities | Yes | Partially implemented | Application owner | ID.RA-01 | Vulnerability report per account |
| A.8.9 | Configuration management | Yes | Implemented | Head of cloud platform | PR.PS-01 | Template versions; drift findings |
| A.8.10 | Information deletion | Yes | Planned | Application owner | ID.AM-08 | Retention schedule |
| A.8.11 | Data masking | Yes | Partially implemented | Application owner | PR.DS-01 | Non-production personal-data findings |
| A.8.12 | Data leakage prevention | Yes | Partially implemented | Head of cloud platform | PR.DS-02 | Egress policies per pattern |
| A.8.13 | Information backup | Yes | Partially implemented | Application owner | PR.DS-11 | Backup policies; restore test plan |
| A.8.14 | Redundancy of information processing facilities | Yes | Implemented | Head of cloud platform | PR.IR-03 | Pattern templates |
| A.8.15 | Logging | Yes | Implemented | Head of cloud platform | PR.PS-04 | Log archive configuration |
| A.8.16 | Monitoring activities | Yes | Partially implemented | Security operations | DE.CM-01 | Detection catalogue entries for the unit |
| A.8.17 | Clock synchronization | Yes | Implemented | Head of cloud platform | PR.PS-01 | Pattern templates |
| A.8.18 | Use of privileged utility programs | Yes | Implemented | Head of cloud platform | PR.AA-05 | Network policy; session gateway logs |
| A.8.19 | Installation of software on operational systems | Yes | Partially implemented | Head of cloud platform | PR.PS-05 | Admission policy; virtual machine baseline |
| A.8.20 | Networks security | Yes | Implemented | Head of cloud platform | PR.IR-01 | Organization policies |
| A.8.21 | Security of network services | Yes | Implemented | Head of cloud platform | PR.IR-01 | Gateway configuration |
| A.8.22 | Segregation of networks | Yes | Implemented | Head of cloud platform | PR.IR-01 | Account and network layout |
| A.8.24 | Use of cryptography | Yes | Partially implemented | Chief security architect | PR.DS-01 | Key policy; TLS profile; replacement order |
| A.8.25 | Secure development life cycle | Yes | Partially implemented | Application owner | PR.PS-06 | Pipeline policy checks |
| A.8.26 | Application security requirements | Yes | Partially implemented | Chief security architect | ID.RA-03 | Threat model register |
| A.8.27 | Secure system architecture and engineering principles | Yes | Implemented | Chief security architect | GV.PO-01 | Principles document |
| A.8.28 | Secure coding | Yes | Partially implemented | Application owner | PR.PS-06 | Delivery teams' code review and scanning records |
| A.8.29 | Security testing in development and acceptance | Yes | Implemented | Head of cloud platform | PR.PS-06 | Pipeline and admission policy versions |
| A.8.31 | Separation of development, test and production environments | Yes | Implemented | Head of cloud platform | PR.IR-01 | Account hierarchy |
| A.8.32 | Change management | Yes | Implemented | Head of cloud platform | PR.PS-01 | Pipeline history |
| A.8.33 | Test information | Yes | Partially implemented | Application owner | PR.DS-01 | Non-production personal-data findings |

<a id="sec-exclusions"></a>

# Exclusions

End-user devices (A.8.1) never enter the unit; they are managed by end-user computing. Secure coding (A.8.28) stays applicable although most migrations change only infrastructure and configuration: the replatformed web applications change their images and build, and the delivery teams' own life cycle covers their code.

<a id="tbl-control-exclusions"></a>**Table 4.** Excluded controls

| ID | Control | Justification for exclusion |
| :--- | :--- | :--- |
| A.8.1 | User endpoint devices | No end-user devices are in the migration unit; they are managed by end-user computing |

<a id="sec-implementation_status"></a>

# Implementation Status

Nineteen controls are implemented, all of them by policy or template: they hold for every workload that fits a pattern, whatever its team does. That is the point of the unit. Network exposure (A.8.20 to A.8.22), logging (A.8.15), privileged access (A.8.2) and configuration (A.8.9) are the controls whose absence produced the 14 critical findings per account in the accounts that predate the landing zone [1].

<a id="fig-control-coverage"></a>

![How many of 41 controls are implemented, partly implemented, planned or excluded, by theme.](draft_files/diagram-1.svg)

Figure 1. Coverage matrix diagram: Control implementation by theme

[Figure 2](#fig-guardrails) shows how the unit answers the misconfiguration classes that a lift and shift brings with it. A **full** cell is denied before deployment, by a preventive policy or by admission control on the container platform; a **partial** cell is found after deployment by a detective rule, which remediates some of them automatically; a **none** cell is left to the workload's owner.

<a id="fig-guardrails"></a>

![Coverage matrix of misconfiguration classes in five groups. Exposure: public IP on a virtual machine and management port from outside the hub are denied by preventive policy; public storage and an open inbound rule are found by detective rules with remediation. Data: personal data under provider keys and personal data outside EU regions are denied; unencrypted storage is found and remediated; personal data in non-production is found by a detective rule. Identity: human access keys are denied; an over-privileged workload role is found by a detective rule; a static secret in configuration is left to the owner and secret scanning. Runtime: unsigned or root container images are denied at admission; an unpatched virtual machine is found by a detective rule. Logging: deletion of the log archive is denied; a missing flow log is found and remediated.](draft_files/diagram-2.svg)

Figure 2. Coverage matrix diagram: Misconfiguration classes and the guardrails that answer them

Public storage is deliberately a detective rule with remediation rather than a preventive denial: a few migrated applications publish content, and a rule that acts within minutes was preferred to a policy that blocks a cut-over on the day. ADR 0001 records the window as an accepted risk. Static secrets are left to the owner because no policy can see inside an application's configuration; the patterns avoid them by design, and secret scanning in the pipeline finds those that remain [4].

The twenty partial controls fall into four groups:

- **Shared with the application owner.** Classification (A.5.12), continuity (A.5.30), vulnerability management of rehosted virtual machines (A.8.8, to the known-exploited deadlines of 7 and 14 days [5]), backup restores (A.8.13), masking and test data (A.8.11, A.8.33), source code (A.8.4), the development life cycle and secure coding (A.8.25, A.8.28) depend on each application. The unit gives the mechanism; the owner gives the schedule.
- **Weaker for rehosted virtual machines.** Software installation (A.8.19) is enforced on the container platform, where signed-image admission runs with the same policy as the pipeline [6]. A rehosted virtual machine gets its malware agent from the template (A.8.7), but it still has local administrators, who can install software and stop the agent.
- **Detective rather than preventive.** Public storage (A.8.3) is removed by a remediation rule, not denied; egress (A.8.12), identity and credentials (A.5.16, A.5.17) hold for the patterns, while the workloads expected to need exceptions may differ until each exception expires.
- **Not finished before the first cut-over.** The runbook for a compromised workload identity (A.5.24), detection use cases for migrated workloads (A.8.16), the threat models of the two personal-data applications (A.8.26), the impact assessment of one of them (A.5.34) and the replacement of one load balancer type (A.8.24) are due before those applications move, not before the wave starts.

Deletion (A.8.10) is the one planned control: retention jobs exist in the retention schedule but are not built for the migrated stores.

<a id="sec-gaps_and_treatment"></a>

# Gaps and Treatment

<a id="tbl-treatment"></a>**Table 5.** Gaps and treatment

| Controls | Gap | Treatment | Due |
| :--- | :--- | :--- | :--- |
| A.8.26, A.5.34 | Threat models and one impact assessment for the personal-data applications | Full threat models; impact assessment updated with the data protection officer | Before each application's cut-over |
| A.5.24, A.8.16 | Detection and response for migrated workloads | Runbook for workload identity compromise; use cases for the unit's accounts | Before the first personal-data application moves |
| A.8.24 | One load balancer type cannot move to hybrid key exchange | Replaced before its application migrates [7] | With that application |
| A.8.7, A.8.19 | Local administrators on rehosted virtual machines | Agent from the template; administrator access through the hub's session gateway; replatform in a later wave | Wave 3 review |
| A.8.10 | Deletion jobs for migrated stores | Retention jobs per application from the retention schedule | Within three months of each cut-over |
| A.5.16, A.5.17 | Vaulted credentials in the workloads that need exceptions | Rotation and expiry under each exception | Each exception's expiry |

The due dates and treatments are the case's own [3].

<a id="sec-approval"></a>

# Approval

Approved by the chief information security officer on 21 March 2026. The matrix is reviewed after wave 2, when a pattern changes and before each later wave. A control moves to implemented only when the unit provides it by policy or template and its evidence comes from the platform's own tools.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 12.6: Security guardrails for the second migration wave*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.2/manuscript/chapters/ch12-cloud-security-architecture.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 12.2: Secure landing zones and organization policies*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.2/manuscript/chapters/ch12-cloud-security-architecture.qmd
3. DocForge security architecture examples (2026). *Cloud wave case: illustrative assumptions*. https://github.com/cesarcastrocuba/docforge-security-architecture/blob/main/cases/cloud-wave-guardrails/assumptions.yaml
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 9.6: Secretless access from the order service*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.2/manuscript/chapters/ch09-workload-and-machine-identity.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 13.1: Hardening and immutable infrastructure*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.2/manuscript/chapters/ch13-platform-and-workload-security.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 13.6: A hardened runtime for the checkout platform*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.2/manuscript/chapters/ch13-platform-and-workload-security.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 15.6: A post-quantum migration plan*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.2/manuscript/chapters/ch15-cryptography-and-key-management.qmd

# Control Matrix: The Acquired Chain After Day 1

*ISO/IEC 27001:2022 Annex A for the acquired estate, 30 days after closing*

2024-12-06
<a id="sec-scope_and_context"></a>

# Scope and Context

This matrix states which ISO/IEC 27001:2022 Annex A controls apply to the acquired chain and how far each is in place 30 days after closing. It is the Statement of Applicability the acquired estate would need to join the acquirer's certified scope, which today covers online ordering and the shared platforms [1]; until then it is the integration team's map of where the acquired estate stands. It covers the 40 stores, about 46 applications, the directory, the webshop with 1.4 million customer accounts and the connection zone to the acquirer [2].

The matrix answers two questions for the integration board. Which controls protect the acquirer from the acquired estate today, while the estates are joined only through the connection zone? And which controls must be built before a tranche may widen that connection?

This document follows [ISO/IEC 27001:2022 (clause 6.1.3 and Annex A)](https://www.iso.org/standard/27001) and [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework). It is aligned with their structure and vocabulary; it is not a certification of conformance.

The control names are short labels; the full requirement of each control is in the standard.

<a id="sec-method"></a>

# Method

The Day-1 baseline set the first controls: endpoint detection, privileged credential resets, multi-factor authentication on remote access and email, log forwarding to the acquirer's security operations centre and the connection zone [2]. The gap assessment against the acquirer's 18 critical standards in the first 30 days then gave each Annex A control a status [3].

<a id="tbl-sources"></a>**Table 1.** Evidence behind the statuses

| Source | What it gave the matrix |
| :--- | :--- |
| Endpoint detection, from Day 1 | Device and software inventory, local administrator rights, removable media and screen lock settings |
| Directory export | Privileged accounts, group memberships, leavers still enabled, service accounts |
| Log collector | What the acquired estate logs and whether clocks agree |
| Visits to five stores | Physical controls, cabinets, terminals and cabling |
| Interviews with the acquired security and IT staff | Policies, procedures, suppliers and incidents |
| Pre-closing external assessment and due diligence | Exposure, leaked credentials, obligations and contracts |

Statuses follow one rule: a control is **implemented** when the acquirer's own standard is met and evidenced; **partial** when the acquired organization runs the control by its own procedure, or the acquirer's standard is met for part of the estate; **planned** when the control is absent and a work package will build it; **not-implemented** when it is absent and no work package yet owns it. Where the acquirer reports against NIST CSF 2.0, the matrix names the subcategory.

The statuses, owners and evidence are the case's own; the handbook gives the Day-1 controls and the gap counts, not the matrix [4].

<a id="sec-statement_of_applicability"></a>

# Statement of Applicability

<a id="tbl-control-summary"></a>**Table 2.** Controls by theme and implementation

| Theme | Controls | Excluded | Implemented | Partially implemented | Planned | Not implemented |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| Organizational | 37 | 0 | 3 | 29 | 3 | 2 |
| People | 8 | 0 | 1 | 6 | 1 | 0 |
| Physical | 14 | 0 | 0 | 14 | 0 | 0 |
| Technological | 34 | 2 | 4 | 22 | 4 | 2 |

<a id="tbl-control-matrix"></a>**Table 3.** Statement of Applicability

| ID | Control | Applicable | Implementation | Owner | NIST CSF 2.0 | Evidence |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| A.5.1 | Security policies | Yes | Partially implemented | Chief security architect | GV.PO-01 | Acquired policy collected in the 30-day assessment; acquirer policy set issued to acquired managers |
| A.5.2 | Security roles | Yes | Partially implemented | Chief security architect | GV.RR-02 | Practice design and role descriptions |
| A.5.3 | Segregation of duties | Yes | Partially implemented | Integration security lead | PR.AA-05 | Privileged account list from the 30-day assessment |
| A.5.4 | Management duties | Yes | Partially implemented | Integration programme director | — | Briefing records |
| A.5.5 | Contact with authorities | Yes | Partially implemented | Chief information security officer | RS.CO-03 | Contact list in the Day-1 runbook |
| A.5.6 | Contact with special interest groups | Yes | Partially implemented | Security operations | — | Membership list |
| A.5.7 | Threat intelligence | Yes | Partially implemented | Security operations | ID.RA-02 | SOC rule set covering the acquired log collector |
| A.5.8 | Security in project management | Yes | Partially implemented | Chief security architect | — | Design authority agenda |
| A.5.9 | Inventory of information and assets | Yes | Partially implemented | Integration security lead | ID.AM-01 | Endpoint detection inventory of 99% of devices |
| A.5.10 | Acceptable use of assets | Yes | Partially implemented | Integration security lead | — | Acquired staff handbook |
| A.5.11 | Return of assets | Yes | Partially implemented | Human resources | — | Sample of ten leaver files |
| A.5.12 | Classification of information | Yes | Not implemented | Data protection officer | ID.AM-05 | 30-day assessment interview notes |
| A.5.13 | Labelling of information | Yes | Not implemented | Data protection officer | — | 30-day assessment interview notes |
| A.5.14 | Information transfer | Yes | Partially implemented | Network team | PR.DS-02 | Connection zone rule set |
| A.5.15 | Access control | Yes | Partially implemented | Identity team | PR.AA-05 | Trust configuration and connection zone rules |
| A.5.16 | Identity management | Yes | Partially implemented | Identity team | PR.AA-01 | Directory consolidation plan |
| A.5.17 | Authentication information | Yes | Partially implemented | Identity team | PR.AA-01 | Reset log with application owner sign-off |
| A.5.18 | Access rights | Yes | Partially implemented | Identity team | — | Review schedule |
| A.5.19 | Security in supplier relationships | Yes | Partially implemented | Procurement and security | GV.SC-04 | Removal ticket; supplier inventory |
| A.5.20 | Security in supplier agreements | Yes | Planned | Procurement | — | — |
| A.5.21 | Security in the ICT supply chain | Yes | Planned | Procurement | — | — |
| A.5.22 | Monitoring of supplier services | Yes | Partially implemented | Procurement and security | — | List of monitored suppliers |
| A.5.23 | Security for use of cloud services | Yes | Partially implemented | Cloud platform team | — | Cloud service list |
| A.5.24 | Incident management planning | Yes | Partially implemented | Security operations | RS.MA-01 | Retainer contract and runbook |
| A.5.25 | Assessment of security events | Yes | Implemented | Security operations | DE.AE-02 | SOC triage records |
| A.5.26 | Response to incidents | Yes | Implemented | Security operations | RS.MA-01 | Runbook and retainer contract |
| A.5.27 | Learning from incidents | Yes | Partially implemented | Security operations | ID.IM-03 | Review of the Day-3 price failure |
| A.5.28 | Collection of evidence | Yes | Implemented | Security operations | RS.AN-06 | Retainer contract; runbook evidence section |
| A.5.29 | Security during disruption | Yes | Partially implemented | Business continuity | — | Store continuity procedures |
| A.5.30 | ICT readiness for continuity | Yes | Planned | Business continuity | — | — |
| A.5.31 | Legal and contractual requirements | Yes | Partially implemented | Legal counsel | GV.OC-03 | Due diligence obligation list |
| A.5.32 | Intellectual property rights | Yes | Partially implemented | Legal counsel | — | Licence register |
| A.5.33 | Protection of records | Yes | Partially implemented | Data protection officer | — | Acquired retention schedule |
| A.5.34 | Privacy and protection of personal data | Yes | Partially implemented | Data protection officer | PR.DS-01 | Account merge rules |
| A.5.35 | Independent review of security | Yes | Partially implemented | Internal audit | GV.OV-01 | External assessment report |
| A.5.36 | Compliance with policies and standards | Yes | Partially implemented | Integration security lead | — | Gap assessment |
| A.5.37 | Documented operating procedures | Yes | Partially implemented | IT operations | — | Day-1 runbook |
| A.6.1 | Screening | Yes | Partially implemented | Human resources | — | Contractor screening list |
| A.6.2 | Terms of employment | Yes | Partially implemented | Human resources | — | Contract template |
| A.6.3 | Security awareness and training | Yes | Planned | Security awareness | — | — |
| A.6.4 | Disciplinary process | Yes | Partially implemented | Human resources | — | Acquired disciplinary procedure |
| A.6.5 | Duties after termination | Yes | Partially implemented | Human resources | PR.AA-05 | Leaver sample from the 30-day assessment |
| A.6.6 | Confidentiality agreements | Yes | Partially implemented | Legal counsel | — | Clean-team agreements |
| A.6.7 | Remote working | Yes | Implemented | Identity team | PR.AA-03 | Remote access configuration |
| A.6.8 | Reporting of security events | Yes | Partially implemented | Security operations | DE.AE-06 | Service desk forwarding rule |
| A.7.1 | Physical perimeters | Yes | Partially implemented | Store operations | — | Store visit sample of five stores |
| A.7.2 | Physical entry | Yes | Partially implemented | Store operations | — | Store visit sample of five stores |
| A.7.3 | Securing offices and rooms | Yes | Partially implemented | Store operations | — | Store visit sample of five stores |
| A.7.4 | Physical security monitoring | Yes | Partially implemented | Store operations | — | Camera contract |
| A.7.5 | Protection against physical threats | Yes | Partially implemented | Facilities | — | Facilities survey |
| A.7.6 | Working in secure areas | Yes | Partially implemented | Store operations | — | Store visit sample of five stores |
| A.7.7 | Clear desk and clear screen | Yes | Partially implemented | Store operations | — | Endpoint detection configuration report |
| A.7.8 | Equipment siting | Yes | Partially implemented | Store operations | — | Store visit sample of five stores |
| A.7.9 | Assets off-premises | Yes | Partially implemented | End-user computing | — | Endpoint detection inventory |
| A.7.10 | Storage media | Yes | Partially implemented | IT operations | — | Endpoint configuration report |
| A.7.11 | Supporting utilities | Yes | Partially implemented | Facilities | — | Facilities survey |
| A.7.12 | Cabling security | Yes | Partially implemented | Network team | — | Cabling survey plan |
| A.7.13 | Equipment maintenance | Yes | Partially implemented | Store operations | — | Supplier visit logs |
| A.7.14 | Secure disposal of equipment | Yes | Partially implemented | IT operations | — | Disposal certificates |
| A.8.1 | User endpoint devices | Yes | Partially implemented | End-user computing | — | Endpoint detection console |
| A.8.2 | Privileged access rights | Yes | Partially implemented | Identity team | — | Reset log; privileged account list |
| A.8.3 | Restriction of access to information | Yes | Partially implemented | Identity team | PR.AA-05 | Share permission report |
| A.8.4 | Access to source code | No | — | — | — | — |
| A.8.5 | Secure authentication | Yes | Partially implemented | Identity team | PR.AA-03 | Sign-in configuration |
| A.8.6 | Capacity management | Yes | Partially implemented | IT operations | — | Hosting partner reports |
| A.8.7 | Protection against malware | Yes | Partially implemented | Security operations | DE.CM-09 | Coverage report: 61% to 99% |
| A.8.8 | Management of technical vulnerabilities | Yes | Partially implemented | Vulnerability management | ID.RA-01 | External exposure scan: 14 to none |
| A.8.9 | Configuration management | Yes | Planned | Network team | — | — |
| A.8.10 | Information deletion | Yes | Partially implemented | Data protection officer | PR.DS-01 | Deletion request log |
| A.8.11 | Data masking | Yes | Not implemented | Commerce domain | PR.DS-01 | Partner environment description |
| A.8.12 | Data leakage prevention | Yes | Planned | Security architecture | — | — |
| A.8.13 | Information backup | Yes | Partially implemented | Infrastructure | — | Backup reports |
| A.8.14 | Redundancy of facilities | Yes | Partially implemented | IT operations | PR.IR-03 | Hosting contract |
| A.8.15 | Logging | Yes | Implemented | Security operations | PR.PS-04 | Log collector ingestion report |
| A.8.16 | Monitoring activities | Yes | Implemented | Security operations | DE.CM-01 | SOC coverage report |
| A.8.17 | Clock synchronisation | Yes | Implemented | IT operations | — | Log collector time-skew report |
| A.8.18 | Use of privileged utility programs | Yes | Partially implemented | IT operations | PR.PS-01 | Endpoint software inventory |
| A.8.19 | Software installation on operational systems | Yes | Partially implemented | IT operations | PR.PS-02 | Endpoint software inventory |
| A.8.20 | Network security | Yes | Partially implemented | Network team | PR.IR-01 | Connection zone rule set |
| A.8.21 | Security of network services | Yes | Partially implemented | Network team | PR.IR-01 | Connection zone change log |
| A.8.22 | Segregation of networks | Yes | Planned | Network team | — | — |
| A.8.23 | Web filtering | Yes | Partially implemented | IT operations | PR.IR-01 | Proxy configuration |
| A.8.24 | Use of cryptography | Yes | Planned | Payments lead | PR.DS-02 | Terminal inventory |
| A.8.25 | Secure development life cycle | Yes | Partially implemented | Commerce domain | — | Partner contract |
| A.8.26 | Application security requirements | Yes | Partially implemented | Commerce domain | — | Flow approval records |
| A.8.27 | Secure system architecture | Yes | Partially implemented | Chief security architect | — | Design authority agenda |
| A.8.28 | Secure coding | No | — | — | — | — |
| A.8.29 | Security testing in development | Yes | Partially implemented | Commerce domain | — | Penetration test summary |
| A.8.30 | Outsourced development | Yes | Partially implemented | Commerce domain | — | Partner contract |
| A.8.31 | Separation of environments | Yes | Partially implemented | Commerce domain | — | Partner environment description |
| A.8.32 | Change management | Yes | Partially implemented | Network team | — | Change records |
| A.8.33 | Test information | Yes | Not implemented | Commerce domain | — | Partner environment description |
| A.8.34 | Protection during audit testing | Yes | Implemented | Internal audit | — | Audit plan |

<a id="sec-exclusions"></a>

# Exclusions

Two controls are excluded because the acquired estate holds no source code and develops no software; the webshop is developed and hosted by a partner, which A.8.30 covers. Both exclusions end if the webshop code is brought in house, which the integration does not plan, because the webshop is retired in the third tranche.

<a id="tbl-control-exclusions"></a>**Table 4.** Excluded controls

| ID | Control | Justification for exclusion |
| :--- | :--- | :--- |
| A.8.4 | Access to source code | No source code is held in the acquired estate: the webshop code belongs to its hosting partner |
| A.8.28 | Secure coding | No software is developed in house in the acquired estate; outsourced development is covered by A.8.30 |

<a id="sec-implementation_status"></a>

# Implementation Status

The implemented controls are almost all the Day-1 baseline: logging and monitoring, assessment of and response to events through the acquirer's security operations centre and the retainer, evidence collection, credential resets and remote working [2]. They are the controls that protect the acquirer, which is what Day 1 was for. Detection itself is partial by the matrix's own rule: 99% of devices is not every device.

<a id="fig-control-coverage"></a>

![How many of 93 controls are implemented, partly implemented, planned or excluded, by theme.](draft_files/diagram-1.svg)

Figure 1. Coverage matrix diagram: Control implementation by theme

Most of the rest are partial, and for three different reasons that call for different treatment:

- **Run by the acquired organization's procedure.** Organizational and people controls such as policies, screening, terms of employment and leavers exist but follow the acquired chain's procedures. They become implemented when the acquirer's procedure replaces them, mostly at the tranche 1 gate.
- **Met for part of the estate.** Endpoint controls are met on the 99% of devices with detection, web filtering only at head office, and cryptography of card data only where terminals already encrypt. They become implemented with the work package that reaches the rest.
- **Waiting for an elimination.** File-share access and network controls (A.8.3, A.8.20, A.8.22) are partial because the shares and the flat store networks they depend on are to be removed, not fixed, within the second tranche; the connection zone and detection are the bridge until then [3]. Privilege (A.8.2) is the exception: the acquired directory lives about 19 months [5], too long to leave standing administrator rights in place, so standing privilege is removed there in the second tranche even though the directory goes later [6].
- **Bridged by a trust.** Access control (A.5.15) relies on a trust from the acquirer to the acquired directory. Anyone who controls that directory can reach the three trusted applications, which is why the trust uses selective authentication and SID filtering, sign-ins through it are monitored, and it is the first thing to widen only with the chief information security officer's approval.

The four not-implemented controls concern information handling: the acquired chain classifies and labels no information (A.5.12, A.5.13), and the webshop's test environment uses live customer data (A.8.11, A.8.33). The webshop is retired once its customers have moved, about 14 months after closing [7], but 1.4 million customer accounts are too many to leave in a test environment that long; masked test data is required from tranche 1.

<a id="sec-gaps_and_treatment"></a>

# Gaps and Treatment

<a id="tbl-treatment"></a>**Table 5.** Gaps and treatment

| Controls | Gap | Treatment | Work package |
| :--- | :--- | :--- | :--- |
| A.8.22, A.8.9, A.8.24, A.7.3, A.7.8 | Flat store networks; terminals without point-to-point encryption | Site template with validated P2PE terminals, store by store, overnight [8] | SW-06 |
| A.5.16, A.5.18, A.6.5 | Separate directory; slow leaver deprovisioning | One workforce identity provider driven by human resources [5] | SW-03 |
| A.8.2, A.5.3, A.8.18, A.8.19, A.5.19 | Standing privilege, local administrators and unmanaged supplier access | Tiering and just-in-time elevation [6] | SW-05 |
| A.5.17, A.8.5, A.8.24, A.5.34 | Customer accounts with fast password hashes and unverified email | Wrapped hashes and merge after proof of control [7] | SW-04 |
| A.5.20, A.5.21, A.5.22 | Supplier contracts without security clauses | Clauses at renewal; critical suppliers monitored now | SW-01 |
| A.5.30, A.8.13, A.8.14 | ICT continuity of acquired applications untested | Restore and failover tests in tranche 2 | SW-07 |
| A.6.3 | Acquired staff outside the awareness programme | Join the acquirer programme in tranche 1 | SW-01 |
| A.8.11, A.8.33 | Live customer data in webshop tests | Masked test data from tranche 1 | Not yet assigned |
| A.5.12, A.5.13 | No classification or labelling | The acquirer scheme with each data migration | Not yet assigned |

The last two rows have no work package yet; the integration security lead brings them to the next integration board with a proposal to add the test data to SW-04, which already owns the customer data, and classification to SW-03, which moves the files [4].

<a id="sec-approval"></a>

# Approval

Approved by the chief information security officer on 6 December 2024. The matrix is reviewed at each tranche gate, when a work package closes and when the acquired estate joins the certified scope. A control moves to implemented only with evidence from the acquirer's own tools or procedures.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Appendix A.1: The reference organization*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.0.0/manuscript/appendices/appendix-a-worked-security-cases.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 19.6: Day-1 security for the acquired chain*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.0.0/manuscript/chapters/ch19-third-party-and-ecosystem-security.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 2.6: Standing up the practice after the acquisition*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.0.0/manuscript/chapters/ch02-security-architecture-practice.qmd
4. DocForge security architecture examples (2026). *Day-1 case: illustrative assumptions (cases/acquired-chain-day-one/assumptions.yaml)*.
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 6.6: Consolidating three workforce directories*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.0.0/manuscript/chapters/ch06-identity-architecture.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 7.6: Removing standing privilege from store systems*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.0.0/manuscript/chapters/ch07-authorization-and-access-governance.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 8.6: Merging customer accounts after the acquisition*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.0.0/manuscript/chapters/ch08-customer-and-partner-identity.qmd
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 11.6: Segmenting the cardholder data environment*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.0.0/manuscript/chapters/ch11-network-security-architecture.qmd

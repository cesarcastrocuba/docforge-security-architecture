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

Statuses follow one rule: a control is **implemented** when the acquirer's own standard is met and evidenced, at the threshold that standard sets; **partial** when the acquired organization runs the control by its own procedure, or the acquirer's standard is met for part of the estate; **planned** when the control is absent and a work package will build it; **not-implemented** when it is absent and no work package yet owns it. Where the acquirer reports against NIST CSF 2.0, the matrix names the subcategory.

For endpoint detection the threshold is 98% of endpoints and servers, with every exception listed, kept out of the connection zone and given a replacement date. The gap analysis applies the same threshold to standard S-01.

The statuses, owners and evidence are the case's own; the handbook gives the Day-1 controls and the gap counts, not the matrix [4].

<a id="sec-statement_of_applicability"></a>

# Statement of Applicability

<a id="tbl-control-summary"></a>**Table 2.** Controls by theme and implementation

| Theme | Controls | Excluded | Implemented | Partially implemented | Planned | Not implemented |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| Organizational | 37 | 0 | 3 | 26 | 6 | 2 |
| People | 8 | 0 | 1 | 6 | 1 | 0 |
| Physical | 14 | 0 | 0 | 9 | 5 | 0 |
| Technological | 34 | 2 | 5 | 18 | 7 | 2 |

<a id="tbl-control-matrix"></a>**Table 3.** Statement of Applicability

| ID | Control | Applicable | Implementation | Owner | NIST CSF 2.0 | Evidence |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| A.5.1 | Security policies | Yes | Partially implemented | Chief security architect | GV.PO-01 | Acquired policy collected in the 30-day assessment; acquirer policy set issued to acquired managers |
| A.5.2 | Security roles | Yes | Partially implemented | Chief security architect | GV.RR-02 | Practice design and role descriptions |
| A.5.3 | Segregation of duties | Yes | Planned | Integration security lead | PR.AA-05 | Privileged account list from the 30-day assessment |
| A.5.4 | Management duties | Yes | Partially implemented | Integration programme director | — | Briefing records |
| A.5.5 | Contact with authorities | Yes | Partially implemented | Chief information security officer | RS.CO-03 | Contact list in the Day-1 runbook |
| A.5.6 | Contact with special interest groups | Yes | Planned | Security operations | — | Membership list |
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
| A.5.18 | Access rights | Yes | Planned | Identity team | — | Review schedule |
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
| A.5.31 | Legal and contractual requirements | Yes | Partially implemented | Legal counsel | GV.OC-03 | Due diligence obligation list; notice to the card-acquiring bank |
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
| A.7.6 | Working in secure areas | Yes | Planned | Store operations | — | Store visit sample of five stores |
| A.7.7 | Clear desk and clear screen | Yes | Planned | Store operations | — | Endpoint detection configuration report |
| A.7.8 | Equipment siting | Yes | Planned | Store operations | — | Store visit sample of five stores |
| A.7.9 | Assets off-premises | Yes | Partially implemented | End-user computing | — | Endpoint detection inventory |
| A.7.10 | Storage media | Yes | Planned | IT operations | — | Endpoint configuration report |
| A.7.11 | Supporting utilities | Yes | Partially implemented | Facilities | — | Facilities survey |
| A.7.12 | Cabling security | Yes | Planned | Network team | — | Cabling survey plan |
| A.7.13 | Equipment maintenance | Yes | Partially implemented | Store operations | — | Supplier visit logs |
| A.7.14 | Secure disposal of equipment | Yes | Partially implemented | IT operations | — | Disposal certificates |
| A.8.1 | User endpoint devices | Yes | Partially implemented | End-user computing | — | Endpoint detection console |
| A.8.2 | Privileged access rights | Yes | Partially implemented | Identity team | — | Reset log; privileged account list |
| A.8.3 | Restriction of access to information | Yes | Partially implemented | Identity team | PR.AA-05 | Share permission report |
| A.8.4 | Access to source code | No | — | — | — | — |
| A.8.5 | Secure authentication | Yes | Partially implemented | Identity team | PR.AA-03 | Sign-in configuration |
| A.8.6 | Capacity management | Yes | Partially implemented | IT operations | — | Hosting partner reports |
| A.8.7 | Protection against malware | Yes | Implemented | Security operations | DE.CM-09 | Coverage report: 61% to 99%; exception list with dates |
| A.8.8 | Management of technical vulnerabilities | Yes | Partially implemented | Vulnerability management | ID.RA-01 | External exposure scan: 14 to none; monthly external scan of the webshop |
| A.8.9 | Configuration management | Yes | Planned | Network team | — | — |
| A.8.10 | Information deletion | Yes | Partially implemented | Data protection officer | PR.DS-01 | Deletion request log |
| A.8.11 | Data masking | Yes | Not implemented | Commerce domain | PR.DS-01 | Partner environment description |
| A.8.12 | Data leakage prevention | Yes | Planned | Security architecture | — | — |
| A.8.13 | Information backup | Yes | Partially implemented | Infrastructure | — | Backup reports |
| A.8.14 | Redundancy of facilities | Yes | Partially implemented | IT operations | PR.IR-03 | Hosting contract |
| A.8.15 | Logging | Yes | Implemented | Security operations | PR.PS-04 | Log collector ingestion report |
| A.8.16 | Monitoring activities | Yes | Implemented | Security operations | DE.CM-01 | SOC coverage report |
| A.8.17 | Clock synchronisation | Yes | Implemented | IT operations | — | Log collector time-skew report |
| A.8.18 | Use of privileged utility programs | Yes | Planned | IT operations | PR.PS-01 | Endpoint software inventory |
| A.8.19 | Software installation on operational systems | Yes | Planned | IT operations | PR.PS-05 | Endpoint software inventory |
| A.8.20 | Network security | Yes | Partially implemented | Network team | PR.IR-01 | Connection zone rule set |
| A.8.21 | Security of network services | Yes | Partially implemented | Network team | PR.IR-01 | Connection zone change log |
| A.8.22 | Segregation of networks | Yes | Planned | Network team | — | — |
| A.8.23 | Web filtering | Yes | Partially implemented | IT operations | PR.IR-01 | Proxy configuration |
| A.8.24 | Use of cryptography | Yes | Planned | Payments lead | PR.DS-02 | Terminal inventory |
| A.8.25 | Secure development life cycle | Yes | Partially implemented | Commerce domain | — | Partner contract |
| A.8.26 | Application security requirements | Yes | Planned | Commerce domain | — | Flow approval records |
| A.8.27 | Secure system architecture | Yes | Partially implemented | Chief security architect | — | Design authority agenda |
| A.8.28 | Secure coding | No | — | — | — | — |
| A.8.29 | Security testing in development | Yes | Partially implemented | Commerce domain | — | Penetration test summary |
| A.8.30 | Outsourced development | Yes | Partially implemented | Commerce domain | — | Partner contract |
| A.8.31 | Separation of environments | Yes | Partially implemented | Commerce domain | — | Partner environment description |
| A.8.32 | Change management | Yes | Partially implemented | Network team | — | Change records |
| A.8.33 | Test information | Yes | Not implemented | Commerce domain | — | Partner environment description |
| A.8.34 | Protection during audit testing | Yes | Implemented | Internal audit | — | Audit plan |

<a id="sec-inclusion"></a>

## Why each control is included

ISO/IEC 27001 asks for the reason behind every control in the Statement of Applicability, and for a control that is not finished the reason is what justifies its cost. Each reason below names its kind: a **risk** of the acquired estate, a **law**, a **contract** or an **acquirer policy** that binds every estate of the group. The third column says what was found and what is still missing. The reasons are the case's own [4].

<a id="tbl-reasons-org"></a>**Table 4.** Organizational controls: reason and state

| Control | Why it is included | State 30 days after closing |
| :--- | :--- | :--- |
| A.5.1 | Acquirer policy: joining the certified scope requires one approved policy set | The acquired chain has a short security policy last approved three years ago; the acquirer policy set applies from closing and replaces it at the tranche 1 gate |
| A.5.2 | Risk: three security staff cannot cover 40 stores without defined roles | Three security staff without architects; roles redefined in the federated practice, one trained as domain security architect for stores |
| A.5.3 | Risk: one administrator could both approve and make a change unseen | In the acquired directory the same administrators approve and make changes; separated when standing privilege is removed |
| A.5.4 | Acquirer policy: managers answer for their staff's security from closing | Acquired managers briefed on the acquirer policy; their sign-off of the acquired estate risk register is due at the tranche 1 gate |
| A.5.5 | Law: NIS2 and GDPR notifications need a known authority and a deadline owner | Authority contacts of the acquired chain listed; notification paths merged into the joint incident response plan |
| A.5.6 | Risk: sector warnings about retail ransomware reach only members | The acquired team takes part in no sector information sharing; it joins through the acquirer's membership in SW-01 |
| A.5.7 | Risk: the retailer and its suppliers are targets of active ransomware groups | Detection rules of the acquirer cover the acquired estate; threat intelligence shared by the acquirer SOC |
| A.5.8 | Risk: integration projects open new flows between the estates every month | Two integration projects started without a security review; integration projects now pass the design authority with the combined checklist |
| A.5.9 | Risk: an unlisted device or data set cannot be protected or migrated | Endpoints and servers inventoried with an owner by endpoint detection, which meets the acquirer standard for devices; information assets are not yet listed, nor are the cameras, signage and network equipment outside the endpoint standard |
| A.5.10 | Acquirer policy: store staff handle customer data and shared devices | An acceptable use statement exists for office staff only; store staff covered when they join the acquirer awareness programme |
| A.5.11 | Risk: store devices hold access to stock and customer systems | Store leavers return devices to the store manager without a record; the acquirer leaver process applies when human resources records move |
| A.5.12 | Law: personal data of 1.4 million customers must be identified to be protected | The acquired chain classifies no information; the acquirer scheme applies with the data migration of each tranche |
| A.5.13 | Acquirer policy: leakage rules act on labels | No labelling; follows classification |
| A.5.14 | Risk: every transfer to the acquirer could carry a compromise | Transfers to the acquirer pass only through the connection zone: the nine business flows and the log and detection channel; transfers to suppliers are not yet inventoried |
| A.5.15 | Risk: acquired users reach three acquirer applications | Acquired users reach three acquirer applications through a trust from the acquirer limited to those applications with selective authentication and SID filtering; all other flows limited by the connection zone |
| A.5.16 | Risk: a second directory keeps identities human resources no longer knows | Acquired staff identities are run in a separate directory by the acquired chain's own procedure until the consolidation |
| A.5.17 | Risk: leaked credentials for 9 accounts were found before closing | Administrators' credentials reset on Day 1 and those of privileged service accounts on Day 3; since the Day-3 price failure every reset is preceded by service account discovery; customer passwords are still stored with a fast outdated hash until the account merge |
| A.5.18 | Risk: rights in the acquired directory were never reviewed | Rights in the acquired directory have never been reviewed; the first review runs in tranche 1 as the start of SW-03 |
| A.5.19 | Risk: a former supplier left a remote access tool in the estate | Former supplier remote access tool removed; supplier inventory under review |
| A.5.20 | Law: NIS2 requires security in the supply chain, which contracts must carry | Acquired supplier contracts lack security clauses; added at renewal, except for the webshop partner, whose contract is amended by 31 January 2025 |
| A.5.21 | Law: NIS2; the acquired applications depend on software suppliers nobody assessed | ICT supply chain controls follow the supplier review |
| A.5.22 | Risk: the webshop and terminals run on suppliers' services | Critical suppliers monitored by the acquirer; others at contract renewal |
| A.5.23 | Risk: acquired cloud services sit outside the acquirer's guardrails | Acquired cloud services run on the acquired chain's own settings and are now listed; the acquirer's guardrails apply after migration |
| A.5.24 | Law: NIS2 early warning is due within 24 hours, whichever estate is hit | The retainer and the Day-1 runbook cover both organizations; one incident response plan, exercised jointly, follows in tranche 1 |
| A.5.25 | Law: the 24-hour clock starts when a significant incident is recognized | Events from the acquired estate assessed by the acquirer SOC |
| A.5.26 | Risk: an incident in one estate must be stopped before it reaches the other | Joint response through the retainer and the acquirer SOC |
| A.5.27 | Risk: the Day-3 price failure must not repeat in a later reset | Incidents of the acquired estate go through the acquirer post-incident process from Day 1; the Day-3 price failure was the first, and its alert on failed price jobs is not in place yet |
| A.5.28 | Law: evidence may be needed for claims against the seller and for authorities | Evidence from the acquired estate is collected by the retainer and the acquirer SOC under the joint runbook |
| A.5.29 | Risk: stores must sell through an incident or a lost connection | Stores keep trading on offline tills; continuity plans of the acquired estate under review |
| A.5.30 | Risk: nobody has tested whether the acquired applications can be restored | ICT continuity of acquired applications assessed in tranche 2 |
| A.5.31 | Law and contract: PCI DSS, NIS2 and GDPR apply from closing | Acquired obligations listed in due diligence; NIS2 applies to the combined entity; PCI DSS applies to the acquired stores and to the webshop, whose unsupported platform cannot meet the patching requirement and has no compensating control accepted by the card-acquiring bank yet |
| A.5.32 | Contract: software licences transfer with conditions | Software licences of the acquired applications checked in due diligence; store software licence counts not yet reconciled |
| A.5.33 | Law: accounting, staff and sales records have legal retention periods | Retention of acquired customer and staff records follows the acquired schedules until the data migration |
| A.5.34 | Law: GDPR applies to 1.4 million customer accounts and the staff records | The acquired chain handles consent and data requests by its own procedure; the contract with the webshop partner, which processes the customer data, lacks the security, breach notice and deletion terms of GDPR Article 28; the merge rules apply when customer accounts move |
| A.5.35 | Acquirer policy: the certified scope needs an independent review each year | The external pre-closing assessment is the only independent review; internal audit samples the acquired estate in its next annual plan |
| A.5.36 | Acquirer policy: the 18 critical standards bind every estate of the group | Compliance measured in the gap assessment: 8 of the 18 critical standards met, 10 not |
| A.5.37 | Risk: the acquired estate's knowledge sits with a few people who may leave | Store procedures are documented; server and directory procedures were written during the Day-1 runbook preparation |

<a id="tbl-reasons-people"></a>**Table 5.** People controls: reason and state

| Control | Why it is included | State 30 days after closing |
| :--- | :--- | :--- |
| A.6.1 | Risk: contractors held privileged access without the acquirer's screening | Acquired staff were screened at hiring under the acquired procedure; contractors with privileged access are re-screened under the acquirer standard |
| A.6.2 | Acquirer policy: security duties are part of every employment contract | Acquired contracts carry a confidentiality clause but no security responsibilities; updated at the contract harmonization |
| A.6.3 | Law: NIS2 requires cyber hygiene training; acquired staff are new to the rules | Acquired staff join the acquirer awareness programme in tranche 1 |
| A.6.4 | Acquirer policy: a breach of policy must have a known consequence | The acquired disciplinary process does not name security breaches; harmonized with the contracts |
| A.6.5 | Risk: leavers kept accounts for a median of three days | Leavers kept directory accounts for a median of 3 days in the sample of ten files; the joint leaver process disables access from the human resources event |
| A.6.6 | Contract: staff see commercial data of both companies during integration | Clean-team agreements covered the deal only; confidentiality agreements of acquired staff are valid but name no security duties |
| A.6.7 | Risk: remote access was an open way into the acquired estate | Remote access requires multi-factor authentication from Day 1 |
| A.6.8 | Risk: store staff are the first to notice tampering or a strange request | Acquired staff report to their own service desk, which now forwards security reports to the acquirer SOC |

<a id="tbl-reasons-physical"></a>**Table 6.** Physical controls: reason and state

| Control | Why it is included | State 30 days after closing |
| :--- | :--- | :--- |
| A.7.1 | Risk: back offices hold servers, cash and network equipment | Store back offices and server rooms locked; the store perimeter is the acquired chain standard until the store refit |
| A.7.2 | Risk: anyone with a copied key can reach a store's network cabinet | Keys, not badges, in acquired store back offices; badge readers with the site template refit |
| A.7.3 | Contract: PCI DSS restricts physical access to network points and terminals | Network cabinets in back offices are often unlocked; locked cabinets with the site template |
| A.7.4 | Risk: theft and terminal tampering happen in public space | Cameras record entrances and back offices in the five stores visited; the other 35 are checked during the site template work |
| A.7.5 | Risk: older stores have no water detection in their server rooms | Fire and flood protection follows building codes; server rooms without water detection in older stores |
| A.7.6 | Risk: contractors work in server rooms alone | No rules for working in server rooms, only a paper log of contractors; rules and supervised access come with the site template |
| A.7.7 | Risk: shared back-office PCs stand near customers | Shared back-office PCs stay signed in between users; screen lock comes with the store PC hardening of the site template |
| A.7.8 | Contract: PCI DSS asks for terminals protected from tampering and substitution | Terminals and network equipment share counters and back offices with other equipment and nobody checks them for tampering; repositioned with the refit |
| A.7.9 | Risk: area managers carry laptops between stores | Laptops of area managers encrypted; no tracking of devices off premises |
| A.7.10 | Risk: removable media brings malware past the connection zone | Removable media allowed on store PCs; blocked through the endpoint detection device control in tranche 1 |
| A.7.11 | Risk: a store without power to its network falls back to offline tills | Store network equipment on uninterruptible power in 22 of the 40 stores; remainder with the refit |
| A.7.12 | Risk: undocumented cabling hides devices on a flat network | Store cabling undocumented; documented store by store during the site template work |
| A.7.13 | Risk: maintenance suppliers touch terminals and tills | Terminal and till maintenance by suppliers under the acquired contracts, without access records |
| A.7.14 | Law: discarded devices can hold personal data | Disposal through a certified contractor for PCs only; store handhelds and network equipment not included |

<a id="tbl-reasons-tech"></a>**Table 7.** Technological controls: reason and state

| Control | Why it is included | State 30 days after closing |
| :--- | :--- | :--- |
| A.8.1 | Risk: 39% of devices had no detection before closing | Endpoint detection on 99% of devices; hardening of store PCs follows the site template |
| A.8.2 | Risk: standing administrator rights are the shortest path to both estates | Privileged credentials reset; standing rights remain until the privileged access path |
| A.8.3 | Risk: file shares are open to broad groups | Broad group access to file shares in the acquired directory; narrowed when shares move to the acquirer platform |
| A.8.5 | Risk: passwords alone protected remote access and email | Multi-factor authentication on remote access and email from Day 1; webshop customers still sign in against fast-hashed passwords and unverified emails |
| A.8.6 | Risk: the first peak season started two weeks after closing | Capacity of acquired servers monitored by the hosting partner; no capacity planning for peak season |
| A.8.7 | Risk: ransomware in stores is the group's largest modelled loss | Endpoint detection on 99% of devices since week three, above the 98% of the critical standard; each device that cannot run the agent is listed with a replacement date, the partner's webshop servers among them |
| A.8.8 | Risk: 14 services were exposed to the internet before closing | The 14 exposed services were closed before closing. The webshop has to stay public on a platform out of vendor support, which gets no more patches: it is scanned from outside every month and gets a web application firewall by 31 January 2025. Internal scanning starts in tranche 1 |
| A.8.9 | Risk: stores configured one by one cannot be checked or recovered alike | Configuration baselines applied with the site template |
| A.8.10 | Law: GDPR gives customers the right to erasure | Customer data deletion requests handled by hand in the webshop; automated in the merged customer platform |
| A.8.11 | Law: GDPR limits the use of live customer data in tests | Webshop test environment uses copies of live customer data; masked copies required from tranche 1 |
| A.8.12 | Risk: customer and staff files leave unnoticed by email or share | None today; the leakage rules of the acquirer apply when shares and mailboxes move with the directory consolidation |
| A.8.13 | Risk: ransomware recovery depends on backups | Backups exist; restore tests of acquired applications in tranche 2 |
| A.8.14 | Risk: the webshop must trade until its customers have moved | The hosting partner runs the webshop on redundant servers in one data centre; there is no second site |
| A.8.15 | Risk: an attack across two estates can only be followed in one log | Logs of the acquired estate flow to the acquirer SOC through a log collector; the partner forwards the webshop's web, application and administrator logs to it |
| A.8.16 | Risk: a compromise that predates closing has to be found | Acquired estate monitored by the acquirer SOC from Day 1 |
| A.8.17 | Risk: events of both estates must line up in time | All acquired servers and PCs synchronise time from the directory; checked by the log collector |
| A.8.18 | Risk: administrative tools on store PCs help an intruder | Administrative tools installed on store PCs; removed with local administrator rights |
| A.8.19 | Risk: store managers can install anything | Store managers install software as local administrators; restricted when standing privilege is removed |
| A.8.20 | Risk: a flat network spreads one compromise to a whole store | Connection zone controls flows between estates; store networks still flat |
| A.8.21 | Risk: each flow between the estates is a way across | Nine allowed flows through the connection zone, each with an owner and a check; the store link contracts of the acquired chain state no security terms |
| A.8.22 | Contract: PCI DSS scope includes every device beside a terminal | Flat store networks rebuilt on the site template |
| A.8.23 | Risk: store PCs browse the internet | Web filtering on head office only; store PCs browse without filtering until the site template |
| A.8.24 | Contract: PCI DSS; card data crosses the store network | Terminals in the acquired stores do not use point-to-point encryption; replaced with validated P2PE terminals with the site template |
| A.8.25 | Risk: the partner changes the webshop that sends customers to the payment page | The webshop partner has its own development process, which nobody at the retailer has reviewed |
| A.8.26 | Risk: six application integrations cross the connection zone | The six application integrations were approved as flows without security requirements for the applications; the requirements are written by the end of SW-02 |
| A.8.27 | Risk: acquired designs were never reviewed for security | Acquired designs were never reviewed; new designs go to the design authority; existing ones are retired with the tranches |
| A.8.29 | Risk: the webshop faces the internet | The webshop partner runs a yearly penetration test; findings shared after closing |
| A.8.30 | Risk: the webshop code is written outside the company | Webshop developed and hosted by a partner under the acquired contract, which has no security clauses |
| A.8.31 | Risk: a test administrator is also a live administrator | The webshop's test and live environments are separate but share the same administrator accounts |
| A.8.32 | Risk: an unreviewed change to the connection zone joins the estates | Changes to the connection zone go through the acquirer change process; other changes follow the acquired chain's own |
| A.8.33 | Law: GDPR; the webshop's tests hold live customer data | Live customer data used in webshop tests; same treatment as A.8.11 |
| A.8.34 | Risk: an audit tool can stop a trading store | Audit testing of the acquired estate is scheduled with the integration security lead and run from the acquirer audit accounts |

<a id="sec-exclusions"></a>

# Exclusions

Two controls are excluded because the acquired estate holds no source code and develops no software; the webshop is developed and hosted by a partner, which A.8.30 covers. The assessment checked the two places where code was likely. The six application integrations are standard connectors that the application suppliers maintain, and the nightly price and promotion job is a function of the till supplier's software, which the acquired staff schedule and do not program [4]. Changes to either go through change management (A.8.32). Both exclusions end if the webshop code is brought in house, which the integration does not plan, because the webshop is switched off in January 2026.

<a id="tbl-control-exclusions"></a>**Table 8.** Excluded controls

| ID | Control | Justification for exclusion |
| :--- | :--- | :--- |
| A.8.4 | Access to source code | No source code is held in the acquired estate: the webshop code belongs to its hosting partner, and suppliers maintain the code of the integrations and the price job |
| A.8.28 | Secure coding | No software is developed in house in the acquired estate; outsourced development is covered by A.8.30 |

<a id="sec-implementation_status"></a>

# Implementation Status

Nine controls are implemented, and almost all of them come from the Day-1 baseline: protection against malware (A.8.7), with detection on 99% of devices against a threshold of 98%; logging, monitoring and synchronized clocks (A.8.15 to A.8.17); assessment of and response to events through the acquirer's security operations centre and the retainer (A.5.25, A.5.26), evidence collection (A.5.28) and remote working with multi-factor authentication (A.6.7) [2]. The ninth, protection during audit testing (A.8.34), came with the acquirer's audit accounts. One part of the Day-1 baseline stays partial: the credential resets covered administrators on Day 1 and privileged service accounts on Day 3, but not customer passwords (A.5.17).

<a id="fig-control-coverage"></a>

![How many of 93 controls are implemented, partly implemented, planned or excluded, by theme.](draft_files/diagram-1.svg)

Figure 1. Coverage matrix diagram: Control implementation by theme

Of the other 82 applicable controls, 59 are partial, for four different reasons that call for different treatment:

- **Run by the acquired organization's procedure.** Organizational and people controls such as policies, screening, terms of employment and leavers exist but follow the acquired chain's procedures. They become implemented when the acquirer's procedure replaces them, mostly at the tranche 1 gate.
- **Met for part of the estate.** Store PCs are watched by endpoint detection but not hardened (A.8.1), devices are inventoried but information assets are not (A.5.9), and web filtering runs only at head office (A.8.23). They become implemented with the work package that reaches the rest.
- **Waiting for an elimination.** File-share access (A.8.3) and network security (A.8.20) are partial because the shares and the flat store networks they depend on are to be removed, not fixed; the connection zone and detection are the bridge until then [3]. Privilege (A.8.2) is the exception: the acquired directory lives about 23 months [5], too long to leave standing administrator rights in place, so standing privilege is removed there in the second tranche even though the directory goes later [6].
- **Bridged by a trust.** Access control (A.5.15) relies on a trust from the acquirer to the acquired directory. Anyone who controls that directory can reach the three trusted applications, which is why the trust uses selective authentication and SID filtering, sign-ins through it are monitored, and no widening of it happens without the chief information security officer's approval.

Nineteen controls are planned: the control itself is absent today and a work package will build it.

- **In stores, with the site template (SW-06).** Segregated networks (A.8.22), configuration baselines (A.8.9), encryption of card data from the terminal (A.8.24), rules for server rooms (A.7.6), screen locks (A.7.7), protected positions for terminals (A.7.8) and documented cabling (A.7.12).
- **In the acquired directory.** Separation of approval from change (A.5.3), removal of administrative tools and of the right to install software (A.8.18, A.8.19) with SW-05; access reviews (A.5.18) and data leakage prevention (A.8.12) with SW-03.
- **Before the tranche 1 gate, with SW-02.** Blocking of removable media (A.7.10) and security requirements for the six integrations (A.8.26).
- **Across the organization.** Supplier clauses and the ICT supply chain (A.5.20, A.5.21), awareness (A.6.3) and sector information sharing (A.5.6) with SW-01; continuity of the acquired applications (A.5.30) with SW-07.

The four not-implemented controls concern information handling: the acquired chain classifies and labels no information (A.5.12, A.5.13), and the webshop's test environment uses live customer data (A.8.11, A.8.33). The webshop's customers move before its platform contract ends, about 14 months after closing [7], and the shop is switched off in the month after, on a one-month extension of the contract to 31 January 2026 under the same security and data processing terms [4], but 1.4 million customer accounts are too many to leave in a test environment that long; masked test data is required from tranche 1.

<a id="sec-gaps_and_treatment"></a>

# Gaps and Treatment

Every one of the 82 unfinished controls is in one row of this table; the first column gives the theme and then the numbers of its controls, so "A.8: 9, 20" means A.8.9 and A.8.20. The dates are the end of the package in the plan [4].

<a id="tbl-treatment"></a>**Table 9.** Gaps and treatment

| Controls | Gap | Treatment | Work package and end |
| :--- | :--- | :--- | :--- |
| A.8: 9, 20, 22, 23, 24 | Flat store networks without baselines or web filtering; terminals without point-to-point encryption | Site template with validated P2PE terminals, store by store, overnight [8] | SW-06, June 2025 |
| A.7: 1 to 8, 11, 12; A.8: 1 | Store back offices: keys, open cabinets, shared signed-in PCs, unprotected terminals, missing power and water protection, unknown cabling | Fixed during the same store visits: locked cabinets, badge readers, hardened PCs, terminal positions, cabling record | SW-06, June 2025 |
| A.5: 11, 15, 16, 18; A.6: 5 | Separate directory; rights never reviewed; slow leaver deprovisioning; unrecorded device returns | Access review in tranche 1, then one workforce identity provider driven by human resources [5] | SW-03, Q3 2026 |
| A.8: 3, 12 | Broad access to file shares; no data leakage prevention | Shares move to the acquirer's platform with their owners; its leakage rules then apply | SW-03, Q3 2026 |
| A.5: 3, 19; A.8: 2, 18, 19 | Standing privilege, local administrators and unmanaged supplier access | Tiering and just-in-time elevation; suppliers on named accounts [6] | SW-05, Q4 2025 |
| A.5: 17, 33, 34; A.8: 5, 10 | Customer accounts with fast password hashes, unverified email and manual deletion | Wrapped hashes and merge after proof of control; the acquirer's consent, retention and deletion rules apply to the merged accounts [7] | SW-04, Q4 2025 |
| A.5: 9, 14; A.7: 10; A.8: 8, 26, 32 | Day-1 baseline incomplete: information assets and equipment outside the endpoint standard, supplier transfers, removable media, internal scanning, integration requirements, change process; webshop without vendor patches | Finished as the second half of the baseline, before the tranche 1 gate, with the web application firewall in front of the webshop by 31 January 2025. Cameras, signage and network equipment are listed store by store during the SW-06 visits. The missing patches stay as a risk, accepted with the webshop partner's row | SW-02, Q1 2025; store equipment June 2025 |
| A.5: 1, 2, 4, 5, 6, 7, 8, 10, 24, 27, 37; A.6: 3, 8; A.8: 27 | Policies, roles, procedures, reporting and response still partly the acquired chain's | Acquirer policy set, joint response plan, awareness programme and design authority replace them | SW-01; policy set, awareness and the joint response plan with its first exercise at the tranche 1 gate, the rest Q4 2025 |
| A.6: 1, 2, 4, 6 | Employment terms and the disciplinary process name no security duties; contractors screened late | Contract harmonization led by human resources, with the acquirer's clauses; privileged contractors re-screened first | SW-01, Q4 2025 |
| A.5: 20, 21, 22; A.7: 13; A.8: 21 | Supplier contracts without security clauses, monitoring or visit records | Clauses at renewal; the webshop partner's contract amended by 31 January 2025; critical suppliers monitored now | SW-01, Q4 2025 |
| A.5: 29, 30; A.8: 6, 13, 14 | Continuity and capacity of the acquired applications untested; webshop in one data centre | Restore and load tests in tranche 2. No second site is built for a webshop that is being retired | SW-07, Q4 2025 |
| A.8: 25, 29, 30, 31 | The webshop partner's development, testing and environments follow its own rules, on a platform out of vendor support | Not rebuilt or upgraded. Monthly external scans, web application firewall from January 2025, yearly penetration test with its findings fixed in the partner's code and configuration, separate administrator accounts requested; the rest accepted until the webshop is retired, except the PCI DSS duty of [The webshop's duty under PCI DSS](#sec-webshop-pci) | SW-08; switched off January 2026 |
| A.5: 23, 31, 32, 35, 36; A.7: 9, 14 | Cloud settings, obligations, licences, internal audit, standards compliance, laptop tracking and disposal | No package: each control's owner in the matrix closes it as normal work and reports at the tranche gates | None; first report April 2025, but the webshop's part of A.5.31 by 31 January 2025 ([The webshop's duty under PCI DSS](#sec-webshop-pci)) |
| A.8: 11, 33 | Live customer data in webshop tests | Masked test data from tranche 1 | Not yet assigned |
| A.5: 12, 13 | No classification or labelling | The acquirer scheme with each data migration | Not yet assigned |

The last two rows hold the four controls that are absent and have no work package yet. The integration security lead brings them to the next integration board with a proposal to add the test data to SW-04, which already owns the customer data, and classification to SW-03, which moves the files [4].

The chief information security officer accepts the remaining risk of two rows by approving this matrix. The webshop's row is the heavier one: for about 14 months a public shop with 1.4 million accounts runs on software that its vendor no longer patches, and until the end of January 2025 without a firewall of its own. The acceptance ends when the webshop is switched off. It ends earlier if a scan or a test finds a critical weakness that neither the partner nor the firewall closes within seven days; the chief information security officer and the commerce domain then decide which function goes offline [4]. This acceptance covers the retailer's own risk. It does not replace the agreement of the card-acquiring bank, which the next section describes. For the seven controls without a package, it lasts until the tranche 1 gate, where a control that shows no progress is given a package.

<a id="sec-webshop-pci"></a>

## The webshop's duty under PCI DSS

The webshop holds no card data, and it still has a duty under PCI DSS. A server that sends customers to a payment provider's page must itself be protected, patches included, because whoever changes the redirect can send customers to a false page [9]. A platform without vendor support cannot meet the patching requirement (6.3.3). A compensating control can answer it for a limited time, with a plan to leave the platform, and an external scan may report the platform as failed until that control is assessed [10]. The facts and dates below are the case's own [4].

<a id="tbl-webshop-pci"></a>**Table 10.** The webshop's card payments under PCI DSS

| Question | Answer on 6 December 2024 |
| :--- | :--- |
| Who takes the card data? | Vantmoor's payment provider, on its own page. The checkout redirects the customer there and receives only a payment reference and a token |
| Who attests? | Vantmoor, as the merchant. The payments lead prepares self-assessment questionnaire A (SAQ A) and an executive officer of Vantmoor signs the attestation for the card-acquiring bank. The provider's attestation covers the provider's page only |
| What about the hosting partner? | It has no attestation of its own, so its hosting is assessed as part of Vantmoor's. The contract amendment records which requirements each party meets (12.8) and adds the data protection terms of A.5.34 |
| What cannot be met? | Requirement 6.3.3 on the redirecting server: no patches exist |
| What compensates? | Web application firewall rules for each published weakness of the platform, a weekly review of new weaknesses and exploits, the webshop's logs monitored by the security operations centre, and a daily check that the checkout still leads to the provider's address. One monthly scan in each quarter is run by an approved scanning vendor (11.3.2) |
| Who decides whether that is enough? | The card-acquiring bank, told in December 2024. It receives the compensating control worksheet with the SAQ A by 31 January 2025, when the firewall is in place |

Until the bank agrees in writing, requirement 6.3.3 is reported as not in place. If the bank refuses, the chief information security officer and the commerce domain agree with it which payment methods the shop may keep. The stores and the acquirer's own payment page are assessed separately, at the end of July 2025 [8].

<a id="sec-approval"></a>

# Approval

Approved by the chief information security officer on 6 December 2024. The matrix is reviewed at each tranche gate, when a work package closes and when the acquired estate joins the certified scope. A control moves to implemented only with evidence from the acquirer's own tools or procedures.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Appendix A.1: The reference organization*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/appendices/appendix-a-worked-security-cases.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 19.6: Day-1 security for the acquired chain*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch19-third-party-and-ecosystem-security.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 2.6: Standing up the practice after the acquisition*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch02-security-architecture-practice.qmd
4. DocForge security architecture examples (2026). *Day-1 case: illustrative assumptions*. https://github.com/cesarcastrocuba/docforge-security-architecture/blob/main/cases/acquired-chain-day-one/assumptions.yaml
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 6.6: Consolidating three workforce directories*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch06-identity-architecture.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 7.6: Removing standing privilege from store systems*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch07-authorization-and-access-governance.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 8.6: Merging customer accounts after the acquisition*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch08-customer-and-partner-identity.qmd
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 11.6: Segmenting the cardholder data environment*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch11-network-security-architecture.qmd
9. PCI Security Standards Council (2019). *FAQ 1439: How do PCI DSS Requirements 2, 6 and 8 apply to SAQ A merchants?*. https://www.pcisecuritystandards.org/faqs/1439/
10. PCI Security Standards Council (2013). *FAQ 1130: Are operating systems that are no longer supported by the vendor non-compliant with the PCI DSS?*. https://www.pcisecuritystandards.org/faqs/1130/

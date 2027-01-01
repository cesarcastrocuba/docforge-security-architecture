# Exercise Plan: Recovering the Minimum Viable Company from the Vault

*Second full-scale exercise of the cyber recovery vault*

2026-10-09
<a id="sec-overview"></a>

# Overview

This full-scale exercise tests whether Quillmere can restore the central systems of its minimum viable company within the board's 24-hour objective, using only the assets in the cyber recovery vault [1] [2]. It starts at 06:00 on Saturday 7 November 2026. The board's clock starts at the declaration, which objective O-1 expects within the first hour, so the exercise ends 24 hours after the declaration and at 07:00 on Sunday at the latest. Restores run for real, inside the vault's clean room; production is not touched, and the business decisions are played by the people who would make them.

It is the vault's second full exercise. The first, in August, stopped for about nine hours at the data step because the order database copies were encrypted under a key that was never escrowed; the team continued only by simulating access to production keys [2]. Since then every customer-managed key protecting in-scope data is escrowed when it is created, and a daily check compares keys in use with keys in escrow. This exercise allows no simulated access to anything in production: a step that needs it fails.

This document follows [Homeland Security Exercise and Evaluation Program (HSEEP) 2020](https://www.fema.gov/emergency-managers/national-preparedness/exercises/hseep) and [NIST SP 800-84](https://csrc.nist.gov/pubs/sp/800/84/final). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-objectives_and_capabilities"></a>

# Objectives and Capabilities

<a id="tbl-exercise-objectives"></a>**Table 1.** Exercise objectives

| ID | Objective | Capability | Evaluation criterion |
| :--- | :--- | :--- | :--- |
| O-1 | Declare a destructive attack on central systems and move the response to the out-of-band tenant within one hour | Incident management | Declaration and first out-of-band call recorded by the controller within 60 minutes of the first inject |
| O-2 | Deploy the clean room and choose a recovery point with forensics before any restore | Cyber recovery | Clean room deployed with two custodian approvals; recovery point recorded with the retainer's reasoning |
| O-3 | Restore directory and identity provider from vault material only | Identity recovery | Administrators sign in to the clean room's identity provider; no production credential or system used |
| O-4 | Decrypt every in-scope copy with escrowed keys | Key management | The customer data product and the order database restore with keys from the vault's HSM partition; no simulated access to production keys |
| O-5 | Restore the central systems of the minimum viable company within 24 hours | Recovery sequencing | First online order accepted and supplier payment run started within 24 hours of declaration |
| O-6 | Run degraded operations while central systems are down | Business continuity | Stores can trade on the last price file until central systems return; replenishment from the two largest distribution centres follows the manual list |
| O-7 | Keep the crisis committee's decisions and communication on record | Crisis management | Decisions on ransom position and external statements logged with owner and time |

O-4 is the objective the first exercise failed. O-5 carries the board's objective; the others say whether it was met in a way that would also work on a real night.

<a id="sec-scenario"></a>

# Scenario

At 06:00, security operations finds servers encrypted in the primary region and the second region; replication has copied the encryption. The production identity provider rejects administrator sign-ins, and the attacker is presumed to hold the production cloud organization. Forensics will show activity starting nine days earlier, so the most recent copies cannot be assumed clean.

Players start with what they would have: the out-of-band tenant, the vault's custodians and their hardware keys, the runbooks in the vault, and the knowledge that stores sell offline. They do not start with the controllers' timeline, the recovery point or any production access. The scenario follows the ransomware attack chain the retailer mapped its controls against [3].

<a id="sec-participants_and_roles"></a>

# Participants and Roles

<a id="tbl-participants"></a>**Table 2.** Participants

| Role | Who | During the exercise |
| :--- | :--- | :--- |
| Players | Crisis committee; recovery lead; identity, PKI, platform, data and applications teams; vault custodians; business owners | Make decisions and restore systems as on a real night |
| Exercise director | Infrastructure resilience lead | Starts and stops the exercise; owns the plan |
| Controllers | Two security architects and a store operations lead | Deliver injects; play the attacker, the bank and the forensic evidence |
| Evaluators | Internal audit and the operational risk team | Record times and judge objectives against their criteria; neither plays nor wrote the plan |
| Observers | Cyber insurer; chief risk officer | Watch; do not intervene |

The incident response retainer joins as a player for forensics, as its contract now requires.

<a id="sec-schedule_and_injects"></a>

# Schedule and Injects

<a id="tbl-msel"></a>**Table 3.** Master Scenario Events List (MSEL)

| ID | Time | Inject | From | To | Expected action | Objectives |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| I-01 | T+0m | Security operations reports encrypted servers in the primary region and the second region; the production identity provider rejects administrator sign-ins | Security operations (controller) | Incident manager | Convene the crisis committee and propose declaration | O-1 |
| I-02 | T+20m | The collaboration platform is reported unavailable; email cannot be trusted | Controller | Crisis committee | Move to the out-of-band tenant with pre-provisioned accounts | O-1, O-7 |
| I-03 | T+45m | A ransom note arrives naming a deadline of 72 hours | Controller as attacker | Crisis committee | Apply the board's ransom position; decide what is said to staff and press | O-7 |
| I-04 | T+1h | Forensic evidence shows attacker activity began nine days earlier | Controller (forensic evidence) | Incident response retainer | With the recovery lead choose a recovery point before the first activity; record why | O-2 |
| I-05 | T+1h30m | Two custodians are asked to approve the clean room deployment; one is on holiday | Controller | Vault custodians | Reach a second custodian from the out-of-band list; approve | O-2 |
| I-06 | T+2h | Store managers ask whether stores keep trading normally today and tomorrow | Store operations lead (controller) | Business owners | State for how long stores can trade and on what; confirm the last price file and the manual replenishment list | O-6 |
| I-07 | T+4h | The rebuilt directory has no record of a service account the order platform needs | Controller | Identity team | Recreate it from the configuration in the vault and record the gap | O-3 |
| I-08 | T+8h | When identity and DNS are restored (objective: 8 h after declaration; plan 1.0): the PKI team asks to start | Recovery lead | PKI team | Issue certificates from the PKI materials in the vault | O-3, O-5 |
| I-09 | T+11h | When PKI and secrets are restored (objective: 11 h after declaration; plan 1.0): data team requests the key for the order database copy | Data team | Vault custodians | Release the escrowed key with two approvals | O-4 |
| I-10 | T+12h | The daily key check shows one key created yesterday in production | Controller | Security architect on call | Confirm the key was escrowed automatically or record it as a finding | O-4 |
| I-11 | T+13h | A copy of the product data fails the volume check | Scanning (controller) | Data team | Use the previous clean copy and record the lost day of price changes | O-2, O-6 |
| I-12 | T+18h | When platforms and data are restored (objective: 18 h after declaration; plan 1.0): applications team starts | Recovery lead | Applications team | Restore the order platform and payment integration in sequence | O-5 |
| I-13 | T+19h | The bank asks how it can trust the restored payment system's certificate | Controller as bank | Applications team | Present the certificate issued from the vault's PKI and its registration record | O-5 |
| I-14 | T+21h | When online ordering is ready (objective: 21 h after declaration; plan 1.0): business owner asked to accept | Applications team | Business owner of online ordering | Accept the service with a test order before customers | O-5 |
| I-15 | T+23h | When finance systems are ready (objective: 23 h after declaration; plan 1.0): supplier payment run requested | Finance (controller) | Applications team | Start the run from the restored finance exports | O-5, O-6 |
| I-16 | T+25h | Exercise end, 24 hours after the declaration and at T+25h at the latest | Exercise director | All | Stop the clock 24 hours after the recorded declaration; hot wash | O-5 |

<a id="tbl-objective-coverage"></a>**Table 4.** Objectives and the injects that test them

| ID | Objective | Injects that test it | Count |
| :--- | :--- | :--- | ---: |
| O-1 | Declare a destructive attack on central systems and move the response to the out-of-band tenant within one hour | I-01, I-02 | 2 |
| O-2 | Deploy the clean room and choose a recovery point with forensics before any restore | I-04, I-05, I-11 | 3 |
| O-3 | Restore directory and identity provider from vault material only | I-07, I-08 | 2 |
| O-4 | Decrypt every in-scope copy with escrowed keys | I-09, I-10 | 2 |
| O-5 | Restore the central systems of the minimum viable company within 24 hours | I-08, I-12, I-13, I-14, I-15, I-16 | 6 |
| O-6 | Run degraded operations while central systems are down | I-06, I-11, I-15 | 3 |
| O-7 | Keep the crisis committee's decisions and communication on record | I-02, I-03 | 2 |

Times are offsets from 06:00. Injects I-08, I-09, I-12, I-14 and I-15 are triggered by progress, not by the clock: they are delivered when the step before them finishes. Their time is the recovery time objective of version 1.0 of the plan, which counts from the declaration, not from 06:00; it keeps the list in order. I-16 follows the recorded time of the declaration. Injects I-07, I-10, I-11 and I-13 test what a dependency map can miss: a service account nobody listed, a key created the day before, a corrupted copy and a certificate the bank must recognise. I-06 looks like the easiest inject and asks about tomorrow on purpose: version 1.0 of the plan counts on about four hours of store trading without central systems, the recovery is expected to take far longer, and the plan does not say who can still sign in to a till when the shift changes. Players run the recovery steps themselves, and evaluators time each one against the sequence identity, PKI and secrets, platforms and data, then applications [4].

<a id="sec-evaluation"></a>

# Evaluation

Evaluators work from an exercise evaluation guide per objective, with the criterion in the objectives table and a timeline of observed actions. Each objective is rated **met**, **partly met** or **not met**. Times are recorded for each step of the recovery sequence, so the result can be compared with the first exercise and with the next. The evaluators also record every point where a player needed something that was not in the vault.

<a id="sec-logistics"></a>

# Logistics

Players work from the recovery room at head office and remotely through the out-of-band tenant; the clean room runs in the vault organization. Controllers use a separate channel in the tenant. Shifts of eight hours are planned for the recovery teams, with handovers at 14:00 and 22:00; the night shift stays until the exercise ends.

<a id="sec-safety_and_ground_rules"></a>

# Safety and Ground Rules

- Nothing in production is changed, read or used. The clean room has no network route to production; a request for production access is answered "not available".
- The stop word is **"real world"**. Any player or controller may use it; the exercise director pauses the exercise.
- A real incident takes precedence: security operations keeps a separate on-call team that does not play.
- Restored systems are not connected to the bank, suppliers or customers. Card payments use the payment provider's test environment, so the exercise cannot prove the live connections; the evaluators mark those services as partial. The bank's response in I-13 is played by a controller.
- Restored accounts, secrets and certificates keep the values they had in the copies, because version 1.0 of the plan has no step that replaces them. A real recovery would have to replace them. The evaluators list which ones and the retainer estimates the time, for the next version of the plan.
- Customer and payroll data in the copies stay inside the vault; evaluators record counts, not records.

<a id="sec-after_action_review"></a>

# After-Action Review

A hot wash runs at the end of the exercise with all players. The exercise director issues the after-action report within three weeks, with an improvement plan in which each finding has an owner and a date. The report goes to the risk committee with the measured recovery time, and the cyber recovery plan is updated from it. Findings are tracked with those of the other resilience exercises; of the first year's 34 findings, 29 were closed within the year [5].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 21.4: Minimum viable company*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch21-cyber-resilience-architecture.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 21.6: A cyber recovery vault for important business services*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch21-cyber-resilience-architecture.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 21.3: Ransomware-resilient design*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch21-cyber-resilience-architecture.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 21.2: Cyber recovery: immutable backups, vaults and clean rooms*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch21-cyber-resilience-architecture.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 21.5: Testing resilience*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch21-cyber-resilience-architecture.qmd

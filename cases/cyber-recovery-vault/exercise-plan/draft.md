---
title: "Exercise Plan: Recovering the Minimum Viable Company from the Vault"
subtitle: "Second full-scale exercise of the cyber recovery vault"
doc_type: "exercise-plan"
exercise_type: "full-scale"
scenario: "A destructive attack encrypts central systems in both regions and takes over production identity"
exercise_date: "2026-11-07"
version: "1.0.0"
status: "Approved"
owner: "Exercise director, infrastructure resilience"
language: "en"
date: "2026-10-09"
data:
  objectives: "data/objectives.csv"
  injects: "data/injects.csv"
document_control:
  version: "1.0.0"
  status: "Approved"
  owner: "Exercise director, infrastructure resilience"
  reviewers:
    - "Chief security architect"
    - "Security operations lead"
    - "Incident response retainer"
  approvers:
    - "Chief information security officer"
  history:
    - version: "1.0.0"
      date: "2026-10-09"
      author: "Exercise director, infrastructure resilience"
      changes: "Plan for the second full exercise, with the first exercise's findings as objectives"
---

# Overview {#sec-overview}

This full-scale exercise tests whether Quillmere can restore the central systems of its minimum viable company within the board's 24-hour objective, using only the assets in the cyber recovery vault [@vault-handbook-21-4] [@vault-handbook-21-6]. It starts at 06:00 on Saturday 7 November 2026. The board's clock starts at the declaration, which objective O-1 expects within the first hour, so the exercise ends 24 hours after the declaration and at 07:00 on Sunday at the latest. Restores run for real, inside the vault's clean room; production is not touched, and the business decisions are played by the people who would make them.

It is the vault's second full exercise. The first, in August, stopped for about nine hours at the data step because the order database copies were encrypted under a key that was never escrowed; the team continued only by simulating access to production keys [@vault-handbook-21-6]. Since then every customer-managed key protecting in-scope data is escrowed when it is created, and a daily check compares keys in use with keys in escrow. This exercise allows no simulated access to anything in production: a step that needs it fails.

<!-- standards -->

# Objectives and Capabilities {#sec-objectives_and_capabilities}

<!-- exercise-objectives -->

O-4 is the objective the first exercise failed. O-5 carries the board's objective; the others say whether it was met in a way that would also work on a real night.

# Scenario {#sec-scenario}

At 06:00, security operations finds servers encrypted in the primary region and the second region; replication has copied the encryption. The production identity provider rejects administrator sign-ins, and the attacker is presumed to hold the production cloud organization. Forensics will show activity starting nine days earlier, so the most recent copies cannot be assumed clean.

Players start with what they would have: the out-of-band tenant, the vault's custodians and their hardware keys, the runbooks in the vault, and the knowledge that stores sell offline. They do not start with the controllers' timeline, the recovery point or any production access. The scenario follows the ransomware attack chain the retailer mapped its controls against [@vault-handbook-21-3].

# Participants and Roles {#sec-participants_and_roles}

| Role | Who | During the exercise |
| :--- | :--- | :--- |
| Players | Crisis committee; recovery lead; identity, PKI, platform, data and applications teams; vault custodians; business owners | Make decisions and restore systems as on a real night |
| Exercise director | Infrastructure resilience lead | Starts and stops the exercise; owns the plan |
| Controllers | Two security architects and a store operations lead | Deliver injects; play the attacker, the bank and the forensic evidence |
| Evaluators | Internal audit and the operational risk team | Record times and judge objectives against their criteria; neither plays nor wrote the plan |
| Observers | Cyber insurer; chief risk officer | Watch; do not intervene |

: Participants {#tbl-participants}

The incident response retainer joins as a player for forensics, as its contract now requires.

# Schedule and Injects {#sec-schedule_and_injects}

<!-- msel -->

<!-- objective-coverage -->

Times are offsets from 06:00. Injects I-08, I-09, I-12, I-14 and I-15 are triggered by progress, not by the clock: they are delivered when the step before them finishes. Their time is the recovery time objective of version 1.0 of the plan, which counts from the declaration, not from 06:00; it keeps the list in order. I-16 follows the recorded time of the declaration. Injects I-07, I-10, I-11 and I-13 test what a dependency map can miss: a service account nobody listed, a key created the day before, a corrupted copy and a certificate the bank must recognise. I-06 looks like the easiest inject and asks about tomorrow on purpose: version 1.0 of the plan counts on about four hours of store trading without central systems, the recovery is expected to take far longer, and the plan does not say who can still sign in to a till when the shift changes. Players run the recovery steps themselves, and evaluators time each one against the sequence identity, PKI and secrets, platforms and data, then applications [@vault-handbook-21-2].

# Evaluation {#sec-evaluation}

Evaluators work from an exercise evaluation guide per objective, with the criterion in the objectives table and a timeline of observed actions. Each objective is rated **met**, **partly met** or **not met**. Times are recorded for each step of the recovery sequence, so the result can be compared with the first exercise and with the next. The evaluators also record every point where a player needed something that was not in the vault.

# Logistics {#sec-logistics}

Players work from the recovery room at head office and remotely through the out-of-band tenant; the clean room runs in the vault organization. Controllers use a separate channel in the tenant. Shifts of eight hours are planned for the recovery teams, with handovers at 14:00 and 22:00; the night shift stays until the exercise ends.

# Safety and Ground Rules {#sec-safety_and_ground_rules}

- Nothing in production is changed, read or used. The clean room has no network route to production; a request for production access is answered "not available".
- The stop word is **"real world"**. Any player or controller may use it; the exercise director pauses the exercise.
- A real incident takes precedence: security operations keeps a separate on-call team that does not play.
- Restored systems are not connected to the bank, suppliers or customers. Card payments use the payment provider's test environment, so the exercise cannot prove the live connections; the evaluators mark those services as partial. The bank's response in I-13 is played by a controller.
- Restored accounts, secrets and certificates keep the values they had in the copies, because version 1.0 of the plan has no step that replaces them. A real recovery would have to replace them. The evaluators list which ones and the retainer estimates the time, for the next version of the plan.
- Customer and payroll data in the copies stay inside the vault; evaluators record counts, not records.

# After-Action Review {#sec-after_action_review}

A hot wash runs at the end of the exercise with all players. The exercise director issues the after-action report within three weeks, with an improvement plan in which each finding has an owner and a date. The report goes to the risk committee with the measured recovery time, and the cyber recovery plan is updated from it. Findings are tracked with those of the other resilience exercises; of the first year's 34 findings, 29 were closed within the year [@vault-handbook-21-5].

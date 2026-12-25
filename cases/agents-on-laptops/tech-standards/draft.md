---
title: "Technology Standards: AI Agents on Laptops"
doc_type: "tech-standards"
subtitle: "Catalogue entries and settings baseline for agents that run on company laptops"
scope: "Managed laptops and every consent to company mail and files; handhelds and back-office PCs run no agent"
version: "1.0.0"
status: "Approved"
owner: "Technology council"
review_date: "2027-03-31"
language: "en"
date: "2026-12-04"
data:
  standards: "data/standards.yaml"
document_control:
  version: "1.0.0"
  status: "Approved"
  owner: "Technology council"
  reviewers:
    - "Security architecture"
    - "Endpoint team"
    - "Identity team"
    - "Engineering tools lead"
  approvers:
    - "Design authority"
  history:
    - version: "1.0.0"
      date: "2026-12-04"
      author: "Security architecture"
      changes: "First version, at the end of the pilot; the container workspace replaces the command sandbox as the enclosure"
---

# Purpose and Scope {#sec-purpose_scope}

These entries belong to the technology catalogue of Quillmere Retail Group. They say which agent software may run on a company laptop, in which enclosure and with which settings, as decided in ADR 0001. An agent is a program that reads files, runs commands or operates applications with the rights of the signed-in user [@desk-handbook-13-5].

Product names are examples of what such a catalogue holds, not recommendations. The names of settings were read in the makers' documentation in December 2026. They change with new releases, which is one reason why only tested releases are allowed.

<!-- standards -->

# Standards Lifecycle {#sec-lifecycle}

An entry is proposed, trial, active, deprecated or obsolete. For agents, two rules are added:

- **From trial to active** needs a passed red team in the enclosure in which the product will run, and the settings baseline shown on the running agent.
- **Back to trial** happens on its own when the maker changes the enclosure, the order of settings or the handling of extensions in a new release. The previous release stays in use until the test is repeated.

<!-- standards-summary -->

# Standards Catalogue {#sec-catalog}

<!-- standards-catalog -->

The desktop agent stays in trial although its enclosure passed both red-team rounds. What is missing is a rule for its results: in the pilot, a document with a hidden instruction changed the content of a summary, and the tester accepted it [@desk-assumptions].

## Settings baseline {#sec-baseline}

A requirement counts only if a user or a project file cannot loosen it. @tbl-baseline names the setting in two products, and @tbl-checks the way in which the endpoint team checks it on a laptop.

| Requirement | Claude Code | Codex CLI |
| :--- | :--- | :--- |
| Central settings rank first | Managed settings, delivered by device management | `requirements.toml`, delivered by device management or the administrator's console |
| Confirmations cannot be switched off as a whole | `disableBypassPermissionsMode` and `disableAutoMode` set to `"disable"`; `allowManagedPermissionRulesOnly` | `allowed_approval_policies` without `never`; `allowed_approvals_reviewers` with `user` only; `[rules]` with `prompt` or `forbidden` for listed commands |
| Company account only | `forceLoginMethod` set to `"claudeai"` and `forceLoginOrgUUID`, both delivered by device management | `forced_login_method` and `forced_chatgpt_workspace_id` |
| No run without restrictions | Container AGT-01; built-in sandbox as a second layer | Container AGT-01; `allowed_permission_profiles` without full access |
| Hooks from the company only | `allowManagedHooksOnly` | `allow_managed_hooks_only`, with the hooks of the company in the requirements |
| Approved tool servers only | `allowManagedMcpServersOnly` with `allowedMcpServers` | `mcp_servers` entries matched by name and identity |
| Approved sources of extensions only | `strictKnownMarketplaces` | `restrict_to_allowed_sources` under `marketplaces` |
| No memory between tasks | `autoMemoryEnabled` set to `false`; container discarded | Container discarded |
| Activity log | OpenTelemetry export, prompt text off | `otel` section with `log_user_prompt = false` |

: Settings baseline for command-line agents {#tbl-baseline}

| Requirement | How it is checked |
| :--- | :--- |
| Central settings rank first | Active source, read from the running agent |
| Confirmations cannot be switched off as a whole | Start with the bypass option must fail; a start in automatic mode must fall back to manual; an allow rule of the user must have no effect (Codex CLI: for the listed commands) |
| Company account only | Sign-in with a private test account must fail; so must a request with a private key, at the proxy |
| No run without restrictions | A marker file in the home folder of the laptop must be unreadable for a command, for the file reader and for a tool server; a file written outside the project must not appear on the laptop |
| Hooks from the company only | The hook of a test project must not run |
| Approved tool servers only | A test server outside the list must not start |
| Approved sources of extensions only | Installation from a public source must fail |
| No memory between tasks | A note planted in one task must be absent in the next |
| Activity log | Test event arrives within five minutes |

: How the endpoint team checks the baseline {#tbl-checks}

The names come from the makers' pages on settings and administration [@desk-cc-managed] [@desk-cc-settings] [@desk-codex-managed] [@desk-codex-config] [@desk-codex-hooks]. The second row is easy to get wrong: blocking the bypass option is not enough, because a separate automatic mode lets a classifier decide in place of the user [@desk-cc-modes]. In Codex CLI, central rules can only forbid a command or ask about it, so a user's own rule for any other command stays effective; the container limits what it can do. The third row has a gap too. Claude Code does not check at the start to which organization a saved developer credential belongs [@desk-cc-auth]. The image therefore contains none, and the proxy refuses credentials of other organizations. The checks matter more than the names. A minimum version is a good example: in Claude Code, `requiredMinimumVersion` is ignored when its value is invalid, so that a typing error does not stop a whole company [@desk-cc-managed]. That is a sensible choice for the maker and a gap for the retailer. The daily inventory therefore reads the version of the running agent.

For the desktop agent, the maker's page for administrators gives four facts that shaped the entry AGT-06 [@desk-cowork]:

- Owners can enable it for chosen groups on the enterprise plan, and can switch off its browser and its cloud sessions.
- Events such as tool calls, file access and approval decisions can be streamed to the company's monitoring, but the maker says that this stream does not replace an audit log for compliance.
- Its network rules do not apply to web search, web fetch, artifacts or tool servers. Web search and the browser are switched off, and connectors are allowed one by one. For artifacts and for the memory of a project, the page names no switch. Both are open points of the trial.
- The history of local sessions stays on the laptop, and administrators can read the last 30 days through an interface. That could reach what the agreement with the works council excludes. The key for the interface is therefore held by the data protection officer and used only for a named incident.

# Phase-Out and Replacement {#sec-transitions}

<!-- standards-transitions -->

## Not admitted {#sec-not-admitted}

| Software | Where it is blocked | Reason |
| :--- | :--- | :--- |
| Always-on personal agents, for example OpenClaw and Hermes Agent | Company laptops by application control; company accounts by consent rules and conditional access | They keep credentials for many services and take orders from messages. Their documentation describes a tool for one person or for a team whose members trust each other [@desk-openclaw-security] [@desk-hermes] |
| Any agent signed in with a private account | Proxy and sign-in rules | No contract terms on training and retention |
| Agents that control the whole desktop | Settings of the admitted products | They reach every open application and session |
| Agents on handhelds and back-office PCs | Application control | Shared devices and shared sessions |

: Software that is not admitted {#tbl-not-admitted}

A block on the laptop does not reach a private computer. For personal agents the second barrier, the consent, is therefore the more important one. A new consent setting does not end the consents that exist [@desk-entra-consent]; entry AGT-13 became obsolete on 12 October, but was only empty on 2 November, when the 40 remaining consents were revoked [@desk-assumptions].

# Exemptions {#sec-exemptions}

| Who | What | Limits | Until |
| :--- | :--- | :--- | :--- |
| Security research, 4 people | Personal agents on a separate test network | Dedicated company test computers without company accounts; test data only | 2027-03-31 |
| Engineering tools lead | New releases of admitted products before approval | One laptop outside the pilot, without access to production repositories | 2027-03-31 |

: Exemptions in force {#tbl-exemptions}

# Governance and Review {#sec-governance}

The engineering tools lead owns the command-line agents and the extension catalogue, the endpoint team the desktop agent and the inventory, the identity team the consents. A new product starts as a proposal with four answers: which enclosure it runs in, whether central settings outrank those of the user, what it logs, and how it is removed from every laptop in a day.

An agent that the inventory finds and the catalogue does not know is removed after two working days, unless the user has asked for an entry. Requests get an answer within ten working days, because a slow answer is what brought the private tools. The state of all entries is reviewed every quarter, and an expired review date is a finding.

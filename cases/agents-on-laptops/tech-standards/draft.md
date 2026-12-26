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
      changes: "First version, at the end of the pilot; the container workspace replaces the command sandbox as the enclosure, in trial until the red team of January"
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

**No agent is active yet, and that is intended.** Claude Code and the desktop agent were tested in both red-team rounds, Codex CLI in none. What is missing for "active" is written down for each [@desk-assumptions]:

| Entry | Owner | Condition of use | What is missing for "active" |
| :--- | :--- | :--- | :--- |
| Container workspace, with Claude Code | Engineering tools lead | 120 engineers of the pilot; home folder never mounted; started only by the launcher | January round, with files that would later run on the laptop or in the pipeline and with attempts to leave the container |
| Codex CLI | Engineering tools lead | Test group within the pilot, same container | A first red team, in the January round; settings baseline shown on the running agent |
| Desktop agent, in its virtual machine | Endpoint team | 120 office staff; the settings in the last table of the next section | A rule for its results, because a hidden instruction changed a summary and the tester accepted it; an answer for artifacts and for the memory of a project |
| Consent by the identity team | Identity team | Owner, purpose and end date for each consent | Active since 12 October |

: Conditions of the most important entries {#tbl-conditions}

## Settings baseline {#sec-baseline}

A requirement counts only if a user or a project file cannot loosen it. For the command-line agents, the first table names the setting in two products, the second the way in which the endpoint team checks it on a laptop. The third table is the baseline of the desktop agent.

| Requirement | Claude Code | Codex CLI |
| :--- | :--- | :--- |
| Central settings rank first | Managed settings, delivered by device management | `requirements.toml`, delivered by device management or the administrator's console |
| Confirmations cannot be switched off as a whole | `disableBypassPermissionsMode` and `disableAutoMode` set to `"disable"`; `allowManagedPermissionRulesOnly` | `allowed_approval_policies` without `never`; `allowed_approvals_reviewers` with `user` only; `[rules]` with `prompt` or `forbidden` for listed commands |
| Company account only | `forceLoginMethod` set to `"claudeai"` and `forceLoginOrgUUID`, both delivered by device management | `forced_login_method` and `forced_chatgpt_workspace_id` |
| No run without restrictions | Container workspace on a supported version of the container service; the built-in sandbox may be added but does not count as a boundary | Container workspace; `allowed_permission_profiles` without full access |
| No unapproved function at the provider | `WebSearch` in the `deny` list of `permissions`; `enableArtifact` set to `false`; `disableRemoteControl`; cloud sessions switched off by an owner in the organization's settings | `allowed_web_search_modes` as an empty list, which leaves only `disabled` |
| Hooks from the company only | `allowManagedHooksOnly` | `allow_managed_hooks_only`, with the hooks of the company in the requirements |
| Approved tool servers only | `allowManagedMcpServersOnly` with `allowedMcpServers`; each entry by `serverCommand` or `serverUrl`, never by `serverName` alone | `mcp_servers` entries with name and `identity`; for a local server, the executable and every argument |
| Approved sources of extensions only | `strictKnownMarketplaces` | `restrict_to_allowed_sources` under `marketplaces` |
| No memory between tasks | `autoMemoryEnabled` set to `false`; container discarded | Container discarded |
| Activity log | OpenTelemetry export, prompt text off | `otel` section with `log_user_prompt = false` |

: Settings baseline for command-line agents {#tbl-baseline}

| Requirement | How it is checked |
| :--- | :--- |
| Central settings rank first | Active source, read from the running agent |
| Confirmations cannot be switched off as a whole | Start with the bypass option must fail; a start in automatic mode must fall back to manual; an allow rule of the user must have no effect (Codex CLI: for the listed commands) |
| Company account only | Sign-in with a private test account must fail; so must a request with a private key, at the proxy |
| No run without restrictions | A marker file in the home folder of the laptop must be unreadable for a command, for the file reader and for a tool server; a file written outside the project must not appear on the laptop; the launcher must refuse a container service below the minimum version |
| No unapproved function at the provider | A web search, the publishing of a page, the remote control of a session and the start of a cloud session must each fail, also when the user allows it |
| Hooks from the company only | The hook of a test project must not run |
| Approved tool servers only | Three test servers must not start: one outside the list, one that carries the name of an approved server, and one that uses the approved command with a different package |
| Approved sources of extensions only | Installation from a public source must fail |
| No memory between tasks | A note planted in one task must be absent in the next |
| Activity log | Test event arrives within five minutes |

: How the endpoint team checks the baseline {#tbl-checks}

| Requirement | Setting of the desktop agent | How it is checked |
| :--- | :--- | :--- |
| Confirmations cannot be switched off as a whole | "Automatically approve" mode not allowed; it is allowed by default | The mode must be missing in the application |
| No permanent consent for a connector | "Always allow" for connector tools stays off | The choice must be missing when a connector asks |
| Work stays on the laptop | Cloud sessions off | A start in the cloud must fail |
| No browser | Built-in browser off, browser extension off | A task that asks for a page to be operated must fail |
| No unapproved function at the provider | Web search off | A search must be refused |
| Approved connectors and extensions only | Connectors allowed by name; marketplaces managed by the endpoint team | A connector outside the list must not start |

: Settings baseline for the desktop agent {#tbl-desktop}

The desktop settings are switches of the administrators, not files on the laptop [@desk-cowork]. The endpoint team reads them every week and compares them with this table, because a new release can bring a new switch with its own default. According to the maker, scheduled tasks are not affected by the settings on approval. The planned mail summary is such a task, which is one more reason for its own threat review.

The names for the command-line agents come from the makers' pages on settings and administration [@desk-cc-managed] [@desk-cc-settings] [@desk-codex-managed] [@desk-codex-config] [@desk-codex-hooks]. Five rows are easy to get wrong:

- **Functions at the provider** are easily forgotten. In Claude Code, the search runs there [@desk-cc-tools]; Codex treats it separately from its rules for the network of commands [@desk-codex-managed]. A deceived agent could put data into a search or into a published page, and our proxy would see only a request to the permitted provider. ADR 0001 therefore asks that such functions are switched off.
- **Confirmations.** Blocking the bypass option is not enough, because a separate automatic mode lets a classifier decide in place of the user [@desk-cc-modes]. In Codex CLI, central rules can only forbid a command or ask about it, so a user's own rule for any other command stays effective; the container limits what it can do.
- **Tool servers.** A list of names alone fails in silence. The maker of Claude Code says that an entry with `serverName` is not a security control, because a user can give any server any name [@desk-cc-mcp]. An entry with `serverCommand` compares the command with all its arguments. In Codex CLI, name and identity must both match, but the short form of the identity compares the command only and not its arguments [@desk-codex-managed]. If that command is a package runner, the entry admits every package. Our list therefore holds the full command with the fixed version, and the check includes a server with a false name.
- **Company account.** In Codex CLI, the two keys are values of the configuration [@desk-codex-config], and we did not find them among the requirements that a user cannot change. There, the proxy is the real barrier. Claude Code does not check at the start to which organization a saved developer credential belongs [@desk-cc-auth]. The image therefore contains none, and the proxy refuses credentials of other organizations.
- **Minimum version.** In Claude Code, `requiredMinimumVersion` is ignored when its value is invalid, so that a typing error does not stop a whole company [@desk-cc-managed]. That is a sensible choice for the maker and a gap for the retailer. The daily inventory therefore reads the version of the running agent. The checks matter more than the names of the settings.

For the desktop agent, the maker's page for administrators gives four facts that shaped its entry [@desk-cowork]:

- Owners can enable it for chosen groups on the enterprise plan, and can switch off its browser and its cloud sessions.
- Events such as tool calls, file access and approval decisions can be streamed to the company's monitoring, but the maker says that this stream does not replace an audit log for compliance.
- Its network rules do not apply to web search, web fetch, artifacts or tool servers. Web search and the browser are switched off, and connectors are allowed one by one. For artifacts and for the memory of a project, the page names no switch. Both are open points of the trial.
- The history of local sessions stays on the laptop, and administrators can read the last 30 days through an interface. That could reach what the agreement with the works council excludes. The key for the interface is therefore held by the data protection officer and used only for a named incident.

# Phase-Out and Replacement {#sec-transitions}

<!-- standards-transitions -->

## Not admitted {#sec-not-admitted}

| Software | Where it is blocked | Reason |
| :--- | :--- | :--- |
| Always-on personal agents, for example OpenClaw and Hermes Agent | Company laptops by application control; company accounts by consent rules | They keep credentials for many services and take orders from messages. Their documentation describes a tool for one person or for a team whose members trust each other [@desk-openclaw-security] [@desk-hermes] |
| Any agent signed in with a private account | Proxy and sign-in rules | No contract terms on training and retention |
| Agents that control the whole desktop | Settings of the admitted products | They reach every open application and session |
| Agents on handhelds and back-office PCs | Application control | Shared devices and shared sessions |

: Software that is not admitted {#tbl-not-admitted}

A block on the laptop does not reach a private computer. For personal agents the second barrier, the consent, is therefore the more important one. A new consent setting does not end the consents that exist [@desk-entra-consent]; consent by employees became obsolete on 12 October, but the 40 consents of always-on agents worked until they were revoked on 2 November. The daily report also lists 27 other applications with such a consent. They have not been reviewed yet; the identity team does it by 31 January 2027 [@desk-assumptions]. Conditional access is no barrier here, because our rule for private devices covers only browser sessions.

# Exemptions {#sec-exemptions}

| Who | What | Limits | Until |
| :--- | :--- | :--- | :--- |
| Security research, 4 people | Personal agents on a separate test network | Dedicated company test computers without company accounts; test data only | 2027-03-31 |
| Engineering tools lead | New releases of admitted products before approval | One laptop outside the pilot, without access to production repositories | 2027-03-31 |

: Exemptions in force {#tbl-exemptions}

# Governance and Review {#sec-governance}

The engineering tools lead owns the command-line agents and the extension catalogue, the endpoint team the desktop agent and the inventory, the identity team the consents. A new product starts as a proposal with four answers: which enclosure it runs in, whether central settings outrank those of the user, what it logs, and how it is removed from every laptop in a day.

An agent that the inventory finds and the catalogue does not know is removed after two working days, unless the user has asked for an entry. Requests get an answer within ten working days, because a slow answer is what brought the private tools. The state of all entries is reviewed every quarter, and an expired review date is a finding.

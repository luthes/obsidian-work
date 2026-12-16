# Orchestrator as Service (OaS) Initiative Design Doc (IDD) v2 (draft)

> Generated from the v8 → v2 redline (2026-11-23). Unchanged v8 text is marked `[keep v8 text]` where it was elided. Open decisions are marked **DECIDE**.

## Header

| Status | DRAFT v2: redline of v8 (2026-09-28) against code at 2026-11-23 |

| Product Manager / TPM | TBD / Yana Berkovich (TPM) |

| Reviewers | Steven Luther (tech lead), Matt Olsen (STL), Jing (Synapse / NRAI-CS), MCP Platform owner, Security (STAR NR-630128) |

| Source of truth | This doc for intent. `oas-blueprints/schema/*.json` for the agent schema, and the code (oas-executor-service, oas-api-service) for behaviour. |

## Problem

Today, every team at New Relic that wants to build an AI agent builds their own runtime infrastructure. …  *[keep v8 text]*

Orchestrator as Service (OaS) solves this by giving teams a shared, managed runtime. A team describes their agent in a YAML file, commits it to a git repository, and the platform takes care of compiling, storing, and running it. Teams write no Python for the common cases. The platform handles observability and scale.

commits it to **its own repository** (any GHE repo registered in Grand Central)

## Solution: tools and MCP (¶2)

Tools are MCP servers **owned by the teams that run them**. An agent can call any MCP server that meets the platform's endpoint rule, with **no change to OaS**: no catalog entry, tool list or signature from the OaS team. Each MCP server authorizes every call itself; OaS only forwards the caller's credentials. OaS doesn't decide which tools a server has or which of them write. The server declares that (MCP tool annotations `readOnlyHint` / `destructiveHint`), and the agent author decides which tools need human approval.

The platform sets two rules and nothing more:
1. **Endpoint rule:** https only, on a host under an allowed New Relic domain (`OAS_MCP_ENDPOINT_DOMAINS`, today `.nr-ops.net` / `.newrelic.com`) and fronted by Gate.
2. **Credential rule:** the caller's New Relic credential is forwarded **only** to Gate-fronted New Relic hosts. Any other server (Slack, GitHub, Atlassian, …) gets its own credential through Connection Manager / OAuth. A New Relic credential is never forwarded to an external host.

OaS (and later the MCP Platform) may maintain a small set of **common servers**: NR MCP Server, Slack, Jira/Confluence. Those are referenced by name. Tool access can still be narrowed per org or account through the profile.

> **DECIDE:** Do we keep build-time validation of tool names? Without a registered inventory, either (a) check the names at run time and fail the run clearly, or (b) list tools at build time with a service identity. Proposal: (a).

> **DECIDE:** Who owns the common servers: OaS, or the MCP Platform/Gateway (offshore, coming)? Proposal: MCP Platform when it exists, with OaS as the interim owner.

## Solution: runtime (¶3)

The platform is built on LangGraph with DeepAgents as the default authoring surface. Every agent runs on the same execution engine regardless of which team built it.

(Decision recorded in DACI 6020694116, which is still marked "Outcome: pending" and should be closed with this outcome.)

## Solution: telemetry and audit (¶4)

The platform routes monitoring telemetry to the NR account configured by the agent developer team …  *[keep v8 text]*

Each team gets a `run.finished` record per request in its own account, from the blueprint's `telemetry:` block (CDD 6047695031, `runtime/team_telemetry.py`). For agents exposed to customers, the platform **will** emit `NrAudit` events at onboarding, identity provisioning, governance change, limit breach and deactivation (see NrAudit; **not built yet**).

## Architecture: OaS-terraform-provider → Publish pipeline

#### Publish pipeline (Grand Central build → oas-api-service)
A team keeps its agents in **its own repo**, created from `oas-agent-template` today (`agents/<team>/<agent>/agent.yaml`, plus `prompts/`, `skills/`, `examples/`). The repo needs no secret and no OaS token.

- **Pull request:** the repo's Grand Central build runs `bin/oas ci publish --check`. All checks run server-side in oas-api-service (schema, gates, ownership, sizes) and report back as a check. Nothing is written.
- **Merge to the default branch:** the build calls `POST /api/v1/internal/builds/publish`. oas-api-service:
  1. verifies the build with Grand Central and reads the owning team from the project catalog;
  2. fetches the files at that commit through the OaS GitHub App;
  3. compiles, checks gates and ownership;
  4. publishes `AiAgentSpec` / `AiAgentSkill` through Blob Store;
  5. releases (staging) and syncs to Ask AI.
- **Team metadata comes from Grand Central**, not from the agent file: team = `identity.owning_team`; help channel = `slack_channel` (an agent may override it with `support:`); agent id = `<team>/<folder>`.

**Future (nice-to-have): a native Grand Central resource.** `grandcentral/agents/<agent>/agent.yaml` in *any* repo, parsed by Grand Central the way `grandcentral/ingressdomains.yml` is. It wouldn't need an agents repo or `oas.yaml`, and would extend GC's existing `deploy_mechanism: agent` and AI Hub sync. It needs the Tools team (@tools/tools-core).

> **DECIDE:** Is a repo with two Grand Central projects supported? Today publish never sends `project_id`, so it returns 409 (gap G8).

## Architecture: OaS-streamlite

#### OaS sandbox and previews
`ai-platform/oas-sandbox` (Streamlit) runs an agent change against real input before merge. The executor also serves **PR previews**: a run with `?preview` executes the PR's compiled agent without touching the released one (`runtime/pr_overlay.py`). As before, the developer supplies their own API key.

## Architecture: OaS-api-service

The control plane. It:
- **Publishes agents:** compile, PR checks, build publish, release, Ask AI sync.
- **Signs the registry of common MCP servers.**
- **Exposes the NGEP validation hooks:** `/validate/ai-agent-spec|ai-agent-skill|ai-agent-mcp-server`.
- **Serves onboarding GraphQL:** `aiAgentCatalog`, `aiAgentNameAvailability`, `aiAgentOnboard`, `aiAgentProfileUpdate`, `aiAgentIdentityProvision`, `aiAgentOffboard`.
- **Mints per-team telemetry keys.**

When a customer org opts in to an NR-published agent, this service checks the org's eligibility, provisions the acting identity where the agent needs one, and creates an **`AiAgentProfile`** in the customer's org. **The profile's existence is the entitlement**; there is no separate `NrAiAgent` (CDD 6212911263).

> **DECIDE:** Who requests the `AiAgentProfile` type registration from NGEP, and by when? Onboarding and per-org governance are blocked on it.

## Architecture: OaS-executor-service

The service that runs agents. **The target is a stateless executor:** all durable state lives in Postgres (later Valkey for short-lived coordination), so any pod can serve any request, and the pod holds only caches of immutable, version-keyed artifacts. Status is in *Runtime state and scale* below.

When an approval gate fires, the run is checkpointed to **Postgres** (LangGraph `AsyncPostgresSaver`, AES-sealed with `CHECKPOINT_AES_KEY`), the pause goes into the approval ledger, a paused event is emitted, and the stream closes. Execution resumes when Synapse forwards the approver's answer. Any replica can take it: a per-thread advisory lock makes sure each pause gets exactly one answer. **A resume runs on the version that paused.** Today an answer that arrives after a re-release is refused with `run.version_changed`; the target is to resume on the paused version itself.

**Tool calls carry the caller's identity.** For a human-invoked run, the executor forwards the caller's Gate login context / API key to the MCP server, which authorizes the call. For an unattended run, it uses the agent's System Identity (CDD 6090523236). `access.principals` (HUMAN / SYSTEM_IDENTITY) is enforced on every run.

## NEW: Runtime state and scale

#### Runtime state and scale
| State | Where (target) | Status 2026-11-23 |
|---|---|---|
| Checkpoints | Postgres | ✅ staging (#115, #126) |
| Approval ledger | Postgres store | ✅ staging (#124) |
| Conversation working context | Postgres store, sealed | ✅ staging (#123) |
| Released version per thread | Pinned at pause | ⚠️ refuse-on-change (#122); pin needs #109 |
| A2A conversation handles | Valkey with TTL, org-bound | ❌ in process (`registry/a2a.py:136`) |
| Preview pins | Postgres, with the paused run | ❌ in process (`runtime/flagged_previews.py:164`) |
| MCP tool-list cache | Per pod, bounded LRU | ❌ unbounded (`registry/mcp.py:175`) |
| Cancel, run leases, rate limits | Valkey | ❌ not built |

**Retention:** checkpoints and working context hold user content. A scheduled prune job (`adelete_thread`, skipping threads with pending approvals) plus a store TTL keep them for **N days** (to be decided). LangGraph's Postgres saver never expires anything on its own.

**Scale:** one uvicorn worker per pod; min 3 / max 16 pods; autoscale at 70% CPU; 2 CPU / 4 GB; spread across AZs; a PDB allowing one pod down; drain within the 600 s ingress timeout. PgBouncer / RDS Proxy at 8+ pods.

**Exit test before production:** a resume works on a different pod; an approval survives a deploy; another org's `thread_id` returns 403.

> **DECIDE:** Retention period N? Proposal: 30 days, and immediately on offboard.

> **DECIDE:** Executor #124 says "staging runs 4 executor pods", but grandcentral.yml says `instances: 1`. Which is true?

## Architecture: cells

| OaS-api-service | GP |  | OaS-executor-service | GP |

| OaS Postgres (Aurora) | per region: `stg-unusual-mixture`, `us-snowy-bed`, `eu-frank-smoke`, `jp-sacred-relics` (`ai-platform/oas-dbs`, `ai-platform-dbs`) |

Today both services have **staging only**; no production environment exists.

## Object: AiAgentSpec

| owner | String! | Owning team, **inferred from Grand Central** (`identity.owning_team` of the source repo). |
| supportChannel | String | Help channel. Defaults to the Grand Central `slack_channel`; an agent can override it with `support:`. |
| repository | String! @final | Source repo (`org/name`) |

| monitoringAccountId | Long | **Optional.** From the blueprint `telemetry:` block; omitted, telemetry goes to the platform account. |

| entitlement | AiAgentEntitlementMode! | `PLATFORM` (Synapse global entitlement checks; default) or `AGENT_OWNED` (the owning team's service enforces; Synapse skips global checks). See *Entitlements*. |

## Object: AiAgentSkill

| displayName | String! | Human-readable skill name. |
| version | String! @final | Skill version. Immutable. |
| description | String! | The trigger condition the skill selector scores (max 1,024 chars). |

## Object: AiAgentProfile

**AiAgentProfile is the entitlement record.** It exists in a customer org if, and only if, that org may run the agent. **Status: blocked**, because the type isn't registered in NGEP yet, and the executor doesn't merge profiles yet.

| mcpToolsAdd | [AiAgentMcpToolConfig!] | Add an MCP server not in the base agent: a common server by name, or any URL that meets the endpoint rule. |

| governance | AiAgentGovernance {maxTokens, maxSeconds, dailyRunLimit} | Usage limits for this org. |

(Governance per org is **not built**. Today only per-run limits from the blueprint apply: `access.budget.max_tokens|max_seconds`. Customer Zero needs org token limits.)

## Object: NrAiAgent

*(Removed. Folded into AiAgentProfile per CDD 6212911263.)*

## Object: AiAgentMcpServer

AiAgentMcpServer is the registry of **common, platform-maintained MCP servers** (NR MCP Server, Slack, Jira/Confluence, …), so agents can name them instead of a URL and the platform can attach the right credential. **It's optional for every other server.** Entries are signed by oas-api-service; the executor verifies the signature before use.

| toolInventory | [AiAgentMcpTool!] | **Discovered** from the server (`tools/list`), not hand-copied. |

mutating: Boolean! # From the server's tool annotations (destructiveHint / readOnlyHint). The server owner may override it; OaS doesn't set it.

| auth | <<Connection Manager reference>> | Authentication configuration. Raw credentials never stored. |

(`auth` is required for any server that is not a Gate-fronted New Relic host. Not built yet: today every server receives the caller's forwarded credential.)

## APIs

| mutation: aiAgentOnboard | … |  | Query: aiAgentCatalog | … |  *[keep v8 text]*

| mutation: aiAgentProfileUpdate / aiAgentIdentityProvision / aiAgentOffboard, query: aiAgentNameAvailability | Built in oas-api-service GraphQL; served once the profile store is available. |

| *(Resolve API removed.)* Synapse resolves the agent itself through NGEP `entitySearch`: NR_AI_AGENT → AI_AGENT (tag `oas.agentSpec`) → the released `AI_AGENT_SPEC` (status PUBLISHED, `releasedVersionId`). See nrai-synapse #230. |

| POST /api/v1/run/{agentID} | Runs an agent. … Streams AG-UI events back to the caller. INTERNAL |  *[keep v8 text]*

| POST /api/v1/run/{agentID}/resume | Answers a paused run's approval gate (any replica). INTERNAL |

> **DECIDE:** Do we need FCM/FGA checks on the OaS side at all, or is Synapse's lookup plus the entitlement mode enough?

## NRDB

| Platform account | `AgentRuntimeLatency` | Per-request latency and phase timings (`runtime/timings.py:210`) |
| Team account (opt-in) | `run.finished` log | One per request: latency, phases, token totals, agent/version (`runtime/team_telemetry.py`) |

> **DECIDE:** Is a per-tool-call audit trail (the old `AiAgentRun`) a security or compliance requirement for customer-facing agents? If yes, keep it as planned work; if no, drop it.

## NrAudit

| Status | ONBOARD, SI_CONFIGURED, DEACTIVATED: action names defined, no event is emitted yet. GOVERNANCE_CONFIGURED, LIMIT_BREACHED: not started. |

## Limits

| Max file size in an agent folder | 1 MB; 10 MB total per team folder (`builds/layout.py:20–21`) |

| Skill description field (trigger condition) | 1,024 characters |

| Max skills injected per request | `max_active`, default 3, max 10 |

| Max tokens per run | `access.budget.max_tokens` / `limits.max_tokens`; **no default in the schema** |

| Recursion limit | Derived from `limits.max_iterations` (agents) or the pipeline's size (pipelines); not a fixed 40 |

## Agent Builder vs OaS (table)

| Write path | NGEP entity storage | Team repo → Grand Central build → oas-api-service publish |

| MCP tools | MCP servers as NGEP entities | Any allowed MCP endpoint; registry only for common servers |

| Durable execution | None today; Temporal worker planned | Postgres checkpoints, approval ledger and working context (staging, 2026-11-23); multi-pod in progress |

| Deployment | Agent Builder + agent registration | 2 services + Postgres per region + OaS GitHub App + Synapse routing (#230) + NerdGraph stitching (#7550) |

## Scenarios: developer creates an agent

1. Create your team's agents repo from `oas-agent-template` (`bin/oas setup`), or use an existing one. (Future: add `grandcentral/agents/<agent>/` to any repo.)
2. Add `agents/<team>/<agent>/agent.yaml`, plus `prompts/`, `skills/` and `examples/` as needed. Team, owner and help channel come from Grand Central.
3. Try it in `oas-sandbox`, or as a PR preview.
4. Open a PR. The "OaS agents" check runs every rule server-side and reports named errors. Get review and merge.
5. On merge, the Grand Central build publishes and releases the agent in staging and syncs it to Ask AI.
6. Only for unattended (alert-driven) agents: provision a System Identity. Human-invoked agents act as the caller.

## Scenarios: user runs an agent

- Synapse checks entitlements according to the agent's **entitlement mode**: `PLATFORM` runs the global checks; `AGENT_OWNED` skips them, and the owning team's MCP server or service enforces access.
- Synapse resolves the released agent spec through NGEP (#230) and calls the executor with the caller's login context (#246).

- The executor loads the released, compiled agent (cached per version) and, once built, the org's profile overlay.

## NEW: Entitlements

#### Entitlements
By default, every run through Synapse gets the global AI entitlement and capability checks. Some agents (for example the Monetization onboarding agent, Customer Zero) must run for users without AI entitlements. For those, the spec declares `entitlement: AGENT_OWNED`: Synapse skips the global checks for that agent only, and the owning team's service enforces who may use it. FedRAMP orgs are always blocked. Needs: a Synapse change (owner: NRAI-CS / Jing), legal / AI-terms sign-off for free users, and an audit event per bypass.

> **DECIDE:** Owner and date for the Synapse change? Has legal been asked about free users?

## NEW: Security considerations

#### Security considerations
- **Credential forwarding:** a New Relic credential goes only to Gate-fronted New Relic hosts. Every other host uses Connection Manager. This prevents credential exfiltration through a URL an agent author controls.
- **SSRF:** the endpoint rule keeps agents from reaching arbitrary hosts inside the mesh.
- **A2A:** `a2a_tools` require `allowed_orgs`; a handle is bound to its org.
- **Thread ownership:** another org's `thread_id` returns 403 (to build).
- **Publish trust:** builds are verified with Grand Central; files are fetched by the OaS GitHub App at the commit, never taken from the caller.
- **Data at rest:** checkpoints and working context are AES-sealed; retention as above.
- **Review:** STAR (NR-630128) before production.

## Customer Zero

**Customer Zero: Monetization & Adoption (Steve Schwartz), AI onboarding agent.** The first agent is `mind/install_helper` (in `ai-platform/oas-all-agents`, moving to `monetization-adoption/oas-agents-monetization-adoption`). It uses Monetization's own MCP server (8 tools), with human approval on `create_users`.

Needs, in order:
1. durable sessions (done in staging);
2. their own MCP server (done in staging);
3. HITL for writes (done);
4. **no entitlement checks / free users** (Entitlements);
5. per-org enablement and a per-user off switch;
6. **org token limits**;
7. EU/JP region rules;
8. a production date.

**Gate:** by 2026-12-18, staging shows multi-pod plus durable pauses, the entitlement decision is made, and a production date is committed. Otherwise Monetization continues on its own loop until limited preview.

Second customer: SRE / Autopilot (NR-618255, backlog).

## Teams

| MIND / OaS (Matt Olsen) | NR-618237 (epic) |
| NRAI-CS / Synapse (Jing) | Routing #230, entitlement mode: tickets TBD |
| NerdGraph (stitching) | after/nerd-graph #7550 |
| Monetization & Adoption | NR-652138 (MonA spike) |
| MCP Platform / Gateway (offshore) | Common servers, Connection Manager: TBD |
| Tools / Grand Central (@tools/tools-core) | Future native agents resource: TBD |
| NGEP | AiAgentProfile type registration: TBD |
| Security | STAR NR-630128 |

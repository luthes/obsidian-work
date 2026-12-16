# OaS IDD v2 redline

Source: Confluence 6159958120 (v8, 2026-09-28). Code compared at 2026-11-23. `-` remove, `+` add; WHY = evidence; DECIDE = your call.

## 1. Header

```diff
- | Status | DRAFT |
+ | Status | DRAFT v2: redline of v8 (2026-09-28) against code at 2026-11-23 |
- | Product Manager | |
+ | Product Manager / TPM | TBD / Yana Berkovich (TPM) |
- | Reviewers | Relevant eng leader, Relevant prod leader, Relevant architects |
+ | Reviewers | Steven Luther (tech lead), Matt Olsen (STL), Jing (Synapse / NRAI-CS), MCP Platform owner, Security (STAR NR-630128) |
+ | Source of truth | This doc for intent. `oas-blueprints/schema/*.json` for the agent schema, and the code (oas-executor-service, oas-api-service) for behaviour. |
```

> **WHY:** Two months of building happened with no PM or reviewers named. The schema and code have moved past the doc, so say which wins.

## 2. Problem

```diff
  Today, every team at New Relic that wants to build an AI agent builds their own runtime infrastructure. …
  Orchestrator as Service (OaS) solves this by giving teams a shared, managed runtime. A team describes their agent in a YAML file, commits it to a git repository, and the platform takes care of compiling, storing, and running it. Teams write no Python for the common cases. The platform handles observability and scale.
- commits it to a git repository
+ commits it to **its own repository** (any GHE repo registered in Grand Central)
```

> **WHY:** Agents no longer live in one central `ai-agents` repo. Team repos exist today: `ai-platform/oas-all-agents` and `monetization-adoption/oas-agents-monetization-adoption`, both created from `ai-platform/oas-agent-template`.

## 3. Solution: tools and MCP (¶2)

```diff
- Tools, the external systems an agent can call, are registered centrally as platform entities. A team registers an MCP server once, declaring its endpoint, its tool inventory, and which tools mutate production state. Agents then reference servers by name, not by URL. The platform ensures agents can only reach servers that have been reviewed and registered. Tool access can be customised per org or account without changing the base agent. An org-wide profile can add tools that apply across all accounts.
+ Tools are MCP servers **owned by the teams that run them**. An agent can call any MCP server that meets the platform's endpoint rule, with **no change to OaS**: no catalog entry, tool list or signature from the OaS team. Each MCP server authorizes every call itself; OaS only forwards the caller's credentials. OaS doesn't decide which tools a server has or which of them write. The server declares that (MCP tool annotations `readOnlyHint` / `destructiveHint`), and the agent author decides which tools need human approval.
+ 
+ The platform sets two rules and nothing more:
+ 1. **Endpoint rule:** https only, on a host under an allowed New Relic domain (`OAS_MCP_ENDPOINT_DOMAINS`, today `.nr-ops.net` / `.newrelic.com`) and fronted by Gate.
+ 2. **Credential rule:** the caller's New Relic credential is forwarded **only** to Gate-fronted New Relic hosts. Any other server (Slack, GitHub, Atlassian, …) gets its own credential through Connection Manager / OAuth. A New Relic credential is never forwarded to an external host.
+ 
+ OaS (and later the MCP Platform) may maintain a small set of **common servers**: NR MCP Server, Slack, Jira/Confluence. Those are referenced by name. Tool access can still be narrowed per org or account through the profile.
```

> **WHY:** The v8 model makes OaS the gatekeeper for every server: a catalog PR in oas-blueprints with a copied tool list and OaS-chosen `mutating_tools`, then registration and signing (oas-blueprints #141, oas-api-service #44/#45). That puts OaS in the change path of every team's MCP server. The executor already forwards the caller's credentials and never its own (`runtime/headers.py:110–118`, `registry/mcp.py`), and servers already check their callers (MonA `create_users`, 2026-11-20).

> **DECIDE:** Do we keep build-time validation of tool names? Without a registered inventory, either (a) check the names at run time and fail the run clearly, or (b) list tools at build time with a service identity. Proposal: (a).

> **DECIDE:** Who owns the common servers: OaS, or the MCP Platform/Gateway (offshore, coming)? Proposal: MCP Platform when it exists, with OaS as the interim owner.

## 4. Solution: runtime (¶3)

```diff
  The platform is built on LangGraph with DeepAgents as the default authoring surface. Every agent runs on the same execution engine regardless of which team built it.
+ (Decision recorded in DACI 6020694116, which is still marked "Outcome: pending" and should be closed with this outcome.)
```

> **WHY:** Everything shipped on this choice, yet the DACI was never closed.

## 5. Solution: telemetry and audit (¶4)

```diff
  The platform routes monitoring telemetry to the NR account configured by the agent developer team …
- For agents exposed to customers, the platform emits `NrAudit` events covering four points in the lifecycle: …
+ Each team gets a `run.finished` record per request in its own account, from the blueprint's `telemetry:` block (CDD 6047695031, `runtime/team_telemetry.py`). For agents exposed to customers, the platform **will** emit `NrAudit` events at onboarding, identity provisioning, governance change, limit breach and deactivation (see NrAudit; **not built yet**).
```

> **WHY:** Per-team telemetry is built. NrAudit has constants and an `AuditSink` interface, but no implementation emits anything (`onboarding/lifecycle.py:36–38`, `onboarding/ports.py:93`).

## 6. Architecture: OaS-terraform-provider → Publish pipeline

```diff
- #### OaS-terraform-provider
- A custom Terraform provider that manages the lifecycle of agent definitions, skill packages, and customisation profiles. Agent developers in the ai-agents repo write agent definitions and skills as YAML. The CI pipeline runs terraform apply on merge to master, which calls either the Blob Store API or NGEP mutation depending on the file type. …
+ #### Publish pipeline (Grand Central build → oas-api-service)
+ A team keeps its agents in **its own repo**, created from `oas-agent-template` today (`agents/<team>/<agent>/agent.yaml`, plus `prompts/`, `skills/`, `examples/`). The repo needs no secret and no OaS token.
+ 
+ - **Pull request:** the repo's Grand Central build runs `bin/oas ci publish --check`. All checks run server-side in oas-api-service (schema, gates, ownership, sizes) and report back as a check. Nothing is written.
+ - **Merge to the default branch:** the build calls `POST /api/v1/internal/builds/publish`. oas-api-service:
+   1. verifies the build with Grand Central and reads the owning team from the project catalog;
+   2. fetches the files at that commit through the OaS GitHub App;
+   3. compiles, checks gates and ownership;
+   4. publishes `AiAgentSpec` / `AiAgentSkill` through Blob Store;
+   5. releases (staging) and syncs to Ask AI.
+ - **Team metadata comes from Grand Central**, not from the agent file: team = `identity.owning_team`; help channel = `slack_channel` (an agent may override it with `support:`); agent id = `<team>/<folder>`.
+ 
+ **Future (nice-to-have): a native Grand Central resource.** `grandcentral/agents/<agent>/agent.yaml` in *any* repo, parsed by Grand Central the way `grandcentral/ingressdomains.yml` is. It wouldn't need an agents repo or `oas.yaml`, and would extend GC's existing `deploy_mechanism: agent` and AI Hub sync. It needs the Tools team (@tools/tools-core).
```

> **WHY:** No Terraform provider exists. The Oct spike (`ai-platform/oas-terraform-spike`, FINDINGS.md) showed the Terraform runner works, but a **PR plan can read all `terraform/ai-platform/` Vault secrets**. The build-publish route is oas-api-service #47–#52 and oas-agent-template #1–#14, merged 2026-11-19 to 11-23.

> **DECIDE:** Is a repo with two Grand Central projects supported? Today publish never sends `project_id`, so it returns 409 (gap G8).

## 7. Architecture: OaS-streamlite

```diff
- #### OaS-streamlite
- An standalone web application …
+ #### OaS sandbox and previews
+ `ai-platform/oas-sandbox` (Streamlit) runs an agent change against real input before merge. The executor also serves **PR previews**: a run with `?preview` executes the PR's compiled agent without touching the released one (`runtime/pr_overlay.py`). As before, the developer supplies their own API key.
```

> **WHY:** Renamed and extended in code.

## 8. Architecture: OaS-api-service

```diff
- A service which is responsible for, initial agent onboarding, agent configuration, managing the required api key/system identity etc and additionally exposes a validation api …
+ The control plane. It:
+ - **Publishes agents:** compile, PR checks, build publish, release, Ask AI sync.
+ - **Signs the registry of common MCP servers.**
+ - **Exposes the NGEP validation hooks:** `/validate/ai-agent-spec|ai-agent-skill|ai-agent-mcp-server`.
+ - **Serves onboarding GraphQL:** `aiAgentCatalog`, `aiAgentNameAvailability`, `aiAgentOnboard`, `aiAgentProfileUpdate`, `aiAgentIdentityProvision`, `aiAgentOffboard`.
+ - **Mints per-team telemetry keys.**
- When a customer org is opting to use an agent (NR published), this service validates the entitlement, confirms the account is active, provisions the acting identity. For each NR-published agent the customer is entitled to use, it creates a record (`NrAiAgent`) in the customer's org that links to the source agent entity id.
+ When a customer org opts in to an NR-published agent, this service checks the org's eligibility, provisions the acting identity where the agent needs one, and creates an **`AiAgentProfile`** in the customer's org. **The profile's existence is the entitlement**; there is no separate `NrAiAgent` (CDD 6212911263).
```

> **WHY:** `onboarding/models.py:68`: "Its existence IS the entitlement… per the CDD's collapse of NrAiAgent into this type." The NGEP-backed profile store **can't run until `AiAgentProfile` is a registered NGEP entity type** (`api/app.py:101`).

> **DECIDE:** Who requests the `AiAgentProfile` type registration from NGEP, and by when? Onboarding and per-org governance are blocked on it.

## 9. Architecture: OaS-executor-service

```diff
- The service that runs agents. It is stateless.
+ The service that runs agents. **The target is a stateless executor:** all durable state lives in Postgres (later Valkey for short-lived coordination), so any pod can serve any request, and the pod holds only caches of immutable, version-keyed artifacts. Status is in *Runtime state and scale* below.
- When an approval gate fires, checkpoints state to History, emits a paused event, and closes the stream. Execution resumes when Synapse forwards a resume request from the approver.
+ When an approval gate fires, the run is checkpointed to **Postgres** (LangGraph `AsyncPostgresSaver`, AES-sealed with `CHECKPOINT_AES_KEY`), the pause goes into the approval ledger, a paused event is emitted, and the stream closes. Execution resumes when Synapse forwards the approver's answer. Any replica can take it: a per-thread advisory lock makes sure each pause gets exactly one answer. **A resume runs on the version that paused.** Today an answer that arrives after a re-release is refused with `run.version_changed`; the target is to resume on the paused version itself.
+ **Tool calls carry the caller's identity.** For a human-invoked run, the executor forwards the caller's Gate login context / API key to the MCP server, which authorizes the call. For an unattended run, it uses the agent's System Identity (CDD 6090523236). `access.principals` (HUMAN / SYSTEM_IDENTITY) is enforced on every run.
```

> **WHY:** Postgres went live in staging on 2026-11-23: executor #126 (config), #124 (cross-replica lock and migration lock), #123 (`WORKING_CONTEXT_BACKEND=store`), #122 (refuse on version change), #125 (principals). The same day, 9d785bb moved it to `ai-platform-dbs (oas-postgres)`. True version pinning waits on #109, because blob-api ignores `?version=` for AiAgentSpec.

## 10. NEW: Runtime state and scale

```diff
+ #### Runtime state and scale
+ | State | Where (target) | Status 2026-11-23 |
+ |---|---|---|
+ | Checkpoints | Postgres | ✅ staging (#115, #126) |
+ | Approval ledger | Postgres store | ✅ staging (#124) |
+ | Conversation working context | Postgres store, sealed | ✅ staging (#123) |
+ | Released version per thread | Pinned at pause | ⚠️ refuse-on-change (#122); pin needs #109 |
+ | A2A conversation handles | Valkey with TTL, org-bound | ❌ in process (`registry/a2a.py:136`) |
+ | Preview pins | Postgres, with the paused run | ❌ in process (`runtime/flagged_previews.py:164`) |
+ | MCP tool-list cache | Per pod, bounded LRU | ❌ unbounded (`registry/mcp.py:175`) |
+ | Cancel, run leases, rate limits | Valkey | ❌ not built |
+ 
+ **Retention:** checkpoints and working context hold user content. A scheduled prune job (`adelete_thread`, skipping threads with pending approvals) plus a store TTL keep them for **N days** (to be decided). LangGraph's Postgres saver never expires anything on its own.
+ 
+ **Scale:** one uvicorn worker per pod; min 3 / max 16 pods; autoscale at 70% CPU; 2 CPU / 4 GB; spread across AZs; a PDB allowing one pod down; drain within the 600 s ingress timeout. PgBouncer / RDS Proxy at 8+ pods.
+ 
+ **Exit test before production:** a resume works on a different pod; an approval survives a deploy; another org's `thread_id` returns 403.
```

> **WHY:** v8 has no state, scale or retention section. Today grandcentral.yml still says `instances: 1 # demo/POC`, 1 CPU / 2 GB.

> **DECIDE:** Retention period N? Proposal: 30 days, and immediately on offboard.

> **DECIDE:** Executor #124 says "staging runs 4 executor pods", but grandcentral.yml says `instances: 1`. Which is true?

## 11. Architecture: cells

```diff
  | OaS-api-service | GP |  | OaS-executor-service | GP |
+ | OaS Postgres (Aurora) | per region: `stg-unusual-mixture`, `us-snowy-bed`, `eu-frank-smoke`, `jp-sacred-relics` (`ai-platform/oas-dbs`, `ai-platform-dbs`) |
+ 
+ Today both services have **staging only**; no production environment exists.
```

> **WHY:** Shows the real footprint and the missing production environments.

## 12. Object: AiAgentSpec

```diff
- | owner | String! | agent.owner e.g. "#help-sre". |
+ | owner | String! | Owning team, **inferred from Grand Central** (`identity.owning_team` of the source repo). |
+ | supportChannel | String | Help channel. Defaults to the Grand Central `slack_channel`; an agent can override it with `support:`. |
+ | repository | String! @final | Source repo (`org/name`) |
- | monitoringAccountId | Long! | NR account where agent telemetry is ingested. |
+ | monitoringAccountId | Long | **Optional.** From the blueprint `telemetry:` block; omitted, telemetry goes to the platform account. |
+ | entitlement | AiAgentEntitlementMode! | `PLATFORM` (Synapse global entitlement checks; default) or `AGENT_OWNED` (the owning team's service enforces; Synapse skips global checks). See *Entitlements*. |
```

> **WHY:** Owner as a Slack string duplicates Grand Central. `monitoringAccountId` is opt-in in code. The entitlement mode is Customer Zero's must-have.

## 13. Object: AiAgentSkill

```diff
- | displayName | String! | Human-readable name shown in UI e.g. AutoPilot. Maps to agent.name. |
- | version | String! @final | agent.version e.g. "1.1.0". |
- | description | String | agent.description. |
+ | displayName | String! | Human-readable skill name. |
+ | version | String! @final | Skill version. Immutable. |
+ | description | String! | The trigger condition the skill selector scores (max 1,024 chars). |
```

> **WHY:** Copy-paste from AiAgentSpec. The description is required and capped at 1024 in code (`validation/rules.py:55`).

## 14. Object: AiAgentProfile

```diff
+ **AiAgentProfile is the entitlement record.** It exists in a customer org if, and only if, that org may run the agent. **Status: blocked**, because the type isn't registered in NGEP yet, and the executor doesn't merge profiles yet.
- | mcpToolsAdd | [AiAgentMcpToolConfig!] | Add a registered MCP server not in the base agent. Server must exist as AiAgentMcpServer. |
+ | mcpToolsAdd | [AiAgentMcpToolConfig!] | Add an MCP server not in the base agent: a common server by name, or any URL that meets the endpoint rule. |
  | governance | AiAgentGovernance {maxTokens, maxSeconds, dailyRunLimit} | Usage limits for this org. |
+ (Governance per org is **not built**. Today only per-run limits from the blueprint apply: `access.budget.max_tokens|max_seconds`. Customer Zero needs org token limits.)
```

> **WHY:** Keeps the IDD's design and states its real status.

## 15. Object: NrAiAgent

```diff
- #### NrAiAgent
- NrAiAgent is the record created in a customer's org when they are entitled to use an NR-published agent, and its existence is the only check the executor performs … (whole section)
+ *(Removed. Folded into AiAgentProfile per CDD 6212911263.)*
```

> **WHY:** Implemented that way in `onboarding/models.py`.

## 16. Object: AiAgentMcpServer

```diff
- AiAgentMcpServer is the platform registry of approved MCP servers. Agents reference servers by name. The tool inventory is what the validator checks when an agent declares include or exclude lists, and the mutating flag on each tool is what triggers approval gate enforcement at runtime.
+ AiAgentMcpServer is the registry of **common, platform-maintained MCP servers** (NR MCP Server, Slack, Jira/Confluence, …), so agents can name them instead of a URL and the platform can attach the right credential. **It's optional for every other server.** Entries are signed by oas-api-service; the executor verifies the signature before use.
- | toolInventory | [AiAgentMcpTool!]! | Full list of tools this server exposes. Every include or exclude in an agent YAML must resolve against this list. |
+ | toolInventory | [AiAgentMcpTool!] | **Discovered** from the server (`tools/list`), not hand-copied. |
- mutating: Boolean! # true = this tool writes to production state. Any agent declaring it must configure an approval gate or CI fails.
+ mutating: Boolean! # From the server's tool annotations (destructiveHint / readOnlyHint). The server owner may override it; OaS doesn't set it.
  | auth | <<Connection Manager reference>> | Authentication configuration. Raw credentials never stored. |
+ (`auth` is required for any server that is not a Gate-fronted New Relic host. Not built yet: today every server receives the caller's forwarded credential.)
```

> **WHY:** Matches the MCP direction. Signature enforcement is still open (executor #120, api #46).

## 17. APIs

```diff
  | mutation: aiAgentOnboard | … |  | Query: aiAgentCatalog | … |
+ | mutation: aiAgentProfileUpdate / aiAgentIdentityProvision / aiAgentOffboard, query: aiAgentNameAvailability | Built in oas-api-service GraphQL; served once the profile store is available. |
- | GET /api/v1/agents/resolve | Resolves an agent name to its runtime details … checks FCM and FGA … Called by Synapse before delegating to the executor. INTERNAL |
+ | *(Resolve API removed.)* Synapse resolves the agent itself through NGEP `entitySearch`: NR_AI_AGENT → AI_AGENT (tag `oas.agentSpec`) → the released `AI_AGENT_SPEC` (status PUBLISHED, `releasedVersionId`). See nrai-synapse #230. |
  | POST /api/v1/run/{agentID} | Runs an agent. … Streams AG-UI events back to the caller. INTERNAL |
- headers: X-blob-id: string!
+ | POST /api/v1/run/{agentID}/resume | Answers a paused run's approval gate (any replica). INTERNAL |
```

> **WHY:** No resolve route exists in oas-api-service. I found no use of `X-blob-id` in `api/runs.py`; the executor resolves the released version itself.

> **DECIDE:** Do we need FCM/FGA checks on the OaS side at all, or is Synapse's lookup plus the entitlement mode enough?

## 18. NRDB

```diff
- | Default | AiAgentRun | timestamp, runId, threadId, agentName, … actionName(RUN_STARTED, …, TOOL_CALL_REJECTED) … |
+ | Platform account | `AgentRuntimeLatency` | Per-request latency and phase timings (`runtime/timings.py:210`) |
+ | Team account (opt-in) | `run.finished` log | One per request: latency, phases, token totals, agent/version (`runtime/team_telemetry.py`) |
```

> **WHY:** The per-action `AiAgentRun` stream was never built.

> **DECIDE:** Is a per-tool-call audit trail (the old `AiAgentRun`) a security or compliance requirement for customer-facing agents? If yes, keep it as planned work; if no, drop it.

## 19. NrAudit

```diff
+ | Status | ONBOARD, SI_CONFIGURED, DEACTIVATED: action names defined, no event is emitted yet. GOVERNANCE_CONFIGURED, LIMIT_BREACHED: not started. |
```

> **WHY:** `onboarding/lifecycle.py:36–38`; `AuditSink` is an interface only.

## 20. Limits

```diff
- | Max SKILL.md file size | 1 MB |
+ | Max file size in an agent folder | 1 MB; 10 MB total per team folder (`builds/layout.py:20–21`) |
  | Skill description field (trigger condition) | 1,024 characters |
+ | Max skills injected per request | `max_active`, default 3, max 10 |
- | Max tokens per run | access.budget.max_tokens, default 200,000 |
+ | Max tokens per run | `access.budget.max_tokens` / `limits.max_tokens`; **no default in the schema** |
- | Max recursion limit (graph-level) | 40 |
+ | Recursion limit | Derived from `limits.max_iterations` (agents) or the pipeline's size (pipelines); not a fixed 40 |
```

> **WHY:** Middleware ≤ 5, MCP servers ≤ 10, subagents ≤ 20, nodes ≤ 50, edges ≤ 100, prompt ≤ 64 KB: none of these were found in code. Either implement them or mark them as targets.

## 21. Agent Builder vs OaS (table)

```diff
- | Write path | NGEP entity storage | Git → Terraform CI |
+ | Write path | NGEP entity storage | Team repo → Grand Central build → oas-api-service publish |
- | MCP tool registry | MCP servers as NGEP entities | AiAgentMcpServer registry entity, tool inventory + mutating flag |
+ | MCP tools | MCP servers as NGEP entities | Any allowed MCP endpoint; registry only for common servers |
- | Durable execution | None today; Temporal worker planned | With use of the state check pointers in history store. |
+ | Durable execution | None today; Temporal worker planned | Postgres checkpoints, approval ledger and working context (staging, 2026-11-23); multi-pod in progress |
- | Deployment | Agent Builder + agent registration | 2 services + 1 CI binary |
+ | Deployment | Agent Builder + agent registration | 2 services + Postgres per region + OaS GitHub App + Synapse routing (#230) + NerdGraph stitching (#7550) |
```

> **WHY:** The v8 table overstated OaS on durability and footprint.

## 22. Scenarios: developer creates an agent

```diff
- - Clone the ai-agents repository.
- - Create a new folder under agents/<agent-name>/. … On merge, the CI pipeline runs terraform apply. … Configure the acting identity for the agent in your org …
+ 1. Create your team's agents repo from `oas-agent-template` (`bin/oas setup`), or use an existing one. (Future: add `grandcentral/agents/<agent>/` to any repo.)
+ 2. Add `agents/<team>/<agent>/agent.yaml`, plus `prompts/`, `skills/` and `examples/` as needed. Team, owner and help channel come from Grand Central.
+ 3. Try it in `oas-sandbox`, or as a PR preview.
+ 4. Open a PR. The "OaS agents" check runs every rule server-side and reports named errors. Get review and merge.
+ 5. On merge, the Grand Central build publishes and releases the agent in staging and syncs it to Ask AI.
+ 6. Only for unattended (alert-driven) agents: provision a System Identity. Human-invoked agents act as the caller.
```

> **WHY:** Matches what `ai-platform/oas-all-agents` did for `mind/install_helper`.

## 23. Scenarios: user runs an agent

```diff
- - Synapse validates the entitlement and capability for the org.
- - Synapse resolves the agent details using the Resolve API.
-   - The Resolve API checks FCM, FGA.
+ - Synapse checks entitlements according to the agent's **entitlement mode**: `PLATFORM` runs the global checks; `AGENT_OWNED` skips them, and the owning team's MCP server or service enforces access.
+ - Synapse resolves the released agent spec through NGEP (#230) and calls the executor with the caller's login context (#246).
- - The executor loads the agent entity and profile details from NGEP.
+ - The executor loads the released, compiled agent (cached per version) and, once built, the org's profile overlay.
```

> **WHY:** #230 is open and blocked with no human reviewers; #246 merged into #230's branch, not master.

## 24. NEW: Entitlements

```diff
+ #### Entitlements
+ By default, every run through Synapse gets the global AI entitlement and capability checks. Some agents (for example the Monetization onboarding agent, Customer Zero) must run for users without AI entitlements. For those, the spec declares `entitlement: AGENT_OWNED`: Synapse skips the global checks for that agent only, and the owning team's service enforces who may use it. FedRAMP orgs are always blocked. Needs: a Synapse change (owner: NRAI-CS / Jing), legal / AI-terms sign-off for free users, and an audit event per bypass.
```

> **WHY:** Customer Zero's must-have. In v8 Synapse always checks entitlements.

> **DECIDE:** Owner and date for the Synapse change? Has legal been asked about free users?

## 25. NEW: Security considerations

```diff
+ #### Security considerations
+ - **Credential forwarding:** a New Relic credential goes only to Gate-fronted New Relic hosts. Every other host uses Connection Manager. This prevents credential exfiltration through a URL an agent author controls.
+ - **SSRF:** the endpoint rule keeps agents from reaching arbitrary hosts inside the mesh.
+ - **A2A:** `a2a_tools` require `allowed_orgs`; a handle is bound to its org.
+ - **Thread ownership:** another org's `thread_id` returns 403 (to build).
+ - **Publish trust:** builds are verified with Grand Central; files are fetched by the OaS GitHub App at the commit, never taken from the caller.
+ - **Data at rest:** checkpoints and working context are AES-sealed; retention as above.
+ - **Review:** STAR (NR-630128) before production.
```

> **WHY:** v8 has no threat model. These are the first questions STAR will ask.

## 26. Customer Zero

```diff
- Initiatives tend to be more successful when we are able to leverage them for internal use cases as customer zero. Explain how this will be rolled out and used by internal teams.
+ **Customer Zero: Monetization & Adoption (Steve Schwartz), AI onboarding agent.** The first agent is `mind/install_helper` (in `ai-platform/oas-all-agents`, moving to `monetization-adoption/oas-agents-monetization-adoption`). It uses Monetization's own MCP server (8 tools), with human approval on `create_users`.
+ 
+ Needs, in order:
+ 1. durable sessions (done in staging);
+ 2. their own MCP server (done in staging);
+ 3. HITL for writes (done);
+ 4. **no entitlement checks / free users** (Entitlements);
+ 5. per-org enablement and a per-user off switch;
+ 6. **org token limits**;
+ 7. EU/JP region rules;
+ 8. a production date.
+ 
+ **Gate:** by 2026-12-18, staging shows multi-pod plus durable pauses, the entitlement decision is made, and a production date is committed. Otherwise Monetization continues on its own loop until limited preview.
+ 
+ Second customer: SRE / Autopilot (NR-618255, backlog).
```

> **WHY:** This was empty template text in v8.

## 27. Teams

```diff
- | | |
+ | MIND / OaS (Matt Olsen) | NR-618237 (epic) |
+ | NRAI-CS / Synapse (Jing) | Routing #230, entitlement mode: tickets TBD |
+ | NerdGraph (stitching) | after/nerd-graph #7550 |
+ | Monetization & Adoption | NR-652138 (MonA spike) |
+ | MCP Platform / Gateway (offshore) | Common servers, Connection Manager: TBD |
+ | Tools / Grand Central (@tools/tools-core) | Future native agents resource: TBD |
+ | NGEP | AiAgentProfile type registration: TBD |
+ | Security | STAR NR-630128 |
```

> **WHY:** Lists every team with work. The TBDs are the asks.

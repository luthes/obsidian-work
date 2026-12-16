# OaS IDD merge: Steven's copy → PF (v9)

- **Base:** PF 6159958120 **v8** (Tharun, 2026-09-28), which your copy was made from.
- **Theirs:** PF **v9** (Tharun, **2026-11-30 13:50**): "Flows updated to what is built and planned: a 'What changed since this draft' section, a note on each changed section, and the three Scenarios rewritten. Diagrams kept."
- **Mine:** your live doc 6450285369 (last saved 2026-11-24 22:36).

The two changed different things. Tharun kept the September text and added a changelog table plus new Scenarios. You rewrote sections in place and added six. They only truly collide where v9 records a **newer onboarding design** than your copy assumes (see ❗ below).

**How to merge: edit the PF page, don't paste over it.** The markdown export drops the diagrams (v9 "Diagrams kept"; neither export contains them), so pasting a whole doc would delete them. Apply the blocks below section by section in PF, or in a copy of v9.

## Summary

| Section | Theirs (v9) | Mine | Action |
|---|---|---|---|
| Title, Problem | – | wording ("the team's git repository") | ✅ take mine |
| Solution | – | telemetry sentence (`run.finished`, NrAudit "will"), "Conceptual overview" | ✅ take mine |
| **What changed since this draft** | **new** changelog table | – | ✅ keep theirs. If the doc is rewritten in place (below), retitle it "Changes since the September draft" and keep it as history |
| Architecture | – | "TODO: insert updated diagram" | ✅ take mine (keep the existing diagram until replaced) |
| OaS-terraform-provider → **Publish Pipeline** | old text, superseded by its table row "Publishing" | rewritten | ✅ take mine, plus 2 edits (below) |
| OaS-streamlite → **OaS Sandbox** | old text; table row "Testing before merge" | rewritten | ✅ take mine, plus one line from theirs |
| OaS-api-service | old text | rewritten | ❗ **conflict**: mine assumes "AiAgentProfile is the entitlement"; v9 says profiles are **not in the plan** and activation is `NR_AI_AGENT` through agentic-platform-registration |
| OaS-executor-service | old text; table row "Run identity" | rewritten (state, identity) | ⚠️ take mine, plus v9's identity wording |
| Runtime State and Scalability | – | new | ✅ take mine (fix typo) |
| AiAgentSpec | – | `owner`, `supportChannel`, `monitoringAccountId`, `entitlement` | ⚠️ take mine; check `entitlement` against oas-api-service #87 (audience) |
| AiAgentSkill, NRDB, NrAudit, Limits, Agent Builder vs OaS | – | – | unchanged |
| AiAgentProfile | old text; table row "Not built, and not in the current plan" | "This is the entitlement record… blocked" | ❗ **conflict**: take v9 |
| **NrAiAgent** | kept; its role is now the activation (`NR_AI_AGENT`) | **deleted** ("folded into the profile") | ❗ **conflict**: restore it, rewritten |
| AiAgentMcpServer | – | "registry of common servers" | ✅ take mine |
| APIs | old table; v9 table: "No resolve API" | adds `/resume` row + question; **still has the resolve row** | ⚠️ take mine, remove the resolve row, point onboarding at agentic-platform-registration |
| Scenarios (×3) | **rewritten** to the built flow | only removed the Customer Zero paragraph | ✅ take theirs; remove Customer Zero from Scenarios (it moves to its own section) |
| Security Considerations | – | new | ✅ take mine |
| Entitlements | – | new | ⚠️ take mine, plus v9's open question (name-only lookup) |
| Customer Zero | template text | new | ✅ take mine; update the agent id |
| Teams | template | template | still empty, fill later |

Also from v9, newer than your copy: release identity and `releasedVersionId` (executor #149, api #74), trusted-forwarder identity headers (executor #150), catalog entries (api #85, AMS #2447), permissions (AMS #2388/#2398), and production identities (NRPRO-1382/1383).

**Facts I checked today (oas-api-service and oas-executor-service master)**
- Catalog entries go to `OAS_CATALOG_ORG = 404742df-…`, the **New Relic Staging** org ("New Relic's Internal Org" in staging), with status `PRODUCTION`. `OAS_INSTALL_ORGS` (Mind Testing) is still set too. So F16 (Mind Testing only) is being fixed by #85.
- v9 says draft runs are "off in staging since #148". Executor master now has `a3c8633` "Run a draft with a published catalog, never its own; **turn drafts back on in staging**", so that table cell is already stale. Tell Tharun.
- `OAS_INSTALL_AGENTS` now names `ai_platform/install_helper` (renamed from `mind/`) and `ai_platform/aixp_agent`.

---

## Blocks to paste

### Problem (one phrase)
Replace "commits it to a git repository" with "commits it to **the team's** git repository".

### Solution, telemetry paragraph (take mine)
The platform routes [monitoring](https://newrelic.atlassian.net/wiki/spaces/PF/pages/6047695031/CDD+Addressing+Per-team+observability) telemetry to the NR account configured by the agent developer team, so each team owns the [observability](https://newrelic.atlassian.net/wiki/spaces/PF/pages/6047695031/CDD+Addressing+Per-team+observability) for their own agents without involving the platform team. Each team gets a `run.finished` record per request in its own account, from the blueprint's `telemetry:` block. For agents exposed to customers, the platform **will** emit `NrAudit` events at onboarding, identity provisioning, governance change, limit breach and deactivation

### Publish Pipeline (replaces OaS-terraform-provider)
A team keeps its agents in its own repo, created from `oas-agent-template` today (`agents/<team>/<agent>/agent.yaml`, plus `prompts/`, `skills/`, `examples/`). The repo needs no secret and no OaS token.

- Pull request: the repo's Grand Central build runs `bin/oas ci publish --check`. All checks run server-side in oas-api-service (schema, gates, ownership, sizes) and report back as a check. Nothing is written.
- Merge to the default branch: the build calls `POST /api/v1/internal/builds/publish`. oas-api-service:

1. verifies the build with Grand Central and reads the owning team from the project catalog;
2. fetches the files at that commit through the OaS GitHub App;
3. compiles, checks gates and ownership;
4. publishes `AiAgentSpec` / `AiAgentSkill` through Blob Store;
5. saves the bundle as a new version of the agent's AiAgentSpec (CI identity); in staging the release identity then points `releasedVersionId` at it (executor #149, oas-api-service #74). Production release is a separate, approved step (proposed).
6. for a listed agent, writes its catalog entry, an `EXTERNAL` `AI_AGENT` in the Internal Org (oas-api-service #85).

- Team metadata comes from Grand Central, not from the agent file: team = `identity.owning_team`; help channel = `slack_channel` (an agent may override it with `support:`); agent id = `<team>/<folder>`.

**Future (nice-to-have)**: a native Grand Central resource. `grandcentral/agents/<agent>/agent.yaml` in any repo, parsed by Grand Central the way `grandcentral/ingressdomains.yml` is. It wouldn't need an agents repo or `oas.yaml`, and would extend GC's existing `deploy_mechanism: agent` and potentially AI Hub sync. It needs the Tools team (@tools/tools-core).

Is a repo with two Grand Central projects supported? Today publish never sends `project_id`, so it returns 409.

> Edit vs. your copy: step 5 now follows v9 (release identity and catalog entry) instead of "syncs to Ask AI".

### OaS Sandbox (replaces OaS-streamlite)
`ai-platform/oas-sandbox` (Streamlit app) runs an agent change against real input before merge. The executor also serves PR previews: a run with `?preview` executes the PR's compiled agent without touching the released one (`runtime/pr_overlay.py`). As before, the developer supplies their own API key.

`bin/oas run` simulates the local copy, with writing tools refused. Drafts run against the published MCP catalog, never their own (executor #148, `a3c8633`). Every PR also gets a preview and an Agent Example Eval check.

### OaS-api-service ❗ (merged)
The control plane:

- Publishes agents: compile, PR checks, build publish (`/publish` for oas-blueprints, `/builds/publish` for team repos), release, and catalog entries.
- Signs the registry of common MCP servers.
- Exposes the NGEP validation hooks: `/validate/ai-agent-spec|ai-agent-skill|ai-agent-mcp-server`.
- Mints per-team telemetry keys.

Making an agent available to an org is not done here. A listed agent gets one catalog entry, an `EXTERNAL` `AI_AGENT` in the Internal Org tagged `oas.agentSpec`, which the CI identity writes. An org admin turns it on through agentic-platform-registration's onboarding (`onboardNrAiAgent`), which creates an `NR_AI_AGENT` in their org pointing at the entry. Per-org customization (`AiAgentProfile`) is not built and not in the current plan.

> Dropped from your copy: "creates an AiAgentProfile… profile existence is the entitlement, no separate NrAiAgent", the onboarding GraphQL bullet (`aiAgentOnboard` etc., superseded by agentic-platform-registration), and the NGEP type-registration question. That code is still in the repo; ask Tharun whether it will be removed.

### OaS-executor-service (take mine, identity paragraph from v9)
The service that runs agents. **The target is a stateless executor: all** durable state lives in Postgres (later Valkey for short-lived coordination), so any pod can serve any request, and the pod holds only caches of immutable, version-keyed artifacts. Status is in *Runtime state and scale* below.

**What it does:** Receives an agent invocation from Synapse over HTTP. Loads the base agent spec and agent profile. Wires the LangGraph execution graph in memory using middleware callables already baked into the container image.

Before each agent run, middleware hooks call the Context Management System to read working memory for this conversation thread (If useMemory is declared as true in agent config). Tool calls pass through the Tool Call Interception layer, which enforces approval gates, writes the audit trail, applies redaction. Streams AG-UI events back to Synapse over the same HTTP connection as they are produced.

When an approval gate fires, the run is checkpointed to Postgres (LangGraph `AsyncPostgresSaver`, AES-sealed with `CHECKPOINT_AES_KEY`), the pause goes into the approval ledger, a paused event is emitted, and the stream closes. Execution resumes when Synapse forwards the approver's answer. Any replica can take it: a per-thread advisory lock makes sure each pause gets exactly one answer. A resume runs on the version that paused. Today an answer that arrives after a re-release is refused with `run.version_changed`; the target is to resume on the paused version itself.

Tool calls carry the caller's identity. A person's run carries their own login context, which the executor forwards to the MCP server, so tools see only what that person can. An unattended run uses **the org's system identity, from its activation** (`si_client_id` on the `NR_AI_AGENT`). The executor accepts caller-set identity headers only from a trusted forwarder such as Synapse (executor #150). `access.principals` (HUMAN / SYSTEM_IDENTITY) is enforced on every run.

### Runtime State and Scalability (take mine)
Retention: checkpoints and working context hold user content. A scheduled prune job (`adelete_thread`, skipping threads with pending approvals) plus a store TTL keep them for N days. LangGraph's Postgres checkpoints do not expire on their own.

Scale: one uvicorn worker per pod; min 3 / max N pods; autoscale at 70% CPU; 2 CPU / 4 GB; spread across cells; a Pod Disruption Budget allowing one pod down; drain within the 600 s ingress timeout.

**Exit test before production:** a resume works on a different pod; an approval survives a deploy; another org's `thread_id` returns 403.

| **State** | **Target** |
| --- | --- |
| Checkpoints | Postgres |
| Approval Ledger | Postgres |
| Conversation Working Context | Postgres |
| Released Version (per Thread) | Pinned at Pause, we should refuse if changed after pause |
| A2A Conversation Handles | Valkey/Redis with TTL |
| Preview Pins | Postgres, with the paused run |
| MCP Tool List Cache | Per Pod, Least Recently Used Cache |
| Cancel, Run Leases, Rate Limits | Valkey |


1. Retention period N? Proposal: 30 days, and immediately on offboard

### AiAgentSpec, added rows (take mine; check one)
| owner | String! | Owning team, inferred from Grand Central. |
| supportChannel | String | Help channel |
| monitoringAccountId | Long | From the blueprint `telemetry:` block; if omitted, goes to the platform account |
| entitlement | AiAgentEntitlementMode! | `PLATFORM`, `AGENT_OWNED`; see Entitlements. |

> ⚠️ oas-api-service #87 (merged 2026-11-30) records each agent's **audience** on its AiAgentSpec (`visibility` plus an `oas.audience` tag). Decide whether `entitlement` is a separate field or part of audience before pasting.

### AiAgentProfile ❗ (take v9)
Keep the September description. Replace your "This is the Entitlement record…" line with:
> **Status:** not built, and not in the current plan (no supplementary prompts, `mcpToolsAdd`, or per-org usage limits). Availability per org is the `NR_AI_AGENT` activation (see NrAiAgent).

### NrAiAgent ❗ (restore, rewritten)
`NR_AI_AGENT` is the **activation**: an org admin creates it through agentic-platform-registration's `onboardNrAiAgent`, which requires `agentic_platform.create.nr_ai_agents` (Organization Manager or Organization Product Admin). It lives in the customer's org and its `nrAgentId` points at the agent's catalog entry. Settings given at onboarding are stored as tags, such as `si_client_id` for unattended runs. Deboarding deletes it. Synapse follows it to the released AiAgentSpec (nrai-synapse #230, #248). OaS doesn't create it.

### AiAgentMcpServer (take mine)
AiAgentMcpServer is the registry of common, platform-maintained MCP servers (NR MCP Server, Slack, Jira/Confluence, …), so agents can name them instead of a URL and the platform can attach the right credential. It's optional for every other server. Entries are signed by oas-api-service; the executor verifies the signature before use.

### APIs (merged)
- **Remove** the `GET /api/v1/agents/resolve` row. There is no resolve API; Synapse resolves (v9, nrai-synapse #230/#248).
- **Replace** `aiAgentOnboard` / `aiAgentCatalog` with: "Onboarding is agentic-platform-registration's `discoverNrAiAgents` / `onboardNrAiAgent` (not OaS)."
- **Keep** your `POST /api/v1/run/{agentID}/resume` row.
- In the run row, drop `X-blob-id`: the executor reads `releasedVersionId` itself (#149).
- Your question, "Do we need FCM/FGA checks on the OaS side at all…", is answered by v9 (activation plus Synapse lookup). Delete it, or move it to Entitlements.

### Scenarios
Take v9's three rewritten scenarios as they are. Remove the trailing **Customer Zero** template paragraph; it moves to its own section.

### Security Considerations (take mine)
- **Credential forwarding:** a New Relic credential goes only to Gate-fronted New Relic hosts. Every other host uses Connection Manager. This prevents credential exfiltration through a URL an agent author controls.
- **SSRF:** the endpoint rule keeps agents from reaching arbitrary hosts inside the mesh.
- **A2A:** `a2a_tools` require `allowed_orgs`; a handle is bound to its org.
- **Thread ownership:** another org's `thread_id` returns 403 (to build).
- **Publish trust:** builds are verified with Grand Central; files are fetched by the OaS GitHub App at the commit, never taken from the caller.
- **Data at rest:** checkpoints and working context are AES-sealed; retention as above.
- **Review:** STAR (NR-630128) before production.

### Entitlements (take mine, plus v9's open question)
By default, every run through Synapse gets the global AI entitlement and capability checks. Some agents (for example the Monetization onboarding agent, Customer Zero) must run for users without AI entitlements. For those, the spec declares `entitlement: AGENT_OWNED`: Synapse skips the global checks for that agent only, and the owning team's service enforces who may use it. FedRAMP orgs are always blocked. Needs: a Synapse change (owner: NRAI-CS / Jing), legal / AI-terms sign-off for free users, and an audit event per bypass.

Open (from v9): Synapse #230 also finds a released spec by its name alone, for an org that never turned the agent on. Whether to keep that is undecided. It matters for an `AGENT_OWNED` / free agent like the onboarding agent, which every org should reach without an activation.

### Customer Zero (take mine, updated)
**Monetization & Adoption (Steve Schwartz), AI onboarding agent.** The first agent is `ai_platform/install_helper` (renamed from `mind/install_helper`; moving to `monetization-adoption/oas-agents-monetization-adoption`). It uses Monetization's own MCP server (8 tools), with human approval on `create_users`.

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

---
Typos fixed in the blocks above: "aand", "teh customers", "orgs eligibility", "Cance, Run Leases".

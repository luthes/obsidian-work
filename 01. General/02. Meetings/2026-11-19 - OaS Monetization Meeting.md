---
date: 2026-03-11
type: Meeting
meetingType: general
summary:
teams:
projects:
attendees:
  - "[[Steven]]"
  - Steve Schwarz
  - kowshik moyya
  - tharun kumar
  - chad hays
  - yashpal ahlawat
  - "[[Zach]]"
tags:
  - ai
  - oaas
---
## Preperation
- [ ] Prepare for Meeting

## Agenda & Files
- Review architecture   
- Changes needed  
- Testing Plan   
- Timelines
## Notes
- Review architecture   
- Changes needed  
- Testing Plan   
- Timelines

Matt Pre-Amble
* Steve's going to kick the tires. 
* We need to make sure Jira tickets are created, or whatever else.

Tharun is presenting

One platform instead of every teams own agent stack
 ![[Screenshot 2026-11-19 at 08.03.40.png|399]]

From Idea to Live Agent in One Pull Request, mostly declaritive
![[Screenshot 2026-11-19 at 08.04.32.png|923]]

Agent.md file, Claude.md file. ONe agent is written have to create a PR for this. Entities can be access through Agent Streaming
![[Screenshot 2026-11-19 at 08.05.22.png|908]]

Why can't we allow users to create their agents in their own repos? For example, create a separate `.grandcentral/agents/<agentfiles>`

Once entities are created, they're available through Synapse.
Config stored in Ngem, version stored in blob storage. Version control is in blob store.
Provide out of the box Observability.
### Questions from Steve:
* He wants to create separate, custom tools through MCP Servers. That is a separate repo, and separate config.
* Expose Agent only in Staging
* Only have in-memory conversation storage, and we're workign on putting in-storage?
	* Integrate with Memory V2
	* But the real question is saved in one session.
	* Real Answer: This is in regards to ***LangChain Check Pointing*** in Postgres, and needs turned on. This is different than memory.
* Org Scoping - You have to actually turn on the agent for every customer individually. You can't just do that right now.
	* Must go through SLC, so you must be able to onboard features
	* This is in reference to only accounts that have aCCU can use AI features
	* Must be approved by Org?
	* As long as SLC agrees that we can do this, then we can do it. I am not sure if this is true because all accounts need aCCU enabled.
* Steve will not charge for the agent. Should be free for their customer onboarding. 
* Some people might not want AI features, so need a way to turn it off for specific users.
	* I think I need to look at how this is done today. Feature Control Manager, some other system, entities?
* Must create some new entity in every org.
	* Yash: This is for internal customer, but we do have to create a new entity in every org. Needs empty reference entity that can be done automatically.
* Authentication
	* Only wants to use Login Context. Currently uses System Identity or API Key
* NerdGraph Stitching Is Done
* Token Limits on Agents, Org Based
* Steve will do his own SLC Review for Onboarding Agent (I think this is their own agent)
* Different Agents in Different Regions
	* JP does not allow Sonnet
	* EU might be different
* Steve wants NO ENTITLEMENT CHECKS. Must be given to a free user. Must be able to turn off Entitlement checks.
	* Synapse, NRAI, etc. Might be a problem.
* What broke in the Agentic Platform?
	* Tools in Internal MCP, exposed in Agentic Platform
	* Go to Prod: No Internal Tools in Production.
* Some notes:
	* Whole Agentic Platform has Entitlement Check
	* We can't create an MCP as part of AI Platform
* https://staging-monetization-adoption-service.vip.cf.nr-ops.net/ -- Monetization can work on this.
### Timeline
* Need to move very, very fast. When will this be ready for production for customer facing?
	* We'll get back to you. For internal, available today.
	* Steven: I need to know Production.
	* Yash: We should be done by early January.
		* SLC
		* PCA
		* Customer Onboarding
* Steve will keep working on his own agent until he's absolutely sure that he can use our stuff.
* Steve will try to make his agent in Staging. 
* Token Limits on Agents, Org Based
* What is not completed?
	* HITL work
* Onboarding will create alerts, Human in the loop is good, but maybe not necessary.
* No Agent to Agent Comms

### Initial Thoughts:
* Promising, hoping this is what we got last agentic platform
### Questions:
* Why can't we allow users to create their agents in their own repos? For example, create a separate `.grandcentral/agents/<agentfiles>`
* Have we done any comparison to the old NRAI Platform?
* Steve will make MCP right now, and will find URL.




## Fact check (Hermes, 2026-11-19)
Checked against code at HEAD today (`oas-executor-service` 43b463e, `oas-api-service` 78d651b, `oas-blueprints` bbd2dd1) and the `after/nerd-graph` repo. ✅ correct · ⚠️ partly · ❌ wrong.

| Claim in notes | Verdict | What's actually true |
|---|---|---|
| Custom tools via MCP servers = separate repo + config | ⚠️ | Correct, but it takes **two** changes plus a deploy. The server goes in `oas-blueprints/catalog.yaml` `mcp_servers:` as a URL `${ENV_VAR}` template, and that env var must also be added to the executor's `grandcentral.yml` (`registry/mcp.py:82-104`). The MCP server forwards the caller's own api-key or login context. |
| Agent exposed only in Staging | ✅ | Both services have only a `staging` environment, 1 instance each. Executor ingress says "Staging only… no production entry yet." |
| Only in-memory conversation storage | ⚠️ was true until today | PR #115 "Durable HITL" merged **2026-11-19 05:49 UTC** and adds `CHECKPOINTER_BACKEND=postgres`. Staging config doesn't set it, though, so it still defaults to `memory` (`runtime/checkpointing.py`). |
| "Real answer: LangChain checkpointing in Postgres, needs turned on; different from memory" | ⚠️ | The distinction is right. It's **LangGraph** checkpointing, and "turn on" understates the work: it needs a Postgres instance (none provisioned), `CHECKPOINTER_POSTGRES_URL` and `CHECKPOINT_AES_KEY`. Separately, the executor's own **conversation transcript** (`runtime/working_context.py`), which it uses for follow-ups, has **no durable backend** ("Tier-2 roadmap item"). **But Synapse does persist the conversation durably** for runs that go through it: every AG-UI event goes to Postgres `collaboration.agent_run_events` (jsonb), plus compacted events, and threads and comments go to the Collaboration service (`AguiEventHandler.java:256,351`, `AguiService.provisionThreadComment`). The executor **doesn't read that back**: it only takes the last user message and uses its own in-memory history (`api/runs.py:_turn_text`). Also, Synapse→OaS routing (nrai-synapse PR #230) is still a **draft, not merged**. Memory V2 hooks do exist (`memory_v2_fetch`/`ingest` in the SRE pipeline). |
| Org scoping: must turn agent on per customer | ✅ | Publish "installs" a stand-in `AI_AGENT` only into orgs listed in the `OAS_INSTALL_ORGS` env var (today: 1 org). The planned per-org switch is FCM `newrelic_ai.agent.<name>` (`onboarding/catalog.py`). That onboarding code exists but **isn't mounted** (`main.py` passes no onboarding deps). |
| Must go through SLC | ✅ (design) | Onboarding requires an allowlist entry carrying `slc_review` / `approved_by` (`onboarding/models.py`), checked before the FCM flag. Not deployed yet. |
| Only accounts with aCCU can use AI features | ⚠️ partly (corrected) | **The platform does check entitlements, in Synapse**, and "OaS doesn't" only holds for the executor itself. Synapse runs global checks on every agent (`AguiService.performAuthorizationChecks`): FedRAMP block, capability (`newrelic_ai.ask.any` / `internal.automate.sre_agent` / `sre_agent.ask.*`), kill-switch flags. It then runs per-agent checks from `application.yml` `agui.agentAccess`: `nrai` and `ask_ai_v2` need `nrai_ccu`/`nrai_discount_usage`/`agentic_ai_ccu`/`agentic_ai_discount_usage` (the aCCU-style entitlements), `sre_agent` needs `sre_agent*` plus FCM `newrelicai.enabled+autopilot_enabled`, and `finops_agent` needs `cci_finops_agent*`. **OaS agents would fall to `default`, which has no entitlement, capability or FCM requirement** (draft PR #230 adds no `agentAccess` entry). Calling the executor directly (API key / SI ingress) skips Synapse's checks entirely. |
| Turn AI off for specific users | ⚠️ | What exists today is **org-level**: FCM `newrelicai` options (`enabled`, `autopilot_enabled`, `memory_enabled`), which Autopilot checks per org (`clients/feature_access/feature_access.py`). I found no per-user switch in OaS or Autopilot. |
| Yash: must create a new entity in every org; empty reference entity, done automatically | ⚠️ | An entity per org is **correct**: a stand-in `AI_AGENT` tagged `oas.agentSpec`, which Synapse follows to the spec. It isn't empty, though: NGEP needs a 100+ char placeholder prompt and category. "Automatic" is only true for orgs hard-coded in `OAS_INSTALL_ORGS`. Customer self-onboarding (profile + SI per org) is unbuilt and blocked on the `AiAgentProfile` entity type. |
| Auth: wants Login Context only; currently SI or API key | ⚠️ | Executor ingress accepts **API key + System Identity only** (`useToken: false`), so an NR1 browser session can't call it directly; it has to come via Synapse. Login context isn't something a caller sends; Gate *produces* it, and OaS already forwards it downstream (`runtime/headers.py`). |
| **NerdGraph stitching is done** | ❌ | **Not done.** `after/nerd-graph` PR #7550 "Initial Import schema: OaS" is **open, unmerged, merge-conflicted**. #7535 was closed unmerged. Scope is read-only `actor.oaS.blueprintRepository` with "no mutations for now", staging only. The existing `AiPlatform` stitch is APv1's registration service (experimental). |
| Token limits, org-based | ❌ not built | OaS enforces only a **per-run** budget from the blueprint (`runtime/token_budget.py`). Per-org `max_tokens`/`daily_run_limit` exists only in the unmounted onboarding model. Autopilot has real per-org compute limits (`services/compute_limit`), and OaS hasn't ported them. |
| Why can't users keep agents in their own repos? | ✅ answer: they can (pilot) | Team repos exist: `ai-platform/oas-agent-template` (template), `oas-agents-mind-demo`, `oas-agents-payments`. Publishing is scoped by `OAS_PUBLISH_TEAM_CALLERS` (only `mind_demo` today). Caveat: over the staging VIP the caller names itself (header trust) until builds go through Gate. |
| Internal available today | ⚠️ | Staging only, 1 pod, installed into 1 org. |
| Prod by early January (SLC, PCA, onboarding) | ❓ not verifiable | Gaps besides SLC/PCA: no prod environment, stitching unmerged, onboarding GraphQL unmounted, Postgres not provisioned, publish trusts caller headers ("set back to \"\" after the demo"), no org-level limits, no thread-ownership check. Early January looks aggressive. |

**Can an OaS agent run with zero entitlement checks in production? No, not through Synapse without a Synapse code change.** `AguiService.performAuthorizationChecks` hard-codes, for every agent:
1. an entitlement lookup on every run (`generic/fedramp`, which *blocks* FedRAMP accounts and requires nothing; it fails open if account-information errors);
2. a required capability: `newrelic_ai.ask.any`, `internal.automate.sre_agent`, or org-level `sre_agent.ask.*`. Users without one are denied;
3. the kill-switch flags `synapse_evicter` and `nrai_block_list`.

Only the per-agent part (`agui.agentAccess`) is config, and the `default` entry already has zero requirements. Getting to zero means a Synapse change, e.g. a per-agent `skipGlobalChecks`, owned by the Synapse/NRAI-CS team. Dropping the FedRAMP block is likely a compliance non-starter. The direct executor ingress has no checks, but it isn't a customer path. Production Synapse also has no OaS org configured yet (PR #230: "production has none yet").

Other: the frontmatter `date: 2026-03-11` is a template leftover; this meeting was 2026-11-19.

![[Meetings Action Items.base]]

##### Confluence/Google Doc Template
###### Purpose
Why we are here
###### Inputs
Doc / backlog / design / decisions
###### Questions to answer
The 2–4 things that must be resolved
###### Decisions needed
What should be finalized today
###### Next steps / owners
Who does what by when
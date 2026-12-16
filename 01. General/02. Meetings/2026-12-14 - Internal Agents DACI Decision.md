---
date: 2026-12-14
type: Meeting
meetingType: general
summary: Decide the "Where to run internal agents" DACI. Slack and the DACI comments already point to Option A, short and long term, with Option B dropped.
teams:
  - AI Platform (OaS)
  - Grand Central / DPT
projects:
  - "[[Orchestrator as a Service]]"
attendees:
  - "[[Steven]]"
  - Gerard Vivancos
  - Julien Erard
  - Tharun Kumar Reddy Amireddy
tags:
  - daci
  - agent-cells
---
## Preperation
- [ ] Re-read Gerard's Dec 11 reply on the DACI (deploy mechanism vs ECR + Terraform; Platform Agent overlap)
- [ ] Have the [AI Agent Cells SDD](https://newrelic.atlassian.net/wiki/spaces/PF/pages/6498419376) (v3) open for the long-term answer

## Agenda & Files
- [DACI: Where to run internal agents](https://newrelic.atlassian.net/wiki/spaces/PF/pages/6487573065). v24 (Dec 8), status OPEN. The approver is "to be confirmed" and the due date is blank.
- [AI Agent Cells SDD](https://newrelic.atlassian.net/wiki/spaces/PF/pages/6498419376) (v3)
- Slack: [#agent-platform-for-internal-agents thread](https://newrelic.enterprise.slack.com/archives/C0CLE1MU1J8/p1796639616611119)

**Goal:** leave with the DACI decided and updated. The aim is to confirm the answer, not reopen it:
- **Short term:** agents stay where they run today, and no-code agents stay on OaS.
- **Long term:** agents move to their own cells, off the GP cells.
- **Option B:** drop the AgentCore Runtime. The sandbox is the only open part.

### Where we already are
Sources are the Slack thread and the DACI comments.
- **Ashley (Dec 7):** she wants a standard way to run agents, "decoupled from" the GP cell. No one should be able to jump from an agent cell to a product GP cell. US only is fine.
- **Yicheng and Tharun (Dec 7):** if only AgentCore's runtime is used, they'd deploy on GC/CF directly. AgentCore can't reach the internal network without NetEng work. Tharun agreed: PDLC stays on GC, prompt-plus-tools agents go on OaS, and AgentCore would be used only for the sandbox and browser.
- **Gerard (DACI reply, Dec 11):**
  - He prefers an AgentCore *deploy mechanism* over an ECR mirror plus per-team Terraform. The Terraform route means bad UX, AWS keys in team repos, and every team repeating the migration.
  - He doubts pro-code agents that use GHE can work on AgentCore.
  - DPT's Platform Agent already covers much of this, and he's working on letting teams add their own agents to it.
- **Ashley (Dec 11):** "look at what the best runtime is … We can do network work if needed. We can also run directly on CF." She wants a short-term and a long-term plan.
- **Steven (Dec 11):** the runtime can vary by use case, but the deploy pattern should be the same. Short term, agents stay where they are. Long term, all agents go to agent cells and nothing runs in GP cells.
- **Ashley (Dec 11):** "This makes sense … all agents should not go in one cell type." This is the basis for the SDD's separate Agent and Sandbox cells.

### 1. Definitions & scope (~10 min)
- **Internal agent:** New Relic builds and runs it for its own work, and doesn't offer it to customer orgs. Ashley: "this is just for internal agents."
- **No-code agent:** a prompt plus tools from the catalog, run by OaS.
- **Pro-code agent:** the team owns the loop and the code, for example to tune accuracy before automating end to end.
- **Untrusted:** code a model writes and pages a browser opens, not the agent's own code. This answers Ashley's "this will be our own code" comment.
- **"Production":** breaking it has a big impact, so it gets production reliability and on-call. It isn't customer-facing.
- **Check:** the SDD says "OaS runs customer facing agents in GP Cells". Confirm that those are out of scope for this DACI.

### 2. Agent inventory (~10 min)

| Agent                                           | Kind                    | Runs today                                      | Needs                                                                           |
| ----------------------------------------------- | ----------------------- | ----------------------------------------------- | ------------------------------------------------------------------------------- |
| PDLC code review (`nr-code-review-ci`)          | Pro-code                | A CI step through GC                            | A machine per run (checks out code)                                             |
| PDLC CDD review (`eng-design-doc-review-agent`) | Pro-code                | A GC service in a GP cell, over streamable HTTP | Internal docs, Nerd Completion                                                  |
| DPT `platform-agent`                            | Pro-code (Go, Temporal) | GC, in staging cells and us-drogue-chute        | It runs `sh -c` over PR content in a workspace container, so it needs a sandbox |
| OaS no-code agents (internal)                   | No-code                 | OaS in GP cells                                 | The tool catalog, and the sandbox later                                         |
| Others? (factory, Bulk Change, …)               |                         |                                                 |                                                                                 |

- **Ask:** does anything need a machine per session, for hours? If nothing does, Option B has no use case.

### 3. Where agents run + sandbox backend (~15 min)

|                                  | Proposal to confirm                                                                                                                            | Why                                                                                                                         |
| -------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| **Short term**                   | Pro-code agents stay as GC services where they run today. No-code agents stay on OaS                                                           | Nothing has to be built first. Tharun, Yicheng and Steven said this in Slack                                                |
| **Long term**                    | All agents move to agent cells, separate from GP, by changing their deploy target                                                              | Ashley's ask. The design is in the SDD                                                                                      |
| **Option B (AgentCore Runtime)** | Drop it                                                                                                                                        | No inventory item needs it, it's a second deploy path, it needs NetEng work, and Gerard doubts GHE works from it            |
| **Option D (Platform Agent)**    | Ask Gerard whether it's a runtime option or an agent that runs in an agent cell like any other                                                 | If teams can add agents to it, it may be a host *inside* Option A                                                           |
| **Sandbox backend**              | Self-hosted, in a separate Sandbox cell, with no AgentCore (the SDD). The isolation runtime is chosen later with Container Fabric and Security | Nothing leaves New Relic, there's no second vendor, and it matches ProdEng's view that untrusted code needs its own account |

- **Open point:** the DACI still says "AgentCore's sandbox and browser as tools" under both options. Is AgentCore's sandbox acceptable as a stopgap until the Sandbox cell exists, or do we go without a sandbox until then? `platform-agent` keeps running `sh -c` as it does today either way. Steven leans towards no AgentCore, not even as a stopgap.

### 4. How agents are deployed + created in GC (~10 min)
- **Pro-code agents ship as GC services.** `deploy_mechanism: agent` already exists in GC (`app/deploymechanism/agent.go`, which wraps the Kubernetes mechanism).
  - Gerard: is this the path?
  - Does it need anything for agent cells, such as default-deny namespaces or a runtime per cell type? This is SDD question 7.
- **The per-team Terraform/ECR path goes away** with Option B, which resolves Gerard's objection.
- **How agents are declared in GC** (a dedicated repo, a GC service type, or a GC resource/kind) belongs to the **new** companion DACI, "How agents are declared and built in Grand Central". Decide who drives it. Do we even need this now?
- **The template and shared library** from the DACI's action items are needed whichever option wins.

### 5. Decisions, owners, next steps (~5–10 min)

| Decision                                                               | Agreed? |
| ---------------------------------------------------------------------- | ------- |
| Option A, short and long term as above                                 |         |
| Drop Option B (AgentCore Runtime)                                      |         |
| Sandbox: a self-hosted Sandbox cell; AgentCore as a stopgap, yes or no |         |
| Platform Agent: inside Option A, or separate                           |         |
| DACI approver (now "to be confirmed"). Proposed: Ashley                |         |

## Notes
* 



![[Meetings Action Items.base]]

##### Confluence/Google Doc Template
###### Purpose
Decide the "Where to run internal agents" DACI.
###### Inputs
The DACI (v24) and its comments, the Slack thread, and the AI Agent Cells SDD (v3).
###### Questions to answer
- Is anything in the inventory a use case for Option B?
- Is Platform Agent a runtime option, or a host inside Option A?
- AgentCore's sandbox as a stopgap: yes or no?
###### Decisions needed
- Option A, short and long term.
- Drop Option B.
- The sandbox backend.
- The approver.
###### Next steps / owners
- **Tharun:** update the DACI (outcome, Option B removed, the sandbox section, short- and long-term plans, a link to the SDD), and set the approver and due date.
- **Gerard:** confirm the GC path for agents in agent cells (SDD question 7), and advise on the declaration DACI.
- **TBD:** drive the declaration DACI.
- **Steven:** the SDD's approver and reviewers, and ProdEng's view on the two cell types (SDD question 1).
- **Matt / Yashpal:** the template and shared library.
- **Steven or Tharun:** post the outcome in #agent-platform-for-internal-agents for Ashley.


Notes:
* Security, how do we manage security of agents.
	* Secrets
* Highlight options between A vs B, security Isolation between Agents, Management of Secrets, MCP Tools
* What types of agents?
	* Interactive vs. Non-Interactive (Automation)
* Gerard: Login to New Relic, from there, start running agent flows.
	* How are we expected to interact with the Agent?
	* User Experience matters -- We cannot depend on the thing that we are deploying.
* Tasks that are more suited to exist, rather that interact with New Relic? Like, we don't want to depend on New Relic at all.
	* Tharun: Agents we are trying to onboard could be New Relic Product Agents as well 
* S2S is kinda broad, so might have some issues.

* Gerard: If we already have these capabilities, how do we manage this?

* To some degree


cells
* Different usecases
	* stateful vs stateless
* Building out agents and taggint hem wit metadata -- A2A*
	* Start out with Metadata
		* There is no current way to validate some sort of metadata attached to a deployment.
			* Maybe question for Gerard, not too hard.
* Agent 2 Agent might be a bit of a stretch.
	* Do we even want this? There are probably some issues. 
* As of today, people just want simple agents that can achieve or atuomate very simple tasks.
	* or asked by leadership to build that kinda stuff
* Chuck might be working on the Sandbox
* Developer Platform also has Test + Eval Framework
	* Devs responsibility to define eval cases + ground truth
	* already available
* who owns the cell? developer platform should own it

Serverless Primitve for Sandboxes

talk to them about cell types
1. prod traffic with prod/staging
2. pdlc 
3. one internal only

### Ashley meeting: action items
*Added from Steven's summary; the full transcript is pending. The notes above this section are from the Yicheng meeting.*
- **Cell ownership (Steven):** our team owns the cell recipe and its maintenance.
- [ ] **Steven:** talk to Nathan Humbert (Principal SWE) about how S2S works for OaS plus cells.
- [ ] **Steven:** start the cell build requests in #cell-arch.
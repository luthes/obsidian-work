---
date: 2026-12-14
type: Meeting
meetingType: general
summary: Yicheng prefers dedicated agent cells over AgentCore. First step is AI agent tagging on deployments; GC blocks untagged services that call Nerd Completion.
teams:
  - AI Platform (OaS)
  - AI-PDLC
projects:
  - "[[Orchestrator as a Service]]"
attendees:
  - "[[Steven]]"
  - Yicheng Shen
tags:
  - agent-cells
  - eval
---
## Preperation
- [x] Prepare for Meeting

## Agenda & Files
- [AI Agent Cells SDD](https://newrelic.atlassian.net/wiki/spaces/PF/pages/6498419376)
- [DACI: Where to run internal agents](https://newrelic.atlassian.net/wiki/spaces/PF/pages/6487573065)

## Notes
*From the meeting summary.*

**Agent platform and cells**
- AgentCore doesn't fit the standard deploy patterns or the Terraform workflows.
- GP cells are a security risk for autonomous pro-code agents.
- Dedicated agent cells are a secure, scalable home for the different kinds of agent workload.
- The future sandbox is air-gapped and returns output artifacts.

**Integrations and eval**
- Internal agents use the existing persistence layers. External agents need knowledge-graph integrations.
- Developer Platform has an evaluation framework that can block regressions in CI/CD at deploy.

### Action items
- [ ] **Yicheng:** send the evaluation framework docs to Steven.
- [ ] **Steven:** forward them to Manny for testing.
- [ ] **Group:** implement AI agent tagging (deployment metadata) as the first step of the cell strategy.
- [ ] **Developer Platform:** build GC deploy-blocking for services that call Nerd Completion endpoints without the right AI agent tags.

### What this changes
- **The eval gate may already exist.** The deck's Monitoring & Eval slide says pro-code agents "have no equivalent yet". Developer Platform's framework might be that equivalent. Check the docs when they arrive.
- **Tagging is new.** Neither the SDD nor the deck has "tag agents first" or a GC block on Nerd Completion calls. That block would be the enforcement point for "no agent without monitoring and eval".



![[Meetings Action Items.base]]

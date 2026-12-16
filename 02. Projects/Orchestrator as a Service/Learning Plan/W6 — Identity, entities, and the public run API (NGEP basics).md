---
type: learning-week
project: "[[Orchestrator as a Service]]"
week: W6
phase: Phase 1 — ~5 h/wk
status: todo
started:
finished:
tags: [oaas/learning]
---
# W6 — Identity, entities, and the public run API (NGEP basics)

## External resources
- [ ] [[A2A protocol v1.0]] 🆕 (1.0 h)
- [ ] [[DeepLearning.AI — A2A The Agent2Agent Protocol]] 🎥 (1.5 h)

## Internal (NR)
- CDD: System Identity for Outbound Authentication ([CF/PF/6090523236](https://newrelic.atlassian.net/wiki/spaces/PF/pages/6090523236)) · CDD: CRUD APIs for AI Entities ([CF/PF/5472256304](https://newrelic.atlassian.net/wiki/spaces/PF/pages/5472256304)) · Autopilot (NrAiAgentEntity) Onboarding NGEP (GitHub & A2A) Schema ([CF/AppInt/6250364977](https://newrelic.atlassian.net/wiki/spaces/AppInt/pages/6250364977)) · Entity Platform – North Star architecture FY27 ([CF/ENTITY/5925371905](https://newrelic.atlassian.net/wiki/spaces/ENTITY/pages/5925371905))

## Exercise
- [ ] Use NerdGraph to create, read and delete an `NR_AI_AGENT` entity in staging. Then work out how an alert-triggered run (which has no user) gets credentials under System Identity.

## Architect question
> Is the NGEP entity the source of truth for agent config, or do the blueprint repo and NGEP drift apart?

**My answer:**


## Feeds into
- [[OaaS Review Index]] · roadmap decisions

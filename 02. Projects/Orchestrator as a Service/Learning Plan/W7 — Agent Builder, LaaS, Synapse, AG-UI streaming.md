---
type: learning-week
project: "[[Orchestrator as a Service]]"
week: W7
phase: Phase 2 — ~8 h/wk
status: todo
started:
finished:
tags: [oaas/learning]
---
# W7 — Agent Builder, LaaS, Synapse, AG-UI streaming

## External resources
- [ ] [[AG-UI events and Deep Agents AG-UI]] (1.5 h)
- [ ] [[Pluralsight — Agentic AI with LangGraph]] 🎥 (0.3 h)
- [ ] [[LangChain Academy — Ambient Agents with LangGraph]] 🎥 (3.0 h)
- [ ] [[LangChain Academy — Building and Deploying Managed Agents]] 🎥 🆕 (2.0 h)
- [ ] [[Pluralsight — LangGraph]] 🎥 🆕

## Internal (NR)
- CDD: LangGraph as a Service ([CF/PF/5929730196](https://newrelic.atlassian.net/wiki/spaces/PF/pages/5929730196)) · CDD – Agent Builder ([CF/PF/5975867599](https://newrelic.atlassian.net/wiki/spaces/PF/pages/5975867599)) · CDD: NRAI-Synapse Public Agent Run Streaming API ([CF/PF/6154911921](https://newrelic.atlassian.net/wiki/spaces/PF/pages/6154911921)) · NRAI proxy service (nrai-synapse) ([CF/PF/4661477986](https://newrelic.atlassian.net/wiki/spaces/PF/pages/4661477986)) · Nrai-synapse Local Setup Guide ([CF/PF/5526913325](https://newrelic.atlassian.net/wiki/spaces/PF/pages/5526913325)) · Sub-Agent Registration Guide ([CF/KOT/5511250172](https://newrelic.atlassian.net/wiki/spaces/KOT/pages/5511250172))

## Exercise
- [ ] Run nrai-synapse locally and stream one run of `aiAgentsRun`. Map its SSE events onto the AG-UI event types and list the events that are missing.

## Architect question
> Once `aiAgentsRun` is GA, the breaking-change protocol freezes it. Is the event schema ready for that?

**My answer:**


## Feeds into
- [[OaaS Review Index]] · roadmap decisions

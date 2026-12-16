---
type: learning-week
project: "[[Orchestrator as a Service]]"
week: W3
phase: Phase 1 — ~5 h/wk
status: todo
started:
finished:
tags: [oaas/learning]
---
# W3 — Interrupts-HITL, subgraphs, Send, multi-agent patterns

## External resources
- [ ] [[LangGraph Interrupts, Subgraphs and Send]] (1.5 h)
- [ ] [[LangChain Multi-agent patterns]] (1.0 h)
- [ ] [[Don't Build Multi-Agents vs Anthropic multi-agent research]] (1.0 h)
- [ ] [[Why Do Multi-Agent LLM Systems Fail]] 🆕 (1.0 h)

## Internal (NR)
- SRE Orchestration Service — Agents & Tools ([CF/PF/6116900914](https://newrelic.atlassian.net/wiki/spaces/PF/pages/6116900914)) · Autopilot Agent Orchestration – Multi-Pattern with Shared Primitives ([CF/AppInt/6379176365](https://newrelic.atlassian.net/wiki/spaces/AppInt/pages/6379176365)) · Sre-Orchestration-Service Routing to Autopilot K8s Agent ([CF/KOT/5678792842](https://newrelic.atlassian.net/wiki/spaces/KOT/pages/5678792842))

## Exercise
- [ ] Build a minimal supervisor that has 3 subagents wrapped as tools and fans out with `Send`. Compare it with how SRE orchestration wraps its 10 YAML subagents as `StructuredTool`s, looking at context isolation and parallelism.

## Architect question
> Does "multi-pattern" need one runtime with many graphs, or is it several runtimes in disguise?

**My answer:**


## Feeds into
- [[OaaS Review Index]] · roadmap decisions

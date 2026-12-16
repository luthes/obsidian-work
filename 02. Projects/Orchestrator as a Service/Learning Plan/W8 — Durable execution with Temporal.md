---
type: learning-week
project: "[[Orchestrator as a Service]]"
week: W8
phase: Phase 2 — ~8 h/wk
status: todo
started:
finished:
tags: [oaas/learning]
---
# W8 — Durable execution with Temporal

## External resources
- [ ] [[Temporal 101 with Python]] 🎥 (3.0 h)
- [ ] [[How to Build a Durable AI Agent with Temporal and Python]] (2.0 h)
- [ ] [[LangGraph Plugin adds Durable Execution]] (0.5 h)
- [ ] [[Long-horizon agents and durable execution]] 🆕 (1.0 h)

## Internal (NR)
- [WIP] Temporal Cost Analysis – Agent Builder ([CF/PF/5641076746](https://newrelic.atlassian.net/wiki/spaces/PF/pages/5641076746)) · repo [ai-platform/oas-executor-service](https://source.datanerd.us/ai-platform/oas-executor-service) · repo [ai-platform/agent-builder](https://source.datanerd.us/ai-platform/agent-builder)

## Exercise
- [ ] Kill the worker in the middle of a run in agent-builder (Temporal) and do the same in a checkpointer-only LangGraph run. Record what resumes, what re-runs, and what gets billed twice.

## Architect question
> Do we need both Temporal and LangGraph checkpoints, or does one layer own retries?

**My answer:**


## Feeds into
- [[OaaS Review Index]] · roadmap decisions

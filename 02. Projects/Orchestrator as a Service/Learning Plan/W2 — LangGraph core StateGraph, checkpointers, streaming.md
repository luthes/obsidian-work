---
type: learning-week
project: "[[Orchestrator as a Service]]"
week: W2
phase: Phase 1 — ~5 h/wk
status: todo
started:
finished:
tags: [oaas/learning]
---
# W2 — LangGraph core StateGraph, checkpointers, streaming

## External resources
- [ ] [[LangChain Academy — Introduction to LangGraph]] 🎥 (3.0 h)
- [ ] [[LangGraph Persistence and Streaming]] (1.0 h)
- [ ] [[Pluralsight — Introduction to LangGraph]] 🎥 (0.25 h)

## Internal (NR)
- SRE Orchestration Service — Architecture & Planning/Execution Flow ([CF/AU/5730795681](https://newrelic.atlassian.net/wiki/spaces/AU/pages/5730795681)) · SRE Orchestrator Service – Local Set Up ([CF/DATA/6262227238](https://newrelic.atlassian.net/wiki/spaces/DATA/pages/6262227238)) · repo [Alerting/sre-orchestration-service](https://source.datanerd.us/Alerting/sre-orchestration-service)

## Exercise
- [ ] Run sre-orchestration-service locally, following the Local Set Up guide and its Apple-Silicon note. Trace one query through its five phases (pre-plan → plan → route → execute → summarize), then rebuild the same skeleton as a ~100-line StateGraph that uses `MemorySaver` and `stream_mode="updates"`.

## Architect question
> Which state survives a pod restart today: the checkpointer, Redis, or nothing?

**My answer:**


## Feeds into
- [[OaaS Review Index]] · roadmap decisions

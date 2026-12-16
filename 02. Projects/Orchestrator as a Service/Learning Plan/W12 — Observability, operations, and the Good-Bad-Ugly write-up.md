---
type: learning-week
project: "[[Orchestrator as a Service]]"
week: W12
phase: Phase 2 — ~8 h/wk
status: todo
started:
finished:
tags: [oaas/learning]
---
# W12 — Observability, operations, and the Good-Bad-Ugly write-up

## External resources
- [ ] [[OTel GenAI agent observability]] 🆕 (1.5 h)
- [ ] [[12-Factor Agents]] (1.0 h)

## Internal (NR)
- Agentic platform runbook ([CF/PF/4377183290](https://newrelic.atlassian.net/wiki/spaces/PF/pages/4377183290)) · IMS 15824/15825 ([CF/INCMGMT/6386516557](https://newrelic.atlassian.net/wiki/spaces/INCMGMT/pages/6386516557)) · IMS 15387 ([CF/INCMGMT/6269240916](https://newrelic.atlassian.net/wiki/spaces/INCMGMT/pages/6269240916)) · IMS 15447 ([CF/INCMGMT/6270157015](https://newrelic.atlassian.net/wiki/spaces/INCMGMT/pages/6270157015)) · Contributing to Autopilot ([CF/AppInt/5460590703](https://newrelic.atlassian.net/wiki/spaces/AppInt/pages/5460590703))

## Exercise
- [ ] For each IMS retro, find which spans and attributes would have cut detection time. Check whether the runs emit `invoke_agent`/`execute_tool` spans with `gen_ai.*` attributes.

## Architect question
> Is a run debuggable end to end (Synapse → OaS → tool) from a single trace ID?

**My answer:**


## Feeds into
- [[OaaS Review Index]] · roadmap decisions

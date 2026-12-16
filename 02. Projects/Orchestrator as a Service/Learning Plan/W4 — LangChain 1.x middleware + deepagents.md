---
type: learning-week
project: "[[Orchestrator as a Service]]"
week: W4
phase: Phase 1 — ~5 h/wk
status: todo
started:
finished:
tags: [oaas/learning]
---
# W4 — LangChain 1.x middleware + deepagents

## External resources
- [ ] [[LangChain v1 release notes and Middleware]] (1.0 h)
- [ ] [[LangChain Academy — Introduction to Deep Agents]] 🎥 (2.0 h)
- [ ] [[Deep Agents overview]] (0.5 h)
- [ ] [[Deep Agents skills revamp and Managed Deep Agents]] 🆕 (1.0 h)
- [ ] [[Anthropic harness posts (long-running agents)]] 🆕 (1.0 h)

## Internal (NR)
- CDD: Onboarding Multi-Agent Orchestrators onto the Deepagents Runtime ([CF/PF/6072140037](https://newrelic.atlassian.net/wiki/spaces/PF/pages/6072140037)) · case study, Onboarding the SRE Orchestrator onto the Deepagents Runtime ([CF/PF/6072271209](https://newrelic.atlassian.net/wiki/spaces/PF/pages/6072271209)) · CDD: Agent Runtime, Packaging & Dependency Isolation ([CF/PF/6024134663](https://newrelic.atlassian.net/wiki/spaces/PF/pages/6024134663)) · repos [ai-platform/oas-middleware-registry](https://source.datanerd.us/ai-platform/oas-middleware-registry), [ai-platform/oas-blueprints](https://source.datanerd.us/ai-platform/oas-blueprints)

## Exercise
- [ ] Write a `create_agent` middleware with PII-scrub (`after_model`) and an audit log (`wrap_tool_call`). Package it the way oas-middleware-registry expects, then load one oas-blueprint with `create_deep_agent`.

## Architect question
> Is team-supplied middleware a supply-chain and isolation risk for the shared runtime?

**My answer:**


## Feeds into
- [[OaaS Review Index]] · roadmap decisions

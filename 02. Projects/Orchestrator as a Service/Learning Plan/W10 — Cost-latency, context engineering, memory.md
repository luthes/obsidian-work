---
type: learning-week
project: "[[Orchestrator as a Service]]"
week: W10
phase: Phase 2 — ~8 h/wk
status: todo
started:
finished:
tags: [oaas/learning]
---
# W10 — Cost-latency, context engineering, memory

## External resources
- [ ] [[Prompt caching and context engineering]] (1.5 h)
- [ ] [[LLM routing (RouteLLM and 2026 survey)]] 🆕 (2.0 h)
- [ ] [[Agent memory (Anthropic, survey, Zep)]] 🆕 (2.0 h)
- [ ] [[A Survey of Context Engineering for LLMs]] 🆕 (1.0 h)
- [ ] [[DeepLearning.AI — Long-Term Agentic Memory with LangGraph]] 🎥 (2.0 h)

## Internal (NR)
- Optimizing Autopilot Latency and Token ([CF/AppInt/5962235948](https://newrelic.atlassian.net/wiki/spaces/AppInt/pages/5962235948)) · nerd-completion — Architecture Overview ([CF/PF/5587042593](https://newrelic.atlassian.net/wiki/spaces/PF/pages/5587042593)) · AI Context Management V2 IDD ([CF/PF/5861409493](https://newrelic.atlassian.net/wiki/spaces/PF/pages/5861409493)) · Onboarding – Memory + RAG ([CF/PF/5920030926](https://newrelic.atlassian.net/wiki/spaces/PF/pages/5920030926)) · repo [crg/context-management](https://source.datanerd.us/crg/context-management)

## Exercise
- [ ] Measure cache-hit rate and tokens per phase for 10 SRE runs through nerd-completion. Reorder the prompt so it puts static content first, then report the delta.

## Architect question
> Should routing and caching live in nerd-completion, as a platform concern, or inside each agent?

**My answer:**


## Feeds into
- [[OaaS Review Index]] · roadmap decisions

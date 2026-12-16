---
type: learning-week
project: "[[Orchestrator as a Service]]"
week: W11
phase: Phase 2 — ~8 h/wk
status: todo
started:
finished:
tags: [oaas/learning]
---
# W11 — Security

## External resources
- [ ] [[OWASP LLM and Agentic Top 10s]] (2.5 h)
- [ ] [[Prompt-injection defenses (patterns, CaMeL, lethal trifecta)]] (2.5 h)
- [ ] [[GenAI and Agentic AI Exploit Roundup]] 🆕 (0.5 h)
- [ ] [[Pluralsight — OWASP Top 10 for LLMs]] 🎥 (0.5 h)

## Internal (NR)
- CDD: Agent Onboarding Service (oas-api-service) ("the security boundary") ([CF/PF/6212911263](https://newrelic.atlassian.net/wiki/spaces/PF/pages/6212911263)) · Action Registry CDD ([CF/AppInt/6242664997](https://newrelic.atlassian.net/wiki/spaces/AppInt/pages/6242664997)) · repo [ai-platform/oas-api-service](https://source.datanerd.us/ai-platform/oas-api-service)

## Exercise
- [ ] Threat-model one Autopilot path against the lethal trifecta: private NRDB data + untrusted alert text + Jira/GitHub write. Check which actions the Action Registry and the oas-api allowlist actually gate.

## Architect question
> Where is the single place an agent's tool permissions are decided and audited?

**My answer:**


## Feeds into
- [[OaaS Review Index]] · roadmap decisions

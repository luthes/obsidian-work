---
type: learning-week
project: "[[Orchestrator as a Service]]"
week: W5
phase: Phase 1 — ~5 h/wk
status: todo
started:
finished:
tags: [oaas/learning]
---
# W5 — MCP spec, elicitation, auth, tool design

## External resources
- [ ] [[MCP spec 2026-07-28]] (2.0 h)
- [ ] [[MCP 2026-07-28 changelog]] 🆕 (0.5 h)
- [ ] [[Writing effective tools and Code execution with MCP]] 🆕 (1.0 h)
- [ ] [[Pluralsight — Model Context Protocol (MCP)]] 🎥 (2.0 h)

## Internal (NR)
- CDD: Tools, Skills & MCP Servers ([CF/PF/6053626238](https://newrelic.atlassian.net/wiki/spaces/PF/pages/6053626238)) · MCP Gateway IDD ([CF/PF/6217170982](https://newrelic.atlassian.net/wiki/spaces/PF/pages/6217170982)) · Integrating an External MCP Server with SRE Orchestration ([CF/AppInt/6252003360](https://newrelic.atlassian.net/wiki/spaces/AppInt/pages/6252003360)) · Onboarding: adding a technology, tool or agent to Autopilot and NR MCP ([CF/INST/6415352371](https://newrelic.atlassian.net/wiki/spaces/INST/pages/6415352371))

## Exercise
- [ ] Build a FastMCP server with one tool that uses elicitation. Point the local sre-orchestration-service at it, using the per-customer URL+credential flow from the integration page.

## Architect question
> Does the Gateway enforce authz per tool call, or does it only authenticate the connection?

**My answer:**


## Feeds into
- [[OaaS Review Index]] · roadmap decisions

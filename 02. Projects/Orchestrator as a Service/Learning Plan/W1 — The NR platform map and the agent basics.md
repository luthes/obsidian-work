---
type: learning-week
project: "[[Orchestrator as a Service]]"
week: W1
phase: Phase 1 — ~5 h/wk
status: todo
started:
finished:
tags: [oaas/learning]
---
# W1 — The NR platform map and the agent basics

## External resources
- [ ] [[Building effective agents]] (1.0 h)
- [ ] [[Scaling Managed Agents with stable interfaces]] 🆕 (0.5 h)
- [ ] [[ReAct paper]] (1.0 h)
- [ ] [[State of Agent Engineering]] 🆕 (0.5 h)
- [ ] [[Pluralsight — GenAI Orchestration and Agent Patterns]] 🎥 (2.0 h)

## Internal (NR)
- OaS IDD ([CF/PF/6159958120](https://newrelic.atlassian.net/wiki/spaces/PF/pages/6159958120)) · Agentic Platform Entities and APIs ([CF/PF/4341531643](https://newrelic.atlassian.net/wiki/spaces/PF/pages/4341531643)) · DACI: Build the generic orchestrator from Autopilot ([CF/~712020bdeff3fd085d407b8ff12c0f8b374e64/6259179659](https://newrelic.atlassian.net/wiki/spaces/~712020bdeff3fd085d407b8ff12c0f8b374e64/pages/6259179659)) · Proposal – Orchestrator as a Service ([CF/~712020bdeff3fd085d407b8ff12c0f8b374e64/6247219622](https://newrelic.atlassian.net/wiki/spaces/~712020bdeff3fd085d407b8ff12c0f8b374e64/pages/6247219622))

## Exercise
- [ ] Draw one diagram that covers the chain Synapse → OaS (api/executor) → agent runtime → MCP tools → nerd-completion. Label each box with its owning team and repo.

## Architect question
> Is OaS a *product* that has users and a contract, or a shared codebase? Who are its customers?

**My answer:**

#### Questions from Content
1. Tree of Thought vs. Chain of Thought vs. ReAct
2. Peer to Peer Collaboration Patterns + Multi-agent Collaboration Pattenrs, how does this apply to what we're workign on with the Orchestration as a Serivce
   
> OaS is a configurable platform with a fixed set of options rather than a Unix-style toolkit. It's good enough for most product agents. It won't support agents that need a novel reasoning shape until custom steps can live outside the platform. Three changes would get it there:
> 
> 1. Make custom steps pluggable: load `function` handlers and loop strategies from versioned packages, the way middleware already comes from `oas-middleware-registry`, instead of an in-process table.
> 2. Reject what isn't implemented: a blueprint using a declared-but-ignored field should fail to load rather than silently doing nothing.
> 3. Make reasoning shapes first-class: let a pipeline be a node in another pipeline, let an agent choose its loop (ReAct, plan-execute, critic), and add handoff alongside supervisor delegation.
> 
> That would extend roadmap decision D1 (one engine): the engine provides the primitives and teams supply the strategies. Want it added to the review and roadmap?

## Feeds into
- [[OaaS Review Index]] · roadmap decisions

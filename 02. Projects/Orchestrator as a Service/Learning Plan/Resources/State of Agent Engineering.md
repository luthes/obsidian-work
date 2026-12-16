---
type: learning-resource
project: "[[Orchestrator as a Service]]"
week: "[[W1 — The NR platform map and the agent basics]]"
kind: report
format: reading
url: https://www.langchain.com/state-of-agent-engineering
hours: 0.5
new_in_refresh: true
status: todo
rating:
started:
finished:
tags: [oaas/learning]
---
# State of Agent Engineering

**From the plan:** LangChain, *State of Agent Engineering* (survey Nov–Dec 2025, 1,340 respondents; page dated Jun 12 2026): <https://www.langchain.com/state-of-agent-engineering> (0.5 h, H)

**Links:** [link 1](https://www.langchain.com/state-of-agent-engineering)

## Why it matters for OaaS
- 1,340 respondents, surveyed Nov 18–Dec 2 2025. 63% work in tech and 49% at companies under 100 people, so it skews toward startups and LangChain users.
- 57% have agents in production (67% at 10k+ orgs). **Quality is the #1 blocker (32%)**, then latency (20%); for 2k+ orgs, **security is #2 (24.9%)**. Cost concerns are falling.
- 89% have observability, 62% full tracing; **offline evals 52%, online evals 37%**. Evaluation: human review 60%, LLM-as-judge 53%.
- More than 75% use multiple models and route by complexity/cost/latency; 57% don't fine-tune.
- **For us:** NR is in the enterprise profile, where quality plus security are the blockers. That supports investing in evals (our weakest area) and identity/authz (D5) over cost work. Multi-model routing is the norm, which counters Opus on every tier.

## Key takeaways
- 

## Highlights
> Readwise synced highlights for this source land in `Readwise/`. Link them here with a wikilink to the synced note once they sync.

## How it applies to our code
- Repo / file:
- Finding it supports or contradicts in the [Good/Bad/Ugly review](file:///Users/sluther/.hermes/assistant/reviews/orchestration/platform-review-gbu.html):

## Questions
-

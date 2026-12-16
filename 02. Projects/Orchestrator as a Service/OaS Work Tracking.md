---
type: note
project: Orchestrator as a Service
date: 2026-11-19
tags: [oaas, jira, tracking]
---
# OaS Work Tracking

Full page: `~/.hermes/assistant/reviews/orchestration/oas-work-tracking.html`

## Jira
- Epic [NR-618237](https://new-relic.atlassian.net/browse/NR-618237), Orchestrator as a Service (ARaaS). Matt Olsen, MIND. Backlog, "On Track", target **2026-12-18**, 355.5 pts. Weekly Flight Deck updates are posted as comments.
- MonA intake spike: [NR-652138](https://new-relic.atlassian.net/browse/NR-652138) (Ammar Hameed), plus GROW page 6437602520.
- Open P1 features: NR-618255 (SRE on OaS test; its AC needs restart-safe checkpoints), NR-624217, NR-630210, NR-618276 (identity stories NR-618355–58 unassigned).
- Onboarding: NR-622464 (94 pts, 22 Backlog stories NR-630127–50).
- Cancel bug: [NR-652386](https://new-relic.atlassian.net/browse/NR-652386) (Synapse cancel never reaches orchestration).

## No tickets yet
- Postgres checkpointing on (PR #115 merged, not configured), prune job
- Stateless executor / multi-pod / HPA
- Blueprint version pinning (cross-pod race)
- Thread ownership on resume/delete
- OaS entitlement routing (`agentAccess` / blueprint `access.entitlements`)

## Notes
- Every open Feature's target end (Oct 23 to Nov 15) has passed.
- The GROW page calls the executor "stateless". That's wrong.
- The executor **does** forward the caller's credential to MCP servers (`registry/mcp.py`).
- The IDD says the executor refuses orgs without an onboarding record. That isn't in the code.

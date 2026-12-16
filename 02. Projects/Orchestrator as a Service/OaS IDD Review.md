---
tags: [oas, review, idd]
date: 2026-11-23
source: https://newrelic.atlassian.net/wiki/spaces/PF/pages/6159958120
---
# OaS IDD Review

Full review (HTML): `~/.hermes/assistant/reviews/orchestration/oas-idd-review.html`

**IDD:** Orchestrator as Service (OaS) IDD. DRAFT v8, last edited 2026-09-28 (Tharun). Architect Jayaram; STL Matt.

## TL;DR
- A September design the code has outrun. About half its mechanisms were built differently or not at all: Terraform provider, single `ai-agents` repo, Resolve API, NrAiAgent, AiAgentRun, org governance, SI-as-actor.
- It says the executor "is stateless". That only started becoming true 2026-11-23 (executor #122–#126: Postgres checkpoints, ledger, working context in staging).
- **Contradicts our direction:**
  - MCP (central reviewed registry, by name only)
  - Entitlements (Synapse checks + FCM per org, vs Customer Zero's free users)
  - Identity (SI per org vs code's "act as the caller")
- **Missing:** capacity, threat model, data retention, A2A, prod rollout, ownership. Customer Zero and Teams are empty template text.

## Recommendation
Propose an **IDD v2** (Jayaram owns, Steven reviews) that rewrites the write path, MCP, identity, entitlements, state/scale and telemetry. Until then, code + `oas-blueprints/docs` are the source of truth.

## Open questions
1. Identity model for human-invoked agents: act as the caller, or as an SI?
2. Who owns IDD v2?
3. Per-org governance before Customer Zero? (blocked on AiAgentProfile NGEP type)
4. Pod count: #124 says 4 staging pods; grandcentral.yml `instances: 1`
5. Is AiAgentRun (per-tool-call audit rows) a compliance requirement?

Related: [[OaS Work Tracking]], [[Agents in Your Repo (Grand Central)]]

Redline: [[OaS IDD v2 Redline]] · clean draft: [[OaS IDD v2 (clean)]]

---
type: note
project: Orchestrator as a Service
date: 2026-11-20
tags: [oaas, grand-central, onboarding]
---
# Agents in Your Repo (Grand Central)

Full page: `~/.hermes/assistant/reviews/orchestration/oas-agents-in-your-repo.html`

## How GC works
- `grandcentral.yml`: one per GC project. A project is `org/repo/path`, and sub-folders can be extra projects (multi-project repos build in lockstep).
- `grandcentral/ingressdomains.yml`: `version: gc/alpha1`, `kind: IngressDomain`. GC plans and syncs it to ERS. It's the only GC-native resource kind, and teams can't add kinds. There's no `.grandcentral/` convention.
- Hooks for other services: `build.publish` (+ PR), `test_suites` (required checks), a deploy mechanism service (`begin_deploy` API, "early beta"), or Terraform DMS (spiked: PR plans can read all of `terraform/ai-platform/`).

## Already built (merged Nov 20)
- oas-api-service #47/#48: `POST /api/v1/internal/builds/publish`. The team repo's GC build step calls it. The server checks GC (newest master build, owning team), reads `<path>/agents/<team>/` via the OaS GitHub App, compiles, checks gates and ownership, then publishes and syncs Ask AI. PR builds are dry runs. No secret in the team repo.
- Template: `ai-platform/oas-agent-template`. First real repo: `ai-platform/oas-all-agents` (GC 16518).
- Open: #49 (alias AI Platform→mind), #50 (drop the `OAS_PLATFORM_TOKEN` Vault requirement).

## Gaps
- G8: a repo with 2 GC projects gets a 409, and the CLI doesn't send `project_id`. This blocks the API-repo case.
- G1: fixed `agents/` location; add `grandcentral/agents/`.
- G2: one repo per team; make ownership per agent.
- G3: staging only, no promotion or rollback.
- G4: build lockstep.
- G5: setup cost.
- G6: aliases are an env var.
- G7: YAML/MD only. That's fine.

## Proposed design (rev 2)
- Agents are a `grandcentral/` resource, like `ingressdomains.yml`: `grandcentral/agents/<agent>/agent.yaml` (+ prompts/, skills/, examples/). No sub-project, no `oas.yaml`, no build step, no Vault secret.
- Inferred from the repo's existing GC project:
  - team from `identity.owning_team` (catalog API `teamName`; already done today)
  - Team Store key by lookup
  - channel from `slack_channel`
  - agent id = `<team>/<folder>`
  - region from environments
- Trigger: OaS GitHub App webhooks (push/PR). The PR gets a Check Run; a merge publishes to staging, and production is gated.
- Option B later: a GC-native `kind`, built with the Tools team. Shape the OaS API like IngressDomain plan/sync/prune.
- Changes C1–C9. Phases: P1 layout + inference (~1 wk), P2 webhooks + Check Runs (~1–2 wk), P3 prod/rollback.

## Rev 3: native kind is the target (2026-11-20)
- Grand Central's IngressDomain is built in `tools/grand-central/app/ingressdomain`:
  - a resource model (`gc/alpha1`, `kind: IngressDomain`)
  - reads `<path>/grandcentral/ingressdomains.yml` from master
  - Plan/Sync/Delete against ERS, with a snapshot table for "prunnable"
  - authz + break-glass + change record
  - added in PR #2879 (Oct 2023)
- `resource/collector.go:60`: "In the future it should process configuration files containing resources".
- Plan:
  - P0: the template as a bridge
  - P1: an OaS backend API (validate/plan/sync/delete)
  - P2: talk to Tools, then an openspec proposal (`openspec/changes/add-agent-resources`)
  - P3: GC build
  - P4: prod/identity
- Agent tiers:
  1. declarative YAML
  2. code in the team's MCP server, in the same repo
  3. external runtime (registered, not run)

## AI Hub (Tools; achatterjee)
- A catalog in Developer Platform: agent (service/slash_command/plugin/skill), mcp_server, documentation.
- Items come from a register wizard (repo path, endpoint, auto-approve for agents) or a push sync of `commune/claude-plugin-marketplace` (16 plugins).
- It doesn't execute agents, and there's no designer in the code (couldn't see the live UI: Okta).
- Discovery overlaps with OaS; runtime doesn't. Pitch: the native kind generalizes their marketplace sync, and OaS agents become runnable AI Hub items. Keep git as the source of truth.
- Ask achatterjee/tools-core first.

---
tags: [oas, onboarding, notes, dx]
started: 2026-11-24
repo: ~/projects/ai-projects/oas/ai-core-platform-agents
---
# OaS Onboarding Notes

Running log while onboarding **AI Core Platform Agents** (`ai-platform/ai-core-platform-agents`, team `ai_core_platform`, Team Store 1307; started as `ai-platform-agents`) as a brand-new customer team. Each item has: what happened, why it matters, and a suggestion. Steven's thoughts are verbatim; findings are from the walkthrough.

## Steven's thoughts

### 2026-11-24: Too many steps; stopped at Grand Central
> That is an absolute ton of steps to create an agent, that's very difficult imo.
>
> [Install the OaS GitHub App] is kinda bad too. There are so many outside dependencies/manual steps for the user to perform, I don't think that's good at all.
>
> I got this to Grand Central, but I think I'm gonna call it there. Also the Github App doesn't show up in Installed GitHub Apps for me to install, only: app-dp-ci-autopilot, GHE NR Service Catalog, GHE-Custom-Properties, New Relic DX-Github, NRDB GitHub Integration PoC. So I think I'm stuck.

**Where it stopped:** repo pushed, Grand Central project registered; blocked on the OaS GitHub App (F18). Not published.

**Count of what a new team does today** (13 steps across 6 systems):
1. Create the repo (GHE)
2. Copy the template and run `bin/oas setup` (CLI)
3. Find a Team Store key (Team Store)
4. Write the agent: `init`, edit, `validate` (CLI)
5. Get an NRAK key into `.env` (NR1)
6. `compile`, then `run` (CLI)
7. Push (GHE)
8. Register the Grand Central project (Grand Central)
9. Install the OaS GitHub App (GHE, needs repo or org admin; F18)
10. Set branch protection (GHE)
11. First publish build (Grand Central)
12. Get listed in Ask AI through a platform PR (F17)
13. Get Mind Testing org access to see or try it (F16)

**What "good" looks like:** one command, `oas onboard`, or none, with the native `grandcentral/agents/` kind from the IDD redline. Grand Central already knows the repo, team and channel. Grand Central already reads repos on push (AI Hub), so no extra App is needed. Ask AI listing and the staging org work by default. The team writes the YAML and merges; nothing else.

### 2026-11-24: Chat mode for local runs (nice to have)
> When I "sim" or "run" an agent locally, I should get a chat interface, so I don't have to keep pressing "up" to create a new message, and we get a full agent conversation. Maybe a nice to have.

**Suggestion:** `bin/oas chat <agent-id>` (or `oas run <id>` with no message) as a REPL. Each turn reuses the thread id, which `oas run` already supports with `--thread ID` and prints as `thread …` at the end of a run, but you have to copy it by hand. Approval gates would show as an approve, reject or edit prompt inline. `/save` would call `oas examples capture` on the conversation, and `/verbose` would toggle tool-call output.

### 2026-11-24: `oas ci check` fails on master for the first push
> oas ci check fails on master (initial agent push): `== Version bump FAIL cannot tell which branch this PR merges into; pass --base origin/<branch> or set OAS_BASE_REF` (2 of 3 checks passed). See F4.

### 2026-11-24: Constant team warning
> I constantly get this message: `bin/oas: team 'ai_core_platform' is not in the platform's catalog.yaml, which is right for a team repo (do not add it): it is added to the local checkout only, so the checks can run. See README.md, Shipping an agent` (on `oas compile ai_core_platform/service_health`). See F12.

### 2026-11-24: CLI distribution and onboarding UX
> For this bin/oas CLI, we should add this to the users PATH on install, maybe we can add it to our NR homebrew so a user can "brew install oas" and just run it from anywhere. Additionally, we should have some onboarding, rather than it just be a CLI.
>
> I know @molsen was talking about having a skill, but we could have oas init run an interactive onboarding, maybe selectors on features (memv2, mcps, etc.). Aside from the interactive mode, you could set it up so that it has an Agent mode, so that if Claude is creating agents from a skill, it can still utilize that CLI with an agent flag oas init --agent or something.

**Suggestions that follow:**
- **`brew install oas`** (NR tap). Today `bin/oas` is a shell wrapper that creates `.oas-platform/venv` and fetches oas-blueprints at the pinned ref into each repo. A global `oas` must still honor each repo's `oas.yaml` pin; it should be a thin launcher that finds the repo root and runs the pinned platform.
- **Interactive `oas init`**: prompts for name, description ("pick me for / not for"), a tool picker over the catalog's MCP servers (with `oas tools` descriptions), memory (Memory V2 middleware), approval gates (offered automatically for mutating tools), skills, and telemetry. It writes a valid agent that passes `validate` on the first try.
- **`--agent` mode**: the same choices as flags or a JSON spec (`oas init --agent --spec spec.json`), with no prompts, machine-readable output (`--json`) and the next commands to run. This complements Matt's skill: the skill teaches Claude *what* to build, and the CLI guarantees it's *valid*.

## Findings from the walkthrough

| #   | Step               | What happened                                                                                                                                                                                                                         | Why it matters                                                   | Suggestion                                                                                                                 |
| --- | ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| F1  | Choose a repo      | "AI Platform" in Grand Central is aliased to `mind` (`team_aliases` in oas-blueprints `catalog.yaml`), so a new repo owned by AI Platform publishes as `mind`, and gets a 409, because `mind` already publishes from `oas-all-agents` | A brand-new team owned by AI Platform cannot onboard             | Move the alias off "AI Platform" (give `oas-all-agents` its own owning team), or don't key aliases on a shared owning team |
| F2  | `bin/oas setup`    | Accepted a placeholder Team Store key (`CHANGE_ME_TEAMSTORE`); `ci check` passes with it                                                                                                                                              | A typo or placeholder ships                                      | Validate the key against Team Store in `setup` and `ci check`, as `validate_teams.py` does for the platform repo           |
| F3  | `bin/oas setup`    | Required Python ≥ 3.12 + PyYAML just to *run* the launcher (system python failed with `No module named yaml`)                                                                                                                         | First command fails on a stock Mac                               | `brew install oas` (see above), or vendor the deps in the launcher                                                         |
| F4  | `bin/oas ci check` | With no remote, fails: "cannot tell which branch this PR merges into"                                                                                                                                                                 | Confusing on day one, before the first push                      | Default to the local default branch, or `HEAD~1`, when there's no origin                                                   |
| F5  | Template           | "Use this template" vs. a local copy: the README assumes the GitHub button                                                                                                                                                            | A team that starts locally has to work out the remote and branch | Document "start locally" (`git archive` + `bin/oas setup` + push)                                                          |
| F6  | `bin/oas init`     | Scaffold is good (agent, example, prompt, starter skill), but the description, prompt and example are placeholders that pass `validate`                                                                                               | A placeholder agent passes CI                                    | Have `validate` reject the scaffold's placeholder strings                                                                  |
| F7  | Platform docs      | `AGENTS.md` still says "checkpoints are in memory today" (no longer true in staging since 2026-11-23) and says only `internal_nr_mcp_server` has mutating tools (`nr_mcp_server` and `monetization_adoption_mcp_server` do too)       | Authors get wrong guidance                                       | Doc fix PR in oas-blueprints                                                                                               |
| F8  | Tool choice        | `oas tools` needs a personal NRAK key; without one, the only list is the catalog's "partial, names-only snapshot"                                                                                                                     | You can't pick tools offline with confidence                     | Publish each server's tool list (names + descriptions) in the catalog or docs                                              |
| F9  | Who can do what    | Repo creation, Grand Central registration, App install and branch protection are web-UI and admin steps, outside the CLI                                                                                                              | Onboarding is half CLI, half clicking                            | One checklist page, or `oas onboard` that checks each step and links to it                                                 |
| F11 | Rename | Renaming a team after setup is manual: `bin/oas setup` only renames from the template's `example_team`, so the folder, ids, `owner`, `oas.yaml` and `grandcentral.yml` were edited by hand | Teams do get renamed and re-owned | `bin/oas setup` (or `oas team rename`) handles an existing team folder |
| F12 | Every `bin/oas` command | Every command prints: "bin/oas: team 'ai_core_platform' is not in the platform's catalog.yaml, which is right for a team repo (do not add it): it is added to the local checkout only, so the checks can run. See README.md, Shipping an agent" | It's noise on every run, and it reads like a warning, so a new team wonders whether something is wrong. It's an internal detail (the launcher patches its local platform checkout so the validators accept the team) | Print it once, on the first run or in `bin/oas doctor`, or behind `--verbose`. Better: have the validators accept the team from `oas.yaml` directly, so the local checkout needn't be patched at all |
| F13 | `bin/oas run` | One message per command. Continuing needs `--thread <id>` copied from the previous run's summary. **The service itself is multi-turn** (state per `thread_id`, Postgres in staging; Synapse sends the UI's `threadId`), so this is CLI friction only | Conversation testing (follow-ups, clarification answers, approvals) is awkward | `oas chat` REPL (see Steven's thoughts) |
| F14 | Using an agent | There is no inbound MCP or A2A surface: a published agent is reachable only through Ask AI (Synapse, routing PR #230 not merged), oas-sandbox, `bin/oas run`, or raw `POST /api/v1/run` | Agents can't be used from Claude, Cursor, Hermes or other tools | Serve published agents as MCP tools (executor or the MCP Gateway), forwarding the caller's credential; optionally inbound A2A with an agent card. A local stdio MCP bridge over `/api/v1/run` would prove it |
| F15 | Checking a publish | The NerdGraph explorer returns `entities: []` for `type = 'AI_AGENT_SPEC'`: specs live in the OaS org (`13f414bf-…`), the explorer searches the user's own org, and AI_AGENT_SPEC is an experimental NGEP type not indexed in Entity Search. Public type names also differ (`EntityManagement…` prefix) | An author has no supported way to see what was published, which version is released, or whether the Ask AI stand-in exists | `oas status <agent-id>`: spec, released version, Blob bundle and stand-in in one call, through the executor (`GET /v1/agents/{id}`) or oas-api-service |
| F16 | Which org | Staging OaS lives in the **Mind Testing** org (`13f414bf-20cb-44dd-9e6a-313c2172a74c`), not **New Relic Staging** (`404742df-e710-4f68-9edb-d22829da2e67`): specs, the MCP registry, and the only Ask AI install target (`OAS_INSTALL_ORGS`) are all there. A normal staging login is in New Relic Staging, so the explorer returns nothing and Ask AI won't list the team's agents | A new team can't see or try its own agent in staging Ask AI | Document the org. Either add New Relic Staging to `OAS_INSTALL_ORGS` (needs a System Identity client id for that org), or give authors access to Mind Testing |
| F17 | Ask AI listing | A merge publishes and releases the agent, but it appears in Ask AI only if it is named in oas-api-service's `OAS_INSTALL_AGENTS` (staging grandcentral.yml), so the team needs a platform PR and deploy to be listed. The publish only warns ("listed, but this deploy puts only the agents OAS_INSTALL_AGENTS names in Ask AI") | "Merge to ship" isn't true for the one surface users see | Move the allowlist to the catalog (reviewed, no deploy), like `team_aliases`, or list team agents by default in staging |
| F18 | Install the OaS GitHub App | The App (`nr-mind-mcp-github-reader`, GHE app id 66) isn't in the list of installable apps a repo admin sees. Only org-installed apps appear there (app-dp-ci-autopilot, GHE NR Service Catalog, …). The direct link is `https://source.datanerd.us/github-apps/nr-mind-mcp-github-reader/installations/new`, and installing on an org repo likely needs an org owner (or the App already installed org-wide with 'selected repositories') | **Hard blocker**: publishing can't read the repo, so the onboarding stops here | Install the App on the `ai-platform` org for all repositories once (platform team), so new repos need nothing. Or have Grand Central fetch the files (it already reads repos on push for AI Hub), removing the App entirely. Rename it: "mind-mcp-github-reader" doesn't say OaS |
| F10 | Environment        | `gh` was logged out on the onboarding machine                                                                                                                                                                                         | Push fails late                                                  | `bin/oas doctor` checks `gh auth status` for the GHE host                                                                  |

## Re-check: oas CLI 0.2.0 (2026-11-30)
The team shipped changes based on these notes (Slack, 2026-11-30): `brew install oas` (NR tap `newrelic/commune`, formula added 2026-11-30 by Vishwanath Bhat), `oas onboard`, `oas login`, and a runbook (`ai-platform/ai-platform-ug`, 117-page book plus a 10-minute demo). Checked against the formula, the bundled `oas_cli-0.2.0` source and the runbook; `oas onboard` was **not run** (it creates real repos).

| Finding | Status | Evidence |
|---|---|---|
| CLI on PATH / brew (Steven's thought) | ✅ fixed | `brew install newrelic/commune/oas` works (needs `brew update`); a global `oas` execs the repo's `bin/oas`, so the pin is honored (`oas/installed.py`) |
| Interactive onboarding (Steven's thought) | ✅ mostly | `oas onboard`: Team Store lookup (picks the team), creates `<org>/oas-agents-<team>` via `gh`, NOS `defer-oas-agents-lib-template` fills it and registers in Grand Central, adds Code Owner + Agent Checks to the GC ruleset, clones. Re-runnable. No feature pickers in `init` and no `--agent` mode yet |
| F2 placeholder Team Store key | ✅ fixed | comes from Team Store |
| F3 Python / PyYAML | ✅ fixed | formula depends on python@3.12, ships a pex |
| F5 "Use this template" only | ✅ fixed | onboard does it |
| F9 web-UI steps | ⚠️ mostly fixed | repo, GC, branch rules automated; App install still manual |
| F11 rename after setup | ➖ moot | onboard names the repo `oas-agents-<team>` from Team Store |
| F18 GitHub App | ⚠️ documented, not fixed | onboard prints the link; runbook: "You need to own the org or be an admin of the repo. If you see Request instead of Install, an org owner has to approve it." Still the step that blocked Steven |
| F17 Ask AI allow-list | ⚠️ documented, not fixed | runbook step 7: "ask in #help-ai-platform to add yours" (`OAS_INSTALL_AGENTS` still in grandcentral.yml) |
| F12 team warning on every command | ❌ still printed | seen on `oas doctor` 2026-11-30 |
| F16 Mind Testing org | ❌ not mentioned in runbook | |
| F1 alias, F4 ci check base, F6 placeholders, F7 doc drift, F8, F10, F13 chat, F14 MCP surface, F15 status | not re-checked | |

**New**
- NOS works as `github-bot`, which "must be an owner of <org>" (runbook prerequisites); another org-admin dependency.
- Onboard asks for a **production** NRAK (Team Store) and `.env` needs a **staging** NRAK. Two keys, kept in different places (`~/.config/oas/credentials.json` vs `.env`).
- `oas doctor` in an existing repo still reports `oas-cli 0.1.0` (the repo's pinned platform), while brew has 0.2.0; expected, but confusing.

**Step count now:** about 7 for a new team (`brew install` → `oas onboard` → install App → `.env` → `init`/edit → `run` → PR/merge), down from 13, plus Ask AI listing by request. Org-owner rights are still needed twice: NOS's github-bot and the App.

## Open
- [x] Team Store key: 1307 (AI Core Platform, as in `ai-platform/infrastructure`)
- [ ] Decide F1 (alias) with Tharun: still blocks any *other* AI Platform-owned team
- [ ] First `bin/oas run` of `ai_core_platform/service_health` with a real key
- [ ] Push, Grand Central project, OaS GitHub App, branch protection
- [ ] Ask the platform team to add `ai_core_platform/service_health` to `OAS_INSTALL_AGENTS` (F17)
- [ ] Mind Testing org access, to see the spec and try it in Ask AI (F16)

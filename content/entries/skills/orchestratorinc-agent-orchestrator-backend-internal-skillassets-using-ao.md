---
slug: orchestratorinc-agent-orchestrator-backend-internal-skillassets-using-ao
name: using-ao
tagline: "Use the Orchestrator `ao` CLI to manage workers, sessions, projects,
  messages, browser previews, and daemon control. Also covers first-time setup
  and "
summary: 'Start here when asked to set Orchestrator up or to hand it work: ao
  setup --json (one command to ready: daemon, agent, GitHub, project; exit 10
  lists what a person must do in nextactions), then ao task start "" --wait...'
categories:
  - agent-frameworks
tags:
  - agent-fleet
  - agent-ide
  - agent-orchestration
  - agent-swarm
status: active
quality_percentile: 76
selection_reason: quality_percentile
first_seen: 2026-10-14
last_updated: 2026-12-14T17:05:36.877Z
source:
  kind: github_repo
  repo: OrchestratorInc/agent-orchestrator
  subpath: backend/internal/skillassets/using-ao
  official_vendor: false
  license: Apache-2.0
signals:
  stars: 15836
  last_commit: 2026-12-14T16:58:13Z
  stars_delta_7d: 288
  stars_growth_pct: 1.9
  trending_score: 293.33
  velocity_source: snapshot_delta
  sparkline_4w:
    - 15040
    - 15313
    - 15548
    - 15836
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: OrchestratorInc/agent-orchestrator
  path: backend/internal/skillassets/using-ao/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:04:44.757Z
  truncated: false
type: agent_skill
skill:
  skill_name: using-ao
  description: Use the Orchestrator `ao` CLI to manage workers, sessions,
    projects, messages, browser previews, and daemon control. Also covers
    first-time setup and importing existing agent sessions.
  folder_path: backend/internal/skillassets/using-ao
  extra_files:
    - commands/access.md
    - commands/account.md
    - commands/app.md
    - commands/artifact.md
    - commands/automation.md
    - commands/browser-remote.md
    - commands/browser.md
    - commands/cloud.md
    - commands/conductor.md
    - commands/connector.md
  pack_total_skills: 18
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: orchestratorinc-agent-orchestrator
---

# Orchestrator CLI Catalog
`ao` is a thin CLI over the local Orchestrator daemon. Every command is `ao <command> --help` for the authoritative flag list.

**Start here** when asked to set Orchestrator up or to hand it work: `ao setup --json` (one command to ready: daemon, agent, GitHub, project; exit `10` lists what a person must do in `next_actions`), then `ao task start "<brief>" --wait --json` (hands the task to the project's orchestrator and confirms it started), then `ao task wait <task-id> --until done --json` to wait for its result (or `ao task status <task-id> --json` to check once). Use `ao spawn` and `ao send` only for what these don't cover.

| Command | What it does | When to use | Details |
|---|---|---|---|
| `spawn` | Spawn a project worker, orchestrator, or projectless standalone worker | Starting a new task or issue | [commands/spawn.md](https://github.com/OrchestratorInc/agent-orchestrator/blob/main/backend/internal/skillassets/using-ao/commands/spawn.md) |
| `subagent` | Start a helper on any agent in this session's folder, list them, and collect their results | Delegating a review, a search, or a second opinion without a new sidebar session | [commands/subagent.md](https://github.com/OrchestratorInc/agent-orchestrator/blob/main/backend/internal/skillassets/using-ao/commands/subagent.md) |
| `task` | Hand a task to the project's orchestrator (or one worker) and report from the exit code whether it started | Sending a task from a script or an outside agent and confirming it really started | [commands/task.md](https://github.com/OrchestratorInc/agent-orchestrator/blob/main/backend/internal/skillassets/using-ao/commands/task.md) |
| `session` | Manage agent sessions (list, interrupt, kill, rename, restore, history, etc.) | Inspecting or controlling running/terminated sessions, or reading the full conversation after taking over from another agent | [commands/session.md](https://github.com/OrchestratorInc/agent-orchestrator/blob/main/backend/internal/skillassets/using-ao/commands/session.md) |
| `account` | List Claude Code and Codex subscription accounts, set the default, show or move a session's account | Starting work on a specific account, or moving a session off an account that hit its limit | [commands/account.md](https://github.com/OrchestratorInc/agent-orchestrator/blob/main/backend/internal/skillassets/using-ao/commands/account.md) |
| `agent` | Inspect installed harnesses and launch readiness | Choosing or diagnosing an agent harness | `ao agent ls --refresh` |
| `pr` | Merge a PR or resolve its review threads | Completing a reviewed change | `ao pr merge` / `ao pr resolve-comments` |
| `pr` (worker guide) | Open, continue, or review a PR/MR from a worker session: branch names, claiming, checkout, review-only rules | Before any PR/MR work in a worker | [commands/pr.md](https://github.com/OrchestratorInc/agent-orchestrator/blob/main/backend/internal/skillassets/using-ao/commands/pr.md) |
| `project` | Register, inspect, configure, or remove projects | Setting up or managing repos Orchestrator knows about | [commands/project.md](https://github.com/OrchestratorInc/agent-orchestrator/blob/main/backend/internal/skillassets/using-ao/commands/project.md) |
| `automation` | Manage durable recurring session automations | Creating, editing, disabling, deleting, and inspecting scheduled runs | [commands/automation.md](https://github.com/OrchestratorInc/agent-orchestrator/blob/main/backend/internal/skillassets/using-ao/commands/automation.md) |
| `connector` | Add an MCP server once for every agent session, sign in, test, import | The user asks to add, check or remove a connector, or a connector tool answers that it needs sign-in | [commands/connector.md](https://github.com/OrchestratorInc/agent-orchestrator/blob/main/backend/internal/skillassets/using-ao/commands/connector.md) |
| `whoami`, `actions`, `call` | Show who the daemon takes you to be and your grant, list the action catalog, and run one catalog action | Checking what you may do, or running an action that has no command of its own | [commands/access.md](https://github.com/OrchestratorInc/agent-orchestrator/blob/main/backend/internal/skillassets/using-ao/commands/access.md) |
| `token` | Make and revoke tokens that hold an agent outside the app to a grant | Only when the user asks for a token for another agent or bot | [commands/access.md](https://github.com/OrchestratorInc/agent-orchestrator/blob/main/backend/internal/skillassets/using-ao/commands/access.md) |
| `orchestrator` | List orchestrator sessions | Viewing which sessions are orchestrators | [commands/orchestrator.md](https://github.com/OrchestratorInc/agent-orchestrator/blob/main/backend/internal/skillassets/using-ao/commands/orchestrator.md) |
| `review` | Start, list, cancel, or submit Orchestrator's native reviewer for a worker's PR (default: this session) | Reviewing implementation PRs owned by workers. For someone else's PR, use a worker that claims it with automatic fixing off | [commands/review.md](https://github.com/OrchestratorInc/agent-orchestrator/blob/main/backend/internal/skillassets/using-ao/commands/review.md) |
| `send` | Send a message to a running agent session | Messaging a live agent; use `--steer` to correct it mid-turn | [commands/send.md](https://github.com/OrchestratorInc/agent-orchestrator/blob/main/backend/internal/skillassets/using-ao/commands/send.md) |
| `report` | Persist a meaningful worker report | Checkpoints, blockers, decisions, outputs, and completion | [commands/report.md](https://github.com/OrchestratorInc/agent-orchestrator/blob/main/backend/internal/skillassets/using-ao/commands/report.md) |
| `artifact` | Register files in the artifact directory as deliverables | Making a finished file appear as one of the session's artifacts | [commands/artifact.md](https://github.com/OrchestratorInc/agent-orchestrator/blob/main/backend/internal/skillassets/using-ao/commands/artifact.md) |
| `preview` | Start a session-owned app or open an exact URL/file | Running and showing the worker's relevant app, Markdown, HTML, PDF, or image | [commands/preview.md](https://github.com/OrchestratorInc/agent-orchestrator/blob/main/backend/internal/skillassets/using-ao/commands/preview.md) |
| `cloud` | Check whether this computer is strained and ask the desktop app to suggest Orchestrator Cloud | Before starting several workers or one long task (orchestrators) | [commands/cloud.md](https://github.com/OrchestratorInc/agent-orchestrator/blob/main/backend/internal/skillassets/using-ao/commands/cloud.md) |
| `app highlight` | Outline a named part of the desktop app (add project, new session, new chat, board, agent settings, mobile pairing, sign in) for 10 seconds | Showing the user where something is instead of describing it | [commands/app.md](https://github.com/OrchestratorInc/agent-orchestrator/blob/main/backend/internal/skillassets/using-ao/commands/app.md) |
| `pane` | Split this session's tabs in the desktop window and run commands in its terminal tabs (Developer Mode preview) | Putting a terminal, file or reviewer beside the chat, or running a command in a terminal the user can see | [commands/pane.md](https://github.com/OrchestratorInc/agent-orchestrator/blob/main/backend/internal/skillassets/using-ao/commands/pane.md) |
| `render` | Show a self-contained HTML page inline in a chat thread | Answering with a chart, table, diagram, mockup, or visual/UI options instead of text questions | [commands/render.md](https://github.com/OrchestratorInc/agent-orchestrator/blob/main/backend/internal/skillassets/using-ao/commands/render.md) |
| `media` | Post a photo or video inline in a chat thread | Showing a screenshot, photo, or video recording in chat | [commands/media.md](https://github.com/OrchestratorInc/agent-orchestrator/blob/main/backend/internal/skillassets/using-ao/commands/media.md) |
| `computer` | List and call the session’s desktop tools | Inspect windows and interact with native apps | [commands/cua.md](https://github.com/OrchestratorInc/agent-orchestrator/blob/main/backend/internal/skillassets/using-ao/commands/cua.md) |
| `browser` | Inspect and control the session's shared live browser | Verifying a web app through snapshots, interactions, waits, screenshots, console, and errors; `batch` runs a known multi-step flow in one call | [commands/browser.md](https://github.com/OrchestratorInc/agent-orchestrator/blob/main/backend/internal/skillassets/using-ao/commands/browser.md) |
| `browser` (remote host) | Drive the host's shared remote Chromium, used when `AO_AGENT_BROWSER_URL` is set | Same browser verification on a self-hosted remote host; one browser is shared across sessions | [commands/browser-remote.md](https://github.com/OrchestratorInc/agent-orchestrator/blob/main/backend/internal/skillassets/using-ao/commands/browser-remote.md) |
| `login`, `hosts`, `remote` | Sign in to the user's Orchestrator account, list its machines and run commands on one with `--host`, or turn this machine's remote access on or off | Setting up a VM or other headless machine so the user's desktops and phones can use it, or working on another of the user's machines | [commands/hosts.md](https://github.com/OrchestratorInc/agent-orchestrator/blob/main/backend/internal/skillassets/using-ao/commands/hosts.md) |
| `device` | Open, install onto and release an iOS Simulator or Android Emulator for this session | Verifying a mobile app on a device the user watches in the Device tab | [commands/device.md](https://github.com/OrchestratorInc/agent-orchestrator/blob/main/backend/internal/skillassets/using-ao/commands/device.md) |
| `start` | Fetch (if needed) and open the Orchestrator desktop app | Launching the app | [commands/start.md](https://github.com/OrchestratorInc/agent-orchestrator/blob/main/backend/internal/skillassets/using-ao/commands/start.md) |
| `stop` | Stop the Orchestrator daemon | Shutting down Orchestrator | [commands/stop.md](https://github.com/OrchestratorInc/agent-orchestrator/blob/main/backend/internal/skillassets/using-ao/commands/stop.md) |
| `serve` | Run the Orchestrator daemon without the desktop app, or reuse the running one | Starting Orchestrator headless (servers, scripts, setting up for a user) | [commands/serve.md](https://github.com/OrchestratorInc/agent-orchestrator/blob/main/backend/internal/skillassets/using-ao/commands/serve.md) |
| `service` | Install, check, or remove a user service that keeps `ao serve` running across reboots | Keeping Orchestrator running without the app | [commands/service.md](https://github.com/OrchestratorInc/agent-orchestrator/blob/main/backend/internal/skillassets/using-ao/commands/service.md) |
| `setup` | Start the daemon, check the agent and GitHub, and register the project in one command; optionally start a first task | Setting up Orchestrator for a user | [commands/setup.md](https://github.com/OrchestratorInc/agent-orchestrator/blob/main/backend/internal/skillassets/using-ao/commands/setup.md) |
| `status` | Show daemon status | Verifying the daemon is up and healthy | [commands/status.md](https://github.com/OrchestratorInc/agent-orchestrator/blob/main/backend/internal/skillassets/using-ao/commands/status.md) |
| `triage` | Collect diagnostics and draft a problem report, even offline | Reporting a bug | [commands/triage.md](https://github.com/OrchestratorInc/agent-orchestrator/blob/main/backend/internal/skillassets/using-ao/commands/triage.md) |
| `doctor` | Run local health checks | Diagnosing Orchestrator setup problems | [commands/doctor.md](https://github.com/OrchestratorInc/agent-orchestrator/blob/main/backend/internal/skillassets/using-ao/commands/doctor.md) |
| `import` | Import projects from a legacy Orchestrator install | Migrating from the old flat-file store | [commands/import.md](https://github.com/OrchestratorInc/agent-orchestrator/blob/main/backend/internal/skillassets/using-ao/commands/import.md) |
| `version` | Print version information | Checking installed version | - |
| `completion` | Generate shell completion scripts | Setting up tab completion | - |

## Conventions

- When the user asks you to set up Orchestrator, add their first project, or get them started, read [commands/setup.md](https://github.com/OrchestratorInc/agent-orchestrator/blob/main/backend/internal/skillassets/using-ao/commands/setup.md) first and follow it: run `ao setup` when it is available.
- For importing existing agent conversations from outside Orchestrator, read [commands/import.md](https://github.com/OrchestratorInc/agent-orchestrator/blob/main/backend/internal/skillassets/using-ao/commands/import.md). This includes Claude Code and Codex terminal sessions.
- Every `ao` command accepts `--json`: it prints one JSON value on stdout (`ao serve --foreground` can exit with none; use `ao serve --json`), and a failure prints `{"error": {"message", "code", "requestId", "exitCode", "hint", "suggestions"}}` on one line of stderr. Interactive commands, command groups and internal processes refuse it with exit 2.
- The `ao` tool server gives a Chat session commands as tools: `subagent_start`, `session_spawn`, `session_wait`, `session_read`, `session_send`, `session_list`, `pending_list`, `pending_respond`, `pr_status`, `report`, and others. Each does what the matching `ao` command does, and works when the shell cannot reach the daemon. The `actions` and `call` tools reach the catalog actions that have no named tool, as `ao actions` and `ao call` do. After `session_spawn`, call `session_wait` rather than polling `ao session ls`. After you give a Chat session a task, `session_wait` with `until: "done"` waits until the task and its workers finished and returns its `reply`. `subagent_start` and `session_spawn` run in any mode except plan mode, and what they start is held to this session's permission mode. Other tools that change another session run only when this session has full access and is not in plan mode, except on a subagent this session started. When one refuses, run the matching `ao` command if the shell can reach the daemon; it asks the user for approval as any command does. Otherwise ask the user to do that step in Orchestrator, or to set this session to full access.
- To wait for another session, run `ao session wait <id>` once after `ao spawn`, not a loop of `ao session get`. To message a session and wait for its reply, run `ao send --wait --json` on a session that is idle (the result holds the reply): if the session is in the middle of a turn, the command refuses with exit 1 and sends nothing, so run `ao session wait <id>` first or add `--steer`. Exit 3 means the session waits for an answer, 4 that it is still working when the wait ended, and 1 that it failed or was terminated.
- Exit 5 with `GRANT_REFUSED` means your grant does not allow the call. Do not retry it and do not look for another route: tell the user what was refused. `ao whoami` shows the grant.
- A failed command prints its error on stderr, then `Did you mean this?` with the closest command or flag names when you mistyped one, and, when the next step is known, a `hint:` line with the command to run (for example `ao session ls` after an unknown session id). When there is a hint, follow it before retrying.
- `-p` is short for `--project` on every command that takes it; on session subcommands it scopes the lookup to one project.
- Session and project ids are shown by `ao session ls` and `ao project ls`.
- To refer to a session in Orchestrator Chat or the Orchestrator terminal, use the canonical in-app
  link `ao://sessions/{project-id}/{session-id}`. Read
  [commands/session.md](https://github.com/OrchestratorInc/agent-orchestrator/blob/main/backend/internal/skillassets/using-ao/commands/session.md) for identity, encoding, and safety
  rules before constructing one.
- To point the user at a place in the app (a Settings page, Artifacts, Automations,
  a project's board or settings, or one section of a page), link it, for example
  `ao://settings/mobile`. Read [commands/links.md](https://github.com/OrchestratorInc/agent-orchestrator/blob/main/backend/internal/skillassets/using-ao/commands/links.md) for every link.
- When the user asks to bring a repository's Conductor settings (scripts, environment variables, prompt) into Orchestrator, read [commands/conductor.md](https://github.com/OrchestratorInc/agent-orchestrator/blob/main/backend/internal/skillassets/using-ao/commands/conductor.md) first.
- `--agent` is an alias for `--harness` on `ao spawn`.
- Every command accepts `-h / --help` for the full flag list.
- For frontend launch or preview selection, read
  [commands/preview.md](https://github.com/OrchestratorInc/agent-orchestrator/blob/main/backend/internal/skillassets/using-ao/commands/preview.md) before acting. Its static-file,
  project-runtime, and artifact rules are load-bearing: artifacts render in the
  Artifacts tab after `ao artifact add`, never through `ao preview` unless the
  user explicitly asks to see one in the Browser panel.
- For page inspection, interaction, or request diagnosis, read
  [commands/browser.md](https://github.com/OrchestratorInc/agent-orchestrator/blob/main/backend/internal/skillassets/using-ao/commands/browser.md). It defines shared-tab behavior
  and the opt-in network policy.

Use [references.md](https://github.com/OrchestratorInc/agent-orchestrator/blob/main/backend/internal/skillassets/using-ao/references.md) only when a natural-language request does
not map clearly to a command above.

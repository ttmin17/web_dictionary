---
slug: orchestratorinc-agent-orchestrator-integrations-grok-bot-skills-ao-checkup
name: ao-checkup
tagline: "Health check of Orchestrator on every machine: stuck or stale
  sessions, sessions that failed to start, coding agents that aren't installed
  or signed i"
summary: Follow the ao-rules skill. Read-only. Run on every host, in parallel.
categories:
  - agent-frameworks
tags:
  - agent-fleet
  - agent-ide
  - agent-orchestration
  - agent-swarm
status: active
quality_percentile: 77
selection_reason: quality_percentile
first_seen: 2026-12-07
last_updated: 2026-12-07T11:14:56.796Z
source:
  kind: github_repo
  repo: OrchestratorInc/agent-orchestrator
  subpath: integrations/grok-bot/skills/ao-checkup
  official_vendor: false
  license: Apache-2.0
signals:
  stars: 15548
  last_commit: 2026-12-07T11:10:17Z
  stars_delta_7d: 235
  stars_growth_pct: 1.5
  trending_score: 238.61
  velocity_source: snapshot_delta
  sparkline_4w:
    - 14784
    - 15040
    - 15313
    - 15548
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: OrchestratorInc/agent-orchestrator
  path: integrations/grok-bot/skills/ao-checkup/SKILL.md
  branch: main
  fetched_at: 2026-12-07T11:14:10.362Z
  truncated: false
type: agent_skill
skill:
  skill_name: ao-checkup
  description: "Health check of Orchestrator on every machine: stuck or stale
    sessions, sessions that failed to start, coding agents that aren't installed
    or signed in, and how much memory sessions use. Use for \"health\",
    \"checkup\", \"is Orchestrator ok\", \"why is it slow\", or the weekly
    health check routine."
  folder_path: integrations/grok-bot/skills/ao-checkup
  extra_files: []
  pack_total_skills: 18
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: orchestratorinc-agent-orchestrator
---

Follow the ao-rules skill. Read-only. Run on every host, in parallel.

## 1. Sessions
```sh
f(){ export PATH="/workspace/ao-bot/bin:$PATH"; H='<host>'
  ao session ls -a --host "$H" --json | python3 -c '
import json,sys,time,datetime
now=time.time(); hrs=lambda t: (now-datetime.datetime.fromisoformat(t.replace("Z","+00:00")).timestamp())/3600 if t else 0
c={"stuck":[],"waiting_1d":[],"exited":0,"failed_setup":[],"turn_error":[]}
for s in json.load(sys.stdin)["data"]:
    a=s.get("activity"); h=hrs(s.get("lastActivityAt"))
    if a=="active" and h>1: c["stuck"].append(s["id"])
    if a in ("waiting_input","blocked") and h>24: c["waiting_1d"].append(s["id"])
    if a=="exited": c["exited"]+=1
    if s.get("provisionState")=="failed": c["failed_setup"].append(s["id"])
    if s.get("lastTurnError"): c["turn_error"].append(s["id"])
print(json.dumps(c))'
  ao session top -a --host "$H" --json | python3 -c '
import json,sys; d=json.load(sys.stdin); print("sessions use %.1f GB" % ((d.get("meta") or {}).get("totalRssBytes",0)/1e9))
for s in (d.get("data") or [])[:3]: print("top", json.dumps(s)[:200])'; }; f
```

## 2. Coding agents
```sh
f(){ export PATH="/workspace/ao-bot/bin:$PATH"; ao call agent.readiness --host '<host>' | python3 -c '
import json,sys
for a in json.load(sys.stdin).get("agents") or []:
    i=(a.get("installation") or {}).get("state"); u=(a.get("authentication") or {}).get("state")
    if i=="installed" and u=="unauthorized": print(a["id"], "not signed in:", (a.get("authentication") or {}).get("reason",""))'; }; f
```
It lists installed agents that need a sign-in. Mention one only if the user's sessions use it.

## 3. Report
One line per host: stuck sessions (`active` with no activity for over an hour), questions waiting over a day, sessions whose setup failed, sessions whose last turn failed, agents not signed in, and session memory with the biggest one.

Suggest fixes, apply none: a stuck session can be looked at (ao-status) or interrupted (ao-actions); a failed setup is read with `ao session get <id> --host <host> --json` (`provisionError`); a sign-in is fixed in Orchestrator on that machine; old ended sessions can be cleaned up (ao-cleanup). Disk, memory and CPU of the computer itself aren't visible from here: the user checks them on the machine.

## Weekly health check
Only when the user asks for it: Mondays at 9:30, runs this and sends a message only when something needs attention.

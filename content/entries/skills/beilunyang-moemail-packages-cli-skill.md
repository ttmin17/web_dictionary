---
slug: beilunyang-moemail-packages-cli-skill
name: moemail
tagline: Use when an AI agent needs a temporary/disposable email address — for
  receiving verification emails, testing email integrations, or any task
  requiring
summary: "Or via environment variables: MOEMAILAPIURL, MOEMAILAPIKEY."
categories:
  - productivity-ops
tags:
  - ai-agents
  - cloudflare
  - cloudflare-workers
  - disposable-email
status: slowing
quality_percentile: 64
selection_reason: quality_percentile
first_seen: 2026-11-23
last_updated: 2026-11-30T11:22:32.587Z
source:
  kind: github_repo
  repo: beilunyang/moemail
  subpath: packages/cli/skill
  official_vendor: false
  license: MIT
signals:
  stars: 2839
  last_commit: 2026-08-29T10:20:42Z
  stars_delta_7d: 6
  stars_growth_pct: 0.2
  trending_score: 6.01
  rank_current: 132
  rank_delta: null
  velocity_source: snapshot_delta
  sparkline_4w:
    - 2833
    - 2839
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: beilunyang/moemail
  path: packages/cli/skill/SKILL.md
  branch: master
  fetched_at: 2026-11-30T11:20:36.092Z
  truncated: false
type: agent_skill
skill:
  skill_name: moemail
  description: Use when an AI agent needs a temporary/disposable email address —
    for receiving verification emails, testing email integrations, or any task
    requiring a temporary inbox via the moemail CLI
  folder_path: packages/cli/skill
  extra_files: []
  pack_total_skills: 1
  is_pack_primary: true
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: beilunyang-moemail
---

# MoeMail — Temporary Email for AI Agents
## Overview
MoeMail provides disposable email addresses with an agent-first CLI (`moemail`). Create inboxes, wait for messages, read content, and send emails programmatically.

## Install

Install the MoeMail CLI globally when it is not already available:

```bash
npm i -g @moemail/cli
```

Then confirm the binary is available:

```bash
moemail --help
```

## Setup

Configure once per environment:
```bash
moemail config set api-url https://moemail.app
moemail config set api-key YOUR_API_KEY
```

Or via environment variables: `MOEMAIL_API_URL`, `MOEMAIL_API_KEY`.

## Core Workflow: Receive an Email

```bash
# 1. Create inbox — capture ONCE, parse both fields
RESULT=$(moemail --json create --expiry 1h)
ID=$(echo "$RESULT" | jq -r '.id')
EMAIL=$(echo "$RESULT" | jq -r '.address')

# 2. Use $EMAIL wherever needed (registration, forms, etc.)

# 3. Wait for message (exits when message arrives or times out)
MSG=$(moemail --json wait --email-id "$ID" --timeout 120)
MSG_ID=$(echo "$MSG" | jq -r '.messageId')

# 4. Read full message content
moemail --json read --email-id "$ID" --message-id "$MSG_ID"
```

## Command Reference

| Command | Required Options | Notable Options |
|---------|-----------------|-----------------|
| `config set` | `<key> <value>` | keys: `api-url`, `api-key` |
| `create` | — | `--name`, `--domain`, `--expiry` (1h\|24h\|3d\|permanent) |
| `list` | — | `--email-id` (lists messages in mailbox), `--cursor` |
| `wait` | `--email-id` | `--timeout` (default 120s), `--interval` (default 5s) |
| `read` | `--email-id`, `--message-id` | `--format` (text\|html) |
| `send` | `--email-id`, `--to`, `--subject`, `--content` | — |
| `delete` | `--email-id` | — |

**`--json` is a global flag — it works before or after the subcommand:**
```bash
moemail --json create --expiry 24h   # both work
moemail create --expiry 24h --json
```

## JSON Output Shapes

**create:** `{ "id": "...", "address": "user@domain.com", "expiresAt": "2025-..." }`

**wait:** `{ "messageId": "...", "from": "...", "subject": "...", "receivedAt": "2025-..." }`

**read:** `{ "id": "...", "from": "...", "to": "...", "subject": "...", "content": "plain text", "html": "...", "receivedAt": "..." }`

**send:** `{ "success": true, "remainingEmails": 10 }`

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Calling `create` twice to get id + address | Call once, save to variable, parse both fields |
| Timeout too short for slow services | Use `--timeout 300` for unreliable senders |
| Inbox expired mid-test | Use `--expiry permanent` for long-running workflows |
| Using `content` field for HTML emails | Check both `content` (plain text) and `html` fields |

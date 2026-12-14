---
slug: elementalsouls-claude-bughunter-skills-hunt-clickjacking
name: hunt-clickjacking
tagline: Hunt Clickjacking — missing X-Frame-Options / CSP frame-ancestors lets
  an attacker embed the target page in an invisible iframe and trick victims
  into
summary: Clickjacking (UI Redressing) lets an attacker load a target page inside
  a transparent iframe on a malicious site. The victim sees the attacker's decoy
  UI but clicks the hidden target UI beneath it. No JavaScript on th...
categories:
  - security-auth
tags:
  - ai-security
  - anthropic
  - application-security
  - bug-bounty
status: active
quality_percentile: 67
selection_reason: quality_percentile
first_seen: 2026-11-23
last_updated: 2026-12-14T17:05:36.877Z
source:
  kind: github_repo
  repo: elementalsouls/Claude-BugHunter
  subpath: skills/hunt-clickjacking
  official_vendor: false
  license: MIT
signals:
  stars: 38345
  last_commit: 2026-12-14T04:36:07Z
  stars_delta_7d: 2242
  stars_growth_pct: 6.2
  trending_score: 2381.23
  velocity_source: snapshot_delta
  sparkline_4w:
    - 18688
    - 29309
    - 36103
    - 38345
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: elementalsouls/Claude-BugHunter
  path: skills/hunt-clickjacking/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:04:33.223Z
  truncated: false
type: agent_skill
skill:
  skill_name: hunt-clickjacking
  description: "Hunt Clickjacking — missing X-Frame-Options / CSP frame-ancestors
    lets an attacker embed the target page in an invisible iframe and trick
    victims into clicking buttons they cannot see (UI redressing). Targets:
    login flows, money transfers, account settings, OAuth confirmation pages.
    Confirm by fetching the page, then PROVE it frames in a real browser and a
    sensitive state-changing action survives the cross-site context (SameSite
    cookies / framebusting JS can defeat it) — header-absence alone is not a
    finding."
  folder_path: skills/hunt-clickjacking
  extra_files: []
  pack_total_skills: 25
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: elementalsouls-claude-bughunter
---

## What is Clickjacking

Clickjacking (UI Redressing) lets an attacker load a target page inside a transparent iframe on a malicious site. The victim sees the attacker's decoy UI but clicks the hidden target UI beneath it. No JavaScript on the target is required.

**Highest-value targets:**
- Login / authentication pages — force login with attacker credentials
- Money transfer / checkout / "confirm payment" buttons
- Account settings (email change, password change, 2FA disable)
- OAuth / social-login "Authorize app" confirmation dialogs
- Admin actions (delete, promote user, change role)

## Protection Headers

Two mechanisms prevent framing:

```
X-Frame-Options: DENY              # strongest — blocks all framing
X-Frame-Options: SAMEORIGIN        # allows same-origin frames only
Content-Security-Policy: frame-ancestors 'none'     # CSP equivalent of DENY
Content-Security-Policy: frame-ancestors 'self'     # CSP equivalent of SAMEORIGIN
```

If NEITHER is present, the page is frameable from any origin.

## How to Test

Header-absence is the **trigger for investigation, not the finding**. Two steps:

**Step 1 — Header check (screening).** Fetch the target page and inspect the response headers:

```
curl -sI https://target.example/account/transfer | grep -iE 'x-frame-options|content-security-policy'
```
If BOTH `X-Frame-Options` and CSP `frame-ancestors` are absent, the page is a *candidate*. If either is present and restrictive (`DENY`/`SAMEORIGIN`/`frame-ancestors 'none'|'self'`), stop — it's protected.

**Step 2 — Prove it actually frames and clicks (required for a real finding).** Build a minimal PoC and load it in a real browser:

```html
<!doctype html>
<h1>Win a prize — click below</h1>

```
Confirm ALL of the following, or it is not exploitable:
- The page **actually renders inside the iframe** (no framebusting JS that blanks/redirects it — e.g. `if(top!==self)` breakout, or a `Sec-Fetch-Dest`/JS frame check).
- The **sensitive action still works while framed** — critically, the action must succeed *cross-site*. If it relies on a session cookie set `SameSite=Lax` or `SameSite=Strict` (the modern default), the cookie is **not** sent on the cross-site framed request, and the clickjack fails. Verify the victim's authenticated state carries into the frame.
- The target is a **state-changing action** (transfer, settings/email/password change, 2FA disable, OAuth authorize, admin action), not a read-only page.

**Strategy:** target the most sensitive action pages first — severity scales directly with what the victim is tricked into doing.

## False Positives

- Public, read-only pages (home/marketing) lacking frame protection are low/informational — no sensitive action to redress.
- APIs and non-HTML endpoints (JSON, images) are not clickjacking targets.
- **Header-absence alone is NOT a finding.** SameSite cookies, framebusting JS, or the lack of any sensitive framed action can each fully defeat it — which is why Step 2 is mandatory.

## Proof Requirements

A valid clickjacking report shows: (1) the target page rendered inside an attacker-controlled iframe in a real browser, (2) a sensitive state-changing action reachable by a framed click while the victim is authenticated (cookies survive the cross-site context), and (3) a screenshot/recording of the overlay. Reporting missing headers with no working frame PoC is a documentation-quality issue, not a vulnerability.

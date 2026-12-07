---
slug: feder-cr-jobs_applier_ai_agent
name: Jobs_Applier_AI_Agent
tagline: "AIHawk: AI job application bot, automated job search, job hunting,
  auto-apply to resume-matching jobs while you sleep."
summary: "An AI job application bot: automated job search, then it auto-applies
  to the jobs that match your resume, while you sleep."
categories:
  - browser-web
tags:
  - agentic-ai
  - ai-agent
  - ai-automation
  - aihawk
status: active
quality_percentile: 75
selection_reason: quality_percentile
first_seen: 2026-11-09
last_updated: 2026-12-07T11:14:56.796Z
source:
  kind: github_repo
  repo: feder-cr/Jobs_Applier_AI_Agent
  official_vendor: false
  license: MIT
signals:
  stars: 32760
  last_commit: 2026-12-02T05:30:55Z
  stars_delta_7d: 73
  stars_growth_pct: 0.2
  trending_score: 73.16
  rank_current: 67
  rank_delta: -2
  velocity_source: snapshot_delta
  sparkline_4w:
    - 32550
    - 32614
    - 32687
    - 32760
language: en
needs_keys: false
prerequisites:
  - python
readme_source:
  repo: feder-cr/Jobs_Applier_AI_Agent
  path: README.md
  branch: main
  fetched_at: 2026-12-07T11:14:42.577Z
  truncated: false
type: agent_tool
tool:
  subcategory: coding_agent
  install_command: pip install aihawk
  runtime: python
  execution_mode: local
  has_mcp_support: true
  mcp_launch:
    transport: stdio
    command: uvx
    args:
      - aihawk
    env_vars: []
    confidence: manifest
---

<div align="center">
<picture>
  <source media="(max-width: 374px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/feder-cr/Jobs_Applier_AI_Agent/main/assets/banner-small-dark.gif">
  <source media="(max-width: 374px)" srcset="https://raw.githubusercontent.com/feder-cr/Jobs_Applier_AI_Agent/main/assets/banner-small-light.gif">
  <source media="(max-width: 1239px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/feder-cr/Jobs_Applier_AI_Agent/main/assets/banner-phone-dark.gif">
  <source media="(max-width: 1239px)" srcset="https://raw.githubusercontent.com/feder-cr/Jobs_Applier_AI_Agent/main/assets/banner-phone-light.gif">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/feder-cr/Jobs_Applier_AI_Agent/main/assets/banner-dark.gif">
  <img alt="AIHawk. An animation: the app starts from a terminal and narrows 10 million job postings to the 25 that fit a resume; you pick three and say yes once; a Firefox window fills each form and submits it; the app shows them sent. An illustration, with invented companies and an invented person." src="https://raw.githubusercontent.com/feder-cr/Jobs_Applier_AI_Agent/main/assets/banner-light.gif" width="100%">
</picture>
<h3 align="center">An AI job application bot: automated job search, then it auto-applies to the jobs that match your resume, while you sleep.</h3>

<a href="https://decodo.com/deals/residential-offer?utm_medium=affiliate&utm_source=Federico+Elia&promoter_id=15854270&fpr=7859773"><img alt="Decodo residential proxies, free trial (sponsored)" src="https://raw.githubusercontent.com/feder-cr/Jobs_Applier_AI_Agent/main/assets/decodo-residential-proxies-trial.png" width="560"></a><br>
<sub>Sponsored</sub>

<sub>FEATURED IN</sub><br>
<a href="https://www.businessinsider.com/aihawk-applies-jobs-for-you-linkedin-risks-inaccuracies-mistakes-2024-11"><b>Business Insider</b></a> ·
<a href="https://techcrunch.com/2024/10/10/a-reporter-used-ai-to-apply-to-2843-jobs/"><b>TechCrunch</b></a> ·
<a href="https://www.semafor.com/article/09/12/2024/linkedins-have-nots-and-have-bots"><b>Semafor</b></a> ·
<a href="https://www.wired.it/article/aihawk-come-automatizzare-ricerca-lavoro/"><b>Wired</b></a> ·
<a href="https://www.theverge.com/2024/10/10/24266898/ai-is-enabling-job-seekers-to-think-like-spammers"><b>The Verge</b></a> ·
<a href="https://www.vanityfair.it/article/intelligenza-artificiale-candidature-di-lavoro"><b>Vanity Fair</b></a> ·
<a href="https://www.404media.co/i-applied-to-2-843-roles-the-rise-of-ai-powered-job-application-bots/"><b>404 Media</b></a>
</div>

---

## How it works

Give it your resume. The job search finds the postings that fit, you pick, and it fills in and sends each job application on the company's own form.

| Step | What happens |
|---|---|
| **1. Reads your resume** | Turns it into a search: the titles, the skills and the places that fit you. |
| **2. Searches** | Millions of postings of the last 30 days from 38 public sources, rebuilt every five hours, searched on your computer. |
| **3. Scores** | Asks of every posting, against your resume, one question: is it in line with you? How sure the answer is makes the score, from 1 to 5. 50 jobs to a page, the next one ready while you read this one. |
| **4. You pick** | Select the jobs you want and say yes once. |
| **5. Applies** | First a quick check that the posting is still open, on the sites where that can be told without a browser. Then a real Firefox opens the company's form, fills every required field, attaches your CV and sends. |
| **6. Keeps the answer** | What each page said, with a screenshot, for every application. |

---

## Install

**What you need:** an OrcaRouter key ([free sign-up](https://www.orcarouter.ai/ref/ref_accd17afb78fc95ac4d7); add about $5 there, and each application costs a few cents). It pays the AI that reads your resume and fills the forms.

Windows, in PowerShell:

```powershell
irm https://raw.githubusercontent.com/feder-cr/Jobs_Applier_AI_Agent/main/run.ps1 | iex
```

Linux, and macOS (on a Mac AIHawk finds and scores the jobs, but cannot send applications yet: its browser has no Mac version):

```bash
curl -LsSf https://raw.githubusercontent.com/feder-cr/Jobs_Applier_AI_Agent/main/run.sh | sh
```

The first start downloads about 250 MB and takes a minute or two; after that it opens in seconds, also without a connection. Nothing else needs installing first (on Linux, `curl`). The first application brings the browser, about 430 MB more, and opens it in a window: on Linux that needs a desktop.

## Guides

Written by the AIHawk team:

- [How to auto-apply to jobs](https://autoapplytools.com/how-to-auto-apply-to-jobs/): what auto-apply tools do, and what to check before you let one send applications.
- [How to apply for jobs, step by step](https://jobhuntlab.com/how-to-apply-for-jobs/): from reading a posting to following up.
- [ATS-friendly resume template](https://atsresumeguide.com/ats-resume-template/): a plain resume layout that application systems read cleanly.
- [How to write a cover letter](https://coverletterdesk.com/how-to-write-a-cover-letter/): structure, length and what to include.
- [How to keep track of job applications](https://trackyourjobsearch.com/how-to-track-job-applications/): what to log for each application, so you know what was sent and when to follow up.

---

[Sites](https://github.com/feder-cr/Jobs_Applier_AI_Agent/blob/main/docs/sites.md) · [Configuration](https://github.com/feder-cr/Jobs_Applier_AI_Agent/blob/main/docs/configuration.md) · [Writing a plugin](https://github.com/feder-cr/Jobs_Applier_AI_Agent/blob/main/docs/plugins.md) · [Contributing](https://github.com/feder-cr/Jobs_Applier_AI_Agent/blob/main/CONTRIBUTING.md) · [Security](https://github.com/feder-cr/Jobs_Applier_AI_Agent/blob/main/SECURITY.md) · [Changelog](https://github.com/feder-cr/Jobs_Applier_AI_Agent/blob/main/CHANGELOG.md)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=feder-cr/Jobs_Applier_AI_Agent&type=Date&theme=dark">
  <img alt="Star history of AIHawk" src="https://api.star-history.com/svg?repos=feder-cr/Jobs_Applier_AI_Agent&type=Date" width="100%">
</picture>

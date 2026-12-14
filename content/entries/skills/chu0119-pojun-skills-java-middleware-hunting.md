---
slug: chu0119-pojun-skills-java-middleware-hunting
name: java-middleware-hunting
tagline: Java
  中间件/框架专项（Shiro/Fastjson/Log4j/Spring/Nacos/WebLogic/Jenkins/Confluence）。当指纹显示
  Java 栈、要判断组件 CVE、找反序列化/Actuator 面或决定先打哪条链时调用。
summary: 1. 指纹：Server/X-Powered-By、错误页、Cookie（rememberMe）、静态资源版本、 favicon
  hash、Actuator/登录页版权。 2. 组件与版本：Shiro、Fastjson、Log4j2、Spring
  Boot、Tomcat、WebLogic、Nacos、 XXL-JOB、Jenkins、Confluence、GitLab。 3. CVE
  流程：searchvulns → getvul...
categories:
  - security-auth
tags:
  - ai-agent
  - autonomous-agents
  - autonomous-pentest
  - c2
status: active
quality_percentile: 83
selection_reason: quality_percentile
first_seen: 2026-12-07
last_updated: 2026-12-14T17:05:36.877Z
source:
  kind: github_repo
  repo: chu0119/Pojun
  subpath: skills/java-middleware-hunting
  official_vendor: false
  license: AGPL-3.0
signals:
  stars: 852
  last_commit: 2026-12-14T16:25:32Z
  stars_delta_7d: 61
  stars_growth_pct: 7.7
  trending_score: 65.7
  velocity_source: snapshot_delta
  sparkline_4w:
    - 464
    - 618
    - 791
    - 852
language: zh
needs_keys: false
prerequisites: []
readme_source:
  repo: chu0119/Pojun
  path: skills/java-middleware-hunting/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:05:24.037Z
  truncated: false
type: agent_skill
skill:
  skill_name: java-middleware-hunting
  description: Java
    中间件/框架专项（Shiro/Fastjson/Log4j/Spring/Nacos/WebLogic/Jenkins/Confluence）。当指纹显示
    Java 栈、要判断组件 CVE、找反序列化/Actuator 面或决定先打哪条链时调用。
  folder_path: skills/java-middleware-hunting
  extra_files: []
  pack_total_skills: 25
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: chu0119-pojun
---

# Java 中间件专项
## 先指纹，再版本，再行为

1. **指纹**：`Server`/`X-Powered-By`、错误页、Cookie（`rememberMe`）、静态资源版本、
   favicon hash、Actuator/登录页版权。
2. **组件与版本**：Shiro、Fastjson、Log4j2、Spring Boot、Tomcat、WebLogic、Nacos、
   XXL-JOB、Jenkins、Confluence、GitLab。
3. **CVE 流程**：`search_vulns` → `get_vuln` → `get_poc` → 行为验证；
   版本区间、backport、KEV 的判定统一见 `component-vuln-intel`，本页不重复。
4. **行为验证**：先 OOB（DNS/HTTP），再无害回显（echo 标记）；版本匹配不算漏洞。

## 高频面与验证顺序

| 面 | 先做什么 | 通过标准 |
|---|---|---|
| Shiro | `rememberMe=deleteMe` 看响应 | Cookie 被 Shiro 处理 + OOB/回显 |
| Fastjson | `@type` 探测 + OOB | OOB 命中/版本可复现 |
| Log4j2 | header/参数/UA 注入 JNDI | 自有 OOB 收到请求 |
| Actuator | `/actuator/env`、`/actuator/heapdump` | 匿名可读真实配置 |
| Nacos | `/nacos/v1/auth/users` 等 | 匿名返回用户/配置 |
| WebLogic | 控制台 + T3 握手 | 版本 + 行为验证 |
| Jenkins | 脚本控制台/CLI | 无害 `println` 回显 |
| Confluence | `/rest/api/`、`/setup/` | 版本/插件行为验证 |

## 误报

- WAF 统一 403/200 登录页 → 先换路径/编码确认是不是真入口；
- 版本号可见但厂商已 backport → 必须行为验证；
- heapdump/env 里的凭据要记录来源与可用性（能否登录/调 API），只贴字符串不算影响。

## 报告口径

组件 + 版本 + CVE/配置 + 验证方式（OOB/回显/双流量）+ 影响 + 修复版本/配置。
KEV 命中标注“在野利用”；只有版本匹配的写 medium + “行为未验证”。

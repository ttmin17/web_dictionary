---
slug: chu0119-pojun-skills-cloud-k8s-hunting
name: cloud-k8s-hunting
tagline: K8s/容器面快速入口：发现 6443/10250/2375/2379 或拿到容器壳时，按本页枚举控制面/节点面；云元数据、凭据、逃逸全链见
  cloud-attack-methods。
summary: 1. API Server：:6443/version、/api/v1/namespaces、/apis； 有 token 时 kubectl
  --token= --server=https://:6443 auth can-i --list。 2.
  Kubelet：:10250/pods、:10250/runningpods/、:10250/metrics； 匿名可列 pod 即节点面打开。 3.
  etcd：:2379/v2/k...
categories:
  - cloud-infra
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
  subpath: skills/cloud-k8s-hunting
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
  path: skills/cloud-k8s-hunting/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:05:24.036Z
  truncated: false
type: agent_skill
skill:
  skill_name: cloud-k8s-hunting
  description: K8s/容器面快速入口：发现 6443/10250/2375/2379
    或拿到容器壳时，按本页枚举控制面/节点面；云元数据、凭据、逃逸全链见 cloud-attack-methods。
  folder_path: skills/cloud-k8s-hunting
  extra_files: []
  pack_total_skills: 25
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: chu0119-pojun
---

# K8s / 容器面入口
先加载 `cloud-attack-methods`：元数据、STS/IAM、对象存储、容器逃逸、CI/CD 都在那里。
本页只补控制面/节点面的枚举顺序与判据。

## 枚举顺序

1. **API Server**：`:6443/version`、`/api/v1/namespaces`、`/apis`；
   有 token 时 `kubectl --token=<t> --server=https://<host>:6443 auth can-i --list`。
2. **Kubelet**：`:10250/pods`、`:10250/runningpods/`、`:10250/metrics`；
   匿名可列 pod 即节点面打开。
3. **etcd**：`:2379/v2/keys`、`:2379/health`；`etcdctl --endpoints=<host>:2379 endpoint health`。
4. **Docker API**：`:2375/version`、`:2375/containers/json`；`docker -H tcp://<host>:2375 ps`。
5. **容器内**：`/var/run/secrets/kubernetes.io/serviceaccount/token`、`env | grep -i kube`；
   `capsh --print`、`mount`、`/proc/1/root`、`/var/run/docker.sock`。

## 通过判据

- 能列出 namespace/pod/secret/configmap，或能读到 SA token 对应的 API 权限；
- Kubelet 匿名 `/pods` 返回真实 pod 列表（不是 401/403）；
- etcd 能读 keys；Docker API 能列容器/镜像；容器内能读宿主文件或宿主进程；
- 只是端口开放/证书错误/统一 403，不算面打开。

## 常见假点

- 6443 返回 401 但换 SA token 后有权限；先枚举 token 再判死。
- 10250 需要客户端证书；`/pods` 403 不代表 `/metrics` 也关。
- 2375 只开 TLS 版（2376）或被网络策略挡住；先看握手。
- 云元数据 401/403 多为 IMDSv2/加固，换 PUT token 再试。

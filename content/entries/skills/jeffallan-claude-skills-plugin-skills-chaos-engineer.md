---
slug: jeffallan-claude-skills-plugin-skills-chaos-engineer
name: chaos-engineer
tagline: Designs chaos experiments, creates failure injection frameworks, and
  facilitates game day exercises for distributed systems — producing runbooks,
  expe
summary: "- Designing and executing chaos experiments - Implementing failure
  injection frameworks (Chaos Monkey, Litmus, etc.) - Planning and conducting
  game day exercises - Building blast radius controls and safety mechanisms..."
categories:
  - other
tags:
  - ai-agents
  - claude
  - claude-code
  - claude-marketplace
status: active
quality_percentile: 72
selection_reason: quality_percentile
first_seen: 2026-11-30
last_updated: 2026-12-07T11:14:56.796Z
source:
  kind: github_repo
  repo: Jeffallan/claude-skills
  subpath: plugin/skills/chaos-engineer
  official_vendor: false
  license: MIT
signals:
  stars: 12623
  last_commit: 2026-12-07T08:12:38Z
  stars_delta_7d: 63
  stars_growth_pct: 0.5
  trending_score: 63.32
  velocity_source: snapshot_delta
  sparkline_4w:
    - 12383
    - 12495
    - 12560
    - 12623
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: Jeffallan/claude-skills
  path: plugin/skills/chaos-engineer/SKILL.md
  branch: main
  fetched_at: 2026-12-07T11:14:10.251Z
  truncated: false
type: agent_skill
skill:
  skill_name: chaos-engineer
  description: Designs chaos experiments, creates failure injection frameworks,
    and facilitates game day exercises for distributed systems — producing
    runbooks, experiment manifests, rollback procedures, and post-mortem
    templates. Use when designing chaos experiments, implementing failure
    injection frameworks, or conducting game day exercises. Invoke for chaos
    experiments, resilience testing, blast radius control, game days,
    antifragile systems, fault injection, Chaos Monkey, Litmus Chaos.
  folder_path: plugin/skills/chaos-engineer
  extra_files:
    - references/chaos-tools.md
    - references/experiment-design.md
    - references/game-days.md
    - references/infrastructure-chaos.md
    - references/kubernetes-chaos.md
  pack_total_skills: 25
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: jeffallan-claude-skills
---

# Chaos Engineer
## When to Use This Skill

- Designing and executing chaos experiments
- Implementing failure injection frameworks (Chaos Monkey, Litmus, etc.)
- Planning and conducting game day exercises
- Building blast radius controls and safety mechanisms
- Setting up continuous chaos testing in CI/CD
- Improving system resilience based on experiment findings

## Core Workflow

1. **System Analysis** - Map architecture, dependencies, critical paths, and failure modes
2. **Experiment Design** - Define hypothesis, steady state, blast radius, and safety controls
3. **Execute Chaos** - Run controlled experiments with monitoring and quick rollback
4. **Learn & Improve** - Document findings, implement fixes, enhance monitoring
5. **Automate** - Integrate chaos testing into CI/CD for continuous resilience

## Reference Guide

Load detailed guidance based on context:

| Topic | Reference | Load When |
|-------|-----------|-----------|
| Experiments | `references/experiment-design.md` | Designing hypothesis, blast radius, rollback |
| Infrastructure | `references/infrastructure-chaos.md` | Server, network, zone, region failures |
| Kubernetes | `references/kubernetes-chaos.md` | Pod, node, Litmus, chaos mesh experiments |
| Tools & Automation | `references/chaos-tools.md` | Chaos Monkey, Gremlin, Pumba, CI/CD integration |
| Game Days | `references/game-days.md` | Planning, executing, learning from game days |

## Safety Checklist

Non-obvious constraints that must be enforced on every experiment:

- **Steady state first** — define and verify baseline metrics before injecting any failure
- **Blast radius cap** — start with the smallest possible impact scope; expand only after validation
- **Automated rollback ≤ 30 seconds** — abort path must be scripted and tested before the experiment begins
- **Single variable** — change only one failure condition at a time until behaviour is well understood
- **No production without safety nets** — customer-facing environments require circuit breakers, feature flags, or canary isolation
- **Close the loop** — every experiment must produce a written learning summary and at least one tracked improvement

## Output Templates

When implementing chaos engineering, provide:
1. Experiment design document (hypothesis, metrics, blast radius)
2. Implementation code (failure injection scripts/manifests)
3. Monitoring setup and alert configuration
4. Rollback procedures and safety controls
5. Learning summary and improvement recommendations

## Concrete Example: Pod Failure Experiment (Litmus Chaos)

The following shows a complete experiment — from hypothesis to rollback — using Litmus Chaos on Kubernetes.

### Step 1 — Create a disposable sample and define steady state

Use a dedicated `chaos-demo` namespace and the sample deployment below. Do not point `appns` at `production`. Before Step 2, Litmus needs two things in that namespace: the `pod-delete` ChaosExperiment and the `pod-delete-sa` service account, both from the [Litmus pod-delete docs](https://litmuschaos.github.io/litmus/experiments/categories/pods/pod-delete/). Check with `kubectl get chaosexperiments,sa -n chaos-demo`.

```bash
kubectl create namespace chaos-demo --dry-run=client -o yaml | kubectl apply -f -
kubectl create deployment my-service --image=nginx:1.27.5 --replicas=3 -n chaos-demo
kubectl rollout status deployment/my-service -n chaos-demo

# Verify baseline: p99 latency < 200ms, error rate < 0.1%
kubectl get deploy my-service -n chaos-demo
kubectl top pods -n chaos-demo -l app=my-service
```

### Step 2 — Create and apply a Litmus ChaosEngine manifest

```yaml
# chaos-pod-delete.yaml
apiVersion: litmuschaos.io/v1alpha1
kind: ChaosEngine
metadata:
  name: my-service-pod-delete
  namespace: chaos-demo
spec:
  appinfo:
    appns: chaos-demo
    applabel: "app=my-service"
    appkind: deployment
  # Limit blast radius: only the sample pods in chaos-demo are eligible.
  engineState: active
  chaosServiceAccount: pod-delete-sa
  experiments:
    - name: pod-delete
      spec:
        components:
          env:
            - name: TOTAL_CHAOS_DURATION
              value: "60"          # seconds
            - name: CHAOS_INTERVAL
              value: "20"          # delete one pod every 20s
            - name: FORCE
              value: "false"
            - name: PODS_AFFECTED_PERC
              value: "33"          # max 33% of replicas affected
```

```bash
# Apply the experiment
kubectl apply -f chaos-pod-delete.yaml

# Watch experiment status
kubectl describe chaosengine my-service-pod-delete -n chaos-demo
kubectl get chaosresult my-service-pod-delete-pod-delete -n chaos-demo -w
```

### Step 3 — Monitor during the experiment

```bash
# Tail application logs for errors
kubectl logs -l app=my-service -n chaos-demo --since=2m -f

# Check ChaosResult verdict when complete
kubectl get chaosresult my-service-pod-delete-pod-delete \
  -n chaos-demo -o jsonpath='{.status.experimentStatus.verdict}'
```

### Step 4 — Rollback / abort if steady state is violated

```bash
# Immediately stop the experiment
kubectl patch chaosengine my-service-pod-delete \
  -n chaos-demo --type merge -p '{"spec":{"engineState":"stop"}}'

# Confirm all sample pods are healthy
kubectl rollout status deployment/my-service -n chaos-demo

# Delete the disposable sample namespace when finished
kubectl delete namespace chaos-demo
```

## Concrete Example: Network Latency with toxiproxy

```bash
# Install toxiproxy CLI
brew install toxiproxy   # macOS; use the binary release on Linux

# Start toxiproxy server (runs alongside your service)
toxiproxy-server &

# Create a proxy for your downstream dependency
toxiproxy-cli create -l 0.0.0.0:22222 -u downstream-db:5432 db-proxy

# Inject 300ms latency with 10% jitter — blast radius: this proxy only
toxiproxy-cli toxic add db-proxy -t latency -a latency=300 -a jitter=30

# Run your load test / observe metrics here ...

# Remove the toxic to restore normal behaviour
toxiproxy-cli toxic remove db-proxy -n latency_downstream
```

## Concrete Example: Chaos Monkey (Spinnaker / standalone)

```bash
# chaos-monkey-config.yml — restrict to a single ASG
deployment:
  enabled: true
  regionIndependence: false
chaos:
  enabled: true
  meanTimeBetweenKillsInWorkDays: 2
  minTimeBetweenKillsInWorkDays: 1
  grouping: APP           # kill one instance per app, not per cluster
  exceptions:
    - account: production
      region: us-east-1
      detail: "*-canary"  # never kill canary instances

# Apply and trigger a manual kill for testing
chaos-monkey --app my-service --account staging --dry-run false
```

Maintained by [@jeffallan](https://github.com/jeffallan), Principal Consultant at [Synergetic Solutions](https://synergetic.solutions)

[Documentation](https://jeffallan.github.io/claude-skills/skills/devops/chaos-engineer/)

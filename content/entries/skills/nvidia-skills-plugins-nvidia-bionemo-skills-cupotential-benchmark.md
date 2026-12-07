---
slug: nvidia-skills-plugins-nvidia-bionemo-skills-cupotential-benchmark
name: cupotential-benchmark
tagline: Use whenever a user asks about cuPotential/OpenMM performance or
  interprets its timing data, including read-only analysis with no GPU run.
  Covers cold
summary: Deliver measured throughput and timing variation for an explicitly
  defined comparison, together with the accuracy evidence needed to interpret
  it.
categories:
  - databases-memory
tags:
  - agent-skills
  - agentic-ai
  - ai-agents
  - claude-code
status: active
quality_percentile: 65
selection_reason: quality_percentile
first_seen: 2026-12-07
last_updated: 2026-12-07T11:14:56.796Z
source:
  kind: github_repo
  repo: NVIDIA/skills
  subpath: plugins/nvidia-bionemo/skills/cupotential-benchmark
  official_vendor: false
  license: Apache-2.0
signals:
  stars: 4377
  last_commit: 2026-12-07T10:10:19Z
  stars_delta_7d: 149
  stars_growth_pct: 3.5
  trending_score: 154.25
  velocity_source: snapshot_delta
  sparkline_4w:
    - 4012
    - 4119
    - 4228
    - 4377
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: NVIDIA/skills
  path: plugins/nvidia-bionemo/skills/cupotential-benchmark/SKILL.md
  branch: main
  fetched_at: 2026-12-07T11:14:27.001Z
  truncated: false
type: agent_skill
skill:
  skill_name: cupotential-benchmark
  description: Use whenever a user asks about cuPotential/OpenMM performance or
    interprets its timing data, including read-only analysis with no GPU run.
    Covers cold-start versus warm throughput, ns/day, break-even counts, empty
    test selections and regressions.
  folder_path: plugins/nvidia-bionemo/skills/cupotential-benchmark
  extra_files:
    - BENCHMARK.md
    - agents/openai.yaml
    - evals/evals.json
    - evals/files/benchmark-attempts.json
    - evals/files/benchmark-system.json
    - evals/files/startup-timings.json
    - references/measurement.md
    - skill-card.md
  pack_total_skills: 25
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: nvidia-skills
---

# Measure cuPotential performance
<!-- SPDX-FileCopyrightText: Copyright (c) 2026 NVIDIA CORPORATION & AFFILIATES. All rights reserved. -->
<!-- SPDX-License-Identifier: Apache-2.0 -->

Deliver measured throughput and timing variation for an explicitly defined
comparison, together with the accuracy evidence needed to interpret it.

The upstream library is [NVIDIA/cuPotential](https://github.com/NVIDIA/cuPotential).
This skill was reviewed against [v0.3.5](https://github.com/NVIDIA/cuPotential/tree/v0.3.5);
match version-specific behavior to the user's selected runtime.

## Instructions

### Define comparable arms

Record the user's system, coordinates/box, force field, precision, timestep,
constraints, hydrogen masses, COM policy, ensemble, output cadence and GPU.
Identify whether the requested comparison concerns force evaluation alone,
complete simulation steps, or end-to-end application runtime.

Use the same physical settings in both arms. Label a cuPotential force plus its
integrator/barostat as an integrated configuration. A force-only speedup needs a
comparison isolating that change. Changing a cutoff, tail model, timestep or
represented spectrum is an accuracy/performance study with additional validation.

Read [measurement procedure](https://github.com/NVIDIA/skills/blob/main/plugins/nvidia-bionemo/skills/cupotential-benchmark/references/measurement.md) for a source-tree runner
or a benchmark in an installed-plugin application. Source checkout and committed
golden results are optional. Verify fixed-configuration accuracy against an
appropriate independent reference before recommending a faster configuration.

### CPU-only fallback

When CPU fallback is permitted, exercise a stock OpenMM `CPU` or `Reference`
control with the same supplied model and report its platform explicitly. Check
finite energy/forces, actual step counts and the timing protocol; an isolated
stock OpenMM environment is an option if installation is allowed. Prepare the
cuPotential arms, but mark their CUDA accuracy checks, timings and speedups
`NOT_RUN`. CPU throughput is a control measurement, not a cuPotential or GPU
benchmark, and cannot establish a GPU speedup or hardware comparison.
Keep an explicitly requested GPU benchmark incomplete until its arms execute.

### Measure the workload

For the source-tree runner, list its stages and collect the selected tests before
timing, as shown in the reference. Reject a zero-test selection as executed
benchmark coverage even if the wrapper exits zero. When auditing saved timings,
state the absolute medians with units as well as the speedup; distinguish a
current paired measurement from a historical regression requiring golden data.

In a saved-record audit, separate recorded facts from hypotheses. Matched physical
settings do not establish that arms ran in one session, back-to-back or under the
same thermal state. An empty selection does not by itself prove a misspelled or
nonexistent selector. A missing golden file does not prove that no historical
timing contract exists. Preserve these unknowns in the recommendation.

Measure installation/build work, cold startup/Context/JIT, and warm execution
separately. Warm both arms, synchronize timed boundaries, use a declared step
budget, and repeat paired trials. Record absolute times, throughput, variation
and the speedup calculation. Include representative reporter/checkpoint costs
when the question concerns the user's real application.

For saved timing analysis, preserve the supplied matched-physical-work assumption
and report median warm steps/s and simulation ns/day when a timestep is supplied:
`ns/day = steps_per_second * timestep_ps * 86400 / 1000`. Report the timestep and
units in the final recommendation, alongside startup-inclusive totals and the
break-even calculation. Keep synthetic inputs labeled as synthetic; arithmetic
alone establishes neither measured GPU performance nor accuracy.

Check GPU activity and clock/thermal conditions. Use the environment's available
clock policy and label unlocked measurements. If attributing a change to graphs
or a backend, inspect actual counters/selection evidence before making that claim.
Profile the observed bottleneck before trying execution controls.

The reviewed OpenMM API derives its own mesh and has a fixed accuracy policy;
do not invent a public alpha/grid autotuning interface. Recheck the installed
version before using numerical or execution settings.

### Report the comparison

Return arm definitions, input/build/device identities, correctness results,
raw trial times, cold/warm summaries and limitations. A completed local timing
without historical golden data is still a measurement. A syntax check, a skipped
GPU run or the blog's published speedup is not a measurement of this workload.

## Examples

Request: "Measure cuPotential's speedup on my OpenMM system without changing my
timestep or force field. Include startup and checkpoint costs."

Use the [measurement procedure](https://github.com/NVIDIA/skills/blob/main/plugins/nvidia-bionemo/skills/cupotential-benchmark/references/measurement.md) to define the two
configurations and collect paired trials. Return fixed-configuration accuracy,
cold-start costs, warm throughput and timing variation. Identify any unavailable
GPU measurements instead of substituting published performance numbers.

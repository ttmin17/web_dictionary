---
slug: nvidia-skills-plugins-nvidia-bionemo-skills-cupotential-validate
name: cupotential-validate
tagline: Use whenever cuPotential/OpenMM energy or force results need checking,
  including read-only saved-array audits, model mismatches, finite differences
  an
summary: Deliver a reproducible conclusion with the comparison actually
  performed, its acceptance criteria, measured errors, and remaining
  uncertainty.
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
  subpath: plugins/nvidia-bionemo/skills/cupotential-validate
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
  path: plugins/nvidia-bionemo/skills/cupotential-validate/SKILL.md
  branch: main
  fetched_at: 2026-12-07T11:14:27.002Z
  truncated: false
type: agent_skill
skill:
  skill_name: cupotential-validate
  description: Use whenever cuPotential/OpenMM energy or force results need
    checking, including read-only saved-array audits, model mismatches, finite
    differences and energy drift. Route simulation force-conversion plans to
    cupotential-openmm.
  folder_path: plugins/nvidia-bionemo/skills/cupotential-validate
  extra_files:
    - BENCHMARK.md
    - agents/openai.yaml
    - evals/evals.json
    - evals/files/different-box.json
    - evals/files/exception-comparison.json
    - evals/files/nonfinite.json
    - evals/files/reference-refinement.json
    - evals/files/reference.json
    - evals/files/zero-reference.json
    - references/protocols.md
  pack_total_skills: 25
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: nvidia-skills
---

# Validate cuPotential results
<!-- SPDX-FileCopyrightText: Copyright (c) 2026 NVIDIA CORPORATION & AFFILIATES. All rights reserved. -->
<!-- SPDX-License-Identifier: Apache-2.0 -->

Deliver a reproducible conclusion with the comparison actually performed, its
acceptance criteria, measured errors, and remaining uncertainty.

The upstream library is [NVIDIA/cuPotential](https://github.com/NVIDIA/cuPotential).
This skill was reviewed against [v0.3.5](https://github.com/NVIDIA/cuPotential/tree/v0.3.5);
match version-specific behavior to the user's selected runtime.

## Instructions

Snapshot comparison and analytic checks can run on CPU. If generating a stock
OpenMM reference on `CPU` or `Reference`, record that platform explicitly and
keep it separate from cuPotential CUDA results. Missing candidate GPU results
remain unavailable; CPU reference success cannot establish candidate agreement.

### Choose the question and reference

Separate preservation of the requested physical model, numerical evaluation
accuracy, and physical/statistical validity of a trajectory. Establish the
installed versions and the smallest faithful reproduction before changing a run.
Preserve the failing inputs and original observations.

Read [reference protocols and snapshot format](https://github.com/NVIDIA/skills/blob/main/plugins/nvidia-bionemo/skills/cupotential-validate/references/protocols.md). Match
coordinates, particle order, box, units, exceptions, switching and tail conventions.
For electrostatic accuracy, assess stock and cuPotential against an appropriately
converged reference. Default Prolate and stock PME can have different approximation
errors. For truncated LJ, keep the same physical cutoff and correction model.
Higher precision alone does not prove reference convergence.

Select checks and budgets before examining candidate results, according to the
user's requested claim and independently assessed reference/precision error.
Retain a failed required check. A later calibration is a separately documented
protocol change, not a reinterpretation of the original pass/fail outcome.

### Measure and investigate

Use fixed configurations first. Report absolute energy difference, force RMS,
largest force-component difference, and a defined relative-force metric when
appropriate. Avoid relative normalization by zero or a nearly cancelling energy
without an absolute budget. The bundled `scripts/compare_snapshots.py` checks
canonical JSON snapshots without importing OpenMM. With no thresholds it produces
diagnostics; with thresholds it judges only those declared checks.
Compute each budget-exceedance ratio from that metric and its own tolerance;
an energy ratio cannot stand in for a force ratio. Include units and distinguish
a model/parameter mismatch from a numerical evaluator error.

For custom interactions, compare finite differences across step sizes away from
nonsmooth boundaries, then inspect cutoff behavior separately. For unstable
trajectories, investigate units, overlapping particles, forces, constraints and
integration settings. A deliberate diagnostic change should retain a baseline
and should not silently alter the production model.

Use NVE conservation/timestep diagnostics for a suitable constant-energy test,
and ensemble/kinetic checks for thermostatted or barostatted simulations. A stable
temperature or matching checkpoint state is only evidence for that observation.
Statistical conclusions require adequate equilibrated, effectively independent data.

### State the supported conclusion

Return commands, input/build identities, reference construction, metrics, budgets,
and passed, failed or unavailable checks. Do not score skipped tests or empty test
selections as executed coverage. CPU analysis of saved arrays can establish their
numeric differences; it does not establish that a GPU execution occurred.

### Bundled helper

| Script | Inputs and output |
|---|---|
| `scripts/compare_snapshots.py` | Candidate and reference JSON snapshots plus optional budget flags; writes JSON metrics and declared-check results. Exit 0: diagnostics/pass; 1: failed checks; 2: invalid input or an unevaluable requested check. See the [snapshot contract](https://github.com/NVIDIA/skills/blob/main/plugins/nvidia-bionemo/skills/cupotential-validate/references/protocols.md). |

## Examples

Request: "Compare these saved candidate and reference snapshots and explain what
the differences establish. I have not selected acceptance budgets yet."

```bash
python /path/to/cupotential-validate/scripts/compare_snapshots.py candidate.json reference.json
```

This produces diagnostics, not a passing accuracy test. To judge a declared
protocol, supply its preselected budget flags; use `--help` and the
[metric definitions](https://github.com/NVIDIA/skills/blob/main/plugins/nvidia-bionemo/skills/cupotential-validate/references/protocols.md) to match their units. Keep reference
convergence, model equivalence and GPU execution evidence separate from this
array comparison.

When supplied arrays are synthetic isolated-contribution inputs, label them
as such in both the saved diagnosis and final answer. Their CPU comparison
does not validate GPU execution, a complete System or a trajectory.

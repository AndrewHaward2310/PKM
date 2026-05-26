---
title: "Paper: SafeFlow (Cho et al., 2026)"
type: entity
entity-kind: paper
aliases: [SafeFlow, Cho 2026, paper-cho-2026-safeflow]
tags: [rl, humanoid, motion-generation, rectified-flow, safety, ood]
created: 2026-04-26
updated: 2026-04-26
sources: ["[[src-2026-03-25-cho-safeflow]]"]
---

# Paper: SafeFlow (Cho et al., 2026)

A direct response to [[paper-xie-2026-textop|TextOp]]. SafeFlow accepts the two-level architecture but argues the generator must own physical feasibility — not delegate it to the tracker. Introduces physics-guided rectified flow matching plus a 3-stage safety gate, and reports a jump from 80.6% → 98.5% success rate on the same hardware with the same RL tracker.

## Citation

Hanbyel Cho, Sang-Hun Kim, Jeonguk Kang, Donghan Koo. "SafeFlow: Real-Time Text-Driven Humanoid Whole-Body Control via Physics-Guided Rectified Flow and Selective Safety Gating." arXiv:2603.23983, Mar 2026. [arXiv](https://arxiv.org/abs/2603.23983).

## What it claims

That kinematic-only motion generators in interactive humanoid control "physically hallucinate" (joint-limit violations, self-collisions) and that the right fix is to (a) bake physics constraints into generation via guided rectified flow + reflow distillation, and (b) add a training-free 3-stage runtime safety gate (semantic OOD → flow Jacobian instability → hard kinematic limits) before the tracker ever sees the trajectory.

## Affiliation

[[samsung-future-robot-ai-group|Future Robot AI Group, Samsung Electronics]].

## Status

Published as arXiv preprint v1 on 2026-03-25. No conference venue noted in v1 metadata.

## Headline results (vs. TextOp baseline, Unitree G1, identical tracker)

- Joint-limit violation rate: 43.14% → **3.08%**
- Self-collision rate: 11.05% → **1.42%**
- Success rate: 80.6% → **98.5%**
- Generator latency: 23.59 ms → **10.80 ms** (after reflow distillation to NFE=1)

## See also

- [[src-2026-03-25-cho-safeflow]] — full ingest summary.
- [[paper-xie-2026-textop]] — the predecessor.
- [[rectified-flow-matching]] · [[reflow-distillation]] · [[safety-gating]] · [[ood-detection-mahalanobis]] — the techniques.
- [[physics-aware-vs-kinematics-only-motion-generation]] — synthesis.

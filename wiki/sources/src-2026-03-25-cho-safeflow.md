---
title: "SafeFlow: Real-Time Text-Driven Humanoid Whole-Body Control via Physics-Guided Rectified Flow and Selective Safety Gating"
type: source
source-type: paper
url: https://arxiv.org/abs/2603.23983
author: Hanbyel Cho, Sang-Hun Kim, Jeonguk Kang, Donghan Koo
date-published: 2026-03-25
date-ingested: 2026-04-26
raw-path: raw/papers/2603.23983v1.pdf
aliases: [SafeFlow, Cho 2026]
tags: [rl, humanoid, motion-generation, rectified-flow, safety, ood, real-time-control]
created: 2026-04-26
updated: 2026-04-27
sources: []
---

# SafeFlow: Real-Time Text-Driven Humanoid Whole-Body Control via Physics-Guided Rectified Flow and Selective Safety Gating

> **Where to start:** this page is part of the TextOp + SafeFlow ingest. The recommended entry point is the synthesis topic [[physics-aware-vs-kinematics-only-motion-generation]] — it lays out the architectural disagreement between the two papers and a reading order across all the new pages. SafeFlow only makes sense after you've read [[src-2026-02-07-xie-textop|TextOp]].

SafeFlow is a direct response to [[src-2026-02-07-xie-textop|TextOp]], built by Samsung's Future Robot AI Group. It accepts TextOp's two-level architecture (high-level generator + low-level RL tracker) but argues that purely kinematic generators "physically hallucinate" — emitting joint-limit violations, self-collisions, and unstable configurations that the downstream tracker cannot safely follow. SafeFlow keeps the tracker fixed and rebuilds the generator around two ideas: (1) **physics-guided rectified flow matching** in a VAE latent space that bakes joint feasibility, self-collision avoidance, stability, and smoothness into the sampling process, and (2) a training-free **3-Stage Safety Gate** at deployment that rejects unsafe inputs and outputs at three levels (semantic OOD, generation instability, hard kinematic limits). On a Unitree G1 (same hardware, same tracker as TextOp for fair comparison), SafeFlow lifts success rate from 80.6% → **98.5%**, drops joint-limit violations from 43.14% → **3.08%**, and runs faster than TextOp's generator (10.8ms vs 23.6ms per step) thanks to reflow distillation to NFE=1.

## Summary

SafeFlow targets two failure modes the authors observed in TextOp: kinematic generators frequently emit physically infeasible references (joint-limit violations 43%, self-collisions 11%) even on in-distribution prompts, and they collapse on out-of-distribution (OOD) prompts in unsafe ways. The argument is that the tracker should not be a janitor for the generator's bad outputs.

**High-level generator: physics-guided rectified flow matching.** They replace TextOp's autoregressive diffusion with [[rectified-flow-matching]] over the same VAE latent space. A learned velocity field $v_\theta(z, u \mid \text{history}, \text{text})$ defines an ODE from noise to motion latent. Physics guidance is added at inference time: a differentiable cost $C$ combining joint-limit barriers, self-collision (over 14 link pairs), CoM smoothness, and joint smoothness is differentiated through the frozen VAE decoder, producing a steered velocity

$$\tilde{v}_\theta = v_\theta - \alpha(u)\,\nabla_z C.$$

This is gradient-based guidance applied to a flow-matching generator — to the authors' knowledge, the first time it's been used for real-robot executability rather than character animation. The guided sampler is expensive (NFE=10, 172ms latency); they then apply [[reflow-distillation]] to internalize the physics constraints into a one-step model (NFE=1, 10.8ms).

**3-Stage Safety Gate.** A hierarchical, training-free firewall on top of the generator:
- **Stage 1 (Input semantic OOD):** Mahalanobis distance in [[clip]] text-embedding space against precomputed training prompt statistics $(\mu, \Sigma)$. Threshold $\tau_{90}$ calibrated to pass 90% of training prompts. Reports AUROC 0.9872 on unseen-verb OOD, 0.9715 on extreme-dynamics OOD. Rejects pass-through to a "stand" fallback. Latency: 0.006ms.
- **Stage 2 (Generation instability):** Probes the flow Jacobian $J = \partial v_\theta / \partial z$ along 16 random unit vectors and computes the standard deviation $R$ of directional sensitivities. High $R$ = chaotic flow region, generation likely structurally unstable. Validated by correlating $R$ quintiles with downstream tracking MPJPE — monotonically increasing. Notably, high-$R$ windows from in-distribution prompts (Q5 ID, 87.4mm) have worse tracking error than low-$R$ windows from OOD prompts (Q1 OOD, 56.6mm), motivating Stage 2's necessity beyond Stage 1. Latency: 3.96ms (the bulk of the gate).
- **Stage 3 (Hard kinematic screen):** Deterministic check on joint position, velocity, and acceleration limits against G1 hardware spec. Final fail-safe before execution. Latency: 0.013ms.

**Tracker:** Identical RL setup to TextOp (same dataset, observations, rewards, domain randomization, BABEL-on-G1 retargeting). The point is to isolate generator changes.

## Key takeaways

- **Physical feasibility is the generator's problem, not the tracker's.** A tracker with a beefier MLP can't compensate for a generator that emits kinematically invalid references — it just degrades fidelity. Push the constraint to the source.
- **Rectified flow + reflow distillation is a real-time-control unlock.** The naive physics-guided sampler is 7× slower than TextOp's diffusion (172ms vs 23.6ms). After reflow distillation to NFE=1, it's 2× faster (10.8ms). This is the trick that makes physics-aware generation practical for streaming control.
- **Hierarchical safety gating is composable and cheap.** The whole 3-stage gate adds 4ms total (still 67.7Hz). Stage 1 alone is essentially free; Stage 2 (Jacobian probing) is the only meaningful cost. The hierarchy is designed so cheap filters run first.
- **Mahalanobis on CLIP embeddings is a strong baseline OOD detector.** Training-free at runtime ($\mu, \Sigma$ precomputed once), AUROC ~0.98, latency 6 microseconds. Generalizes well beyond robotics — see [[ood-detection-mahalanobis]].
- **Diversity vs. safety is a real but smaller-than-it-looks tradeoff.** Baseline TextOp shows higher MModality (1.40 rad vs SafeFlow's 1.09 rad), but on prompts where neither method has joint-limit violations the difference collapses to 1.00 vs 0.99 rad. The gap is mostly "diversity from physically broken motions."

## Notable details

- All baselines/metrics use Unitree G1, BABEL prompts, identical RL tracker, 50 Hz onboard Jetson Orin runtime.
- Generator (Reflow): 92.6 Hz on RTX A6000 — *faster than TextOp's 42.4 Hz baseline*.
- Stage 2 instability score R correlates monotonically with tracking MPJPE across both ID and OOD; this is the empirical justification for why Stage 1 alone is insufficient.
- Self-collision computed over 14 link pairs, sphere radii $\in [0.03, 0.10]$ m, margin 0.03 m.
- Authors note their physics-guided sampling is the first application of the technique to real-robot executability rather than offline character animation (e.g. PhysDiff).

## Notable quotes

> "Existing interactive frameworks lack an explicit runtime mechanism to reject such unsafe references; for instance, TextOp [8] and LangWBC [31] treat the generator largely as a black box and rely on downstream motion tracking controllers to cope with the resulting references."

This is the load-bearing critique. It's the architectural disagreement, not just a performance claim.

## How it updates the wiki

Extends [[text-driven-motion-generation]] with a contradiction callout: kinematic-only is insufficient. Updates [[hierarchical-motion-control]] with the failure-mode analysis. Creates concept pages [[rectified-flow-matching]], [[reflow-distillation]], [[safety-gating]], [[ood-detection-mahalanobis]]. Creates topic page [[physics-aware-vs-kinematics-only-motion-generation]] for the synthesis. Creates [[paper-cho-2026-safeflow]] (paper-as-entity) and stub [[samsung-future-robot-ai-group]].

## Open threads

- **Diversity loss on the upper bound.** SafeFlow loses ~0.1 rad of multimodality even on prompts where both succeed. Small but real. Is this the cost of physics constraints, or an artifact of reflow distillation?
- **Reflow distillation generality.** Reflow internalizes the physics constraints into the network weights. Does this hold up if the hardware changes (e.g., different joint limits)? Or do you need to redistill for every robot?
- **Stage 2 latency.** 3.96ms is the bulk of the gate. Could it be batched/amortized further?
- **No mention of what happens under chained safe-fallbacks.** If the user persistently issues OOD prompts, the robot keeps interpolating to nominal pose. What's the UX here?
- **Need to read the original [[rectified-flow-matching|Rectified Flow]] paper (Liu et al. 2022) to fully evaluate the math.**

## Cross-references in this wiki

- [[paper-cho-2026-safeflow]] — paper-as-entity card.
- [[src-2026-02-07-xie-textop]] — the predecessor it critiques and builds on.
- [[hierarchical-motion-control]] — same architectural pattern.
- [[rectified-flow-matching]] — the generative model technique.
- [[reflow-distillation]] — the inference-acceleration trick.
- [[safety-gating]] — the deployment-time filter pattern.
- [[ood-detection-mahalanobis]] — the Stage-1 OOD detector.
- [[physics-aware-vs-kinematics-only-motion-generation]] — the synthesis topic.

## Sources

This is itself a source. See `raw/papers/2603.23983v1.pdf`.

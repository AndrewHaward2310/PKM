---
title: "Topic: Physics-Aware vs. Kinematics-Only Motion Generation"
type: topic
aliases: [physics-aware vs kinematics-only, kinematic vs physical motion generation]
tags: [motion-generation, humanoid, physics, synthesis]
created: 2026-04-26
updated: 2026-04-27
sources: ["[[src-2026-02-07-xie-textop]]", "[[src-2026-03-25-cho-safeflow]]"]
---

# Topic: Physics-Aware vs. Kinematics-Only Motion Generation

A central design question in language-conditioned humanoid control as of early 2026: **should the high-level motion generator be responsible for emitting physically-feasible references, or should that responsibility live downstream with the tracker?** [[paper-xie-2026-textop|TextOp]] (Feb 2026) takes the kinematics-only-but-tracker-aware position; [[paper-cho-2026-safeflow|SafeFlow]] (Mar 2026) argues the position is incoherent and pushes feasibility upstream. This page captures the synthesis.

## Reading order

Anchor page for the TextOp + SafeFlow ingest. If you are reading this material for the first time, follow this sequence:

1. **This page** — the central architectural disagreement and what's at stake. Read the Thesis section first.
2. [[hierarchical-motion-control]] — the two-level architecture (generator + tracker) that both papers share. Sets the vocabulary for everything else.
3. [[src-2026-02-07-xie-textop]] — TextOp, the baseline system. Read this before SafeFlow — SafeFlow's critique only makes sense once you know what it's critiquing.
4. [[src-2026-03-25-cho-safeflow]] — SafeFlow's response. Pay attention to the failure-mode statistics on TextOp (43% joint-limit violations, etc.); they're the load-bearing empirical claim.
5. [[rectified-flow-matching]] — SafeFlow's core technique change vs TextOp's diffusion. Skip if you already know flow matching.
6. [[safety-gating]] — SafeFlow's 3-stage deployment-time filter. The pattern that's most portable to other domains.
7. [[reflow-distillation]] · [[ood-detection-mahalanobis]] — supporting techniques; read on demand.

## Thesis

Kinematic-only motion generators "physically hallucinate" at rates high enough to materially degrade end-to-end system performance, even on in-distribution prompts. Closing the gap purely on the tracker side (TextOp's approach: train the tracker on generator outputs to make it robust to noise) is a real improvement but has a hard ceiling. Closing the gap on the generator side (SafeFlow's approach: physics-guided sampling + reflow distillation + safety gating) lifts that ceiling at the cost of additional generator complexity and a small diversity penalty. The two strategies are complementary, not exclusive — but if forced to choose, the generator-side fix has the higher upside.

## Evidence

**Kinematic-only generators violate hardware constraints frequently.** SafeFlow benchmarks TextOp on the BABEL validation set (Unitree G1, identical RL tracker for fair comparison): joint-limit violations on 43.14% of generated frames, self-collisions on 11.05%. These rates are not at the OOD edge — they're on in-distribution prompts ([[src-2026-03-25-cho-safeflow|SafeFlow]] Table I).

**The downstream tracker partially compensates but cannot rescue success rate.** With TextOp's references, system-level success rate (sequence completion without falling) is 80.6%, even with the tracker explicitly trained on generator-produced motions ([[src-2026-02-07-xie-textop|TextOp]]'s key trick). That's the ceiling of tracker-side compensation in this setup.

**Generator-side physics-aware sampling lifts the ceiling.** Replacing TextOp's autoregressive diffusion with [[rectified-flow-matching|rectified flow matching]] alone drops joint-limit violations from 43% → 13%. Adding physics-guided sampling drops it further to 6.3%. After [[reflow-distillation]] for real-time deployment, 3.1%. Success rate climbs to **98.5%** with the same tracker.

**Generator-side latency is no longer the bottleneck.** Naive physics-guided sampling is 7× slower than TextOp's diffusion (172ms vs 23.6ms). After reflow distillation, the SafeFlow generator is 2× *faster* than TextOp's at 10.8ms. Adding the full 3-stage [[safety-gating|safety gate]] brings the pipeline to 14.78ms (67.7Hz) — still well above the 50Hz tracker rate.

## Counter-evidence and nuance

**Multimodality / diversity slightly suffers.** SafeFlow reports 1.09 rad multimodality vs TextOp's 1.40 rad. But the gap closes when you control for failure: on the 915 prompts where both methods produce zero joint-limit violations, the difference is 1.00 vs 0.99 rad — essentially equivalent. Most of TextOp's apparent "diversity" is from physically broken motions ([[src-2026-03-25-cho-safeflow]]). So the diversity cost is much smaller than headline numbers suggest, but non-zero.

**TextOp's approach is simpler and modular.** The tracker-side compensation is a few hundred extra training steps with mixed data; the generator stays as-is. SafeFlow requires designing differentiable physics costs, gradient propagation through a frozen VAE decoder during sampling, *and* a reflow distillation pass. It's more capable but more code and more failure modes.

**Hardware specificity.** SafeFlow's physics constraints encode Unitree G1 joint limits and link geometries directly; the reflow-distilled model bakes these in. Portability to other humanoid platforms requires redistillation. TextOp's tracker-side approach is more naturally portable since the tracker is already platform-specific.

**Both approaches are open-loop on environment.** Neither paper handles obstacles, perception, or interactive physical reasoning. Whatever the right framework here is, it's untested under closed-loop deployment.

## Open questions

- **Where exactly should the physics constraints live?** Inference-time guidance (SafeFlow), training-time auxiliary losses, hard architectural constraints, or constrained-decoding rejection sampling? The space of design choices isn't fully explored.
- **Can tracker-side and generator-side compensation be jointly optimized?** Currently both papers freeze one side while training the other. End-to-end fine-tuning across the seam might close more of the gap.
- **How does this scale to harder constraints** (balance under contact, manipulation, environment-aware motion)? SafeFlow's costs are joint-limits, self-collision, smoothness, CoM stability — relatively local and differentiable. Constraints involving environment interaction are not.
- **Empirical question:** if you take TextOp's autoregressive diffusion generator and just add SafeFlow's 3-stage safety gate on top (no rectified flow, no physics guidance), how much of the success rate gain do you recover? This ablation isn't reported in either paper.

## Related pages

- [[hierarchical-motion-control]] — the architectural backdrop.
- [[text-driven-motion-generation]] — the family of generators in question.
- [[motion-tracking-policy]] — the downstream tracker.
- [[rectified-flow-matching]] · [[reflow-distillation]] · [[safety-gating]] — SafeFlow's specific techniques.

## Sources

- [[src-2026-02-07-xie-textop]] — kinematics-only generator + tracker-side data augmentation.
- [[src-2026-03-25-cho-safeflow]] — physics-aware generator + safety gating; documents the kinematic-only failure rate empirically.

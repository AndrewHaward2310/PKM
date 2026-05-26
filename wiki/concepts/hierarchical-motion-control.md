---
title: Hierarchical Motion Control
type: concept
aliases: [two-level motion control, hierarchical humanoid control]
tags: [rl, humanoid, motion-control, architecture]
created: 2026-04-26
updated: 2026-04-27
sources: ["[[src-2026-02-07-xie-textop]]", "[[src-2026-03-25-cho-safeflow]]"]
---

# Hierarchical Motion Control

The architectural pattern of decomposing humanoid whole-body control into a high-level **kinematic generator** (which emits short-horizon reference trajectories from semantic intent — typically text) and a low-level **motion-tracking policy** (which converts those references into joint-level commands at the control rate). The split lets each layer specialize: the generator handles language understanding and motion semantics; the tracker handles physics, balance, and disturbance recovery. Emerging as the dominant pattern for language-conditioned humanoid control as of early 2026.

## What it is

Concretely, at each control step the system computes:

```
xref[t : t+Tfut]   = G(xref[t-Thist : t-1], lt)         # high-level generator
a[t]               = π(xrobot[t-1], a[t-1], xref[t : ]) # low-level tracker
```

where $G$ is text-conditioned (e.g. autoregressive diffusion in [[paper-xie-2026-textop|TextOp]], rectified flow matching in [[paper-cho-2026-safeflow|SafeFlow]]) and $\pi$ is typically an [[ppo|PPO]]-trained MLP policy in physics simulation. The two layers run at different rates — generator at 5–10 Hz on a workstation GPU, tracker at 50 Hz on the robot's onboard computer — connected by a motion buffer.

## Why the decomposition

- **Specialization of training data and objective.** Generators train on motion-capture-plus-text datasets ([[amass]] + [[babel]]); trackers train on physics simulation rollouts. Different distributions, different losses.
- **Robustness to intent change.** Because the generator only commits to a short horizon, the user can revise the language command on the fly without destabilizing what the tracker is currently doing.
- **Compute asymmetry.** Heavy semantic reasoning (CLIP, diffusion/flow) can run off-board; lightweight tracking runs on-board. Real hardware budgets work out.

## Key claims

The pattern is not under dispute, but how the layers contract with each other is.

- **The tracker compensates only so far.** The generator must emit references the tracker can physically follow. [[paper-cho-2026-safeflow]] reports that [[paper-xie-2026-textop]]'s generator emits joint-limit violations on 43% of frames and self-collisions on 11%, even on in-distribution prompts. A more capable tracker doesn't fix this — it just degrades more gracefully.
- **Closing the train/deploy distribution gap is essential.** TextOp closes it on the tracker side, training the policy on generator-produced motions to expose it to the noise it will see at deployment. SafeFlow closes it on the generator side via physics-guided sampling. Both work; both are necessary attentions.
- **Hierarchy doesn't mean black-box layers.** SafeFlow's argument is that early systems (TextOp, LangWBC) treated the generator as a black box and let the tracker handle whatever came out. Adding deployment-time gating (see [[safety-gating]]) on the generator's output before the tracker sees it is a cheap, training-free way to enforce contracts between layers.

## Open questions

- **Where to put the OOD detector.** [[ood-detection-mahalanobis|Mahalanobis on text embeddings]] (Stage 1 of SafeFlow) catches OOD prompts before generation. But the generator can also produce unsafe motions on in-distribution prompts (Stage 2 of SafeFlow shows this empirically). What's the right division of labor?
- **What if the layers were jointly trained?** Both papers train the layers separately. Could end-to-end fine-tuning close the gap further, or does it sacrifice the modularity that makes the pattern useful?
- **Does the pattern scale to closed-loop perception?** Both [[paper-xie-2026-textop|TextOp]] and [[paper-cho-2026-safeflow|SafeFlow]] are open-loop with respect to environment. The two-level pattern hasn't been stress-tested with vision-conditioned generation.

## Related

- [[text-driven-motion-generation]] — the high-level generator family.
- [[motion-tracking-policy]] — the low-level RL policy.
- [[physics-aware-vs-kinematics-only-motion-generation]] — synthesis topic on what the generator should optimize for.
- [[safety-gating]] — runtime contract enforcement between layers.

## Sources

- [[src-2026-02-07-xie-textop]] — establishes the pattern as the dominant design for language-conditioned humanoid control.
- [[src-2026-03-25-cho-safeflow]] — argues for stronger generator-side contracts; reports concrete failure-mode statistics.

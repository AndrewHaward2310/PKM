---
title: Motion Tracking Policy
type: concept
aliases: [motion tracker, whole-body tracking policy, low-level tracking controller]
tags: [rl, ppo, humanoid, motion-tracking, sim-to-real]
created: 2026-04-26
updated: 2026-04-27
sources: ["[[src-2026-02-07-xie-textop]]", "[[src-2026-03-25-cho-safeflow]]"]
---

# Motion Tracking Policy

The low-level component in [[hierarchical-motion-control]]: a goal-conditioned RL policy that converts kinematic reference motion into joint-level commands at the control rate, while maintaining balance, smoothness, and recovery from disturbances. Trained in physics simulation ([[isaac-lab|Isaac Lab]]) with [[ppo|PPO]] over rewards combining tracking objectives and regularization. Runs at 50 Hz on the robot's onboard computer in current systems.

## What it is

A policy

```
π(xrobot[t-1], a[t-1], xref[t : t+Tref-1])  →  a[t]
```

that, at each control step, takes the recent robot state, last action, and a short window of upcoming reference frames ($T_{\text{ref}} = 5$ in TextOp), and emits joint commands. SafeFlow's variant outputs *residual* corrections $\Delta q_\pi$ added to the reference joint targets — this improves robustness to imperfect references.

Training is goal-conditioned: an episode initializes the robot to the first frame of a sampled motion segment and rewards tracking fidelity over a horizon, with termination on timeout or large deviation. Reward terms include tracking error, smoothness, and various regularization terms; domain randomization handles sim-to-real transfer.

## Key claims

- **Closing the training distribution gap is essential.** [[paper-xie-2026-textop|TextOp]] reports that training the tracker only on motion-capture data ([[amass|AMASS]] retargeted to [[unitree-g1]]) leads to degraded performance when the tracker is asked to follow generator-produced references at deployment. Adding ~31 hours of generator-produced motions to the training mix closes the gap. This is the load-bearing trick on the *tracker* side of the kinematic-vs-physical-feasibility problem.
- **The tracker is not a janitor for the generator.** [[paper-cho-2026-safeflow|SafeFlow]]'s argument: a tracker can compensate for small reference noise, but joint-limit violations and self-collisions in the reference will always degrade fidelity. SafeFlow keeps the same RL tracker as TextOp and shows that fixing the *generator* lifts success rate from 80.6% → 98.5% — same tracker, dramatically different system performance.
- **Residual control improves robustness.** SafeFlow's residual-action formulation $q_{\text{target}} = q_{\text{ref}} + \Delta q_\pi$ outperforms direct joint-command output, especially under imperfect references.

## Architectural patterns observed

- MLP policy (single hidden network), no fancy attention or memory beyond proprioceptive history.
- One-stage RL (TextOp explicitly discards multi-stage pipelines for simplicity).
- Body-local frame for future reference observations, ensuring invariance to global pose.

## Open questions

- **How well does the tracker generalize to wildly out-of-distribution references?** SafeFlow's safety gate sidesteps this by rejecting unsafe references upstream, but the tracker's degradation curve under increasingly-OOD references isn't characterized in either paper.
- **What's the right reward formulation?** Both papers point to BeyondMimic-style rewards but report results on aggregate success metrics. Per-component reward ablations aren't reported.
- **End-to-end fine-tuning?** Both systems freeze the tracker during high-level training. Joint fine-tuning could close further gaps but might break modularity.

## Related

- [[hierarchical-motion-control]] — the pattern this concept slots into.
- [[text-driven-motion-generation]] — the upstream producer of references.
- [[ppo]] — the RL algorithm used.
- [[isaac-lab]] — the simulation environment.
- [[unitree-g1]] — the standard real-robot target.

## Sources

- [[src-2026-02-07-xie-textop]] — establishes the data-augmentation trick; baseline tracker design.
- [[src-2026-03-25-cho-safeflow]] — uses identical tracker; argues responsibility belongs upstream.

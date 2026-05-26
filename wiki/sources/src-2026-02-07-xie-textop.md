---
title: "TextOp: Real-time Interactive Text-Driven Humanoid Robot Motion Generation and Control"
type: source
source-type: paper
url: https://arxiv.org/abs/2602.07439
author: Weiji Xie, Jiakun Zheng, Jinrui Han, Jiyuan Shi, Weinan Zhang, Chenjia Bai, Xuelong Li
date-published: 2026-02-07
date-ingested: 2026-04-26
raw-path: raw/papers/2602.07439v1.pdf
aliases: [TextOp, Xie 2026]
tags: [rl, humanoid, motion-generation, motion-tracking, diffusion, real-time-control]
created: 2026-04-26
updated: 2026-04-27
sources: []
---

# TextOp: Real-time Interactive Text-Driven Humanoid Robot Motion Generation and Control

> **Where to start:** this page is part of the TextOp + SafeFlow ingest. The recommended entry point is the synthesis topic [[physics-aware-vs-kinematics-only-motion-generation]] — it lays out the architectural disagreement between the two papers and a reading order across all the new pages.

TextOp is the first system to drive a universal humanoid whole-body controller with **streaming language commands** that can be revised on the fly during execution, rather than committing to a fixed motion plan upfront. The authors (TeleAI / Shanghai Jiao Tong University) decompose the problem into a high-level autoregressive text-conditioned motion diffusion model and a low-level RL motion-tracking policy, with two key design choices — a robot-skeleton motion representation respecting single-DoF joints, and tracker training augmented with generator-produced motions — that make the architecture work on real hardware (Unitree G1). Demonstrated through 30-second one-take real-robot trials covering dancing, jumping, martial arts, and instrument-playing, with on-the-fly command edits.

## Summary

The paper frames a control gap: existing universal humanoid controllers are driven either by predefined trajectories (no real-time intent) or teleoperation (no autonomy). TextOp closes this gap with a two-level architecture. The high-level generator $G$ is a VAE-plus-latent-diffusion model (DART-style) that, at each step, emits a horizon-8 future kinematic reference conditioned on a 2-frame history and the current text command. The low-level tracker $\pi$ is an MLP policy trained with [[ppo]] in IsaacLab to convert kinematic references into joint commands at 50 Hz on the robot.

Two design choices are load-bearing. First, the **robot-skeleton motion representation** — a per-frame feature vector encoding root yaw deltas, foot contacts, root height, joint positions, and joint deltas in a yaw-aligned local frame — replaces the standard SMPL/HumanML3D-style human-skeleton representation. The argument: humanoid robots have single-DoF rotational joints, and forcing a 3-DoF ball-joint representation introduces a retargeting gap. Their representation enforces robot kinematic constraints natively. Second, the **tracker is trained on generator-produced motions**, not just MoCap. They sample 5,368 generator clips totalling 31.48 hours and mix them into training, exposing the policy to the noise and variability it will see at deployment. Ablations show this is what makes real-robot deployment robust — without it, tracker performance degrades on generator output even when MoCap performance is fine.

The system is deployed asymmetrically: generator at 6.25 Hz on an external RTX 4090 (TensorRT), tracker at 50 Hz on the robot's onboard computer (ONNX Runtime), with a motion buffer bridging the two over wired/wireless network.

## Key takeaways

- **Two-level decomposition is the right factoring.** Separating semantic intent (high-level generator) from physical execution (low-level tracker) lets each side specialize without compromising the other. This pattern carries over — see [[hierarchical-motion-control]].
- **Robot-skeleton representation > human-skeleton representation for robot motion generation.** Embedding the single-DoF constraint into the feature space means the generator can't easily emit kinematically invalid motions in that dimension. Tabled ablations show this beats HumanML3D-style and RobotMDM-style representations on most segment- and transition-level metrics.
- **Closing the train/deploy distribution gap matters more than fancy losses.** Training the tracker on generator outputs (with self-rollout for the VAE during training) is what makes the system work end-to-end. Both pieces are about distribution alignment, not capacity.
- **Real hardware constraints shape the design.** 50 Hz tracker, 6.25 Hz generator, asymmetric compute — the architecture is implicitly designed around realistic latency budgets, not just metric-chasing.
- **Honest scope limit.** No environment perception. The robot doesn't see obstacles or react to the world; it only follows language. Future work explicitly calls out integrating perception and high-level reasoning.

## Notable details

- Data: AMASS (12,296 clips / 40.67 h public) + BABEL annotations + small private dance/martial-arts dataset (403 clips / 3.12 h). Mirror-augmented to 83,478 segment-text pairs.
- Diffusion: DDPM-style, 5 denoising steps, classifier-free guidance scale 5, [[clip]] text encoder.
- Generator-produced augmentation: 20-second BABEL text streams fed to G, producing 5,368 clips / 31.48 h.
- Real-robot experiments: 30-second long-horizon trials with random command streams or fixed loops (`punch`, `wave right hand`, `strum guitar with left hand`, `play the violin`); high success rate on all.

## How it updates the wiki

This is the founding source for the [[hierarchical-motion-control]] pattern in this wiki. Establishes baseline pages for [[text-driven-motion-generation]] and [[motion-tracking-policy]]. Creates entity page [[paper-xie-2026-textop]] (the paper-as-object — likely to be cited again). Author entity [[weinan-zhang]] (corresponding, well-known RL researcher). Org entity [[teleai]].

## Open threads

- The HumanML3D vs. robot-skeleton comparison is reported on aggregate metrics — would be useful to know which skill *categories* benefit most. Locomotion vs. expressive gestures may behave differently.
- Generator at 6.25 Hz is fine when the tracker handles the 50 Hz interpolation, but it caps how fast intent revision can take effect. Worth investigating in follow-ups (e.g. SafeFlow's reflow-distilled variant — see [[reflow-distillation]]).
- No ablation on $T_{\text{history}}/T_{\text{future}}$ ($=2 / =8$). What's the latency-vs-coherence tradeoff there?
- Generator runs on external GPU. For untethered deployment, on-robot generator inference is required. Reflow distillation (SafeFlow) is one answer.

## Cross-references in this wiki

- [[paper-xie-2026-textop]] — paper-as-entity card.
- [[hierarchical-motion-control]] — the two-level architectural pattern, of which TextOp is the canonical example.
- [[text-driven-motion-generation]] — the high-level generator family.
- [[motion-tracking-policy]] — the low-level RL policy.
- [[src-2026-03-25-cho-safeflow]] — SafeFlow, the direct response to this paper.
- [[physics-aware-vs-kinematics-only-motion-generation]] — synthesis topic on the gap SafeFlow exposes.

## Sources

This is itself a source. See `raw/papers/2602.07439v1.pdf`.

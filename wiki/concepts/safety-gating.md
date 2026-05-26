---
title: Safety Gating
type: concept
aliases: [safety gate, deployment-time safety filter, runtime safety check]
tags: [safety, ood, deployment, motion-control, runtime-filter]
created: 2026-04-26
updated: 2026-04-27
sources: ["[[src-2026-03-25-cho-safeflow]]"]
---

# Safety Gating

A deployment-time pattern that interposes one or more **training-free filters** between a generative model and its downstream consumer, rejecting outputs that would be unsafe to execute. Distinguished from constraint-aware training in that gating runs only at inference, requires no model retraining when the constraints change, and can be added or removed without affecting the underlying generator. Made concrete in [[paper-cho-2026-safeflow|SafeFlow]] as a 3-stage hierarchical filter for [[hierarchical-motion-control|hierarchical humanoid control]].

## What it is

A pipeline `prompt → [Stage 1: input filter] → generator → [Stage 2: model filter] → [Stage 3: output filter] → tracker`, where each stage can reject the trajectory and trigger a safe fallback (e.g. interpolating to a nominal pose). Stages are ordered cheap-first so most rejections happen with minimal latency.

## SafeFlow's three stages (concrete instantiation)

- **Stage 1 — Input semantic OOD filter.** [[ood-detection-mahalanobis|Mahalanobis distance]] in [[clip|CLIP]] text-embedding space. Reject prompts whose distance from the training-prompt distribution exceeds a calibrated threshold $\tau_{90}$. Latency: ~6 microseconds. Catches "levitate," "do a flying tornado kick," etc.
- **Stage 2 — Generation instability filter.** Probes the flow field's Jacobian $J = \partial v_\theta / \partial z$ along 16 random unit vectors. The standard deviation $R$ of directional sensitivities is the **generation instability score**. High $R$ = chaotic / near-singular flow region $\Rightarrow$ reject. Latency: ~4ms (the bulk of the gate's cost). Empirically, $R$ correlates monotonically with downstream tracking MPJPE — even high-$R$ windows from in-distribution prompts have worse tracking error than low-$R$ windows from OOD prompts, motivating Stage 2's necessity beyond Stage 1.
- **Stage 3 — Hard kinematic screen.** Deterministic check on joint positions, velocities, and accelerations against the robot's hardware spec. Rejects motion segments that violate $q \in [q_{\min}, q_{\max}]$, $|\dot{q}| > \dot{q}_{\max}$, or $|\ddot{q}| > \ddot{q}_{\max}$. Latency: ~13 microseconds. Last-line defense.

Total added latency: ~4ms. Total pipeline: 14.78ms / 67.7Hz, comfortably above the 50Hz tracker rate.

## Key claims

- **Hierarchical, cheap-first ordering is the right structure.** Stages 1 and 3 are essentially free; Stage 2 is the only meaningful cost and only fires when Stage 1 lets the prompt through.
- **Multiple stages are necessary, not redundant.** Stage 1 catches semantic OOD. Stage 2 catches in-distribution prompts that produce unstable generations. Stage 3 catches both, plus any latent failures the first two miss. SafeFlow shows empirically that no single stage suffices — high-$R$ windows from ID prompts (87.4mm tracking MPJPE) prove Stage 2 isn't redundant with Stage 1.
- **Training-free is the load-bearing property.** All three stages can be added to any flow- or diffusion-based generator without retraining. This means the safety contract evolves separately from the generator's capabilities.

## Variations and generalizations

- The pattern decouples nicely from the specific generator. Stage 1 (Mahalanobis on embeddings) works for any text-conditioned model. Stage 2 (Jacobian probing) is specific to flow matching but the principle — measure inference-time instability via local geometry — generalizes. Stage 3 is hardware-specific but trivially portable.
- Could be applied to other domains: text-to-action (manipulation), text-to-video, code generation. Anywhere a model produces structured outputs that have feasibility constraints.

## Open questions

- **Persistent OOD UX.** What happens if the user keeps issuing OOD prompts? SafeFlow falls back to "stand" + nominal pose interpolation. No discussion of whether the user is told *why* their prompt was rejected, or how to recover gracefully.
- **Calibration drift.** Stage 1's $\tau_{90}$ is calibrated once on training prompts. As the generator is updated (new training data, fine-tuning), do thresholds need recalibration?
- **Adversarial robustness.** Mahalanobis on text embeddings is well-studied to have failure modes under adversarial inputs. Untested in this paper.

## Related

- [[ood-detection-mahalanobis]] — Stage 1's specific technique.
- [[hierarchical-motion-control]] — the architectural pattern this gating sits inside.
- [[rectified-flow-matching]] — Stage 2 specifically targets flow-matching dynamics.

## Sources

- [[src-2026-03-25-cho-safeflow]] — introduces the 3-stage gate.

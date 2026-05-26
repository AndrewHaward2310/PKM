---
title: Reflow Distillation
type: concept
aliases: [reflow, flow distillation, NFE=1 distillation]
tags: [generative-models, flow-matching, distillation, real-time-inference]
created: 2026-04-26
updated: 2026-04-27
sources: ["[[src-2026-03-25-cho-safeflow]]"]
---

# Reflow Distillation

A distillation procedure for [[rectified-flow-matching|rectified flow matching]] models that compresses a multi-step ODE solver into a one-step model by retraining the network to follow straight paths between sampled noise and target data points. Used by [[paper-cho-2026-safeflow|SafeFlow]] to make physics-guided motion generation real-time-feasible: a slow guided sampler at NFE=10 (172ms / step) is distilled to a one-step model (NFE=1, 10.8ms / step) — fast enough to outpace [[paper-xie-2026-textop|TextOp]]'s baseline diffusion at 23.6ms.

## What it is

Once a base rectified flow model is trained, you do a second training pass:

1. Sample noise points $z_0 \sim \mathcal{N}(0, I)$.
2. Run the (expensive) full sampler — possibly with guidance applied — to get the corresponding target data point $z_1^{\text{guided}}$.
3. Treat the synthetic pairs $(z_0, z_1^{\text{guided}})$ as training data and retrain the velocity field to follow the straight path between them.

The resulting model has internalized whatever the full sampler was doing — including any inference-time guidance — into its weights. At deployment you no longer need to run the multi-step solver or compute online cost gradients.

## Why it matters

- **Internalizes inference-time guidance.** SafeFlow's physics guidance requires backpropagating through a frozen VAE decoder at every ODE integration step, which is expensive. Reflow bakes the result of that guidance into the weights, so deployment-time inference is just one forward pass through the velocity field.
- **Real-time control unlock.** The 172ms → 10.8ms latency drop is what makes physics-aware generation usable for streaming control. Without it, the generator would gate the whole system to ~6 Hz; with it, the generator runs at 92.6 Hz on an A6000 and the bottleneck moves elsewhere.
- **Composes with [[safety-gating]].** SafeFlow's full pipeline — reflow generator + 3-stage safety gate — is 14.78ms total, 67.7Hz, comfortably above the 50Hz tracker rate.

## Key claims

- Reflow distillation **preserves physical compliance** — joint-limit violations stay at 3.08% (vs 6.32% pre-distillation), which the authors interpret as the constraints being well-internalized rather than degraded.
- Distillation is essentially free in compute relative to the original training (200k iterations more in SafeFlow).
- The straightness of rectified flow paths is *why* reflow works — distilling a curvy path into one step would lose information; distilling a roughly straight path doesn't.

## Open questions

- **Hardware specificity.** The physics constraints distilled into the weights bake in a specific robot's joint limits, link geometries, etc. Does this require redistillation for every new robot? SafeFlow's experiments are all on Unitree G1.
- **Diversity loss attribution.** SafeFlow loses ~0.1 rad of multimodality on prompts where both methods succeed cleanly. Is this the cost of physics guidance, of distillation, or both? Not separated in the ablations.
- **Safety bound after distillation.** Distillation is statistical — does it ever produce single-step outputs that violate constraints the multi-step guided sampler would have caught? Stage 3 hard kinematic screen (see [[safety-gating]]) acts as a fail-safe.

## Related

- [[rectified-flow-matching]] — the prerequisite generative model.
- [[safety-gating]] — composes with reflow to keep the deployment pipeline real-time and safe.

## Sources

- [[src-2026-03-25-cho-safeflow]] — uses reflow distillation to compress a physics-guided sampler from NFE=10 to NFE=1.

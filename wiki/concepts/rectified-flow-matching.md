---
title: Rectified Flow Matching
type: concept
aliases: [rectified flow, flow matching, RFM]
tags: [generative-models, flow-matching, ode, motion-generation]
created: 2026-04-26
updated: 2026-04-27
sources: ["[[src-2026-03-25-cho-safeflow]]"]
---

# Rectified Flow Matching

A generative-modeling technique that learns a velocity field defining an ODE which transports a noise distribution to a data distribution along approximately straight paths. Used in [[paper-cho-2026-safeflow|SafeFlow]] as the high-level motion generator's core, replacing the autoregressive diffusion of [[paper-xie-2026-textop|TextOp]]. Foundational reference (not yet ingested into this wiki): Liu et al. 2022, *"Flow Straight and Fast: Learning to Generate and Transfer Data with Rectified Flow."*

## What it is

Given a data distribution $z_1$ (motion latents in SafeFlow's case) and a noise distribution $z_0 \sim \mathcal{N}(0, I)$, train a velocity field $v_\theta(z, u \mid \text{cond})$ such that following the ODE

$$\frac{dz_u}{du} = v_\theta(z_u, u \mid \text{cond})$$

from $u=0$ to $u=1$ carries $z_0$ to $z_1$. Training uses the rectified flow matching loss:

$$\mathcal{L} = \mathbb{E}\left[\,\| v_\theta(z_u, u \mid \text{cond}) - (z_1 - z_0) \|^2\,\right]$$

where $z_u = u \cdot z_1 + (1-u) \cdot z_0$ is a linear interpolation. The target velocity $z_1 - z_0$ is constant along that path — the model learns to predict the straight-line velocity given an intermediate point and conditioning.

At inference, sample $z_0 \sim \mathcal{N}(0, I)$, integrate the ODE with $N$ steps (Euler or similar). $N$ is the **number of function evaluations** (NFE).

## Why use it for motion generation

- **Fewer steps than diffusion.** Diffusion typically needs 5–50+ denoising steps; rectified flow can match generation quality with a handful of Euler steps, and after [[reflow-distillation]] can do it in a single step (NFE=1).
- **Tractable guidance.** The velocity field is differentiable, so gradient-based guidance (e.g. physics costs in SafeFlow: $\tilde{v} = v - \alpha \nabla_z C$) plugs in cleanly.
- **Stable training.** SafeFlow notes that even before physics guidance, switching from autoregressive diffusion to flow matching alone drops joint-limit violations from 43% (TextOp) to 13% (SafeFlow with flow matching only). Some of that may just be that flow matching's smoother path makes the manifold easier to stay on.

## Key claims (in the SafeFlow context)

- Flow matching is a **better backbone than autoregressive diffusion** for this real-time short-horizon motion-generation task: faster, more amenable to physics guidance, intrinsically more stable.
- The straightness of rectified flow paths is what makes [[reflow-distillation]] work — reflow distills a guided multi-step flow into a one-step model by retraining on synthetic $(z_0, z_1^{\text{guided}})$ pairs along straight paths.

## Open questions

- The 13% → 3% drop from physics guidance suggests the constraints are doing real work, but the 43% → 13% drop *before* guidance suggests a chunk of TextOp's failures may be diffusion-specific. Is autoregressive diffusion actually worse at staying on the kinematic manifold, or is something else (e.g. CFG scale, denoising step count) responsible?
- How does flow matching's diversity compare to diffusion? SafeFlow reports lower MModality (1.09 vs 1.40 rad) but mostly attributable to the baseline's invalid motions. Open in general.

## Related

- [[reflow-distillation]] — the inference-acceleration technique that pairs with rectified flow.
- [[text-driven-motion-generation]] — the application here.
- [[paper-cho-2026-safeflow]] — the paper using it.

## To read next

- **Liu et al. 2022, Rectified Flow** — the foundational paper. SafeFlow assumes you know it. Worth queuing as the next ingest.

## Sources

- [[src-2026-03-25-cho-safeflow]] — uses rectified flow matching as the generator's backbone.

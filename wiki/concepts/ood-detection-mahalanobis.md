---
title: OOD Detection via Mahalanobis Distance
type: concept
aliases: [Mahalanobis OOD, Mahalanobis distance OOD detection]
tags: [ood, anomaly-detection, embeddings, runtime-filter]
created: 2026-04-26
updated: 2026-04-27
sources: ["[[src-2026-03-25-cho-safeflow]]"]
---

# OOD Detection via Mahalanobis Distance

A simple, training-free out-of-distribution detector: compute the Mahalanobis distance from a test point's embedding to the precomputed mean and covariance of an in-distribution training set, and reject inputs whose distance exceeds a calibrated threshold. Used in [[paper-cho-2026-safeflow|SafeFlow]] Stage 1 to filter unsafe text prompts before they reach the motion generator. Useful broadly as a baseline OOD detector wherever pretrained embeddings are available.

## What it is

Given a training set of in-distribution embeddings $\{e_i\}$ (e.g. [[clip|CLIP]] text embeddings of the training prompt corpus):

1. **Offline:** compute $\mu = \text{mean}(e_i)$, $\Sigma = \text{cov}(e_i)$. Cache.
2. **Online:** for a new input $e_t$, compute $d^2(e_t) = (e_t - \mu)^\top \Sigma^{-1} (e_t - \mu)$. If $d^2 > \tau$, reject.

Threshold $\tau$ is typically calibrated to a target false-rejection rate on in-distribution data — e.g. SafeFlow uses $\tau_{90}$ set so that 90% of training prompts pass.

## Why it works (and when it doesn't)

- **Cheap.** Single matrix-vector product per input. SafeFlow reports 6 microseconds latency.
- **No training.** Just compute statistics over the training embeddings once.
- **Effective on natural distribution shift.** SafeFlow reports AUROC 0.9872 on "unseen verbs" OOD, 0.9715 on "extreme dynamics" OOD. Strong baselines for naturally-shifted prompts.
- **Failure mode: in-distribution but model-broken.** An input can pass Mahalanobis filtering yet still cause the downstream model to behave poorly (e.g., flow field instability from random sampling, even on familiar prompts). SafeFlow's Stage 2 ([[safety-gating]]) exists exactly because Stage 1 isn't sufficient — high-instability windows on in-distribution prompts (Q5 ID, 87.4mm tracking MPJPE) prove this empirically.
- **Failure mode: adversarial inputs.** Carefully constructed inputs can score low Mahalanobis distance while being semantically OOD. Not addressed in the SafeFlow paper.
- **Assumes Gaussian distribution.** Mahalanobis distance is exact for multivariate Gaussian; embeddings often aren't. Still works in practice as a coarse filter.

## Key claims

- Mahalanobis on a strong pretrained text embedding (CLIP) is a **strong OOD-detection baseline** for text-conditioned models, with effectively zero runtime cost.
- A single-stage filter on input embeddings alone is **insufficient** for safe deployment of generative models — even valid-looking inputs can cause the downstream model to fail. Composes with model-level and output-level filters; see [[safety-gating]].

## Generalizations beyond robotics

- Same pattern works on image embeddings (e.g. CLIP-image), audio embeddings, code-model embeddings, etc.
- For high-dimensional embeddings, regularize $\Sigma$ (or use a low-rank approximation) for stable inversion.
- For non-Gaussian distributions, replace with k-nearest-neighbor distance, kernel density, or normalizing flow likelihood — but Mahalanobis is the cheap default.

## Related

- [[safety-gating]] — the multi-stage pattern that uses this as Stage 1.
- [[clip]] — the text encoder providing the embedding space.

## Sources

- [[src-2026-03-25-cho-safeflow]] — Stage 1 of the 3-stage safety gate.

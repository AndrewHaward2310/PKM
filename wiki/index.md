---
title: Index
type: index
updated: 2026-04-26
---

# Index

The catalog of every page in the wiki. Read this first when answering a query — it's the map. Updated on every ingest.

Counts: **2 sources · 5 entities · 7 concepts · 1 topic · 0 ideas · 0 books**

## Sources

*One page per ingested source, reverse-chronological.*

- [[src-2026-03-25-cho-safeflow]] — SafeFlow (Cho et al., Samsung): physics-guided rectified flow + 3-stage safety gate; direct response to TextOp.
- [[src-2026-02-07-xie-textop]] — TextOp (Xie et al., TeleAI/SJTU): real-time text-driven humanoid control via two-level autoregressive diffusion + RL tracker.

## Entities

*People, models, methods, projects, organizations, papers-as-objects. Alphabetical.*

- [[paper-cho-2026-safeflow]] — SafeFlow paper-as-entity card.
- [[paper-xie-2026-textop]] — TextOp paper-as-entity card.
- [[samsung-future-robot-ai-group]] — Samsung Electronics' Future Robot AI Group; SafeFlow's affiliation.
- [[teleai]] — Institute of Artificial Intelligence (China Telecom); TextOp's lead affiliation.
- [[weinan-zhang]] — RL researcher at SJTU; TextOp corresponding author.

## Concepts

*Abstract ideas, techniques, frameworks. Alphabetical.*

- [[hierarchical-motion-control]] — the dominant two-level architectural pattern (high-level generator + low-level RL tracker) for language-conditioned humanoid control.
- [[motion-tracking-policy]] — the low-level RL policy that converts kinematic references into joint commands at the control rate.
- [[ood-detection-mahalanobis]] — training-free OOD detector via Mahalanobis distance on pretrained embeddings.
- [[rectified-flow-matching]] — flow-matching generative model with approximately straight ODE paths; SafeFlow's generator backbone.
- [[reflow-distillation]] — distill a multi-step (possibly guided) flow into a one-step model; SafeFlow's real-time-inference unlock.
- [[safety-gating]] — training-free runtime filter pattern (input → model → output) for rejecting unsafe generated outputs.
- [[text-driven-motion-generation]] — family of generative models that produce humanoid motion from streaming text.

## Topics

*Cross-cutting overviews and syntheses — pages that pull together evidence from many sources around a thesis. Alphabetical.*

- [[physics-aware-vs-kinematics-only-motion-generation]] — should the high-level generator own physical feasibility, or should that live downstream with the tracker? Synthesis of TextOp vs. SafeFlow.

## Ideas

*Captured ideas, open questions, hypotheses. Newest first.*

_(empty — drop a note in `raw/notes/` or capture an idea in chat.)_

## Books

*One subfolder per book under `wiki/books/`. Alphabetical by title.*

_(empty)_

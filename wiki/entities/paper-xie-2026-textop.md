---
title: "Paper: TextOp (Xie et al., 2026)"
type: entity
entity-kind: paper
aliases: [TextOp, Xie 2026, paper-xie-2026-textop]
tags: [rl, humanoid, motion-generation, real-time-control]
created: 2026-04-26
updated: 2026-04-26
sources: ["[[src-2026-02-07-xie-textop]]"]
---

# Paper: TextOp (Xie et al., 2026)

A canonical paper-as-entity card. TextOp is the first system to drive a universal humanoid whole-body controller with streaming language commands that can be revised on the fly during execution. Likely to be cited frequently in subsequent work — already established as the baseline in [[paper-cho-2026-safeflow|SafeFlow]].

## Citation

Weiji Xie, Jiakun Zheng, Jinrui Han, Jiyuan Shi, Weinan Zhang, Chenjia Bai, Xuelong Li. "TextOp: Real-time Interactive Text-Driven Humanoid Robot Motion Generation and Control." arXiv:2602.07439, Feb 2026. [arXiv](https://arxiv.org/abs/2602.07439) · [project page](https://text-op.github.io/).

## What it claims

That you can drive a universal humanoid controller from streaming text in real time, revising intent during execution, by separating high-level autoregressive motion generation from low-level RL motion tracking — provided you (a) use a robot-skeleton motion representation rather than a human-skeleton one, and (b) augment tracker training with motions produced by the generator itself.

## Affiliation

[[teleai|Institute of Artificial Intelligence (TeleAI)]], China Telecom + [[weinan-zhang|Shanghai Jiao Tong University (SJTU)]] + East China University of Science and Technology.

Corresponding authors: Weinan Zhang (SJTU), Chenjia Bai (TeleAI).

## Status

Published as arXiv preprint v1 on 2026-02-07. No conference venue noted in v1 metadata.

## See also

- [[src-2026-02-07-xie-textop]] — full ingest summary with method, results, and open threads.
- [[hierarchical-motion-control]] — the design pattern.
- [[paper-cho-2026-safeflow]] — direct response.

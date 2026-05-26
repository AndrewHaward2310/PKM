---
title: Text-Driven Motion Generation
type: concept
aliases: [text-conditioned motion generation, language-conditioned motion]
tags: [motion-generation, text-conditioning, diffusion, rectified-flow]
created: 2026-04-26
updated: 2026-04-27
sources: ["[[src-2026-02-07-xie-textop]]", "[[src-2026-03-25-cho-safeflow]]"]
---

# Text-Driven Motion Generation

A family of generative models that produce humanoid motion sequences conditioned on natural-language prompts. Used as the high-level component in [[hierarchical-motion-control]] for language-conditioned humanoid robots. The relevant subfamily for real-time interactive control is **autoregressive, short-horizon** generators that condition on a small history window and the streaming text command, rather than offline one-shot text-to-motion models.

## What it is

A model G that maps `(motion history, current text command) → short-horizon future motion reference`. Typical setup: a VAE encodes motion features into a latent space, and a generative head (diffusion or flow matching) models the text-conditional distribution of latents. Text is encoded with a pretrained encoder ([[clip|CLIP]] in both [[paper-xie-2026-textop|TextOp]] and [[paper-cho-2026-safeflow|SafeFlow]]).

Two design axes matter:

1. **Motion representation.** Whether to use a human-skeleton representation (e.g. [[smpl|SMPL]], HumanML3D-style) or a robot-skeleton representation. TextOp argues the latter is necessary — humanoid robots have single-DoF rotational joints and a 3-DoF ball-joint representation introduces a retargeting gap. Their DoF-based local incremental representation enforces robot kinematic constraints natively.
2. **Generative head.** Autoregressive diffusion (TextOp, DART-style with 5 DDPM steps + classifier-free guidance) vs [[rectified-flow-matching|rectified flow matching]] (SafeFlow, distilled to NFE=1 via [[reflow-distillation]]).

## Key claims

- **Motion representation is load-bearing.** TextOp's ablations show robot-skeleton representations beat human-skeleton ones on most segment- and transition-level metrics for a humanoid target.
- **Kinematic-only generators "physically hallucinate."** > ⚠ Contradicts naive interpretations of TextOp's framing. [[paper-cho-2026-safeflow|SafeFlow]] reports that even a strong autoregressive diffusion generator with TextOp's robot-skeleton representation emits joint-limit violations on 43% of frames and self-collisions on 11%, even on in-distribution prompts. The fix is either to train on generator-produced motions to make the *tracker* robust (TextOp), or to inject [[physics-aware-vs-kinematics-only-motion-generation|physics-aware constraints]] into the generation process itself (SafeFlow). The two strategies are complementary, not exclusive.
- **Streaming text is a continuously-revisable control signal**, not a one-shot specification. Both TextOp and SafeFlow embed this assumption: short-horizon generation ($T_{\text{fut}} = 8$ frames) and a small history window ($T_{\text{hist}} = 2$) let intent updates take effect within a few control steps.

## Open questions

- Is the multimodality drop under physics-aware sampling (~0.1 rad in SafeFlow) the cost of the constraints themselves or an artifact of distillation? See [[reflow-distillation]] open threads.
- What's the right horizon length? Both papers use $T_{\text{fut}} = 8$. No ablation reported.
- All current systems are open-loop on environment. Closed-loop, vision-conditioned generation is the obvious next step but unexplored in the current literature.

## Related

- [[hierarchical-motion-control]] — the architectural pattern this concept slots into.
- [[motion-tracking-policy]] — the downstream consumer of generated references.
- [[rectified-flow-matching]] — SafeFlow's choice of generative head.
- [[physics-aware-vs-kinematics-only-motion-generation]] — the synthesis topic.

## Sources

- [[src-2026-02-07-xie-textop]] — autoregressive diffusion + robot-skeleton representation.
- [[src-2026-03-25-cho-safeflow]] — rectified flow matching + physics-guided sampling; documents the kinematic-only failure mode.

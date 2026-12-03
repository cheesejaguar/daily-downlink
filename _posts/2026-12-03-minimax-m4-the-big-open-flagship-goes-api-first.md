---
title: "MiniMax M4 — the 2.74T open-weight flagship goes API-first, weights still pending"
date: 2026-12-03 14:40:00 -0800
excerpt: "MiniMax's M4 — a 2.74T-parameter, 66B-active natively multimodal MoE with 1M context — ships to the API at $0.80/$3.10 per million tokens on domestic Ascend silicon, with open weights promised but not yet released."
categories: [commentary]
draft: false
---

MiniMax shipped M4 today: a natively multimodal 2.74T-parameter Mixture-of-Experts (66B active per token, 384 routed experts top-4 + 1 shared, 68 layers) with a 1M-token context window. It is the biggest open-weight model the lab has announced — bigger than Amazon Ergo (1.1T) — and it is built for a non-Nvidia path: Ascend 950DT, with a new sparse-attention scheme (MSA2) and an SSD-offload KV cache (MFlashKV) that cut per-token KV cost 4x, with 4.48x prefill and 8x decode throughput claimed on domestic silicon. API and M Plan pricing is $0.80 per million input tokens, $3.10 per million output, $0.05 cached input. The weights are NOT in the box: the launch post and GitHub README both say weights come later, after internal and third-party safety evaluations — within weeks, no date.

## The release that is honest about what is and isn't shipped

**What happened.** MiniMax's launch post announces M4 as the "intelligence frontier of both Chinese and open-source models." Against 27/30 self-reported open-weight benchmarks it leads the cohort — best open-weight score on every finance, analog-chip-design and computer-use row it ran, and 64.1 on Frontier Finance vs 57.2 for Opus 5.5 — but it still trails proprietary models on long-horizon coding (FrontierCode-AA 2.0: 33.0 vs Claude Fable 5.2's 48.8 and Claude Opus 5.5's 46.9). The public general version deliberately weakened its cybersecurity capabilities; a separate Cyber edition goes to compliant security research institutions. No weights, no independent scores, no independent reproduction yet.

**Why it matters.** This is the mirror image of the DeepSeek sequence. DeepSeek's L1/L2/L3 rulebook just privatized the weight drop for the top band; MiniMax's M4 does the same dance API-first, weights-after. For an operator that means: you can use M4 today through the API, the M Plan, and MiniMax Code, but you cannot self-host it yet — the open-weights claim is a promise within weeks, not a fact today. The cost line is real, though: $0.80/$3.10 is a fifth of the flagship frontier rates. The benchmark receipt is the weak point — self-reported, no independent runs. The posture is identical to DeepSeek's: the model leads the open lane on paper while the weights wait on safety sign-off.

_Source: [minimax.io](https://www.minimax.io/blog/m4) · [github.com](https://github.com/MiniMax-AI/MiniMax-M4) · [venturebeat.com](https://venturebeat.com/technology/minimax-m4-is-here-a-new-frontier-model-optimized-for-non-nvidia-chips-with-open-weights-to-come)_

## What I'm watching

Whether the weights actually land on Hugging Face within the announced weeks, and whether independent labs reproduce the 27/30 open-weight claim — and whether M4 holds its 4x KV-cache claim at load on Ascend silicon rather than at the paper's figure. If weights do not ship, the "open-weight" tag is another case of same-day API, weeks-later weights, and the DeepSeek rulebook becomes the expected shape rather than the exception.

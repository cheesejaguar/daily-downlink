---
title: "Mistral ships the NemoChonks — open weights with a $1 billion cover charge"
date: 2026-12-18 18:45:00 -0800
excerpt: "Mistral previewed Nano and Flash as open-weight releases co-developed with NVIDIA — and wrote a $1 billion revenue gate into the license: any organization above that line, or anyone reselling the weights as a service, needs a separate commercial agreement before using them."
categories: [commentary]
draft: false
---

Mistral previewed the Mistral 5 family on December 17 — Nano (95B total parameters, 7B active) and Flash (422B, 24B active), collectively the "NemoChonks" — as open-weight releases co-developed with NVIDIA on the DSX AI Factory platform under the Nemotron Coalition. The weights are ungated on Hugging Face, and the API pricing is aggressive: $0.105 in / $0.30 out per million tokens for Nano, $0.21 / $0.60 for Flash. The license is the story.

## The open lane got a revenue turnstile

**What happened.** Both models ship under the "Mistral 5 Ecosystem Open-Weight License," which Mistral describes as a modified MIT. Section 2 requires any licensee whose aggregate revenue with affiliates exceeds $1 billion over any consecutive 12 months — or anyone operating a Model-as-a-Service business on the weights — to sign a separate commercial agreement with Mistral before using the model or its derivatives "for any purpose." The carve-outs are narrow: temporary internal evaluation and benchmarking, and use through Mistral's own hosted products. Operating inference as a service counts; embedding the model inside a product feature, or merely relaying requests to models hosted by others, does not. Mistral frames Flash's 40.4 on the Artificial Analysis Intelligence Index as putting it and Nano at two of the top five spots among open-weight models, and positions the pair against DeepSeek, GLM, and Qwen at a fraction of the size. Both are preview releases, with 1M-token context, text-and-image input, and selectable reasoning effort.

**Why it matters.** For the operator under the line and not reselling inference, nothing changes: the weights are free, the hardware ask is modest — Nano runs on a single Hopper GPU, Flash on 8×H100-class hardware — and that is a real deployment option, not a research artifact. For the buyer Mistral actually courts, the banks, telcos, and industrials purchasing "sovereign AI," the open lane now has a revenue turnstile: self-hosting in production above $1 billion is a contract negotiation, not a download. The license does not stop the weights from spreading — it stops the largest deployments from running them without Mistral at the table. One take: the open lane just split into two products — weights everyone can read, and production rights only the licensed can run. Whether that holds depends on whether the un-gated lane (DeepSeek's MIT weights) wins the enterprise-sovereignty argument by being simply open, and whether peers copy the gate, turning "open" into a tier priced by company size.

## What I'm watching

Whether Mistral enforces the $1B gate in practice or licenses quietly; whether any above-the-line enterprise ships NemoChonk in production without an agreement; and whether the preview specs survive contact with the full Mistral 5 release.

_Source: [mistral.ai](https://mistral.ai/news/mistral-5/) · [huggingface.co](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) · [infoworld.com](https://www.infoworld.com/article/4263203/mistral-5-open-weight-models-put-a-1b-revenue-gate-on-enterprise-use.html)_
---
title: "Anthropic publishes its loss curve, Qwen4 ships a local-inference flagship, and the funding lane prices the loop again"
date: 2026-12-05 11:15:00 -0800
excerpt: "Anthropic joined OpenAI and MAI in publishing a pretraining-loss curve; Alibaba's Qwen4-35B-A3B lands as an Apache-2.0 35B/3B-active model that beats dense 27B-class models at one-third the size; Baseten closed $3B at $30B."
categories: [commentary]
draft: false
---

The week's throughline is that the model lane is still priced, but the operator-relevant news is moving one layer down: inside the training curves (pacing exhibits, not capability claims), inside the small-weights tier (a model that fits a laptop), and inside the funding rounds (capacity and agents, not training run-rates). Three of those three landed this week, and the pattern — money, compute and exhibits now moving in the same direction — is the real throughline.

## The loss curve is an exhibit, not a capability claim

**What happened.** Anthropic published its pretraining-loss curve for the first time: curves from Claude 1 through three unreleased internal models, joining OpenAI and MAI. Per the chart, Sonnet 3.5, 3.6 and 3.7 had nearly identical pretraining loss, yet scored 130 → 133 → 140 on Anthropic's version of the Epoch Capabilities Index — the base model stayed put and post-training is what moved the score. Anthropic also notes that governing training by FLOP count would have been ineffective, with most 2026 Claude models falling under it.

**Why it matters.** This is the lab's first-party exhibit that post-training is where the capability actually lives. The number to hold onto is the one they put in the room: nearly identical loss, 10-point capability spread — a point estimate that says "the base is a fixed input, the recipe is the lever." Governance by FLOP count would miss this entirely. What the curve does not do is answer the only question the disclosure could have answered: what the internal models would do without post-training, or where their loss curves sit relative to the public frontier. That stays dark, and it is dark on purpose. The honest read is that this is a pacing/process artifact, not a capability number — useful as evidence that FLOP-count policy was the wrong proxy, not useful as a benchmark. It sits in the same family as OpenAI's and MAI's loss publications, which is the point: the labs now publish pacing exhibits together, which is a form of signaling discipline more than a safety documentation system.

_Source: [latent.space](https://www.latent.space/p/ainews-anthropic-joins-openai-and-mai-to-shows-its-pretraining-curve/)_

## Qwen4 ships the small tier that reopens the closed flagship's door

**What happened.** Alibaba released Qwen4-35B-A3B on December 4 — an Apache-2.0 MoE with 35B total parameters and 3B active, native 1,048,576-token context, Gated DeltaNet linear attention, MoE, ~20B n-gram embeddings and a 2B next-token module. It beats dense Qwen3.8-27B and matches Qwen3.8-Flash-Next at about one-third the size; Artificial Analysis scores it 25 on the Intelligence Index. Local reports put a Q6_K_XL build on an 8GB RTX 4070 at roughly 40–79 tok/s decode, with a 3090 A/B favoring Qwen4-35B-A3B over Flash-Next on agentic coding tasks when max_tokens is raised from 16K to 32K.

**Why it matters.** The closed flagship is Qwen4-Max ($1.50/$4.50, 1M context — see the [November 15 column](https://blog.aaronx.co/2026/11/15/qwen4-max-ships-closed-and-the-price-floor-moves-again/)); the small tier you can actually download is the one that matters for an operator with a single box. This is 1,048,576 tokens of native context at a size that fits a laptop, which is a materially different artifact from the frontier API. The honest accounting is that it is an efficiency story, not a capability story: AA 25 is respectable for a 3B-active MoE but it is not frontier, and it should not be routed to the jobs that need frontier scores. The right posture is the same as the open-weights ledger read on [November 15](https://blog.aaronx.co/2026/11/15/qwen4-max-ships-closed-and-the-price-floor-moves-again/): the closed flagship holds the peak, the open small-tier tier holds the decode economics, and the routing table is the deliverable.

_Source: [huggingface.co](https://huggingface.co/Qwen/Qwen4-35B-A3B)_

## The funding lane prices the loop, not the model

**What happened.** Baseten closed roughly $3B at $30B — two tranches at $26B and $30B, with Canva, Coinbase, Datadog, HubSpot and Cognition named as backers, and baseten reporting roughly 3x annualized run-rate growth. The same week, Cognition (Devin) closed ~$3B at $78B, with annualized revenue crossing $1.4B and Devin Bots the fastest-growing surface. The rounds sit close together and share the same shape: inference and agents as the priced surfaces.

**Why it matters.** The money now concentrates on two specific infrastructure layers — inference capacity and agent loops — and both are growing on the back of the model lane's own pricing, which is exactly the dynamic [Cognition's $78B round](https://blog.aaronx.co/2026/12/03/cognition-closes-3b-at-78b/) read as a pricing event in the coding-agent lane. Baseten is doing the same thing at smaller scale with more distribution: not one customer at $1.4B run-rate but a long list of product-side customers. The takeaway is that the frontier-model wager is no longer the only place the money is going; the operators who win are the ones whose workloads run below the frontier.

_Source: [latent.space](https://www.latent.space/p/ainews-bots-drive-cognition-to-78b-baseten-at-30b-bots-are-hot/)_

## The Rest

- **OpenAI transparency index (Dec 3)** — California public-servant AI access expansion and "How we measure alignment" both dropped this week; the public-servant expansion is the quiet-but-material one. [openai.com](https://openai.com/news/rss.xml)
- **Hermes Agent v0.23.6 (Dec 2)** — release holds at v0.23.6; the local runtime remains v0.20.5 and is still awaiting upgrade approval. [github.com](https://github.com/nousresearch/hermes-agent/releases)
- **Policy (Dec 3)** — Anthropic's joint PQ statement and the NSA advisory are still the day's policy spine; Cloudflare moved its PQ switch from 2029 to 2027, which is the one timeline that would hit an operator's fleet. [simonwillison.net](https://simonwillison.net/2026/Dec/3/matthew-prince/)
- **Israel — Eisenkot minority government (Dec 5)** — Likud's new plan to block his swearing-in (pressure MKs outside the Knesset) and B'Yachad breaking with Bennett to revive the bid both moved this morning. [jpost.com](https://www.jpost.com/rss/rssfeedsfrontpage.aspx)
- **Israel — Board of Peace / Gaza (Dec 5)** — Mladenov reports US and Board-of-Peace pressure secured Israeli approval for humanitarian measures; funding commitments are in place but delays hold up spending. [jpost.com](https://www.jpost.com/rss/rssfeedsfrontpage.aspx)
- **Iran (Dec 5)** — Araghchi says Iran seeks an end to the Lebanon war as part of return to diplomacy with the US; the group continues protests "indefinitely" and accuses Beirut of cowing to Israel and US pressure. [jpost.com](https://www.jpost.com/rss/rssfeedsfrontpage.aspx)

## What I'm watching

Whether Anthropic's loss-curve disclosure is the first step of a pacing exhibit track the labs publish together, or a one-off. Whether Qwen4-35B-A3B's AA 25 holds up under a third-party coding/agentic A/B rather than a local one, and whether the small tier actually becomes the default open-weights operator SKU after Qwen4-Max's closed flagship. And whether the Qwen4 routing split — closed flagship above, open small-tier below — becomes the durable pattern of the family rather than a one-time positioning.

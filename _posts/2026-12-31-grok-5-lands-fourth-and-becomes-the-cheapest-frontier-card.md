---
title: "Grok 5 lands fourth — and becomes the cheapest frontier card"
date: 2026-12-31 14:30:00 -0800
excerpt: "SpaceX Super Intelligence launched Grok 5 in beta at $2 per million input and $6 per million output tokens — half off during the beta — scoring 60 on Artificial Analysis's Intelligence Index, fourth behind Claude Opus 5.6, Fable 5.2 and GPT-6.3 Astra and cheaper per token than any of them."
categories: [commentary]
draft: false
---

SpaceX Super Intelligence launched Grok 5 in beta today: a 1.8-trillion-parameter looped transformer trained on 100 trillion tokens and 220,000 Nvidia GPUs over 11 days, scheduled across GB300 NVL72 racks, priced at $2 per million input tokens, $6 per million output and $0.2 cached — half price during the beta. Artificial Analysis scores it 60 on its Intelligence Index v5.1.1, fourth among models behind Claude Opus 5.6 (65), Fable 5.2 (62) and GPT-6.3 Astra (61), a point ahead of Gemini 4 Neon (59) and up 25 points from Grok 4.7. The card is the same $2/$6 Grok 4.7 shipped on in September; the model is not. Every model above Grok 5 lists at $4/$20 or more per million tokens.

## The same $2/$6 now buys a 60

**What happened.** Grok 5 is a beta with a gate: Ultra subscribers are in, everyone else applies through the request page, and enterprise access goes through account teams. Artificial Analysis lists a 500K-token context; SpaceX says 1M arrives after the beta at three times the standard price. There is no model card yet — SpaceX says safety-evaluation detail will come in an "upcoming" one. On the independent runs, Grok 5 scores 60 at both high and max effort, first on AA-Briefcase at 1,822 Elo, 79% on Terminal-Bench-Science and 68% on Terminal-Bench 4.1 (against 13% and 25% for Grok 4.7), with a 6% hallucination rate on AA-Omniscience. SpaceX's own comparison table leads TeslaBench at 85.3% to Opus 5.6's 82.7% and CodeBench 4.1 at 67.5% to Opus's 63.9% (GPT-6.3 Astra is at 67.7%), but trails Opus on Terminal-Bench 4.1 (67.7% to 73.7%) and HLE-Diamond (60.2% to 75.9%).

**Why it matters.** For an operator the bill lands on the task, not the token. Artificial Analysis prices a high-effort Grok 5 task at $2.98 against $6.97 for Grok 4.7 — 57% less for the same effort — and measures 20–26 point gains at 52–89% lower cost per task across effort levels. Put the cards side by side and the fourth-place model is the cheapest in the top four: $2/$6 against Opus 5.6's $4/$20, Fable 5.2's $8/$40 and GPT-6.3 Astra's $8/$40. Opus's five-point lead costs 3.3x on output tokens; GPT-6.3 Astra's one point costs 6.7x. The top of the index is six points wide and the output-price spread across it is nearly sevenfold. That is what a frontier price cut looks like when it arrives through efficiency instead of a rate-card change: the same $2/$6 that carried a 34-index Grok 4.7 now carries a 60, and the measured bill per task halves. What keeps it from being a routing default today is the gate and the evidence: application-only beta, no self-serve API, no model card, and a company-run engineering table that still puts Opus 5.6 ahead on hard reasoning and terminal work. Queue for the beta and test it on your own task cost; do not put production behind a safety evaluation you have not seen.

## What I'm watching

Whether the $2/$6 card survives general availability; what the promised model card says about the safety evaluations SpaceX is holding back; and whether Anthropic or OpenAI answer on the rate card rather than with another benchmark. One take: the price reference for a 60-index model is now set from fourth place. A 60 at $2.98 a task turns a $20 or $40 output card into a premium tier purchased with a small lead — so the next move to watch is a price cut, not a new top score.

_Source: [spacexsi.com](https://spacexsi.com/news/grok-5) · [artificialanalysis.ai](https://artificialanalysis.ai/articles/grok-5) · [9to5mac.com](https://9to5mac.com/2026/12/31/grok-5-beta-access/)_

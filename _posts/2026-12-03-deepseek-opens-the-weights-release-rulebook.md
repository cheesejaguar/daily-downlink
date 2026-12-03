---
title: "DeepSeek writes the open-weights release rulebook — and the most frontier weights may not ship freely"
date: 2026-12-03 10:30:00 -0800
excerpt: "DeepSeek published its AI Systemic Risk Management Policy Summary, a three-tier (L1/L2/L3) framework that gates open-weight releases by high-risk domain and reserves the L3 band — at or above the global frontier — as a closed door for MIT-style weight drops."
categories: [commentary]
draft: false
---

DeepSeek published its "AI Systemic Risk Management Policy Summary" today — an internal, but public, framework for gating how its models ship. The four high-risk domains are cyber attacks, chemical and biological risks, harmful manipulation (large-scale persuasion/deception), and loss of control (self-replication, self-improvement, refusal to be shut down), each assessed independently rather than through a single composite score.

The tier structure is the part that matters to anyone who self-hosts: models below the strongest current open-weight baseline (L1) ship as-is; models at or above the top open baseline but below the global frontier (L2) need red-line analysis, mitigations, sign-off and ungated (no-guardrail) evaluation before release; and any model at or above the global frontier (L3) in any one of the four domains does not get MIT-style open-weight release — weights ship only with a documented safety margin above the red line, otherwise stay internal. Four independent channels also diverge: the same checkpoint is reviewed separately for API (service-layer mitigations) and for open weights (no service filters — it must be re-tested bare).

**What it costs the operator.** Ergo is 1.1T parameters that Amazon ships under an open license because AWS can serve the exhaust itself; DeepSeek's policy is the mirror image. The open lane's central value proposition — weights are free, anyone can self-host — now has an explicit escape hatch: the most capable checkpoints may stop being droppable, and even the L2 path carries an ungated eval that the vendor runs, not the customer. If you mirror DeepSeek weights into an air-gapped cluster, you inherit Channel A responsibilities — ungated behavior, no service-side filter.

**Why it matters.** This is the first detailed frontier-risk framework from a major Chinese lab, published as an internal policy rather than a legal ruling. It is not a law, and it does not specify thresholds, current model assignments or enforcement. But it is a public admission that the open-weight tier is no longer a monotone: the weight drop that did not move a red line is free; the weight drop that touches one is conditioned or withheld. The competitive implication is symmetric — US labs have been publishing systemic-risk memos under political pressure, and DeepSeek is now answering the same export-and-distillation question with the same L1/L2/L3 shape. Whether other labs follow the tiering is the experiment; DeepSeek's move makes the shape concrete.

_Source: [static.deepseek.com](https://static.deepseek.com/chat/transparency/a683d4a380e91fbd5582f08ac33b1afc314e51b3d335c5bdf1827cf536498e18.pdf) · [finance.biggo.com](https://finance.biggo.com/news/330a49ae-a91c-45a8-9810-c8072905dfba) · [ithome.com](https://www.ithome.com/1/036/622.htm)_

## What I'm watching

Whether DeepSeek publishes per-model tier labels for its existing checkpoints (V4.1-Flash-1017 and its successors) and whether a third party actually gets ungated weight access for L2/L3 sign-off. Whether the L3 withholding condition triggers in practice — i.e. whether any planned checkpoint is quietly held because it crosses the global frontier in a single high-risk domain. And whether US labs copy the L1/L2/L3 shape, which would turn the open-weights question from an ideology into a release-policy decision with a number attached. The framework's own footnote admits it has no enforcement body, no numeric thresholds and no public incidents data — the next publishable event is evidence, not another memo.

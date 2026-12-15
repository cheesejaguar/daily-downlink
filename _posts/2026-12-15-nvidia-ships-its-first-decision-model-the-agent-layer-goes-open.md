---
title: "NVIDIA ships its first decision model — the agent layer goes open"
date: 2026-12-15 08:30:00 -0800
excerpt: "NVIDIA's Nemotron 3.5 Decision is an open-weights 8B model that returns probabilities instead of prose for the routing, safety, and escalation calls agents make thousands of times per task — shipping today with a DGX Spark benchmark, an ~18 ms per-decision latency, and an OpenMDW license."
categories: [commentary]
draft: false
---

NVIDIA shipped Nemotron 3.5 Decision today — its first decision model, an open-weights 8B that reads a state, a question, and a list of options and returns a probability for every option without generating a single token of text. The weights are live on Hugging Face in BF16 and NVFP4 under the permissive OpenMDW-1.1 license, the model is in the NVIDIA API Catalog, and the technical blog frames it as "available today." The category NVIDIA is entering is already large by its own numbers: decision models drew more than 20% of all OpenRouter requests from mid-September to late October — more than any model type except text models.

## The decision layer gets its own model class

**What happened.** Nemotron 3.5 Decision is an 8.49B-parameter dense model with bidirectional attention and a 128K context window, built for the bounded choices every agent makes constantly — which tool to call, whether an action is safe, whether a passage is relevant, whether to escalate — and it answers with a probability per option in one forward pass, no text generation. It runs in two modes: fast (read the state once, answer every question about it) and accurate (read the state alongside each question). On Hugging Face's Decision Index it posts about 18 ms median latency per decision on a single RTX PRO 6000, the fastest of any 5–10B model, and in EXO Labs' local.ai benchmark it lands on the speed-accuracy frontier on the DGX Spark. vLLM and SGLang are supported out of the box.

**Why it matters.** The decision layer is where agent cost and latency actually pile up: every tool call, safety check, and escalation is a small judgment call, and routing them through a chat model means paying frontier rates and generating prose you then have to parse. NVIDIA's move opens that layer as its own model class — small, fast, probabilistic, and now open. For an operator running agents on local hardware, the practical read is that the routing/safety/escalation tier can move on-device: an 8B decision model benchmarked on a DGX Spark at ~18 ms per call is cheap and fast enough to sit in front of a frontier model and absorb the high-frequency, low-stakes calls, handing only the low-confidence ones up. The probabilities are the feature — they are what lets an application decide when to escalate to a larger model or a human.

## What I'm watching

Whether the decision layer becomes a standard open piece of agent infrastructure or stays an NVIDIA niche. The category stat (20%+ of OpenRouter traffic) says the demand is real; the open license plus the Spark benchmark say NVIDIA is positioning to own it. One take: NVIDIA is not competing at the frontier chat layer here — it is opening the plumbing underneath it, and the lab that makes the decision layer free and local sets the default for how agents route. Watch whether peers answer with open decision models of their own, and whether the ~18 ms Spark figure holds under real agent load rather than a benchmark.

_Source: [developer.nvidia.com](https://developer.nvidia.com/blog/nvidia-nemotron-3-5-decision-brings-fast-accurate-decisions-to-ai-agents/) · [huggingface.co](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-BF16) · [openmdw.ai](https://openmdw.ai/license/1.1/)_
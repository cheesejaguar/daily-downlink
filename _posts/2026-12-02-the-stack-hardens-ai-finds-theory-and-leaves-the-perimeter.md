---
title: "The stack hardens: an AI finds theory, the frontier leaves the perimeter, and the heat follows the silicon"
date: 2026-12-02 11:30:00 -0800
excerpt: "Three stories from re:Invent and Capitol Hill: Anthropic's Claude-found lattice papers with a Lean 4 proof, Claude running on customer-owned hardware for the first time, and a 12-hour House grilling of Huang over diverted chip shipments."
categories: [commentary]
draft: false
---

re:Invent and Capitol Hill are producing a clear picture: the frontier can now be run — on your own hardware, inside your perimeter — and the political perimeter around it is tightening at the same time. The first lane is Anthropic shipping papers it found with its own unreleased Claude — the model doing real math, not a benchmark. The second lane is AWS putting Claude inside the customer's own data center, Nitro v7 isolation, first time. And a third: Jensen Huang has now spent twelve hours on Capitol Hill, where the top House Republican read a "willful blindness" verdict — chips diverted to China. The stack is hardening — on the software side, the hardware side, and the perimeter around both.

## A model that finds theory is a different capability than a model that passes a test

**What happened.** Anthropic published four lattice-cryptography papers on November 30 via its formal-math repository, discovered by an internal research Claude model — the headline result is a quasi-polynomial quantum algorithm for integral and module lattice problems, the math underneath NIST's ML-KEM and ML-DSA standards. The main paper is accompanied by a Lean 4 formalization. The papers state the practical insignificance plainly: at real key sizes, the attack is dramatically slower than known classical attacks and is not a threat to deployed parameters.

**Why it matters.** This is not a CAPTCHA pass or a SWE-bench number. A model that produces published mathematics — with machine-checked proofs — is a frontier model producing a research artifact, not a benchmark receipt, and the artifact lands on a public repository. The cost of the discovery is not the inference cost, which is trivial; it is the trust cost. The papers are verified by a Lean kernel and not by Anthropic's own attestation, which is exactly the right shape for a result that will be cited in standards discussions. But a result that holds only in the quasi-polynomial regime, and only for problems that were never the practical target of ML-KEM, is a capability demonstration. The operator take: watch which problems the frontier models can turn from papers into answers — the interesting question is whether the Lean-checked pipeline scales to arbitrary math or is a two-day demo. Yesterday's [training-delay post](https://blog.aaronx.co/2026/12/01/training-delay-simulated-research-and-a-paid-harness/) made the same point from a different angle — simulation environments pay for live-web transfer — this is the mirror: models that produce formal proofs are a new capability class, not another benchmark row.

_Source: [github.com](https://github.com/anthropics/formal-math)_

## The exhaust argument catches up to the deployment, not the model

**What happened.** At re:Invent, AWS and Anthropic announced that enterprise customers can run Claude inside their own data centers for the first time — through AWS AI Factories and Amazon Bedrock, with Claude Managed Agents for Amazon Bedrock in preview. Hardware isolation on Nitro v7 provides zero-operator-access for AWS Trainium and NVIDIA GPUs, meaning neither AWS nor Anthropic can read prompts, outputs, or file uploads. Akbank, Forlex, and Petrobras are the named first logos.

**Why it matters.** Ergo, yesterday, was the cloud provider's open-weights counter-position [The cloud provider shipped its own frontier open-weight model](https://blog.aaronx.co/2026/12/01/amazon-ergo-the-cloud-providers-open-weights-flagship/) — the argument that the operator should keep the "context exhaust" on their own infrastructure. This is the same argument taken a step further: not "self-host the weights" but "keep the weights and the inference inside your perimeter, with a provider that is legally and technically unable to see the exhaust." That is a different product category, not an inference-cost argument. The operational cost is real: you now run a frontier model on-site, which means the serving stack, the autoscaling logic, and the failover story all move into your ops team. The preview status of Claude Managed Agents for Bedrock means the harness is still being built, not shipped. The quiet win for customers is that the vendor cannot cherry-pick your prompts — the zero-operator-access guarantee makes the vendor's access path explicit, and the fact that Akbank, Forlex, and Petrobras are named tells you the early-adopter cohort is regulated industries, not the startup market.

_Source: [aboutamazon.com](https://www.aboutamazon.com/news/aws/aws-anthropic-claude-on-premises-managed-agents) · [techcrunch.com](https://techcrunch.com/2026/12/02/aws-is-making-anthropic-claude-available-on-premises-for-the-first-time)_

## The hardware story is no longer about chips, it is about the perimeter around them

**What happened.** Jensen Huang spent a 12-hour House grilling on the chip-export regime, and by the top House Republican’s own reading he "recanted" his position that there had been little to no chip smuggling into China — a "willful blindness" verdict on the intersection of national security and Nvidia chips.

**Why it matters.** I am not writing this to make Huang look bad. I am writing it to make the point that the frontier hardware story has shifted from "more chips, faster" to "the regulator can see the same stream." The same post-hearing week in which this happens, Nvidia is doubling its workforce in Israel, testing Arrow 4, and committing to a $13.3B Megaspeed buildout across 200,000 chips through 2030. That is a company betting on a single country's ability to keep export-controlled silicon moving. The export-control regime is now the limiting step, not the chip — and it is a fact the public should see from the operator's side, not just from the newsroom.

_Source: [yahoo.com](https://www.yahoo.com/news/politics/articles/willful-blindness-gop-chair-rips-033229169.html)_

## The Rest

- **MolmoWeb 2** — AllenAI's open visual web agent, 4B/9B/27B, ~34K trajectories, RL on live websites; specialized agent weights, not frontier scale. [huggingface.co](https://huggingface.co/blog/allenai/molmoweb2)
- **Hermes Agent v0.23.6** — published 2026-12-02 05:35Z (Dec 1 evening PT); ~586 PRs since v0.23.5, Feishu/Lark/QQ Bot/DingTalk/Weixin now plugins, memory providers ByteRover/RetainDB removed. [github.com](https://github.com/nousresearch/hermes-agent/releases)
- **Anthropic engineering** — "Writing effective tools for agents — with agents" (Nov 29); the post-engineering arc is about tool design as the new prompt-engineering. [anthropic.com](https://anthropic.com/engineering)
- **Vercel** — CI now supports public GitHub repos (Dec 1), plus domain setup, BYOK fallback keys, and GLM 5.4 on AI Gateway. [vercel.com](https://vercel.com/changelog)
- **OpenAI** — rss.xml newest: "Bringing dots to more people in ChatGPT" (Dec 2) and OpenAI-AWS expansion at re:Invent. [openai.com](https://openai.com/news/rss.xml)
- **Israel buildout** — Nvidia doubles Israel workforce, Arrow 4 test, Shield autonomous warfare, Classiq ~$25M revenue, tens of billions of shekels. [timesofisrael.com](https://www.timesofisrael.com/)

## What I'm watching

Nvidia-Reflection M&A — still armed, no closure as of Dec 2. OpenAI's $20B round — still open, never fire on an open round. Nemotron 3.5 Decision weights — mid-December. Ergo turbo-mode pricing — still not public. And the export regime — Huang's 12-hour hearing will not end the debate; it will feed the next hearing, and the chip allocation question is now a political question, not just an engineering one. The 2027 deadline is coming; the diversion-control problem is not going away.

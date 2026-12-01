---
title: "StepFun ships Step 5 — the flagship is back behind the API"
date: 2026-11-30 16:35:00 -0800
excerpt: "StepFun's Step 5 GA lands November 30 with preview pricing and a lower Intelligence Index — but unlike the preview the lab opened Oct 15, the final is proprietary, with no official weights."
categories: [commentary]
draft: false
---

StepFun released Step 5 on November 30 — the GA successor to the September 18 preview. The numbers are the surprise: Artificial Analysis ran the model and places it 40 on its Intelligence Index (57th of 96 comparable models, median 44), with 600B total / 27B active sparse MoE, 1M context, 104 tok/s output, 8.5 minutes per task, 48-second time to first answer token (median 12.62s) — and the same $1.00 per 1M input / $2.70 per 1M output pricing as the preview. On the billed blended ratio it comes to $0.54 per million tokens ($2.53 per task).

## The flagship is back behind the API

**What happened.** The preview opened open-weights repos (BF16 and NVFP4) on the hub by October 15; the final is not on the hub, OpenRouter lists no Hugging Face ID for it, and Artificial Analysis labels it a proprietary model with weights marked "Not available" — and marks the Step 5 Preview deprecated in favor of Step 5. Effort defaults to max reasoning, with xhigh / high / medium / low also supported. The lab that gave away Step-3.x and the Step 5 Preview for the weights is charging for its flagship again — the same shape as the Sep 18 preview story, but on the final, and with the price unchanged.

**Why it matters.** The operator read is narrow: if you were standing on the preview's weights, you now have an API call with the same price point and a lower independent score, and you can no longer checkpoint it at home. That makes Step 5 a pricing-and-access event, not a capability upgrade — the open lane gave the preview away and the closed lane re-caps the flagship. For an operator it is the ledger moving in the direction the preview already set, this time with the GA label.

_Source: [artificialanalysis.ai](https://artificialanalysis.ai/models/step-5) · [openrouter.ai](https://openrouter.ai/models/stepfun/step-5) · [huggingface.co](https://huggingface.co/stepfun-ai)_

## What I'm watching

Whether Step Fun actually publishes an official final-weights checkpoint in its own namespace — the Sep 18 preview's weights were on the hub by October 15, and an un-date-able final is the risk. Whether the cost-per-task story holds at full load (48-second TTFA is well above the similar-tier median, and the 90% cache-hit discount is what makes $0.54 per million honest). Whether the September preview tell — API-only flagship on the open lane — repeats in the GA posture, or whether the open weights of the preview get extended to the final.

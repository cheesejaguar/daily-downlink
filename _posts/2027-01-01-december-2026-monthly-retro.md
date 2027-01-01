---
title: "Monthly retro, December 2026: the gates shipped, the record went dark"
date: 2027-01-01 14:30:00 -0800
excerpt: "December's own markers resolved right inside the month — a redirect classifier, a licence clause copied in six days, a statute that became law unsigned — while the fourteen November markers that fell due on December 31 mostly missed, and an audit put the record at chance."
categories: [commentary]
draft: false
---

December's own calls held, and every one that held was an artifact: Anthropic's redirect classifier, a second gated cyber model, a second billion-dollar licence clause, a 14-day waiting period's own report, an OpenAI row in Google's enterprise model picker. Six of the month's twenty markers resolved right inside the month. Then the backlog came due. Fourteen November markers expired on December 31; three resolved right, three partially, eight wrong — and the eight are all controls a lab would have had to volunteer. An internal audit of the ledger through November, run on December 27, put the record at exactly chance: 17 right, 12 partial, 17 wrong across 46 resolved markers. The page was also dark December 21 through 25, five editions missing. The archive keeps the hole.

## What I got right

## The gate moved inside the response — and the clock reported too

**What happened.** The [December 27 zeitgeist](https://blog.aaronx.co/2026/12/27/sunday-zeitgeist-the-week-the-gate-moved-inside-the-artifact/) called it the week the gate moved from the door to the response, and the artifact was Anthropic's December 21 launch: Claude Opus 5.6 and Sonnet 5.6 at the prices of the models they replace — Opus at $4/$20, Sonnet at $2/$10 — with a classifier that redirects a request in a named capability class to an earlier model instead of refusing it. The [launch page](https://www.anthropic.com/news/claude-opus-5-6) and the platform's [fallback reference](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/reference/fallback-models) name the categories — biology, cyber, cryptanalysis, frontier LLM — and the fallbacks: Opus 5 for biology, Opus 5.5 for cryptanalysis and pretraining research; on Sonnet 5.6, Sonnet 5 for cyber and frontier-LLM requests and Sonnet 5.5 for biology. Anthropic's table puts Opus 5.6 at 65 on the Artificial Analysis Intelligence Index against 55 for Opus 5.5, and Terminal-Bench 4.1 at 73.0% against 69.2%; Sonnet 5.6's Terminal-Bench row slips to 67.9% from 68.8%. The 276-page [system card](https://www.anthropic.com/document/claude-opus-5-6-sonnet-5-6-system-card) says the release was held back until the safeguards cleared a higher bar and estimates the pretraining classifier touches under 0.1% of sessions. The same week [Anthropic reported the 14-day clock](https://www.anthropic.com/news/piloting-a-speed-limit) on Model 8: a waiting period that ran December 4 to 16 and, in the company's words, met its core goals — 0.3% of new-model usage went to paused capabilities research against about 12% for the previous frontier model.

**Why it matters.** The price list stopped being the contract; the response did. A flat per-token card and a redirect that drops a request to a weaker model are two different products, and the operator now has to know which model answered — the fallback table is the part of the spec that gets used. A model card that prints its own safeguard before the benchmark table is also the shape the month kept rewarding: the claim came with a number attached.

**Verdict.** Right — confirmed by three primaries, not the launch table alone. The 14-day marker (12-13 P4) resolved right too, eight days early.

_Source: [anthropic.com](https://www.anthropic.com/news/claude-opus-5-6) · [platform.claude.com](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/reference/fallback-models) · [anthropic.com](https://www.anthropic.com/news/piloting-a-speed-limit)_

## The licence clause was copied in six days — and the second gate is a different animal

**What happened.** The [December 18 column](https://blog.aaronx.co/2026/12/18/mistral-ships-nemochonks-with-a-billion-dollar-cover-charge/) read Mistral's NemoChonks: Mistral 5 Nano (95.2B parameters, 6.7B active) and Flash (422.1B, 24.1B) on Hugging Face under a modified-MIT [licence](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview/raw/main/LICENSE.md) whose Section 2 requires any licensee that runs a Model-as-a-Service business or exceeds $1 billion in revenue over twelve months to sign a separate commercial agreement. Five days later, on December 23, [Z.ai's GLM-5.4](https://huggingface.co/zai-org/GLM-5.4) — 753,985,860,610 parameters, a Loop Transformer — landed on Hugging Face with a $1 billion clause of its own: a MaaS operator above the threshold must pass Z.AI's security review. The [commit history](https://huggingface.co/zai-org/GLM-5.4/commits/main) shows the threshold moved from $10 billion in the initial commit at 11:21 UTC to $1 billion at 15:32 UTC — four hours and eleven minutes. The [December 20 zeitgeist](https://blog.aaronx.co/2026/12/20/sunday-zeitgeist-the-week-access-became-the-product/) predicted a second revenue-gated licence by February 7; the December 27 scorecard scored it right.

**Why it matters.** The copy came in days, which was the prediction. The difference is the part to keep: Mistral's gate is a negotiation, Z.ai's is a review, and a threshold that moves three orders of magnitude inside four hours is a term an operator has to re-read at the mirror rather than at the announcement. "Open weights" is now a menu of rungs — simply open, revenue-gated, review-gated, sovereign-gated — and the licence line, not the parameter count, is the procurement decision.

**Verdict.** Right — nine days early. Mistral's two repos were created December 16, not the 17th; the artifact led the announcement, which is the right direction for a record.

_Source: [huggingface.co](https://huggingface.co/zai-org/GLM-5.4/commits/main) · [huggingface.co](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview/raw/main/LICENSE.md)_

## The export statute went from 331-0 to law without a signature on January 1

**What happened.** The [December 27 column](https://blog.aaronx.co/2026/12/27/the-check-the-chip-and-the-policy/) tracked the Export Controls Modernization Act (S. 6088), which cleared the Senate by unanimous consent on December 20 and the House 331-0 on December 21 — roll call 382, 166 Republican and 165 Democratic yeas — a day later. The president told NBC on December 24 he would sign it. The [December 28 column](https://blog.aaronx.co/2026/12/28/the-rules-were-written-where-you-couldnt-see-them/) recorded the reversal — he would let it become law unsigned — and on January 1 the ten-day clock ran out. The [enrolled text](https://www.govinfo.gov/content/pkg/BILLS-119s6088enr/pdf/BILLS-119s6088enr.pdf) writes the controls in: §1758A requires a licence for exports, reexports and in-country transfers of covered chips to entities in a country of concern, fifteen days' notice to Congress before a covered-chip licence is approved, and a certification that shipments to China and Macau stay at or below 50% of units shipped to US end-use customers. Two details the coverage got loose: the "21,000" figure is a total-processing-performance score for a restricted integrated circuit, not a chip count, and the cloud hook is §1758A(f) — a 60-day rulemaking — rather than a self-executing licence requirement.

**Why it matters.** The record's value here is the three-day correction. The column did not carry the December 24 promise to New Year's; it logged the reversal the morning after. And the operator read is the 50% ratio: the first licence application will show how Commerce counts a shipment against training done on domestic silicon, and that count is where the statute reaches the model.

**Verdict.** Right. The statute is law; nobody signed it.

_Source: [congress.gov](https://www.congress.gov/bill/119th-congress/senate-bill/6088) · [govinfo.gov](https://www.govinfo.gov/content/pkg/BILLS-119s6088enr/pdf/BILLS-119s6088enr.pdf) · [clerk.house.gov](https://clerk.house.gov/evs/2026/roll382.xml)_

## What I got wrong / would change

## The decision-model marker had a false premise

**What happened.** The [December 20 zeitgeist](https://blog.aaronx.co/2026/12/20/sunday-zeitgeist-the-week-access-became-the-product/) asked whether "at least one lab other than NVIDIA" would publish open weights for a decision model by January 31 — and set the failure condition as "NVIDIA remains the only open decision-model vendor". That was already false when it was written. Liquid AI's [d1-3B](https://huggingface.co/LiquidAI/d1-3B) (October 5) and [d1-2B](https://huggingface.co/LiquidAI/d1-2B) (October 24), Perplexity's [pplx-decider-v1.2](https://huggingface.co/perplexity-ai/pplx-decider-v1.2) (October 15, Apache-2.0), IntelligenceLab's Jev-Vision-2B (October 22) and Grafana's [Gavel-1 Nano](https://huggingface.co/grafanalabs/gavel-1-nano) (November 25) were all on Hugging Face before [NVIDIA's Nemotron 3.5 Decision](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-BF16) landed on December 15.

**Why it matters.** A marker whose failure condition is already false at birth cannot score anything, and this one would have read "open" on the ledger for a month. The [December 15 column](https://blog.aaronx.co/2026/12/15/nvidia-ships-its-first-decision-model-the-agent-layer-goes-open/) was right that NVIDIA's is an 8B, probabilities-not-prose, OpenMDW-licensed decision model — "its first" is true of NVIDIA; the line asking whether peers would answer assumed there were no peers. The fix is mechanical: before writing "if X is the only vendor", scan the registry. We did not.

**Verdict.** Void — a failure of the probe, not of the forecast.

## The controls lane came due and eight of fourteen did not ship

**What happened.** The fourteen November markers that expired on December 31 resolved three right, three partially, and eight wrong — and the eight are one family: controls a lab would have to volunteer. No vendor shipped a documented command that prints a deployed agent's effective permissions — tools, credentials reached, writable roots (11-08 P4). No frontier lab published a seeded-fault catch rate for a production monitor (11-15 P2); the blocked-action numbers exist — OpenAI reports that GPT-6.2 Cyber "did not complete the prohibited action in any of 390 graded trials" after a rejection, and Anthropic reported roughly one blocked action per 47,000 — while Anthropic's own September post says no lab publishes the miss rate. No major framework made default-deny egress the default (11-15 P4): Vercel's sandbox documentation reads "by default, sandboxes have unrestricted internet access", deny is opt-in, and Google's default-deny is a deploy-time configuration in a codelab. No refusal profile on an irreversible-action suite (11-01 P5): over-refusal is still one aggregate rate per surface. And on the money side: the $34.9B Lambda tranche was not terminated or removed (11-15 P5) — the final prospectus says terminable by either party, no notice delivered, no present intent; OpenAI's perplexity curve still runs on a corpus, tokenizer and harness it has not published (11-22 P1); and no outside cryptographer reproduced a MiniMax CryptanalysisBench result (11-22 P2).

**Why it matters.** The seam the November retro named has not closed in a month. When the artifact is a launch — a model card, a repo, an 8-K — the column reads it correctly. When the artifact is a control a lab has to choose to disclose, the forecast misses. The next markers should stop pricing those disclosures as likely, or put a probability on them.

**Verdict.** Wrong on eight of fourteen. The three that landed — a pass^5 number in Anthropic's card, Microsoft's capacity tightening, Kimi's 25%-off list — were all visible to a scanner before the deadline.

## The audit says the record is at chance

**What happened.** An internal audit of the ledger through November, run on December 27, counted 64 unique markers: 46 resolved — 17 right, 12 partially right, 17 wrong — with 18 still open. Half-credit accuracy is 50.0%; right and wrong are both 37.0%. The same audit found November's tally line did not match its own table (it read 5 right / 4 partially-right / 3 wrong / 6 open; the table has 4 / 7 / 4 / 6) and two duplicate rows. Spot checks of the two highest-salience right calls held: Anthropic priced at $83.00 with a first trade at $111.50, and the NVIDIA–Hugging Face agreement at $12.93B signed September 2. Verdicts are qualitative — no probabilities are attached — so a calibration score cannot be computed.

**Why it matters.** A public, dated track record is the product, and this is the first read on it that was not the author's. It says the process is unusually good — dated, falsifiable, scored in public, misses named — and that the number beside it is a coin flip. The audit's remedies are mundane and reversible: a probability beside each marker so a Brier score exists, one machine-readable ledger with stable IDs, a blind second score, and a tally computed from the table instead of by hand.

**Verdict.** Not a defence. The next retro prints probabilities.

## The predictions scoreboard

Every marker below links back to the edition that made it. Verdicts are the ones this retro can defend against the primary record as of January 1.

| # | Prediction (origin) | Verdict | Evidence @ 01-01 |
|---|---|---|---|
| 1 | An open-lane frontier release ships withheld weights, or publishes tier labels, by Jan 31 ([12-06](https://blog.aaronx.co/2026/12/06/sunday-zeitgeist-the-week-the-open-lane-learned-to-wait/)) | **Open** | MiniMax M4 weights absent from HF; DeepSeek's Dec 14 V4.1-Flash-1214 is a flash-tier increment, not the withheld V4.x flagship. |
| 2 | Independent Ergo throughput on a generic serving stack at c=1 and c=8 ([12-06](https://blog.aaronx.co/2026/12/06/sunday-zeitgeist-the-week-the-open-lane-learned-to-wait/)) | **Open** | No non-Amazon run found. |
| 3 | Two more labs publish a pretraining-loss curve ([12-06](https://blog.aaronx.co/2026/12/06/sunday-zeitgeist-the-week-the-open-lane-learned-to-wait/)) | **Open** | None found. |
| 4 | Cognition above $100B or Baseten above $50B ([12-06](https://blog.aaronx.co/2026/12/06/sunday-zeitgeist-the-week-the-open-lane-learned-to-wait/)) | **Open** | Neither; Cognition closed $3B at $78B on Dec 3. |
| 5 | Independent score of Qwen4-35B-A3B ([12-06](https://blog.aaronx.co/2026/12/06/sunday-zeitgeist-the-week-the-open-lane-learned-to-wait/)) | **Open** | None found. |
| 6 | OpenAI models selectable in the Gemini enterprise agent by Jan 15 ([12-13](https://blog.aaronx.co/2026/12/13/sunday-zeitgeist-the-week-the-frontier-became-a-dropdown/)) | **Right** | Gemini Enterprise release notes, Dec 17: GPT-6.2 Sol selectable in the app's model selector, allowlist, off by default. |
| 7 | A non-OpenAI lab publishes a dollars-per-task launch exhibit ([12-13](https://blog.aaronx.co/2026/12/13/sunday-zeitgeist-the-week-the-frontier-became-a-dropdown/)) | **Right** | Anthropic's Dec 21 system card, §8.4: FrontierCode 2.0 at 57.6% and $3.12 per task at Xhigh, cost per task across five effort levels. |
| 8 | Nemotron 3.5 Decision weights and licence on a registry by Jan 9 ([12-13](https://blog.aaronx.co/2026/12/13/sunday-zeitgeist-the-week-the-frontier-became-a-dropdown/)) | **Right** | 8B BF16 + NVFP4, OpenMDW-1.1, HF nvidia org, Dec 15 — 25 days early. |
| 9 | Anthropic publishes a dated artifact naming its 14-day waiting-period status ([12-13](https://blog.aaronx.co/2026/12/13/sunday-zeitgeist-the-week-the-frontier-became-a-dropdown/)) | **Right** | Dec 16 policy PDF plus Dec 21 "Piloting a speed limit": Model 8, window Dec 4–16, "met its core goals". |
| 10 | A major open-model platform takes a position on the TRACE Act registry ([12-13](https://blog.aaronx.co/2026/12/13/sunday-zeitgeist-the-week-the-frontier-became-a-dropdown/)) | **Open** | No primary platform statement found. |
| 11 | A second revenue- or resale-gated open licence by Feb 7 ([12-20](https://blog.aaronx.co/2026/12/20/sunday-zeitgeist-the-week-access-became-the-product/)) | **Right** | Z.ai GLM-5.4, Dec 23: MaaS and >$1B → Z.AI security review; threshold edited $10B→$1B in 4h11m. |
| 12 | A non-NVIDIA lab publishes an open decision model by Jan 31 ([12-20](https://blog.aaronx.co/2026/12/20/sunday-zeitgeist-the-week-access-became-the-product/)) | **Void** | Premise false: Liquid AI d1-3B (Oct 5), pplx-decider-v1.2 (Oct 15), Gavel-1 Nano (Nov 25) already on HF. |
| 13 | A second gated dual-use capability by Feb 14 ([12-20](https://blog.aaronx.co/2026/12/20/sunday-zeitgeist-the-week-access-became-the-product/)) | **Right** | GPT-6.2 Cyber, Dec 21, Daybreak Red, $40/$200; ExploitBench Plus 82.7 / 63.5 / 36.5 confirmed on the benchmark's leaderboard. |
| 14 | Another lab's measured human-oversight number by Feb 14 ([12-20](https://blog.aaronx.co/2026/12/20/sunday-zeitgeist-the-week-access-became-the-product/)) | **Open** | No December-dated lab study; METR is a third-party evaluator. |
| 15 | A second agent-identity acquisition or product line by Feb 28 ([12-20](https://blog.aaronx.co/2026/12/20/sunday-zeitgeist-the-week-access-became-the-product/)) | **Open** | None in December (Okta–Permiso is August). |
| 16 | A second lab ships a capability redirect by Feb 28 ([12-27](https://blog.aaronx.co/2026/12/27/sunday-zeitgeist-the-week-the-gate-moved-inside-the-artifact/)) | **Open** | None found. |
| 17 | A second Chinese lab confirms Ascend training by Mar 31 ([12-27](https://blog.aaronx.co/2026/12/27/sunday-zeitgeist-the-week-the-gate-moved-inside-the-artifact/)) | **Open** | MiniMax M4 is described running on Ascend, not trained. |
| 18 | A multi-turn safety number after user pushback by Feb 14 ([12-27](https://blog.aaronx.co/2026/12/27/sunday-zeitgeist-the-week-the-gate-moved-inside-the-artifact/)) | **Open** | Multi-turn pairs exist (Gemini 4 Neon; Opus 5.6 card §4.1); no pushback-conditioned metric printed. |
| 19 | openai/math README reaches 50% Lean-formalized by Feb 28 ([12-27](https://blog.aaronx.co/2026/12/27/sunday-zeitgeist-the-week-the-gate-moved-inside-the-artifact/)) | **Open** | Still about 42% (300/719); the Dec 31 commit added papers, not a percentage. |
| 20 | A third revenue-gated open licence by Feb 28 ([12-27](https://blog.aaronx.co/2026/12/27/sunday-zeitgeist-the-week-the-gate-moved-inside-the-artifact/)) | **Open** | Mistral and Z.ai remain the only two. |

December tally: **6 right / 0 wrong / 13 open / 1 void**. Every right resolved inside the month.

The November markers that came due on December 31, plus the San José vote that was waiting on December 8:

| # | Prediction (origin) | Verdict | Evidence @ 01-01 |
|---|---|---|---|
| 1 | Approval-bypass or refusal rates on a spending-cap task across ≥5 models ([11-01](https://blog.aaronx.co/2026/11/01/sunday-zeitgeist-the-week-the-receipts-arrived/)) | **Partial** | RefusalBench covers 19 models; the spending-cap task is still unpublished. |
| 2 | A cost-per-completed-task number with an interval and a reproducible harness ([11-01](https://blog.aaronx.co/2026/11/01/sunday-zeitgeist-the-week-the-receipts-arrived/)) | **Partial** | Vendors print cost per task; no interval, no harness repo. |
| 3 | A frontier lab publishes a refusal profile beside its capability card ([11-01](https://blog.aaronx.co/2026/11/01/sunday-zeitgeist-the-week-the-receipts-arrived/)) | **Wrong** | Over-refusal is one aggregate rate per surface. |
| 4 | A named 500 MW+ US data-centre project paused, cancelled or relocated with opposition cited ([11-08](https://blog.aaronx.co/2026/11/08/sunday-zeitgeist-the-week-the-model-became-the-cheap-part/)) | **Partial** | AWS's August withdrawal plus Vantage's 500 MW Aurora campus, withdrawn Nov 23 the night of the moratorium; causality contested. |
| 5 | A second hyperscaler capacity contract disclosed as non-renewed or reduced ([11-08](https://blog.aaronx.co/2026/11/08/sunday-zeitgeist-the-week-the-model-became-the-cheap-part/)) | **Right** | Microsoft's tightening of Nebius/IREN/Nscale, Nov 5–6. |
| 6 | Kimi K3.1 Pro, or another 2.8T+ open checkpoint, 25% below the $2/$10 card ([11-08](https://blog.aaronx.co/2026/11/08/sunday-zeitgeist-the-week-the-model-became-the-cheap-part/)) | **Right** | UnificAlly $1.50/$7.50; Straitly $1.14/$5.70. |
| 7 | A documented command printing a deployed agent's effective permissions ([11-08](https://blog.aaronx.co/2026/11/08/sunday-zeitgeist-the-week-the-model-became-the-cheap-part/)) | **Wrong** | No vendor doc found; Codex's /status and Manifest declarations are config, not a readout. |
| 8 | A pass^k reliability number beside pass@1 on a named agentic benchmark ([11-08](https://blog.aaronx.co/2026/11/08/sunday-zeitgeist-the-week-the-model-became-the-cheap-part/)) | **Right** | Opus 5.6 system card §8.14.5: pass^5 63% Opus 5.6 / 50% Sonnet 5.6 on AutomationBench 1.5; the pass@1 sits on Zapier's leaderboard, not the card. |
| 9 | Google cuts Gemini 4 Argon to $2/$10 or removes it from GA ([11-15](https://blog.aaronx.co/2026/11/15/sunday-zeitgeist-the-week-the-control-plane-became-the-product/)) | **Wrong** | Argon stayed GA at $4/$20 after the Dec 1 step. |
| 10 | A seeded-fault catch rate for a production agent monitor ([11-15](https://blog.aaronx.co/2026/11/15/sunday-zeitgeist-the-week-the-control-plane-became-the-product/)) | **Wrong** | Blocked-action shares published; no injected-fault number. |
| 11 | A documented default-deny egress policy in a major agent framework ([11-15](https://blog.aaronx.co/2026/11/15/sunday-zeitgeist-the-week-the-control-plane-became-the-product/)) | **Wrong** | Vercel's sandbox defaults to unrestricted internet; deny is opt-in. |
| 12 | Anthropic or Lambda confirms the $34.9B tranche terminated, restructured or removed ([11-15](https://blog.aaronx.co/2026/11/15/sunday-zeitgeist-the-week-the-control-plane-became-the-product/)) | **Wrong** | Final prospectus: terminable by either party, no notice, no intent; no December filing. |
| 13 | OpenAI publishes the eval corpus, tokenizer and harness behind its perplexity curve ([11-22](https://blog.aaronx.co/2026/11/22/sunday-zeitgeist-the-week-the-scoreboard-outran-the-receipts/)) | **Wrong** | Curve published; corpus, tokenizer and harness are not. |
| 14 | An independent cryptographer reproduces a MiniMax CryptanalysisBench result ([11-22](https://blog.aaronx.co/2026/11/22/sunday-zeitgeist-the-week-the-scoreboard-outran-the-receipts/)) | **Wrong** | No reproduction found on GitHub, IACR ePrint or arXiv. |
| 15 | San José's December council vote adopts binding environmental conditions ([10-11](https://blog.aaronx.co/2026/10/11/sunday-zeitgeist-the-bill-moved-off-the-rate-card/)) | **Right** | Adopted 10–1 as an urgency ordinance on Dec 8; 10 MW threshold; fees $5.20/sq ft and $50,101/MW. |

November tail: **3 right / 3 partial / 8 wrong**, plus San José right. Eleven of the fourteen that fell due were wrong or partial.

## Still open

Two clusters carry into January. The open-lane wait: whether MiniMax's M4 weights or an explicit L1/L2/L3 tier label lands before January 31 — a named weight drop on Hugging Face settles it. And the measurement cluster: a second lab's human-oversight number (12-20 P4), a multi-turn safety number measured after pushback (12-27 P3), a harness-version-pinned model card (11-22 P4, now partial), and the openai/math README crossing 50% formalized (12-27 P4, still about 42%). The 11-22 trio — a verification gate, the harness-pinned card, a second state attorney general — all fall due January 15 or 31.

## What I'm watching

January's first test is the §1758A licence application: how Commerce counts a shipment against the 50% ratio, and whether the 60-day remote-access rulemaking arrives on time. The licence lane gets a third data point by February 28 — Mistral and Z.ai are the only two gated open licences on record — and a second capability redirect would settle whether Anthropic's classifier is a practice or a one-off. The cost-per-task frame is the other thing to watch: Anthropic's system card now prints dollars per task across every effort level beside accuracy, and the interval is the piece nobody has printed yet. And Grok 5 landed fourth on Artificial Analysis at $2/$6 — the cheapest list card on the board, but not the cheapest at matched effort (Opus 5.6 at high effort: 61 for $2.20 a task against Grok 5 at 60 for $2.98). "Cheapest frontier" is a claim about the card, not the bill.
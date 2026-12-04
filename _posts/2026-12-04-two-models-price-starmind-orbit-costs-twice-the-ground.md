---
title: "Two models price SpaceX's million-satellite datacenter plan — both put orbit at about twice the ground"
date: 2026-12-04 15:58:00 -0800
excerpt: "Claude Fable 5.2 and ChatGPT Astra 6.2 each built an interactive cost model of SpaceX's Starmind constellation; from different satellite specs and different units, both put orbital compute at roughly two to two and a half times terrestrial cost and about 30 launches a day."
categories: [commentary]
draft: false
---

SpaceX holds an FCC license for up to one million Starmind compute satellites. Two frontier models each produced an interactive report on what that would cost to build, launch, replace and pay back: [Claude Fable 5.2's cost review](https://blog.aaronx.co/reports/starmind/claude/) and [ChatGPT Astra 6.2's economics model](https://blog.aaronx.co/reports/starmind/chatgpt/), the second run in reasoning mode. They start from different versions of the satellite spec, count in different units and cite different sources. They land in the same place: orbit costs roughly two to two and a half times the ground, the fleet needs about 30 launches a day, and the return is negative unless SpaceX's own unflown targets hold.

## Claude: mass per kilowatt decides it, and free launch doesn't close the gap

**What happened.** Claude Fable 5.2 built the satellite bottom-up from the June AI1 spec: 120 kW average, so a million satellites is 120 GW. Its base case comes out at 3.9 t and 20 per Starship, against 1.8 t and 50 on SpaceX's stated figures. A megawatt costs $69.1M up front in orbit against $40.0M on the ground, and $23.2M per delivered MW-year against $10.5M. One million working satellites arrive in 2044, after 88,600 Starship flights, 1.77 million satellites launched and $14.3T of cumulative capital. Keeping them there takes about 28 launches a day from 59 pads and roughly $1.7T a year. One vintage of satellites returns −15% a year, against 14% for the same chips on the ground and 19% if every SpaceX target is met.

**Why it matters.** The public argument about orbital compute is conducted in dollars per kilogram, and this model says launch price is the second-order term. At the base satellite mass, free launch still leaves orbit 93% dearer, because the satellite platform and the capacity lost to failures nobody can repair cost more than the building and the power bill they replace. Chips cost the same in both places and are about two thirds of a ground build, so sunlight has only a third of the bill to save. The other structural point is the five-year design life. The constellation is a conveyor, not a build, which is why it takes 1.77 million satellites launched to get a million working.

_Source: [blog.aaronx.co/reports/starmind/claude](https://blog.aaronx.co/reports/starmind/claude/)_

## ChatGPT: $9.17 an accelerator-hour in orbit, $3.61 on Earth, and a license that can stop the cash

**What happened.** ChatGPT Astra 6.2 worked from the later AI1 envelope, 250 kW peak and 175 kW average, and found the radiator limits it to 157.2 kW sustained at a 3.0 t wet mass, 30 to a Starship. Its reference case prices a sustained gigawatt at $73.8B in orbit against $37.9B on the ground, and a paid accelerator-hour at $9.17 against $3.61 over ten years. Meeting the FCC's November 2040 milestone takes 33.7 launches a day in the final year and $13.33T of cumulative capital. Under its assumed launch-slot and factory limits the fleet reaches 339,640 by that date, 34% of the requirement, and misses the 2035 gate with 72,005 against 100,000.

**Why it matters.** This report prices something the other one doesn't: the license as a financial event. If the grant lapses at the first missed milestone, cash flows stop in November 2035 with a net $815.1B drawn and never recovered, for a program NPV of −$461.1B. With regulatory relief the NPV is −$2.82T at its $4 starting price per hour. It also reaches the same structural result by a different route. Free launch only lowers the orbital hurdle to $8.22 an hour. Its high-performance preset is the only one that turns a positive NPV, and that at $8 an hour, double the reference price.

_Source: [blog.aaronx.co/reports/starmind/chatgpt](https://blog.aaronx.co/reports/starmind/chatgpt/)_

## Different inputs, same shape: the agreement is structural, the disagreement is the ramp

**What happened.** The two reports disagree on nearly every input. Claude uses the June spec at 120 kW and a 3.9 t satellite; ChatGPT uses the later 175 kW envelope at 3.0 t. Claude prices revenue at $13M per MW-year and discounts at 10%; ChatGPT prices $4 per accelerator-hour at 72% utilization and discounts at 8%. Claude treats Falcon 9 as a bridge vehicle; ChatGPT flies it on 10% of launches. The outputs converge anyway: an up-front premium of 1.7 times in one and 1.9 times in the other, a peak of 30 and 33.7 launches a day, a first gigawatt in orbit in 2032 in both, and a negative return in both central cases.

**Why it matters.** Convergence from different inputs says the conclusion doesn't hang on one modeling choice. It comes from structure both models share: chips dominate cost in either location, and a short-lived satellite has to be bought and launched again every few years. That is weaker than independent confirmation, because both models read the same public literature. The one large disagreement is the 2040 fleet, 753,000 against 339,640, and it traces to a single assumption nobody can check yet, which is how fast Starship launch slots grow. That is the number to argue about, not the cost per kilogram.

_Source: [blog.aaronx.co/reports/starmind/claude](https://blog.aaronx.co/reports/starmind/claude/) · [blog.aaronx.co/reports/starmind/chatgpt](https://blog.aaronx.co/reports/starmind/chatgpt/)_

## The Rest

- **Falcon 9 is a bridge, not a fleet** — Claude: its whole 2025 flight rate would lift about 0.3% of the mass the base case needs each year. ChatGPT: carrying the 2040 manifest on Falcon 9 alone would take 229.6 launches a day. [blog.aaronx.co/reports/starmind/chatgpt](https://blog.aaronx.co/reports/starmind/chatgpt/)
- **Chips come first** — holding 120 GW takes about 25 GW of new accelerators every year, more than the world built in 2026, by Claude's count. [blog.aaronx.co/reports/starmind/claude](https://blog.aaronx.co/reports/starmind/claude/)
- **One failure grounds everything** — ChatGPT: a 30-day Starship stand-down at the 2040 rate defers about 26,476 satellites, 4.16 GW. Claude: even a four-day stand-down per failure keeps the fleet grounded 36% of the year at that flight rate. [blog.aaronx.co/reports/starmind/chatgpt](https://blog.aaronx.co/reports/starmind/chatgpt/)
- **Power would have to cost four figures** — ground electricity would need to reach $1,769/MWh (ChatGPT) or about $1,215/MWh (Claude) before orbit breaks even, against the $80 to $90 the two models assume. [blog.aaronx.co/reports/starmind/claude](https://blog.aaronx.co/reports/starmind/claude/)
- **Read the labels** — both pages are scenario models built by language models from public sources. Each carries its own source list, neither list has been audited link by link, and the figures quoted here are model outputs, not forecasts.

## What I'm watching

The handful of measurements that would settle it, all due from 2027: AI1's flown mass and radiator temperature, a year of GPU failure data in orbit, the turnaround of a reflown Starship, and whether the FAA licenses launch rates in the thousands against the 145 a year approved today. ChatGPT's report frames the same list as investment gates, with a pilot funded on measured panel temperature and sustained chip power, and a 1 GW block only on take-or-pay demand at the hurdle price. Until those numbers exist, both models are pricing a design, not a machine.

---
title: "Curtailment"
searchTitle: "Curtailment: What It Means in Energy and Bitcoin Mining"
searchDescription: "Curtailment is a deliberate cut in electricity generation or use to keep a grid in balance. Why wind and solar are curtailed, and why Bitcoin miners switch off."
slug: curtailment
linkText:
  - "curtailment"
draft: false
published: "2026-06-17"
updated: "2026-12-21"
shortDefinition: "A deliberate cut in electricity generation or use to keep a grid in balance. Bitcoin miners are customers who can switch off in seconds when power is short."
keyTakeaways:
  - "A deliberate cut in generation or in use, made to keep a grid's supply and demand matched"
  - "Wind and solar farms are curtailed when they can make more than the lines can carry or customers want"
  - "A miner curtails when power costs more than the bitcoin it would earn, or when a grid operator pays it to"
  - "A grid can count on a miner's cut only if the miner has signed up to a curtailment or demand response program"
sources:
  - { label: "NERC Large Loads Task Force - Characteristics and Risks of Emerging Large Loads, white paper (July 2025; cryptocurrency mining and AI facilities can cycle their consumption on and off in less than a minute; one North American mining facility ramped down 298 MW within 25 seconds on instruction; such loads are not controllable by the grid operator unless they volunteer for a curtailment or demand-response program; in an ERCOT analysis a handful of large loads were highly responsive to prices and another handful curtailed less than half of their demand when prices were high; fast ramping of large loads can cause issues with voltage and frequency regulation)", url: "https://www.nerc.com/globalassets/who-we-are/standing-committees/rstc/3_doc_white-paper-characteristics-and-risks-of-emerging-large-loads.pdf" }
  - { label: "Riot Platforms - August 2023 production and operations update, SEC Form 8-K exhibit 99.1 (September 6, 2023; power use curtailed by more than 95% during peak demand, forgoing bitcoin mining revenue; Power and Demand Response Credits totaling $31.7 million in August)", url: "https://www.sec.gov/Archives/edgar/data/1167419/000155837023015517/riot-20230906xex99d1.htm" }
  - { label: "ERCOT - news release: ERCOT Creates Voluntary Curtailment Program for Large Flexible Customers During Peak Demand (December 6, 2022; names bitcoin mining facilities among large flexible customers that can reduce their energy use quickly)", url: "https://www.ercot.com/news/release/2022-12-06-ercot-creates-voluntary" }
  - { label: "US Energy Information Administration - Solar and wind power curtailments are increasing in California, Today in Energy (May 28, 2025): the output of wind and solar generators is reduced through price signals or, rarely, through an order, in periods of congestion or oversupply; California's grid operator curtailed 3.4 million MWh of utility-scale wind and solar output in 2024, and solar was 93% of it", url: "https://www.eia.gov/todayinenergy/detail.php?id=65364" }
  - { label: "US Energy Information Administration - As Texas wind and solar capacity increase, energy curtailments are also likely to rise, Today in Energy (July 13, 2023): in 2022 ERCOT curtailed 5% of its total available wind generation and 9% of its utility-scale solar; 64% of the curtailments projected for 2035 come when wind and solar supply outpaces low demand, and an increase in demand could reduce them", url: "https://www.eia.gov/todayinenergy/detail.php?id=57100" }
  - { label: "US Energy Information Administration - Tracking electricity consumption from U.S. cryptocurrency mining operations, Today in Energy (February 1, 2024): electricity is the primary operating cost of a mining facility; miners have become regular participants in demand-response programs and cut their use when wholesale prices are high; operators have relocated facilities, for example adjacent to a wind farm; concerns include strain on the grid at peak demand and higher electricity prices", url: "https://www.eia.gov/todayinenergy/detail.php?id=61364" }
  - { label: "US Energy Information Administration - Glossary, letter I: 'Interruptible or curtailable rate', an arrangement under which, in return for lower rates, the customer must reduce energy demand on short notice or let the utility temporarily cut off its supply", url: "https://www.eia.gov/tools/glossary/index.php?id=I" }
  - { label: "Federal Energy Regulatory Commission - 18 CFR 35.28(b)(4), Code of Federal Regulations, 2025 edition: 'Demand response means a reduction in the consumption of electric energy by customers from their expected consumption in response to an increase in the price of electric energy or to incentive payments designed to induce lower consumption of electric energy'", url: "https://www.govinfo.gov/content/pkg/CFR-2025-title18-vol1/xml/CFR-2025-title18-vol1-sec35-28.xml" }
  - { label: "LearnBitcoin - Bitcoin and Energy (rabbit hole): a miner needs electricity and an internet connection; stranded electrons are the cheapest; the August 2023 credits split into $24.2 million for power sold back to the grid and $7.4 million in demand-response credits; a miner buying at the spot price just stops and saves the bill", url: "https://www.learnbitcoin.com/rabbit-hole/energy" }
  - { label: "LearnBitcoin - Mining (rabbit hole), section 7, Energy as Security Budget: NERC writes the reliability standards for the North American grid; a grid can only count on a miner's flexibility if the miner has signed up for a curtailment or demand-response program", url: "https://www.learnbitcoin.com/rabbit-hole/mining" }
relatedTerms:
  - demand-response
  - stranded-energy
  - energy-fud
  - mining
  - proof-work-pow
  - revenue-ths
  - miner-capitulation
  - methane-mitigation-mining
liveWidget: ~
---

Curtailment is a deliberate cut in the electricity a power plant sends out or a customer takes in, made to keep a grid in balance. Supply and demand on a grid have to match from moment to moment, so when one runs ahead of the other, something is turned down. Bitcoin mining meets the word from both sides: miners buy power that would otherwise be curtailed, and they are customers who can switch off within seconds.

## Two kinds of curtailment

**Generation curtailment** is a cut in supply. The US Energy Information Administration (EIA) describes how it happens to wind and solar farms: their output is reduced "either through price signals or, rarely, through an order to reduce output". The causes are congested power lines and oversupply. California's grid operator curtailed 3.4 million megawatt-hours of wind and solar output in 2024, 93 percent of it solar. In Texas, the grid operator ERCOT curtailed 5 percent of its available wind generation and 9 percent of its utility-scale solar in 2022. Curtailed power is the plainest case of [stranded energy](/glossary/stranded-energy): electricity with no buyer.

**Load curtailment** is a cut in demand. A large customer reduces its draw, sometimes under a standing agreement. The EIA's glossary describes a "curtailable rate", under which a customer pays less for power and must cut its demand on short notice. Programs that pay customers for such cuts are called [demand response](/glossary/demand-response).

## Where miners come in

A [miner](/glossary/mining) needs electricity and an internet connection and little else, so it can set up wherever power is cheapest. Curtailed generation is about as cheap as power gets, because nobody else is bidding for it, and the EIA notes that mining operators have relocated "adjacent to a wind farm".

Miners also cut their own use, for two reasons. The first is price. Electricity is a miner's main running cost, and when an hour of power costs more than the bitcoin that hour would earn, running the machines loses money. The EIA found that miners in areas with fluctuating power prices cut their use when wholesale prices are high. [Revenue per TH/s](/glossary/revenue-ths) is the figure a miner sets against its power bill.

The second is payment. Some grid operators pay large customers to cut back at times of peak demand, and the EIA says miners "have become regular participants in these programs". In December 2022 ERCOT announced a voluntary curtailment program for large flexible customers and gave bitcoin mining facilities as its example.

Mining suits this because it can stop at once. NERC, which writes the reliability standards for the North American grid, recorded one mining facility dropping 298 megawatts in 25 seconds on instruction. What a miner gives up is mining revenue for the duration, not work in progress.

## What a miner is paid

During a heat wave in Texas in August 2023, one large miner told the Securities and Exchange Commission that it had cut its power use by more than 95 percent during periods of peak demand, and that its credits for the month came to $31.7 million. Most of that was for selling power it had bought in advance back to the grid at spot prices, and the rest came from ERCOT's demand response programs. Whether that is a service or a subsidy is argued out in the [demand response](/glossary/demand-response) entry.

A miner with neither a contract nor a place in a program is paid nothing. It saves the cost of the power.

## What to watch out for

- **It is voluntary.** NERC says large loads are typically not controllable by the grid operator "unless they voluntarily enter into a load curtailment or demand-response program". In an ERCOT analysis that NERC cites, some large loads curtailed less than half of their demand when prices were high.
- **Speed is also a risk.** NERC warns that fast ramping can upset voltage and frequency, and that a large load returning suddenly can exhaust a grid's balancing reserves.
- **Absorbing surplus depends on place and time.** In the EIA's study of Texas, 64 percent of the curtailment projected for 2035 came when wind and solar supply outran low demand, and more demand at those hours could reduce it. A miner sited elsewhere is new demand like any other, and the EIA records concerns about strain at peak times and higher prices.
- **It is temporary.** Machines that stay off for weeks, or for good, because mining no longer pays are called [miner capitulation](/glossary/miner-capitulation).

## Questions people ask

### What does curtailment mean in energy?

It means deliberately producing or using less electricity than is possible, to keep a grid in balance. A wind or solar farm is made to produce less than the weather allows, usually by a price signal and rarely by an order. A customer cuts its use by choice or under a contract.

### Why do Bitcoin miners curtail?

Because switching off is sometimes worth more than mining. When power is expensive, an hour of electricity costs more than the bitcoin it would earn. Where a grid operator pays for cuts at peak times, a miner can also earn by agreeing to switch off.

### Do miners get paid to switch off?

Some do. A miner enrolled in a demand response program is paid by the grid operator, and a miner with a fixed-price power contract may be able to sell its unused power back at the market price. One Texas miner reported $31.7 million in such credits for August 2023. A miner with neither arrangement only saves its power bill.

### What is demand response?

It is one cause of load curtailment. The Federal Energy Regulatory Commission's rules define it as customers using less electricity "in response to an increase in the price of electric energy or to incentive payments designed to induce lower consumption of electric energy".

See the [Bitcoin and Energy rabbit hole](/rabbit-hole/energy) for how this plays out on real grids, and the honest limits of the argument.

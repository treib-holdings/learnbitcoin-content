---
title: "Miner Capitulation"
searchTitle: "Miner Capitulation: When Bitcoin Miners Switch Off"
searchDescription: "Miner capitulation is when Bitcoin miners switch off because mining no longer pays. What it does to difficulty, how to spot it, and what the record shows."
slug: miner-capitulation
draft: false
updated: "2026-12-21"
shortDefinition: "When many Bitcoin miners switch off machines, and some sell bitcoin they hold, because mining income no longer covers their costs."
keyTakeaways:
  - "Miners switch off when the bitcoin they earn no longer covers power and other costs; the least efficient go first"
  - "It shows as a falling hash rate, then as cuts in difficulty at the next adjustments"
  - "Lower difficulty raises the income of the miners who stayed, and blocks keep coming throughout"
  - "A market term with no formal test: a fall in difficulty does not say why miners left"
sources:
  - { label: "mempool.space API - every difficulty change since 2009 (read December 21, 2026: 471 changes through December 12, 2026, 112 of them decreases; eight decreases in a row from block 141,120 on August 15, 2011 to block 155,232 on November 29, 2011, the longest run; three in a row at blocks 550,368, 552,384 and 554,400 on November 16, December 3 and December 18, 2018, factors of 0.9261, 0.8487 and 0.9044; four in a row from block 685,440 on May 30, 2021 to block 691,488 on July 17, 2021, among them the largest decrease, a factor of 0.7206 at block 689,472 on July 3, 2021; a factor of 0.9437 at block 842,688 on May 9, 2024 and three more decreases to block 850,752 on July 5, 2024)", url: "https://mempool.space/api/v1/mining/hashrate/all" }
  - { label: "Coin Metrics - BTC daily price, June to December 2011 (29.03 US dollars on June 8, 2011, the highest of the period; 2.11 on November 18, 2011, the lowest)", url: "https://community-api.coinmetrics.io/v4/timeseries/asset-metrics?assets=btc&metrics=PriceUSD&frequency=1d&start_time=2011-06-01&end_time=2011-12-31&page_size=300" }
  - { label: "Coin Metrics - BTC daily price, November and December 2018 (6,342.98 US dollars on November 1, 2018; 3,185.07 on December 15, 2018, the lowest of the two months)", url: "https://community-api.coinmetrics.io/v4/timeseries/asset-metrics?assets=btc&metrics=PriceUSD&frequency=1d&start_time=2018-11-01&end_time=2018-12-31&page_size=100" }
  - { label: "Cambridge Centre for Alternative Finance - Cambridge Digital Mining Industry Report (April 2025): hashprice is revenue per unit of computational power per day and hashcost is the cost; 'if hashcost exceeds hashprice, miners are operating at a loss', and watching both lets miners decide on 'temporarily or permanently shutting down unprofitable segments'", url: "https://www.jbs.cam.ac.uk/wp-content/uploads/2025/04/2025-04-cambridge-digital-mining-industry-report.pdf" }
  - { label: "US Energy Information Administration - Tracking electricity consumption from U.S. cryptocurrency mining operations, Today in Energy (February 1, 2024): 'The primary operating cost of a cryptocurrency mining facility is expenditure for electricity'", url: "https://www.eia.gov/todayinenergy/detail.php?id=61364" }
  - { label: "Core Scientific - June 2022 production and operations update, SEC Form 8-K exhibit 99.1 (July 5, 2022): sold 7,202 bitcoins during June for about $167 million and held 1,959 on June 30, 2022; the proceeds went mainly to ASIC servers, data center capacity and scheduled repayment of debt; its chief executive: 'Our industry is enduring tremendous stress'", url: "https://www.sec.gov/Archives/edgar/data/1839341/000119312522187925/d371642dex991.htm" }
  - { label: "Bitcoin Core - src/pow.cpp: GetNextWorkRequired changes the difficulty only once per difficulty adjustment interval; CalculateNextWorkRequired limits the measured time to between a quarter and four times nPowTargetTimespan and scales the target by it", url: "https://github.com/bitcoin/bitcoin/blob/master/src/pow.cpp" }
  - { label: "Bitcoin Core - src/kernel/chainparams.cpp: mainnet nPowTargetSpacing of 10 * 60 seconds and nPowTargetTimespan of 14 * 24 * 60 * 60 seconds (two weeks, so 2,016 blocks)", url: "https://github.com/bitcoin/bitcoin/blob/master/src/kernel/chainparams.cpp" }
  - { label: "Bitcoin Core - src/rpc/mining.cpp: the getnetworkhashps help text, 'Returns the estimated network hashes per second based on the last n blocks'", url: "https://github.com/bitcoin/bitcoin/blob/master/src/rpc/mining.cpp" }
  - { label: "Coin Metrics - State of the Network, Issue 44, Understanding Miner Economics From First Principles (March 31, 2020): after a difficulty decline of 16 percent, 'inefficient miners are already reaching a point of capitulation'; the least efficient 'have likely either temporarily or permanently shut off their machines'; miners may sell block rewards from earlier periods that they kept on their balance sheet", url: "https://coinmetrics.substack.com/p/coin-metrics-state-of-the-network-e18" }
  - { label: "Coin Metrics - State of the Network's Q2 2024 Mining Data Special (July 2, 2024): after the block reward dropped from 6.25 to 3.125 BTC on April 20, 'Bitcoin's hashrate shows signs of miner capitulation', the 30-day average standing 7% below its all-time high", url: "https://coinmetrics.substack.com/p/state-of-the-network-issue-266" }
  - { label: "LearnBitcoin - Is Bitcoin Dead? (rabbit hole), The mining death spiral: miners pay their bills in dollars; in 2021 Chinese authorities ordered mines shut, the hash rate fell 53 percent and blocks slowed but never stopped; the cut of 27.94 percent at block 689,472 on July 3, 2021 is the largest on record", url: "https://www.learnbitcoin.com/rabbit-hole/bitcoin-is-dead" }
  - { label: "LearnBitcoin - Halvings (rabbit hole): halving 4 at block 840,000 on April 20, 2024 cut the subsidy to 3.125 BTC", url: "https://www.learnbitcoin.com/rabbit-hole/halvings" }
relatedTerms:
  - coinbase-transaction
  - miner
  - mining
  - mining-algorithm
  - mining-colocation
  - mining-centralization
  - mining-subsidy
  - revenue-ths
  - difficulty
  - difficulty-retargeting
  - hash-rate
  - chain-death-spiral
  - halving-halvening
  - curtailment
  - bear-market
liveWidget: ~
---

Miner capitulation is the name market analysts give to a stretch when many Bitcoin [miners](/glossary/miner) switch off their machines because mining no longer covers its costs. A miner is paid in bitcoin and pays its bills, above all for electricity, in ordinary money, so a fall in the price or a cut in the reward can leave the least efficient miners spending more than they earn. Some also sell bitcoin they had been holding to meet those bills.

## How it happens

Mining costs roughly the same in dollars wherever the bitcoin price is: hardware depreciation, electricity, labor, financing. When the price drops far enough that the [block reward](/glossary/block-reward) is worth less than the cost of producing it, the weakest miners (highest power costs, oldest hardware) start losing money on every block. They have two options:

1. **Power down.** Stop mining, mothball the equipment, wait for better conditions.
2. **Sell their BTC reserves** to cover bills that come due in dollars, which keeps the machines on but adds to the selling in an already-falling market.

The yardstick is [revenue per TH/s](/glossary/revenue-ths), which the trade calls hashprice: what a unit of mining power earns in a day. A Cambridge study gives the rule: when the cost of running that unit is higher, the miner is operating at a loss, and its choices include "shutting down unprofitable segments". A falling price gets a miner there, and so does a [halving](/glossary/halving-halvening), which cuts the subsidy in half from one block to the next.

Selling leaves a record. One Nasdaq-listed miner told the Securities and Exchange Commission that it had sold 7,202 bitcoin in June 2022 and held 1,959 at the end of the month. Its chief executive said the industry was "enduring tremendous stress".

## What happens to difficulty

When machines go off, the network's [hash rate](/glossary/hash-rate) falls and blocks come more slowly than one every ten minutes. Nothing corrects that until the next adjustment. Every 2,016 blocks, each node compares the time those blocks took with two weeks and resets the [difficulty](/glossary/difficulty) in proportion, by a factor of four at most. With lower difficulty, each machine still running finds a larger share of the blocks, and the miners who stayed earn more.

Capitulation does not stop the network, which keeps producing blocks throughout. The fear that slow blocks would drive out ever more miners is called the [chain death spiral](/glossary/chain-death-spiral).

## What the difficulty record shows

Difficulty falls often: of the 471 changes recorded through December 12, 2026, 112 were decreases. Several large decreases in a row are the usual trace of miners leaving.

- **2011.** The price fell from about $29 on June 8 to about $2 on November 18 (Coin Metrics' daily figures). Difficulty fell at eight adjustments running, the longest run in the record, from August 15 to November 29, and ended 42 percent lower.
- **2018.** The price fell from $6,343 on November 1 to $3,185 on December 15. Difficulty was cut three times running: 7.4 percent on November 16, 15.1 percent on December 3 and 9.6 percent on December 18.
- **2021.** Four cuts in a row between May 30 and July 17 took difficulty down 45 percent, and the cut of July 3, 27.9 percent, is the largest on record. The cause was a ban: Chinese authorities ordered mines shut, and blocks slowed but never stopped.
- **2024.** The halving of April 20 cut the subsidy to 3.125 BTC. Difficulty fell 5.6 percent on May 9 and by July 5 stood about 10 percent below its April 24 level.

## What to watch out for

- **The term has no formal test.** The protocol measures no such thing, and analysts apply the term by judgment. Coin Metrics, a data firm, wrote in March 2020 that a 16 percent cut in difficulty showed inefficient miners "reaching a point of capitulation", and in July 2024 that a 7 percent fall in the 30-day average hash rate showed "signs of miner capitulation".
- **A fall in difficulty does not say why.** The cuts of 2021 followed a government order. Miners also switch off for hours at a time when power is expensive, which is [curtailment](/glossary/curtailment).
- **Hash rate is an estimate.** Bitcoin Core's help text calls its own figure "estimated": it is worked out from how quickly recent blocks arrived, so a few slow days can look like miners leaving. Difficulty is exact, but it changes only every 2,016 blocks, so it confirms a drop weeks late.

## Questions people ask

### What is miner capitulation?

It is a period when many miners switch off because the bitcoin they earn no longer pays for the electricity and other costs of earning it. The least efficient go first, those with the oldest machines and the most expensive power.

### How can you tell when miners are capitulating?

There is no official signal. The estimated hash rate falls for weeks, and then difficulty is cut at one or more adjustments in a row. The current figure comes from [`getdifficulty`](https://chainquery.com/rpc/getdifficulty), and ChainQuery's [difficulty report](https://chainquery.com/reports/difficulty) gives an estimate of the next adjustment.

### What happens to difficulty when miners switch off?

Nothing at first. Blocks slow down until the current 2,016-block window ends, and then the difficulty falls in proportion to the slowdown, by up to a factor of four. After that the remaining miners find blocks about every ten minutes again, and each earns a larger share.

### Is miner capitulation a signal to buy?

This site gives no investment advice and makes no forecast. The difficulty record shows when hash rate left the network and how much: three cuts in a row at the end of 2018, four in the middle of 2021, and 112 decreases among the 471 changes through December 12, 2026.

The mining death spiral section of [Is Bitcoin Dead?](/rabbit-hole/bitcoin-is-dead) tells the 2021 episode in full, and [section 4 of the Mining rabbit hole](/rabbit-hole/mining) explains the adjustment.

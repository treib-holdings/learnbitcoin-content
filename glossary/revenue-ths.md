---
title: "Revenue per TH/s"
searchTitle: "What Is Hashprice? Bitcoin Mining Revenue per TH/s"
searchDescription: "Hashprice is what a Bitcoin miner earns per day for each terahash per second of hash rate. The formula, worked from live numbers, and what moves the result."
slug: revenue-ths
draft: false
updated: "2026-12-21"
shortDefinition: "What a miner earns per day for each terahash per second (TH/s) of mining power it runs, in bitcoin or in dollars. Miners call it hashprice."
keyTakeaways:
  - "Daily mining income per unit of mining power: bitcoin or dollars per TH/s per day"
  - "In bitcoin it depends on the subsidy, the fees and the difficulty; in dollars it also moves with the price"
  - "Each halving cuts the subsidy part of it in half at a stroke"
  - "A machine pays its way only while this figure is above its electricity cost per TH/s"
sources:
  - { label: "mempool.space API - daily network hash rate since 2009 (June to August 2026 average about 9.1 x 10^20 H/s)", url: "https://mempool.space/api/v1/mining/hashrate/all" }
  - { label: "Coin Metrics - BTC daily price, fees and block count (June to August 2026 averages: about $65,000, 0.02 BTC in fees per block)", url: "https://community-api.coinmetrics.io/v4/timeseries/asset-metrics?assets=btc&metrics=PriceUSD,FeeTotNtv,BlkCnt&frequency=1d&start_time=2026-06-01&end_time=2026-08-31&page_size=100" }
  - { label: "Hashrate Index - Antminer S21 Pro specs (234 TH/s, 3,510 W, 15 J/TH, released March 2024)", url: "https://hashrateindex.com/rigs/bitmain-antminer-s21-pro" }
  - { label: "Cambridge Centre for Alternative Finance - Cambridge Digital Mining Industry Report (April 2025): hashprice is 'the revenue, measured in U.S. dollars or native units, per unit of computational power per day'; it falls in bitcoin terms as the network's hash rate rises, and the dollar and bitcoin figures 'do not move in tandem'; hashcost is the cost side, and 'if hashcost exceeds hashprice, miners are operating at a loss'; a hashprice of $0.0543 per TH/day, written elsewhere as $54.3/PH/day, as of December 31, 2024; 30 J/TH was considered top-of-the-line in 2020; the Antminer S21 Pro runs at 15 J/TH", url: "https://www.jbs.cam.ac.uk/wp-content/uploads/2025/04/2025-04-cambridge-digital-mining-industry-report.pdf" }
  - { label: "Bitcoin Core - src/validation.cpp: GetBlockSubsidy counts the halvings as the height divided by nSubsidyHalvingInterval, starts from 50 * COIN and shifts it right once per halving ('Subsidy is cut in half every 210,000 blocks which will occur approximately every 4 years')", url: "https://github.com/bitcoin/bitcoin/blob/master/src/validation.cpp" }
  - { label: "Bitcoin Core - src/consensus/amount.h: COIN is 100,000,000, the number of satoshis in one BTC", url: "https://github.com/bitcoin/bitcoin/blob/master/src/consensus/amount.h" }
  - { label: "Bitcoin Core - src/chain.cpp: GetBitsProof counts the work in a block as 2**256 / (bnTarget+1), the average number of hashes it takes to find one", url: "https://github.com/bitcoin/bitcoin/blob/master/src/chain.cpp" }
  - { label: "Bitcoin Wiki - Difficulty: the expected number of hashes to find a block at difficulty D is D * 2**48 / 0xffff, which can be simplified to D * 2**32 'without much loss of accuracy'", url: "https://en.bitcoin.it/wiki/Difficulty" }
  - { label: "Bitcoin Core - src/pow.cpp: GetNextWorkRequired works the next block's difficulty out from the chain itself and changes it only once per difficulty adjustment interval, so every node holds the same figure", url: "https://github.com/bitcoin/bitcoin/blob/master/src/pow.cpp" }
  - { label: "Bitcoin Core - src/rpc/mining.cpp: the getnetworkhashps help text, 'Returns the estimated network hashes per second based on the last n blocks'", url: "https://github.com/bitcoin/bitcoin/blob/master/src/rpc/mining.cpp" }
  - { label: "ChainQuery - getdifficulty, run against the Bitcoin Core node powering ChainQuery (read December 21, 2026: 134676186573113.9, at block 981,090)", url: "https://chainquery.com/rpc/getdifficulty" }
  - { label: "ChainQuery - getblockstats, run against the Bitcoin Core node powering ChainQuery for each of blocks 980,947 to 981,090 (read December 21, 2026: a subsidy of 312,500,000 satoshis in every block and 234,012,513 satoshis of fees in all)", url: "https://chainquery.com/rpc/getblockstats" }
  - { label: "mempool.space API - reward stats for the last 144 blocks (read December 21, 2026: blocks 980,947 to 981,090, total fees 234,012,513 satoshis of a total reward of 45,234,012,513, the same fee total as the node gave)", url: "https://mempool.space/api/v1/mining/reward-stats/144" }
  - { label: "mempool.space API - current bitcoin price (read December 21, 2026, 16:55 UTC: 45,032 US dollars)", url: "https://mempool.space/api/v1/prices" }
  - { label: "NIST - Metric (SI) Prefixes: tera (T) is 10^12, a trillion; peta (P) is 10^15", url: "https://www.nist.gov/pml/owm/metric-si-prefixes" }
  - { label: "LearnBitcoin - Halvings (rabbit hole): the subsidy dropped to 6.25 BTC at block 630,000 (May 2020) and to 3.125 at 840,000 (April 2024)", url: "https://www.learnbitcoin.com/rabbit-hole/halvings" }
  - { label: "LearnBitcoin - Mining (rabbit hole), section 5, What Miners Are Paid, and section 8: most miners join a pool that aggregates hash rate and smooths out variance", url: "https://www.learnbitcoin.com/rabbit-hole/mining" }
  - { label: "LearnBitcoin - Who Pays the Miners? (rabbit hole): the fees in every block since 2009, counted", url: "https://www.learnbitcoin.com/rabbit-hole/who-pays-the-miners" }
relatedTerms:
  - difficulty
  - halving-halvening
  - hash-rate
  - hash-rate-derivative
  - hashlet
  - miner
  - miner-capitulation
  - mining
  - mining-pool
  - mining-algorithm
  - mining-colocation
  - mining-subsidy
  - pooled-mining
  - retail-mining
  - block-subsidy
  - transaction-fee
  - curtailment
liveWidget: ~
---

Revenue per TH/s is what a Bitcoin miner earns in a day for each terahash per second of mining power it runs. One terahash per second (TH/s) is a trillion guesses a second at the [proof-of-work](/glossary/proof-work-pow) puzzle. Miners call the figure "hashprice", quote it in bitcoin or in dollars, and set it against what a terahash costs them to run.

## The formula

The simple version:

```
revenue per TH/s per day = (subsidy + fees per block) * blocks per day / network hash rate in TH/s
```

Using June to August 2026 averages, the math works out to:

- Subsidy + fees: ~3.125 BTC + ~0.02 BTC = ~3.15 BTC per block
- Blocks per day: ~144
- Network hash rate: ~910 EH/s = 910,000,000 TH/s

So daily revenue per TH/s was roughly 3.15 * 144 / 910,000,000 = ~5 * 10^-7 BTC per TH/s per day. At the average BTC price over those three months, about $65,000, that came to about $0.03 per TH/s per day.

The network's [hash rate](/glossary/hash-rate) is an estimate, though. The same sum can be done from the [difficulty](/glossary/difficulty), an exact number that every node agrees on. A block takes about difficulty x 2^32 hashes to find, and one TH/s makes 86,400 x 10^12 hashes in a day:

```
revenue per TH/s per day = (subsidy + fees per block) * 86,400 * 10^12 / (difficulty * 2^32)
```

## Worked from a node on December 21, 2026

Every input can be read from a Bitcoin Core node. These are from the node powering ChainQuery, at block 981,090:

- **Subsidy:** 3.125 BTC. Bitcoin Core's `GetBlockSubsidy` starts from 50 BTC and halves it every 210,000 blocks, and four halvings have passed.
- **Fees:** 0.016 BTC per block on average. [`getblockstats`](https://chainquery.com/rpc/getblockstats) for the last 144 blocks adds up to 2.34 BTC.
- **Difficulty:** 134,676,186,573,113.9, from [`getdifficulty`](https://chainquery.com/rpc/getdifficulty). That is about 5.78 x 10^23 hashes per block.

The sum is 3.141 x 86,400 x 10^12 / (5.78 x 10^23), which comes to about 4.7 x 10^-7 BTC, or 47 [sats](/glossary/satoshi-unit), per TH/s per day. At $45,032 a bitcoin, mempool.space's price that afternoon, that is about 2.1 cents.

Against the summer figures above, the bitcoin amount is a little lower and the dollar amount about a third lower, because the price was lower. For a longer view, the Cambridge Centre for Alternative Finance put hashprice at $0.0543 per TH/s per day on December 31, 2024.

## What moves it

- **Difficulty.** When miners add machines, difficulty rises and each terahash wins a smaller share of the blocks.
- **The bitcoin price.** It moves the dollar figure and leaves the bitcoin figure alone. Cambridge's report notes that the two "do not move in tandem".
- **Halvings.** Each [halving](/glossary/halving-halvening) cuts the subsidy in half, immediately halving hashprice unless fees rise to compensate. The one in April 2024 took the subsidy from 6.25 to 3.125 BTC.
- **Fees.** [Transaction fees](/glossary/transaction-fee) were about half of one percent of the reward in the 144 blocks above. As subsidy declines, fees become a larger proportion of revenue.

## What it means for a miner

Hashprice is income, and the cost side can be put in the same units. Cambridge calls that hashcost and states the rule: "if hashcost exceeds hashprice, miners are operating at a loss."

- **Break-even electricity cost.** An Antminer S21 Pro (released 2024) uses about 15 J/TH, so each TH/s draws 15 watts, or 0.36 kWh a day. At $0.05/kWh that costs about $0.018 per TH/s per day, so at any hashprice below that, the machine loses money on electricity alone.
- **Older machines.** A machine at 30 J/TH, which Cambridge describes as top of the line in 2020, needs 0.72 kWh a day, or $0.036 at the same rate. That is more than the 2.1 cents a terahash earned on December 21, 2026.

A miner whose income per terahash falls below its power cost for a few hours may switch off until prices change, which is [curtailment](/glossary/curtailment). When it stays below, the machines stay off, and that is [miner capitulation](/glossary/miner-capitulation).

## What to watch out for

- **Units.** Published figures are often per petahash per second (PH/s), a thousand times larger. Cambridge also writes its December 2024 figure as $54.3 per PH per day.
- **It is an average.** The formula gives expected income. Blocks are found at random, which is why most miners join a [pool](/glossary/pooled-mining) that smooths the payments out.
- **It is not profit.** Hardware and maintenance come on top of electricity.

## Questions people ask

### What is hashprice?

Hashprice is the mining trade's word for revenue per unit of hash rate: what a miner earns per day for each terahash (or petahash) per second it runs. Cambridge's 2025 mining report defines it as the revenue, "measured in U.S. dollars or native units, per unit of computational power per day".

### How is mining revenue per terahash calculated?

Multiply the reward per block (subsidy plus fees) by the hashes one TH/s makes in a day, 86,400 x 10^12, and divide by the hashes a block takes, which is about the difficulty times 2^32. With the numbers of December 21, 2026, the answer was about 47 sats, or 2.1 cents, per TH/s per day.

### What makes hashprice go up or down?

In bitcoin terms it rises when fees rise or difficulty falls, and it falls when difficulty rises or a halving cuts the subsidy. In dollar terms it also follows the bitcoin price.

### What does hashprice mean for a miner?

A miner compares it with the electricity each terahash uses. A machine at 15 J/TH paying $0.05/kWh spends about 1.8 cents per TH/s per day on power. When hashprice is below that, the machine loses money for as long as it runs.

See [section 5 of the Mining rabbit hole](/rabbit-hole/mining) for what miners are paid, and [Who Pays the Miners?](/rabbit-hole/who-pays-the-miners) for the fees in every block since 2009.

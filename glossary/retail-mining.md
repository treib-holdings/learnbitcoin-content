---
title: "Retail Mining"
searchTitle: "Can You Mine Bitcoin at Home? Home Mining and Solo Odds"
searchDescription: "Anyone can mine bitcoin at home; whether it pays depends on the price of electricity. The arithmetic, what solo mining is, and a solo miner's odds."
slug: retail-mining
draft: false
updated: "2026-12-21"
shortDefinition: "The mining trade's label for mining bitcoin at small scale, usually at home. Anyone may do it, but mining firms pay far less for electricity than homes do."
keyTakeaways:
  - "\"Retail mining\" is trade-press shorthand for individuals who mine at small scale; the plain name is home mining"
  - "Anyone can mine: the network asks only that a block be valid, not who found it"
  - "On December 21, 2026 an efficient machine covered its electricity only below about 5.9 cents per kWh; US homes paid 17.23 cents on average in 2025"
  - "Solo mining is mining without a pool: the whole block reward, or nothing"
  - "A solo miner with 200 TH/s had about 1 chance in 4 million per block on December 21, 2026"
sources:
  - { label: "Bitcoin Magazine - Zack Voell, From Hardware To Marketplaces, Retail Bitcoin Miners Are Reshaping The Industry (March 16, 2022): the trade press's use of 'retail miners' and 'retail mining' for small-scale, hobbyist and at-home miners ('The Bitcoin mining industry is targeting retail miners more than ever before'); the magazine files such articles under the tag Retail Mining", url: "https://bitcoinmagazine.com/business/how-retail-miners-are-changing-bitcoin" }
  - { label: "Cambridge Centre for Alternative Finance - Cambridge Digital Mining Industry Report (April 2025): early adopters could 'mine blocks using standard personal computers'; industrialisation 'very likely led to dwindling numbers of at-home miners'; 15 J/TH as the efficiency of a newer hardware model; a median direct electricity rate of $45 per MWh reported by miners; opposition to mining facilities 'often citing noise pollution as a key grievance'", url: "https://www.jbs.cam.ac.uk/wp-content/uploads/2025/04/2025-04-cambridge-digital-mining-industry-report.pdf" }
  - { label: "Bitcoin.org Developer Guide - Mining: solo mining, 'where the miner attempts to generate new blocks on his own', against pooled mining; solo miners typically use bitcoind and its getblocktemplate RPC; the mining hardware is an ASIC", url: "https://developer.bitcoin.org/devguide/mining.html" }
  - { label: "Meni Rosenfeld - Analysis of Bitcoin Pooled Mining Reward Systems (arXiv 1112.4980, December 2011): solo mining defined; a miner with hashrate h mining for time t finds ht / (2^32 x difficulty) blocks on average, in a pool or alone; the process is 'completely random and memoryless'", url: "https://arxiv.org/abs/1112.4980" }
  - { label: "Satoshi Nakamoto - Bitcoin: A Peer-to-Peer Electronic Cash System (2008): nodes 'can leave and rejoin the network at will'; section 5, nodes accept a block 'only if all transactions in it are valid and not already spent'; section 7 supposes blocks 'generated every 10 minutes'", url: "https://www.learnbitcoin.com/bitcoin.pdf" }
  - { label: "ChainQuery - getmininginfo, run against the Bitcoin Core node powering ChainQuery (read December 21, 2026, 23:57 UTC: block 981,112, difficulty 134676186573113.9, networkhashps 7.958 x 10^20, about 796 EH/s)", url: "https://chainquery.com/rpc/getmininginfo" }
  - { label: "Bitcoin Core - src/rpc/mining.cpp: the getnetworkhashps help text, 'Returns the estimated network hashes per second based on the last n blocks' (120 blocks by default); getmininginfo reports the same figure as networkhashps", url: "https://github.com/bitcoin/bitcoin/blob/master/src/rpc/mining.cpp" }
  - { label: "mempool.space API - reward stats for the last 144 blocks (read December 21, 2026, 23:57 UTC: blocks 980,969 to 981,112, total reward 45,301,882,721 satoshis, of which fees 301,882,721: about 3.146 BTC a block)", url: "https://mempool.space/api/v1/mining/reward-stats/144" }
  - { label: "mempool.space API - current bitcoin price (read December 21, 2026, 23:57 UTC: 45,003 US dollars, stamped 23:55 UTC)", url: "https://mempool.space/api/v1/prices" }
  - { label: "U.S. Energy Information Administration - Electric Power Monthly, Table 5.3, Average Price of Electricity to Ultimate Customers (edition with data for September 2026): residential customers paid 17.23 cents per kilowatthour on average in 2025, a final figure", url: "https://www.eia.gov/electricity/monthly/epm_table_grapher.php?t=epmt_5_03" }
  - { label: "U.S. Department of Energy - Energy Saver: Tips on Saving Money and Energy in Your Home (2022): heat pumps are 'the most efficient form of electric heating, providing up to three times more heat than the energy they use', and cut electricity use for heating by about half against electric furnaces or baseboard heaters", url: "https://www.energy.gov/sites/default/files/2022-08/energy-saver-guide-2022.pdf" }
  - { label: "mempool.space API - blocks found by each pool over the last year (live; read December 21, 2026, 23:59 UTC: 52,204 blocks, of which the four entries with 'solo' in their names found 12, 7, 1 and 1)", url: "https://mempool.space/api/v1/mining/pools/1y" }
  - { label: "LearnBitcoin - Mining (rabbit hole), section 8: most miners do not solo-mine and join a pool that smooths out variance; several individuals have found blocks solo-mining", url: "https://www.learnbitcoin.com/rabbit-hole/mining" }
  - { label: "LearnBitcoin - Energy (rabbit hole), Heat is not waste if someone is cold: 'An ASIC converts nearly every watt it draws into heat'; mining heat in Finnish district heating", url: "https://www.learnbitcoin.com/rabbit-hole/energy" }
relatedTerms:
  - asic-application-specific-integrated-circuit
  - cpu-mining
  - energy-fud
  - geographic-mining-distribution
  - hidden-miner-tax
  - merged-mining
  - mining
  - mining-pool
  - mining-centralization
  - mining-colocation
  - mining-rig
  - mining-software
  - revenue-ths
  - pooled-mining
  - hash-rate
  - difficulty
  - miner
  - stranded-energy
  - poisson-process
liveWidget: ~
---

Retail mining is mining bitcoin at small scale, usually at home with one machine or a few. The mining trade press uses the label to tell individuals apart from mining companies; the plain name is home mining. Anyone is free to do it. Whether it pays comes down to the price of electricity, and mining companies pay far less for theirs than the average US household does.

## From home computers to data centres

Mining began at home: the Cambridge Centre for Alternative Finance's 2025 mining report says early adopters could "mine blocks using standard personal computers". Purpose-built chips called [ASICs](/glossary/asic-application-specific-integrated-circuit) ended that, and the report judges that the industry built around them "very likely led to dwindling numbers of at-home miners".

Home mining did not disappear. It's been economically marginal since around 2014 when industrial mining took over, but the category has been quietly revived in 2024-2026 by some specific tailwinds. Bitcoin's rules never shut it out: nodes check whether a block is valid without asking who found it.

## Does home mining pay?

A miner's expected income follows its [hash rate](/glossary/hash-rate) and its main cost follows the watts it draws, so the sum can be done for any machine. Take one that runs 200 TH/s at 15 joules per terahash, the efficiency Cambridge gives for a newer model. It draws 3,000 watts around the clock, which is 72 kWh a day.

On December 21, 2026, [`getmininginfo`](https://chainquery.com/rpc/getmininginfo) on the Bitcoin Core node powering ChainQuery gave a [difficulty](/glossary/difficulty) of about 134.7 trillion, and the last 144 blocks had paid about 3.15 BTC each. At those figures 200 TH/s earned about 9,400 [sats](/glossary/satoshi-unit) a day on average, before any pool fee. That was $4.23 at a price of $45,003.

- At 17.23 cents per kWh, the average US household price in 2025, the day's electricity cost $12.41.
- At 4.5 cents, the median rate mining firms reported to Cambridge, it cost $3.24.

The two sides balance at about 5.9 cents per kWh. That is one day's sum and no forecast. [Revenue per TH/s](/glossary/revenue-ths) explains what moves the income, and the machine has to be bought first.

## Why some people do it anyway

What makes retail mining viable in 2026 for some operators:

- **Heat reuse.** A mining machine turns nearly all its electricity into heat. Where a home would otherwise run an electric furnace or baseboard heaters, that heat does their job. Against a heat pump the case is weaker: the US Department of Energy says heat pumps provide "up to three times more heat than the energy they use".
- **Off-grid energy.** [Stranded](/glossary/stranded-energy) renewables (rural solar, wind, micro-hydro) can power miners without grid connection. The BTC produced is essentially a payment for using energy that would otherwise be curtailed.

## Solo mining and the odds

Home mining and solo mining are different things. Solo mining means mining without a [pool](/glossary/pooled-mining): in the words of the Bitcoin.org developer guide, the miner "attempts to generate new blocks on his own" and keeps the whole reward. It typically runs its own node and asks it for block data with [`getblocktemplate`](https://chainquery.com/rpc/getblocktemplate). Most miners join a pool instead, for small and steady payments.

A solo miner's chance of finding any one block is its share of the network's hash rate. On December 21, 2026, `getmininginfo` estimated the network at about 796 EH/s, or 796 million TH/s. A miner with 200 TH/s had 200 chances in 796 million, about 1 in 4 million per block. At 144 blocks a day that is one block in about 76 years on average, and with 1 TH/s about 15,000 years.

That network figure is an estimate from the pace of recent blocks; worked from the difficulty, as the pooled mining entry does, the waits are about a fifth longer. Meni Rosenfeld's 2011 paper on pool payouts calls the process "completely random and memoryless": after ten years without a block, a miner is no nearer to one than on the first day.

Solo miners do find blocks. In the year to December 21, 2026, entries with "solo" in their names found 21 of the 52,204 blocks in [mempool.space's count](https://mempool.space/graphs/mining/pools), which does not say how big those miners were.

## What to watch out for

The heat comes in summer too, and air-cooled machines are noisy. Cambridge notes that people living near mining sites often cite "noise pollution as a key grievance".

## Questions people ask

### Can you mine Bitcoin at home?

Yes. The network asks no one's permission: a mining machine, electricity and an internet connection are enough, and the miner either joins a pool or runs its own node. Whether it pays is a separate question, and it turns on the price of electricity.

### Is home mining profitable?

It depends mostly on the electricity price. On December 21, 2026, a machine at 15 joules per terahash covered its electricity only below about 5.9 cents per kWh, and US households paid 17.23 cents on average in 2025. That is one day's arithmetic, with the cost of the machine left out, and it says nothing about a later day.

### What is solo mining?

Solo mining is mining without a pool. The miner works on its own blocks and keeps the whole [block reward](/glossary/block-reward) when it finds one, so its income comes in rare, large payments or not at all.

### What are the odds of a solo miner finding a block?

For each block, the odds are the miner's share of the network's hash rate. On December 21, 2026, a miner with 200 TH/s had about 1 chance in 4 million per block, or one block in about 76 years on average. The odds move whenever the network's hash rate does.

[Mining](/rabbit-hole/mining) explains the puzzle every miner works on, and the [Energy](/rabbit-hole/energy) rabbit hole follows mining heat into homes and district heating.

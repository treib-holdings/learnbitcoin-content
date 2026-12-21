---
title: "Block Subsidy"
searchTitle: "Block Subsidy: The New Bitcoin Created in Each Block"
searchDescription: "The block subsidy is the new bitcoin a miner may create in each block. How the halving schedule sets it, how it differs from the block reward, and when it ends."
slug: block-subsidy
draft: false
updated: "2026-12-21"
shortDefinition: "The new bitcoin a miner may create in each block. It began at 50 BTC, halves every 210,000 blocks, and is 3.125 BTC until block 1,050,000."
keyTakeaways:
  - "The only way new bitcoin is made: 50 BTC per block at the start, halved every 210,000 blocks"
  - "3.125 BTC per block from block 840,000 (April 2024) until block 1,050,000"
  - "Block reward = block subsidy + the fees of the transactions in the block"
  - "Every node works the amount out from the block's height and rejects a block that pays its miner more"
  - "Falls to 1 satoshi per block, then to zero at block 6,930,000, around the year 2140"
sources:
  - { label: "mempool.space - block fees vs subsidy chart (has a percentage view of the fee share)", url: "https://mempool.space/graphs/mining/block-fees-subsidy" }
  - { label: "mempool.space API - reward stats for the last 52,560 blocks (fees about 0.6% of revenue as of block 970,650, Oct 2026)", url: "https://mempool.space/api/v1/mining/reward-stats/52560" }
  - { label: "Bitcoin Core - src/validation.cpp: GetBlockSubsidy counts the halvings as the height divided by nSubsidyHalvingInterval, starts from 50 * COIN and shifts it right once per halving ('Subsidy is cut in half every 210,000 blocks which will occur approximately every 4 years'), returning zero from 64 halvings on; ConnectBlock adds the fees to it as blockReward and rejects a block whose coinbase pays more, with the error bad-cb-amount, 'coinbase pays too much'", url: "https://github.com/bitcoin/bitcoin/blob/master/src/validation.cpp" }
  - { label: "Bitcoin Core - src/kernel/chainparams.cpp: mainnet's nSubsidyHalvingInterval is 210000", url: "https://github.com/bitcoin/bitcoin/blob/master/src/kernel/chainparams.cpp" }
  - { label: "Bitcoin Core - src/consensus/amount.h: COIN, the amount of satoshis in one BTC, is 100,000,000, so 50 BTC is 5,000,000,000 satoshis; MAX_MONEY is a sanity check and not the total money supply", url: "https://github.com/bitcoin/bitcoin/blob/master/src/consensus/amount.h" }
  - { label: "Bitcoin Core - src/consensus/consensus.h: COINBASE_MATURITY is 100, 'Coinbase transaction outputs can only be spent after this number of new blocks (network rule)'", url: "https://github.com/bitcoin/bitcoin/blob/master/src/consensus/consensus.h" }
  - { label: "Bitcoin 0.1.5 source - main.cpp ('Copyright (c) 2009 Satoshi Nakamoto'), GetBlockValue: 'int64 nSubsidy = 50 * COIN;' with the comment 'Subsidy is cut in half every 4 years', halved by the height divided by 210000, with the fees added on return", url: "https://github.com/bitcoin/bitcoin/blob/v0.1.5/main.cpp" }
  - { label: "Satoshi Nakamoto - Bitcoin v0.1 released (Cryptography Mailing List, January 8, 2009): total circulation will be 21,000,000 coins, 'distributed to network nodes when they make blocks, with the amount cut in half every 4 years'; when that runs out, the system can support transaction fees if needed", url: "https://www.metzdowd.com/pipermail/cryptography/2009-January/014994.html" }
  - { label: "Satoshi Nakamoto - Bitcoin: A Peer-to-Peer Electronic Cash System (2008), section 6, Incentive: the first transaction in a block starts a new coin owned by the creator of the block, which adds an incentive to support the network and a way to distribute coins with no central authority to issue them; once a predetermined number of coins have entered circulation, the incentive can transition entirely to transaction fees", url: "https://www.learnbitcoin.com/bitcoin.pdf" }
  - { label: "BIP 42 - A finite monetary supply for Bitcoin (assigned 2014-04-01): the original shift repeats its cycle every 64 halvings on all platforms supported at the time; proposes permanently setting the subsidy to zero", url: "https://github.com/bitcoin/bips/blob/master/bip-0042.mediawiki" }
  - { label: "bitcoin.org Developer Glossary - Block reward: 'Equal to the sum of the block subsidy (newly available satoshis) plus the transactions fees paid by transactions included in the block'", url: "https://developer.bitcoin.org/glossary.html" }
  - { label: "ChainQuery - Bitcoin halvings report: the block and UTC time of each completed halving (210,000 on 2012-11-28, 420,000 on 2016-07-09, 630,000 on 2020-05-11, 840,000 on 2024-04-20) and a live count of the blocks left to block 1,050,000 (read December 21, 2026: 68,926 blocks remaining)", url: "https://chainquery.com/reports/halvings" }
  - { label: "ChainQuery - getblockcount, run against the Bitcoin Core node powering ChainQuery (read December 21, 2026: 981074)", url: "https://chainquery.com/rpc/getblockcount" }
  - { label: "LearnBitcoin - The Supply Schedule (rabbit hole): the ceiling of 20,999,999.9769 BTC; block 6,929,999 is the last one with a subsidy; 93.75% issued by the fourth halving; the miner of block 501,726 claimed none of its 12.5 BTC subsidy", url: "https://www.learnbitcoin.com/rabbit-hole/supply" }
  - { label: "LearnBitcoin - Halvings (rabbit hole): the schedule with the date of each halving; the subsidy reaches exactly 1 satoshi at halving 32 and zero at halving 33; a halving cuts the subsidy and leaves fees unaffected", url: "https://www.learnbitcoin.com/rabbit-hole/halvings" }
  - { label: "LearnBitcoin - Who Pays the Miners? (rabbit hole): new coins go to miners and dilute everyone who already holds bitcoin; the fees in every block since 2009, counted", url: "https://www.learnbitcoin.com/rabbit-hole/who-pays-the-miners" }
  - { label: "LearnBitcoin - Mining (rabbit hole), section 9, The Long-Term Picture: whether fee revenue grows to take the subsidy's place is the central long-term question, and it is still open", url: "https://www.learnbitcoin.com/rabbit-hole/mining" }
relatedTerms:
  - asymptote
  - bip-42
  - block
  - block-reward
  - block-size
  - coinbase-transaction
  - genesis-block
  - hal-finneys-running-bitcoin
  - halving-halvening
  - mining-subsidy
  - reward-era
  - transaction-fee
  - satoshi-unit
  - disinflation
sameAs:
  - "https://en.bitcoin.it/wiki/Controlled_supply"
liveWidget: ~
---

The block subsidy is the new bitcoin that the miner of a block is allowed to create and pay to itself. It is the only way bitcoin comes into existence: every coin in circulation was first paid out as a block subsidy. The amount began at 50 BTC per block and is cut in half every 210,000 blocks, about every four years.

As of October 2026 the subsidy is **3.125 BTC per block**, set after the April 2024 halving. It will halve again to 1.5625 BTC at block 1,050,000, expected in the spring of 2028, and continues halving every 210,000 blocks until the subsidy rounds to zero around the year 2140.

## The schedule and the code behind it

The whole schedule is a few lines of Bitcoin Core, in a function named `GetBlockSubsidy`. It divides a block's height by 210,000 to count the halvings so far, starts from 50 BTC, and halves that amount once for each. A comment in the function reads: "Subsidy is cut in half every 210,000 blocks which will occur approximately every 4 years."

| Blocks | Subsidy per block | In force from |
|---|---|---|
| 0 to 209,999 | 50 BTC | January 3, 2009 |
| 210,000 to 419,999 | 25 BTC | November 28, 2012 |
| 420,000 to 629,999 | 12.5 BTC | July 9, 2016 |
| 630,000 to 839,999 | 6.25 BTC | May 11, 2020 |
| 840,000 to 1,049,999 | 3.125 BTC | April 20, 2024 |
| 1,050,000 to 1,259,999 | 1.5625 BTC | expected in the spring of 2028 |

Each stretch is a [reward era](/glossary/reward-era), and each step down is a [halving](/glossary/halving-halvening).

Announcing the first release on January 8, 2009, Satoshi Nakamoto wrote that coins would be "distributed to network nodes when they make blocks, with the amount cut in half every 4 years." The word comes from the code: Satoshi's version 0.1.5 holds the amount in a variable named `nSubsidy`.

## How it is paid and enforced

The subsidy is paid through the [coinbase transaction](/glossary/coinbase-transaction), a special transaction at the start of each block that spends no earlier coin (its one input points at nothing) and pays the miner whatever the rules allow. If a miner tries to pay themselves more than the subsidy plus the fees collected, every other node on the network rejects the block. Bitcoin Core's name for that error is `bad-cb-amount`, "coinbase pays too much". The 21 million cap is enforced this way, one block at a time, by every full node on Earth.

The rule is a ceiling: a miner may claim less, and unclaimed coins are never created. The miner of block 501,726, in December 2017, claimed none of its 12.5 BTC subsidy.

New coins also have to wait: a coinbase transaction's outputs can be spent only after 100 more blocks.

## Subsidy and block reward

Together with [transaction fees](/glossary/transaction-fee), the subsidy makes up the [block reward](/glossary/block-reward), the total a miner gets for finding a block. In the year to October 2026, fees were about 0.6% of the total (about 6.5% in 2024). When the subsidy reaches zero around 2140, fees will be all of it.

The two terms are often swapped. Even the comment inside `GetBlockSubsidy` reads "Force block reward to zero". The difference matters at a halving, which cuts the subsidy and leaves the fees alone.

## Where it ends

The subsidy is counted in whole satoshis, and each halving rounds down. 50 BTC is 5 billion satoshis. After 32 halvings a single [satoshi](/glossary/satoshi-unit) per block is left, paid from block 6,720,000 to block 6,929,999, and the next halving rounds it down to zero. Adding up every block on the schedule gives 20,999,999.9769 BTC, a little under 21 million. By the fourth halving, in April 2024, 93.75% of that total had been issued.

[BIP 42](/glossary/bip-42) keeps the zero permanent: the function returns zero outright once 64 halvings have passed.

## Why it matters

The [whitepaper](/bitcoin.pdf) gives the subsidy two jobs: it "adds an incentive for nodes to support the network, and provides a way to initially distribute coins into circulation, since there is no central authority to issue them." It is not free: new coins go to miners and dilute everyone who already holds bitcoin.

The whitepaper expected fees to take over one day: "Once a predetermined number of coins have entered circulation, the incentive can transition entirely to transaction fees and be completely inflation free." Whether fees will grow enough is still an open question, which [Who Pays the Miners?](/rabbit-hole/who-pays-the-miners) takes up by counting the fees in every block since 2009.

## Questions people ask

### What is the block subsidy?

It is the new bitcoin created in each block and paid to the miner who found it. Every node calculates the amount from the block's height alone, and a block that pays its miner more than the subsidy plus fees is rejected.

### What is the difference between the block subsidy and the block reward?

The block reward is the miner's whole payment: the subsidy plus the fees of the transactions in the block. The subsidy is new money on a fixed schedule, while the fees are existing coins paid by users and vary from block to block. In everyday talk "block reward" often means just the subsidy.

### How much is the block subsidy now?

3.125 BTC per block, from block 840,000 (April 20, 2024) until block 1,050,000. On December 21, 2026, the Bitcoin Core node powering ChainQuery was at block 981,074 ([`getblockcount`](https://chainquery.com/rpc/getblockcount)), which left 68,926 blocks to go. ChainQuery's [halvings report](https://chainquery.com/reports/halvings) keeps the countdown.

### When does the block subsidy end?

At block 6,930,000, expected around the year 2140. The last era pays one satoshi per block, and the halving after it rounds that down to zero. From then on miners are paid in fees alone and no new bitcoin is created.

See the [Mining rabbit hole](/rabbit-hole/mining) for the long version, or the [Halvings rabbit hole](/rabbit-hole/halvings) for when each subsidy cut happens. [The Supply Schedule](/rabbit-hole/supply) works through the arithmetic of the 21 million cap.

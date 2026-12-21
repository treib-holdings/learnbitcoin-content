---
title: "Block Time"
searchTitle: "Bitcoin Block Time: Why 10 Minutes, and Why It Varies"
searchDescription: "Bitcoin aims for one block every ten minutes, yet a single block can take seconds or more than an hour. Why ten minutes was chosen and why the gaps vary."
slug: block-time
updated: "2026-12-21"
draft: false
shortDefinition: "The gap between one Bitcoin block and the next. The network aims for ten minutes on average; a single block can take seconds or more than an hour."
keyTakeaways:
  - "The target is one block every ten minutes on average, and the code has said so since 2009"
  - "Single gaps are random: about 63% are under ten minutes and about 1 in 400 runs past an hour"
  - "A block is never 'due': a long wait does not bring the next one any sooner"
  - "Difficulty resets every 2,016 blocks to pull the average back toward ten minutes"
sources:
  - { label: "Bitcoin Core source - chainparams.cpp: mainnet nPowTargetSpacing of 10 * 60 seconds and a two-week nPowTargetTimespan (2,016 blocks)", url: "https://github.com/bitcoin/bitcoin/blob/master/src/kernel/chainparams.cpp" }
  - { label: "Satoshi Nakamoto - Bitcoin whitepaper: difficulty targets an average number of blocks per hour; blocks generated every 10 minutes (2008)", url: "https://www.learnbitcoin.com/bitcoin.pdf" }
  - { label: "Bitcoin Wiki - Difficulty: adjusted every 2016 blocks toward one block each 10 minutes", url: "https://en.bitcoin.it/wiki/Difficulty" }
  - { label: "Decker and Wattenhofer - Information Propagation in the Bitcoin Network: proof-of-work is a Poisson process with exponential block intervals; propagation delay causes forks; the median time until a node receives a block is 6.5 seconds and the mean 12.6 seconds; 169 forks in 10,000 blocks, a rate of 1.69% (2013)", url: "https://tik-db.ee.ethz.ch/file/49318d3f56c1d525aabf7fda78b23fc0/P2P2013_041.pdf" }
  - { label: "Gervais et al. - On the Security and Performance of Proof of Work Blockchains: block interval trades performance against security (2016)", url: "https://eprint.iacr.org/2016/555" }
  - { label: "Bitcoin Wiki - Confirmation: the often-cited default of 6 blocks; mining has no memory, at every second a block has the same chance of being found; about 63% of blocks are found within 10 minutes, 95% within 30 and 99.7% within 60", url: "https://en.bitcoin.it/wiki/Confirmation" }
  - { label: "Litecoin Core source - chainparams.cpp: mainnet nPowTargetSpacing of 2.5 * 60 seconds", url: "https://github.com/litecoin-project/litecoin/blob/master/src/chainparams.cpp" }
  - { label: "ethereum.org - The Merge: since September 15, 2022, proof-of-stake slots occur every 12 seconds", url: "https://ethereum.org/roadmap/merge/" }
  - { label: "Ethereum consensus specs - mainnet config: SLOT_DURATION_MS 12000, no later fork scheduled (October 2026)", url: "https://github.com/ethereum/consensus-specs/blob/master/configs/mainnet.yaml" }
  - { label: "Satoshi Nakamoto - Bitcoin P2P e-cash paper (Cryptography Mailing List, archive date November 10, 2008): 'The target time between blocks will probably be 10 minutes'", url: "https://www.metzdowd.com/pipermail/cryptography/2008-November/014843.html" }
  - { label: "Satoshi Nakamoto - Bitcoin P2P e-cash paper (Cryptography Mailing List, archive date November 14, 2008): if broadcasts turn out slower than expected the target time between blocks may have to be increased; 'We want blocks to usually propagate in much less time than it takes to generate them, otherwise nodes would spend too much time working on obsolete blocks'", url: "https://www.metzdowd.com/pipermail/cryptography/2008-November/014853.html" }
  - { label: "Bitcoin v0.1.5 source (the tagged commit in the Bitcoin Core repository is dated September 16, 2009) - main.cpp: nTargetSpacing = 10 * 60 and a two-week nTargetTimespan", url: "https://github.com/bitcoin/bitcoin/blob/v0.1.5/main.cpp" }
  - { label: "mempool.space API - every difficulty change since 2009, with the time and height of each: block 0 at 1231006505 (January 3, 2009), difficulty 1; the first change at block 32,256 at 1262153464 (December 30, 2009); block 687,456 at 1623614836 and block 689,472 at 1625294046 (July 3, 2021); the averages of about 16 minutes and almost 14 minutes are this entry's arithmetic", url: "https://mempool.space/api/v1/mining/hashrate/all" }
  - { label: "Bitcoin Core source - src/rpc/blockchain.cpp: the getdifficulty help text, 'Returns the proof-of-work difficulty as a multiple of the minimum difficulty', so a difficulty of 1 is the lowest the network allows", url: "https://github.com/bitcoin/bitcoin/blob/master/src/rpc/blockchain.cpp" }
  - { label: "ChainQuery - getblockchaininfo, run against the Bitcoin Core node powering ChainQuery (read December 21, 2026: block 981,074, time 1797864012; with the genesis block's time that is 566,857,507 seconds, about 578 a block)", url: "https://chainquery.com/rpc/getblockchaininfo" }
  - { label: "Bitcoin Core source - src/validation.cpp, ContextualCheckBlockHeader: a block is rejected as time-too-old ('block's timestamp is too early') when its time is not past the median time of the blocks before it, and as time-too-new when it is too far in the future", url: "https://github.com/bitcoin/bitcoin/blob/master/src/validation.cpp" }
  - { label: "Bitcoin Core source - src/chain.h: MAX_FUTURE_BLOCK_TIME of 2 * 60 * 60 seconds, and a median time span of 11 blocks (nMedianTimeSpan)", url: "https://github.com/bitcoin/bitcoin/blob/master/src/chain.h" }
  - { label: "LearnBitcoin - The Time Warp (rabbit hole): of 974,264 block headers read on November 2, 2026, about one in sixty carries a time earlier than the block before it; the retarget in effect aims for 600.3 seconds a block", url: "https://www.learnbitcoin.com/rabbit-hole/time-warp" }
relatedTerms:
  - bip-152-compact-blocks
  - block
  - block-header
  - block-height
  - block-propagation
  - block-timestamp-rules
  - blockchain
  - difficulty-retargeting
  - mtp-median-time-past
  - difficulty
  - poisson-process
  - stale-block
  - hash-rate
  - transaction-finality
sameAs:
  - "https://en.bitcoin.it/wiki/Block_timestamp"
  - "https://en.bitcoin.it/wiki/Confirmation"
liveWidget: ~
---

Block time is the gap between one Bitcoin block and the next. Bitcoin's target block time is 10 minutes, the *average* interval that [difficulty](/glossary/difficulty) tries to maintain by adjusting how hard the mining puzzle is. It's not the time you should expect to wait for any individual block, which can arrive seconds after the last one or more than an hour later.

## Ten minutes is an average

Mining is a [Poisson process](/glossary/poisson-process). Each second, every miner in the world is independently trying random nonces. There's no "due" block. The gaps between blocks follow an exponential distribution, which is lopsided: short gaps are common, and long ones are rare but keep turning up. At a ten-minute average:

- half of all gaps are shorter than 7 minutes
- about 63% are shorter than 10 minutes, and 95% shorter than 30
- about 130 blocks a year, two or three a week, take over an hour (the chance of an hour-long wait is e^-6, about 0.25%)

Mining has no memory. If the last block came 40 minutes ago, the expected wait for the next one is still ten minutes.

## Why ten minutes

Satoshi Nakamoto named the figure before the software was released. On the Cryptography Mailing List in November 2008, answering questions about the whitepaper, Satoshi wrote: "The target time between blocks will probably be 10 minutes." A reply to Hal Finney a few days later gave the reasoning: "We want blocks to usually propagate in much less time than it takes to generate them, otherwise nodes would spend too much time working on obsolete blocks."

A new block takes time to cross the network, and until it arrives other miners are still working on the old tip. If one of them finds a block in that time, the chain forks for a moment, and one of the two becomes a [stale block](/glossary/stale-block) whose work is wasted. A 2013 study by Christian Decker and Roger Wattenhofer measured the delay: half the nodes had a new block within 6.5 seconds, and the average was 12.6 seconds. They counted 169 forks in 10,000 blocks. Seconds of delay are small next to 600 seconds, and they would weigh far more against a short interval.

The choice of 10 minutes (rather than, say, 2.5 minutes like Litecoin, or 12 seconds like Ethereum as of October 2026) was a deliberate tradeoff. A longer interval loses less work to forks and puts more [proof-of-work](/glossary/proof-work-pow) behind each block. A shorter one brings the first confirmation sooner. Six confirmations (the conventional "settled" threshold for large amounts) is about an hour.

## How close the chain keeps to ten minutes

Version 0.1.5 of the software, from 2009, sets the target spacing to `10 * 60` seconds, and today's chain parameters hold the same value. The measured average is another matter, because the [difficulty](/glossary/difficulty) adjustment only corrects for the 2,016 blocks just past.

In 2009 blocks came slowly. Difficulty was already at its minimum and too few machines were mining to keep pace, so from the genesis block to block 32,256, on December 30, 2009, the average was about 16 minutes. In the 2,016 blocks before the adjustment of July 3, 2021, it was almost 14 minutes.

Over the whole chain the average is a little under ten minutes. Up to block 981,074, on December 21, 2026, real blocks have averaged about 578 seconds since 2009 because hash rate keeps growing. [The Time Warp](/rabbit-hole/time-warp) explains why the retarget's own target sits a fraction of a second above ten minutes.

## What to watch out for

"About an hour" for six confirmations is an average too. Now and then the wait runs much longer, and that is not a fault in the network.

The times shown on a block explorer are timestamps that miners wrote into their blocks, and the rules leave them slack. A timestamp has to be later than the median of the previous eleven blocks and no more than two hours ahead of the checking node's clock. About one block in sixty carries a time earlier than the block before it, so a gap worked out from two timestamps is approximate. [Block timestamp rules](/glossary/block-timestamp-rules) has the details.

## Questions people ask

### How long does a Bitcoin block take?

Ten minutes on average. Any single block is a matter of chance: half arrive within 7 minutes of the one before, about 63% within 10 minutes, and about 1 in 400 takes more than an hour. Across the whole chain up to December 21, 2026, the average works out to about 9 minutes 38 seconds.

### Why is Bitcoin's block time ten minutes?

So that a new block reaches the whole network well before the next one is found. Satoshi put the aim this way in November 2008: "We want blocks to usually propagate in much less time than it takes to generate them". Blocks found too close together waste miners' work on forks. Ten minutes has been the target ever since.

### Why do some Bitcoin blocks take an hour?

Chance. Every hash a miner tries has the same tiny odds of producing a block, so blocks arrive at random moments and no schedule holds them to ten minutes. At that average, about 0.25% of gaps last longer than an hour, which comes to about 130 blocks a year. Nothing is broken when it happens.

### Has Bitcoin's block time ever changed?

The ten-minute target has not: the same `10 * 60` seconds stands in the 2009 code and in today's. The measured average does move, since the difficulty is reset only every 2,016 blocks. Blocks averaged about 16 minutes through 2009 and almost 14 minutes over the 2,016 blocks before the adjustment of July 3, 2021. The [difficulty](/glossary/difficulty) entry explains the reset.

See the [Mining rabbit hole section 4](/rabbit-hole/mining) for the long version, and [The Time Warp](/rabbit-hole/time-warp) for what a miner could do by bending the timestamps.

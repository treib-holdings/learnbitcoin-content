---
title: "Difficulty"
searchTitle: "Bitcoin Difficulty: What It Is and How It Adjusts"
searchDescription: "What Bitcoin's mining difficulty measures, how often it adjusts and why, whether it has ever gone down, and where to read today's figure."
slug: difficulty
draft: false
updated: "2026-12-20"
shortDefinition: "How hard it is to mine a Bitcoin block, as a multiple of the easiest setting. Reset every 2,016 blocks (about two weeks) to keep blocks ten minutes apart."
keyTakeaways:
  - "A multiple of the minimum: difficulty 1 means about 4.3 billion hashes per block on average"
  - "Reset every 2,016 blocks (about two weeks) so that blocks keep averaging ten minutes"
  - "Falls as well as rises, and no single adjustment can move it by more than a factor of four"
  - "Not the same as hash rate: difficulty is an exact number fixed for 2,016 blocks, hash rate is an estimate"
sources:
  - { label: "mempool.space API - every difficulty change since 2009 (466 changes through October 3, 2026, about 1.3 x 10^14 in mid-2026; read December 20, 2026: 471 changes through December 12, 2026, 112 of them decreases; the first change at block 32,256 on December 30, 2009, a factor of 1.1829; the largest decrease at block 689,472 on July 3, 2021, a factor of 0.7206)", url: "https://mempool.space/api/v1/mining/hashrate/all" }
  - { label: "Bitcoin Core - src/rpc/blockchain.cpp: the getdifficulty help text, 'Returns the proof-of-work difficulty as a multiple of the minimum difficulty', and GetDifficulty, which works the figure out from the compact target in a block's nBits field", url: "https://github.com/bitcoin/bitcoin/blob/master/src/rpc/blockchain.cpp" }
  - { label: "Bitcoin Core - src/pow.cpp: CheckProofOfWorkImpl rejects a block whose hash is above the target; GetNextWorkRequired recalculates only when the next height is a multiple of DifficultyAdjustmentInterval(); CalculateNextWorkRequired limits the measured time to between a quarter and four times nPowTargetTimespan, scales the target and caps it at powLimit", url: "https://github.com/bitcoin/bitcoin/blob/master/src/pow.cpp" }
  - { label: "Bitcoin Core - src/kernel/chainparams.cpp: mainnet nPowTargetSpacing of 10 * 60 seconds and nPowTargetTimespan of 14 * 24 * 60 * 60 seconds (two weeks, so 2,016 blocks); the genesis block is created with nBits 0x1d00ffff, which is difficulty 1", url: "https://github.com/bitcoin/bitcoin/blob/master/src/kernel/chainparams.cpp" }
  - { label: "Bitcoin Core - src/primitives/block.h: the block header's fields, among them the 32-bit nBits that holds the target in compact form", url: "https://github.com/bitcoin/bitcoin/blob/master/src/primitives/block.h" }
  - { label: "Bitcoin Core - src/chain.cpp: GetBitsProof counts the work in a block as 2**256 / (bnTarget+1); for the difficulty-1 target that comes to about 4.3 billion hashes (the arithmetic is this entry's)", url: "https://github.com/bitcoin/bitcoin/blob/master/src/chain.cpp" }
  - { label: "Bitcoin Core - src/rpc/mining.cpp: the getnetworkhashps help text, 'Returns the estimated network hashes per second based on the last n blocks'", url: "https://github.com/bitcoin/bitcoin/blob/master/src/rpc/mining.cpp" }
  - { label: "Satoshi Nakamoto - Bitcoin: A Peer-to-Peer Electronic Cash System, section 4, Proof-of-Work: difficulty is set by a moving average that targets an average number of blocks per hour and increases if blocks are generated too fast; to change a past block an attacker must redo its proof-of-work and that of all blocks after it", url: "https://www.learnbitcoin.com/bitcoin.pdf" }
  - { label: "Satoshi Nakamoto - Bitcoin v0.1 released (Cryptography Mailing List, January 8, 2009): the proof-of-work difficulty was made 'ridiculously easy to start with' and would get a lot harder when competition drove the automatic adjustment up", url: "https://www.metzdowd.com/pipermail/cryptography/2009-January/014994.html" }
  - { label: "ChainQuery - getdifficulty, run against the Bitcoin Core node powering ChainQuery (read December 20, 2026: 134676186573113.9, at block 980,984)", url: "https://chainquery.com/rpc/getdifficulty" }
relatedTerms:
  - block-header
  - block-time
  - chain-death-spiral
  - coin-control
  - competitive-mining
  - consensus-parameter
  - difficulty-retargeting
  - double-spend
  - hash-rate
  - mining-subsidy
  - nonce
  - poisson-process
  - proof-work-pow
  - revenue-ths
  - time-warp-attack
sameAs:
  - "https://en.bitcoin.it/wiki/Difficulty"
liveWidget: toyBlockGrind
---

Difficulty is a number that says how hard it is to mine a Bitcoin block right now, measured against the easiest setting the network allows. Every block needs a [hash](/glossary/hash) at or below a **target**, and the higher the difficulty, the lower that target sits and the more guesses it takes to find one. The network resets the number every 2,016 blocks, about two weeks, so that blocks keep arriving about ten minutes apart.

## What the number measures

Bitcoin Core's help text calls difficulty "a multiple of the minimum difficulty". Difficulty 1 is that minimum, and it is the setting the [genesis block](/glossary/genesis-block) was mined at. At difficulty 1, about one hash in 4.3 billion is low enough to count, so finding a block takes about 4.3 billion tries on average. Difficulty 2 takes twice as many.

The target itself is a 256-bit number, stored in each [block header](/glossary/block-header) in a compact 32-bit field called `nBits`. Difficulty is the same information made readable: the difficulty-1 target divided by the current one. Every node works the figure out for itself from the chain it already holds, and rejects any block whose hash is above the target.

On December 20, 2026, the [`getdifficulty`](https://chainquery.com/rpc/getdifficulty) call on the Bitcoin Core node powering ChainQuery returned 134,676,186,573,113.9, about 134.7 trillion. At that setting a block takes about 5.8 x 10^23 hashes on average.

## How it adjusts

The [whitepaper](/glossary/whitepaper) gives the idea two sentences at the end of its section on proof-of-work: difficulty follows a moving average that aims at a set number of blocks per hour, and it goes up when blocks come too fast. Bitcoin Core's chain parameters pin the numbers down: a target spacing of ten minutes and a target timespan of two weeks, which works out to 2,016 blocks.

At the end of each 2,016-block window, every node measures how long the window took from the timestamps of its first and last blocks, then scales the target by that time divided by two weeks. A window that took one week doubles the difficulty, and one that took four weeks halves it. The measured time is held between half a week and eight weeks before the division, so a single adjustment can move difficulty by a factor of four at most, up or down. Between adjustments the number stays put.

The [difficulty adjustment](/glossary/difficulty-retargeting) entry goes through the rule line by line, off-by-one included.

## From 1 to more than 100 trillion

Satoshi started the network low on purpose. The announcement of the first release, on January 8, 2009, said the difficulty had been made "ridiculously easy" to begin with and would get a lot harder once competition pushed the automatic adjustment up. It sat at 1 for almost a year. The first change came at block 32,256 on December 30, 2009, a rise of about 18 percent.

For a rough sense of scale, the Bitcoin network changed its difficulty more than 460 times between the genesis block and October 2026. Genesis-block difficulty was 1. Difficulty in mid-2026 was around 130 trillion. That ratio - about 14 orders of magnitude - is the entire growth of the global Bitcoin mining industry, from one CPU on a desktop to a global industrial sector.

## Why it matters

Difficulty is the part of [proof-of-work](/glossary/proof-work-pow) that makes the system self-tuning. Whether 10 miners or 10,000 are competing, blocks still come out roughly every 10 minutes and BTC is issued on schedule. The rule reads nothing but block timestamps, so the price of hardware or electricity reaches it only through the [hash rate](/glossary/hash-rate) that miners decide to run.

Difficulty is also what makes the past expensive to change. In the whitepaper's argument, an attacker who wants to alter an old block must redo its proof-of-work and that of every block after it, then overtake the honest chain. The higher the difficulty, the more work that is.

## What to watch out for

Difficulty is often mistaken for hash rate. Difficulty is one exact number, fixed for 2,016 blocks. Hash rate is an estimate worked backwards from recent blocks, so a published figure can swing from day to day while difficulty has not moved.

A slow block is not a sign that difficulty rose. Individual gaps are random, and [block time](/glossary/block-time) shows how wide the spread is.

Because the window is counted in blocks, a sudden loss of hash rate is not corrected until the window ends, which is the worry behind the [chain death spiral](/glossary/chain-death-spiral). The adjustment also takes its timing from timestamps the miners write themselves, and [The Time Warp](/rabbit-hole/time-warp) covers what a miner with most of the hash rate could do with that.

## Questions people ask

### How often does Bitcoin's difficulty adjust?

Every 2,016 blocks, which is two weeks when blocks average ten minutes. The schedule is counted in blocks, so the gap on the calendar stretches when blocks run slow and shrinks when they run fast.

### Why does the difficulty change?

Because the amount of mining power pointed at Bitcoin changes. When miners add machines, blocks arrive faster than one every ten minutes, and without a correction new bitcoin would be issued ahead of schedule. The adjustment compares the last 2,016 blocks with two weeks and moves the difficulty up or down in the same proportion.

### Has Bitcoin's difficulty ever gone down?

Yes, many times. Of the 471 changes recorded through December 12, 2026, 112 were decreases. The largest was a cut of 27.9 percent at block 689,472 on July 3, 2021, and the [difficulty adjustment](/glossary/difficulty-retargeting) entry tells what happened that summer.

### What is the Bitcoin mining difficulty right now?

Run [`getdifficulty`](https://chainquery.com/rpc/getdifficulty) on ChainQuery, which asks a Bitcoin Core node and returns the current number. On December 20, 2026, it returned about 134.7 trillion. The figure holds until the next adjustment, and ChainQuery's [difficulty report](https://chainquery.com/reports/difficulty) counts down to it.

See the [Mining rabbit hole section 4](/rabbit-hole/mining) for the mechanism, and the [Node page](/node) for the current difficulty and epoch progress.

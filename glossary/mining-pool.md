---
title: "Mining Pool"
searchTitle: "What Is a Bitcoin Mining Pool? How Pooled Mining Pays"
searchDescription: "A mining pool is miners finding blocks together and splitting the reward by work done. How shares and payouts work, why miners join, and what the risks are."
slug: mining-pool
linkText:
  - "Mining Pool"
  - "Pooled Mining"
draft: false
updated: "2026-12-22"
shortDefinition: "A service through which miners combine their hash power and split each block reward by the work each contributed, for a smaller but steadier income."
keyTakeaways:
  - "Pooling leaves a miner's average income about the same and makes the payments regular"
  - "Miners prove their work with shares: hashes that meet an easier target than the network's"
  - "The pool collects each reward and pays its miners afterwards, less a fee, so miners have to trust the operator"
  - "The operator normally chooses the transactions in each block, which is why a few large pools are a concern"
sources:
  - { label: "Meni Rosenfeld - Analysis of Bitcoin Pooled Mining Reward Systems (arXiv 1112.4980, December 2011): solo mining as a random, memoryless process; a pool as a joint effort that leaves expected income unchanged and cuts its variance; shares; the operator's fee; the proportional, pay-per-share and pay-per-last-N-shares systems; pool-hopping", url: "https://arxiv.org/abs/1112.4980" }
  - { label: "slush on BitcoinTalk - Cooperative mining (thread started November 27, 2010; first post edited later, with the original text kept): 'Join poor CPU miners to one cluster and increase their chance to find a block!'; a proportional part of each block; 'You need to trust in central authority (me)'; the pool describes itself as the world's first, founded in 2010", url: "https://bitcointalk.org/index.php?topic=1976.0" }
  - { label: "satoshi on BitcoinTalk - Re: Cooperative mining (November 28, 2010): a pool can wait for the next block and 'divy it up proportionally', or 'pay a fixed amount for each near-hit immediately', where 'the operator takes the risk from randomness'", url: "https://bitcointalk.org/index.php?topic=1976.msg25119#msg25119" }
  - { label: "Stratum V2 specification - Abstract: in the current version of the protocol only the pool operators can determine a new block's transaction set; the redesigned protocol includes support for transaction selection by the miners themselves", url: "https://github.com/stratum-mining/sv2-spec/blob/main/00-Abstract.md" }
  - { label: "BIP 22 - getblocktemplate, Fundamentals (assigned 2012-02-28): instead of sending a simple block header for hashing, the entire block structure is sent, and left to the miner to customize and assemble", url: "https://github.com/bitcoin/bips/blob/master/bip-0022.mediawiki" }
  - { label: "Bitcoin Wiki - P2Pool: a decentralized pool in which miners who have submitted shares are paid in the generation transaction, which avoids the risk of hard to detect theft by pool operators", url: "https://en.bitcoin.it/wiki/P2Pool" }
  - { label: "The Guardian - Bitcoin currency could have been destroyed by '51%' attack (June 16, 2014): for a few hours on Friday, June 13, the pool GHash.io controlled 51% of the processing power; some members then pulled their computing power, its share dropped to 40%, and there was no evidence that it tried to abuse its position", url: "https://www.theguardian.com/technology/2014/jun/16/bitcoin-currency-destroyed-51-attack-ghash-io" }
  - { label: "Satoshi Nakamoto - Bitcoin: A Peer-to-Peer Electronic Cash System (2008), section 11, Calculations: an attacker with a faster chain cannot create value out of thin air or take money that never belonged to him, and 'can only try to change one of his own transactions to take back money he recently spent'", url: "https://www.learnbitcoin.com/bitcoin.pdf" }
  - { label: "mempool.space API - mining pool shares over the last year (live; read December 22, 2026, 20:12 UTC: Foundry USA 14,422 of 52,201 blocks, 27.6%; with AntPool, F2Pool and ViaBTC, the four largest found 35,970 blocks, 68.9%)", url: "https://mempool.space/api/v1/mining/pools/1y" }
  - { label: "ChainQuery - getdifficulty, run against the Bitcoin Core node powering ChainQuery (read December 21, 2026: 134676186573113.9, at block 981,074)", url: "https://chainquery.com/rpc/getdifficulty" }
  - { label: "LearnBitcoin - Mining (rabbit hole), section 8, Mining Pools, ASICs, and Centralization Risks: the hash rate in a pool comes from individual miners, who can switch pools at will", url: "https://www.learnbitcoin.com/rabbit-hole/mining" }
  - { label: "LearnBitcoin - The 2013 Chain Fork (rabbit hole): the operator of the largest pool settled which chain survived by moving his pool back to the old software", url: "https://www.learnbitcoin.com/rabbit-hole/2013-chain-fork" }
relatedTerms:
  - hashlet
  - mining-subsidy
  - revenue-ths
  - p2pool
  - pool-hopping
  - mining-centralization
  - miner
  - hash-rate
  - difficulty
  - block-reward
  - bip-22-getblocktemplate
  - coinbase-transaction
  - merged-mining
  - mining
  - mining-algorithm
  - mining-colocation
  - mining-rig
  - mining-software
  - retail-mining
sameAs:
  - "https://en.wikipedia.org/wiki/Mining_pool"
  - "https://www.wikidata.org/wiki/Q18207063"
  - "https://en.bitcoin.it/wiki/Mining_pool"
liveWidget: ~
---

A mining pool is many [miners](/glossary/miner) pointing their machines at one shared effort and splitting each [block reward](/glossary/block-reward) it earns according to the work each one put in. Mining this way is called pooled mining. Over time a miner in a pool earns about what it would earn alone, less the pool's fee, but in small regular payments instead of a rare large one. It's how nearly all Bitcoin mining happens in 2026.

## Why miners join pools

At the [difficulty](/glossary/difficulty) of December 21, 2026 (about 134.7 trillion, read from the Bitcoin Core node powering ChainQuery with [`getdifficulty`](https://chainquery.com/rpc/getdifficulty)), a block takes about 5.8 x 10^23 hashes to find on average. A miner with 1 PH/s would find one about every 18 years.

There is about a 37% chance that this miner finds nothing in those 18 years, and a dry spell brings the next block no closer: Meni Rosenfeld's 2011 analysis of pool payouts calls the process "completely random and memoryless". A pool leaves the average where it was and makes the payments regular.

## Shares: how a pool measures work

A pool cannot see how hard a machine is working, so it asks for proof. It gives each miner a target much easier than the network's, and a hash that meets it is called a share. Shares are worth nothing to the Bitcoin network, but they work as a meter: in Rosenfeld's words, it is "impossible to find shares without doing the work required to find blocks". Now and then a share also meets the network's real target, and that share is a block. Which miner finds it is luck, so the reward is divided by shares.

## How mining pools pay miners

The idea reached the BitcoinTalk forum on November 27, 2010, in a post by a user called slush: "Join poor CPU miners to one cluster and increase their chance to find a block!" He named the catch: "You need to trust in central authority (me) that I don't steal block for myself." The service he built, later called Slush Pool, calls itself in that thread the world's first mining pool.

Satoshi Nakamoto answered the next day with two ways to pay. The pool could "wait until the next block is found and divy it up proportionally", or it could "pay a fixed amount for each near-hit immediately", in which case "the operator takes the risk from randomness". Later schemes grew out of those two:

- **Proportional.** Each block's reward is divided by the shares sent in since the pool's previous block. Early shares in a round earn more than late ones, so a miner can join for the start of each round and then leave, a trick called [pool hopping](/glossary/pool-hopping).
- **Pay-per-share (PPS).** The pool pays a fixed amount for every share, whether or not it finds blocks. The operator takes all the luck on itself and charges a higher fee for it.
- **Pay-per-last-N-shares (PPLNS).** Each block's reward goes to the most recent shares, which removes the advantage of mining early in a round.

The operator usually keeps a percentage as a fee. In an ordinary pool the reward reaches the operator before the miners, so slush's catch still holds. [P2Pool](/glossary/p2pool) was built to remove that trust by paying its miners inside the block itself.

## Who decides what goes in a block

Miners in a pool supply the hashing, and the operator normally builds the block. The specification for Stratum V2, a newer miner-to-pool protocol, says of the existing one that "only the pool operators can determine a new block's transaction set". Stratum V2 lets miners choose the transactions themselves. The hope, more than the certainty, is that Stratum V2 adoption gradually shifts power back to individual miners within pools.

## What to watch out for

**Concentration.** Over the year to December 22, 2026, by the count of [mempool.space](https://mempool.space/graphs/mining/pools), the largest pool, Foundry USA, found 27.6% of all blocks, and the four largest (with AntPool, F2Pool and ViaBTC) found 68.9% between them. Its pool ranking shows today's split.

**A pool near half the hash rate.** For a few hours on June 13, 2014, the pool GHash.io held 51% of the network's mining power, enough in theory to reverse its own recent payments. Some members moved their machines away and its share fell to about 40%. The Guardian reported "no evidence" that the pool had tried to abuse its position.

**What a pool cannot do.** Even a pool with most of the hash rate could not create coins or spend anyone else's. The whitepaper says a majority attacker "can only try to change one of his own transactions to take back money he recently spent." Pools also don't own the machines: the hash rate comes from individual miners, who can switch pools at will, as some did in 2014.

## Questions people ask

### What is a mining pool?

A mining pool is a service that combines the hash power of many miners so that together they find blocks often, then divides each reward by the work each miner did. Rosenfeld defines it as "a joint effort between several miners to work on finding blocks together".

### Are mining pools a risk to Bitcoin?

They concentrate power. A few operators choose the transactions in most blocks, and a pool with more than half the hash rate could reverse its own recent payments. It could not create coins or take anyone's bitcoin, and its miners can leave, as some did when one pool reached 51% in June 2014.

### Can you mine Bitcoin without a pool?

Yes. That is solo mining: the miner builds its own blocks, asking its own node for the data with [`getblocktemplate`](https://chainquery.com/rpc/getblocktemplate), and keeps the whole reward when it finds one. A small miner may go years or decades without finding any.

[Mining](/rabbit-hole/mining) explains the puzzle that pools work on, and [The 2013 Chain Fork](/rabbit-hole/2013-chain-fork) follows the night one pool operator's choice settled which of two chains survived. See also [Mining Centralization](/glossary/mining-centralization).

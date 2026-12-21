---
title: "Deployment Threshold (Soft Fork)"
searchTitle: "Soft Fork Activation Threshold: Why 95%, and Why 90%"
searchDescription: "The number of blocks that must signal before a Bitcoin soft fork locks in: 95% under BIP 9, 90% for Taproot. How it is counted and what happens if it is missed."
slug: deployment-threshold-soft-fork
updated: "2026-12-21"
draft: false
shortDefinition: "The number of blocks in one 2,016-block period that must signal for a soft fork before it locks in: 1,916 (95%) under BIP 9, 1,815 (90%) for Taproot."
keyTakeaways:
  - "A soft fork deployment locks in when enough blocks in one 2,016-block period carry its signal bit"
  - "BIP 9 set the bar at 1,916 blocks (95%); Taproot's deployment in 2021 used 1,815 (90%)"
  - "Each period is counted from zero, and a deployment that never reaches the threshold fails at its timeout"
  - "A high bar protects nodes that have not upgraded, but it lets a small share of miners stall an upgrade"
  - "SegWit sat at about 30% against a 95% threshold in 2017 until miners made signaling mandatory"
sources:
  - { label: "BIP 341 - Deployment: modified BIP 9, 90% threshold, signaling April 24 to August 11, 2021, minimum activation height 709,632", url: "https://github.com/bitcoin/bips/blob/master/bip-0341.mediawiki#deployment" }
  - { label: "BIP 9 - Version bits (threshold 1,916 of 2,016 blocks, 95%, in a 2,016-block retarget period; 1,512 or 75% on testnet; bits are tallied each retarget period and all blocks within a period have the same state; a deployment not locked in by its timeout is failed and the bit can be reused; 'The 1916 threshold (based on BIP 34's 95%) does not have to be maintained for eternity')", url: "https://github.com/bitcoin/bips/blob/master/bip-0009.mediawiki" }
  - { label: "BIP 141 - Segregated Witness, deployment (BIP-9 bit 1, signaling from November 15, 2016, timeout November 15, 2017)", url: "https://github.com/bitcoin/bips/blob/master/bip-0141.mediawiki" }
  - { label: "Bitcoin Magazine - BIP91: The SegWit Activation Kludge That Should Keep Bitcoin Whole (Aaron van Wirdum, June 16, 2017): only some 30 percent of hash power signals for SegWit; SegWit2x pairs SegWit with a hard fork to 2 MB; BIP91 uses its own 80% trigger on bit 4 to activate the existing SegWit deployment", url: "https://bitcoinmagazine.com/technical/bip91-segwit-activation-kludge-should-keep-bitcoin-whole" }
  - { label: "Mike Belshe - Segwit2x Final Steps (bitcoin-segwit2x list, November 8, 2017, archived): SegWit had only 30% support among miners in May 2017", url: "https://www.learnbitcoin.com/archive/lists/segwit2x/t/2017/segwit2x-final-steps#m-e7b6eb8c" }
  - { label: "BIP 8 - Version bits with lock-in by height (assigned February 1, 2017): BIP 9's near-unanimous threshold can mean a veto by a small minority of non-signaling hash rate; the threshold is a parameter of each deployment and should be 1,815 blocks, 90% of 2,016; start and timeout are block heights; its lockinontimeout option requires blocks to signal in a deployment's final period", url: "https://github.com/bitcoin/bips/blob/master/bip-0008.mediawiki" }
  - { label: "BIP 148 - Mandatory activation of segwit deployment (from midnight August 1, 2017, blocks that do not signal for SegWit are rejected, until SegWit locks in)", url: "https://github.com/bitcoin/bips/blob/master/bip-0148.mediawiki" }
  - { label: "BIP 91 - Reduced threshold Segwit MASF (its own deployment, segsignal, on bit 4: activates once 269 of 336 blocks, 80%, signal; while active, blocks that do not signal for SegWit on bit 1 are rejected)", url: "https://github.com/bitcoin/bips/blob/master/bip-0091.mediawiki" }
  - { label: "mempool.space - block 477,120 (04:46 UTC, July 23, 2017), first block with BIP 91 active; it and every block after it up to SegWit's lock-in signal bit 1", url: "https://mempool.space/block/0000000000000000015411ca4b35f7b48ecab015b14de5627b647e262ba0ec40" }
  - { label: "mempool.space - block 479,808 (12:36 UTC, August 9, 2017), first block of SegWit's locked-in period; all 2,016 blocks of the previous period signaled bit 1", url: "https://mempool.space/block/0000000000000000012e6060980c6475a9a8e62a1bf44b76c5d51f707d54522c" }
  - { label: "mempool.space - block 481,824 (01:57 UTC, August 24, 2017), the first block under SegWit rules", url: "https://mempool.space/block/0000000000000000001c8018d9cb3b742ef25114f27563e3fc4a1902167f9893" }
  - { label: "Bitcoin Core 31 - kernel/chainparams.cpp (the mainnet Taproot deployment: bit 2, start April 24, 2021, timeout August 11, 2021, min_activation_height 709632, 'threshold = 1815; // 90%', 'period = 2016'; testnet 'threshold = 1512; // 75%')", url: "https://github.com/bitcoin/bitcoin/blob/31.x/src/kernel/chainparams.cpp" }
  - { label: "ChainQuery - getdeploymentinfo, the help text of the Bitcoin Core RPC call: for a deployment in the started state it returns the period, the threshold ('the number of blocks with the version bit set required to activate the feature'), the count so far and 'possible', which is false 'if there are not enough blocks left in this period to pass activation threshold'", url: "https://chainquery.com/rpc/getdeploymentinfo" }
  - { label: "BIP 34 - Block v2, Height in Coinbase, by Gavin Andresen (assigned July 6, 2012): the 95% rule, 'If 950 of the last 1,000 blocks are version 2 or greater, reject all version 1 blocks'", url: "https://github.com/bitcoin/bips/blob/master/bip-0034.mediawiki" }
  - { label: "Bitcoin Optech - Soft fork activation (topic page, a history of every activation method): old nodes accept blocks that break a new rule, which leaves the network reliant on miners refusing to build on them; under BIP 9 bits are for signaling only and are measured once every 2,016 blocks; its first use, for BIPs 68, 112 and 113, quickly locked in; SegWit signaling 'peaked far below the 95% threshold'; BIP 91 cut the threshold from 95% to 80% and the period from 2,016 blocks to 336", url: "https://bitcoinops.org/en/topics/soft-fork-activation/" }
  - { label: "bitcoin.org - Some Miners Generating Invalid Blocks (network alert of July 4, 2015): the 950/1000 (95%) threshold for BIP 66 was reached, a miner in the non-upgraded 5% mined an invalid block, and roughly half the network hash rate, which had indicated it would enforce the rules, built on it without fully validating", url: "https://bitcoin.org/en/alert/2015-07-04-spv-mining" }
  - { label: "Bitcoin Wiki - Taproot activation proposal 202102 (the proposal discussed at the developers' meeting of February 2021): threshold=1815 (90%), 'High enough to ensure the Taproot chain always has a lead ahead of any invalid chains' and 'Low enough to avoid a sudden malicious stall of activation by rented or unknown miners'", url: "https://en.bitcoin.it/wiki/Taproot_activation_proposal_202102" }
  - { label: "David A. Harding - Taproot activation proposal Speedy Trial (bitcoin-dev list, March 6, 2021, archived): nodes count blocks towards a 90% threshold; if it is not reached within about three months the attempt fails, with no mandatory activation; a threshold of 1,815/2,016 blocks 'seemed to have near-universal support' at the meeting of February 16, 2021", url: "https://www.learnbitcoin.com/archive/t/2021/taproot-activation-proposal-speedy-trial#m-7d032404" }
  - { label: "Bitcoin Core 0.21.1 release notes (May 1, 2021): Taproot is activated by a variation of BIP 9 called Speedy Trial; if 90% of blocks within a 2,016-block retarget period (about two weeks) signal, the soft fork locks in and is active as of block 709632", url: "https://bitcoincore.org/en/releases/0.21.1/" }
  - { label: "LearnBitcoin - How Taproot Actually Works (rabbit hole), section The road to activation: signal counting began at block 681,408 on May 1, 2021; the threshold of 1,815 was reached at block 687,284 on June 12, 2021, in the third period tried, and 1,983 of that period's blocks signaled; block 709,632 arrived on November 14, 2021", url: "https://www.learnbitcoin.com/rabbit-hole/how-taproot-works" }
  - { label: "LearnBitcoin - The BIP Process (rabbit hole): BIP 9, BIP 8 and Speedy Trial as three answers to what happens when miners do not signal", url: "https://www.learnbitcoin.com/rabbit-hole/bip-process" }
relatedTerms:
  - bip-9-versionbits
  - bip-91
  - bip-119-ctv
  - bip-148-uasf
  - chain-flag-day
  - consensus-parameter
  - locked-period-soft-fork
  - soft-fork
  - bip-8
  - speedy-trial
  - miner-signaling
  - bip-34
  - bip-66
  - bip-341
  - segwit-segregated-witness-bip-141
  - taproot
liveWidget: ~
---

A deployment threshold is the number of blocks that must signal readiness for a [soft fork](/glossary/soft-fork) before its new rules lock in. Miners signal by setting a bit in the blocks they mine, blocks are counted in periods of 2,016 (about two weeks), and a deployment locks in when one period reaches the threshold: 1,916 blocks (95%) under [BIP 9](/glossary/bip-9-versionbits), 1,815 (90%) for Taproot in 2021. The BIPs call it just "the threshold", and people also say activation threshold or signaling threshold.

## How the count works

Each deployment gets a bit in the block header's version field and a window during which signals count. Nodes tally the bit once per retarget period, the same 2,016-block stretch that sets the [difficulty](/glossary/difficulty-retargeting). Each period is counted from zero, and nothing carries over.

A period that meets the threshold moves the deployment into the [locked-in](/glossary/locked-period-soft-fork) state, and enforcement follows. Under BIP 9 a block is never rejected for failing to signal.

The numbers are constants in node software: Bitcoin Core's `chainparams.cpp` gave Taproot's deployment a threshold of 1815, commented "90%", and a period of 2016. While a deployment is collecting signals, the [`getdeploymentinfo`](https://chainquery.com/rpc/getdeploymentinfo) call reports the threshold, the count so far and whether the threshold is still "possible" in the current period.

## Why 95 percent

The figure was inherited. BIP 34, written in 2012, switched on its rule by counting block versions: once 950 of the last 1,000 blocks were version 2, version 1 blocks were rejected. BIP 9 kept the percentage: "The 1916 threshold (based on BIP 34's 95%) does not have to be maintained for eternity".

The bar is high because nodes that have not upgraded cannot tell a block that breaks the new rule from one that keeps it. They rely on miners to refuse to build on rule-breaking blocks.

A signal is also only a claim. When BIP 66 reached its 95% on July 4, 2015, a miner that had not upgraded produced an invalid block, and roughly half the hash rate, which had signaled, built on it without fully checking it.

## The veto: SegWit in 2017

BIP 9's first deployment, in 2016, quickly locked in, and SegWit's did not. Signaling opened on November 15, 2016, but in May and early June 2017 only about 30% of blocks signaled for SegWit. Many miners wanted a block size increase as part of any deal. A 95% threshold lets a small minority of miners block an upgrade; in SegWit's case, most miners were not signaling.

The resolution came from two directions. [BIP 148](/glossary/bip-148-uasf), a user-activated soft fork, set a [flag day](/glossary/chain-flag-day): from August 1, 2017, its nodes would reject any block that did not signal for SegWit. [BIP 91](/glossary/bip-91) did not lower SegWit's 95% threshold. It ran a separate deployment with its own 80% threshold (269 of 336 blocks), and from block 477,120 on July 23, 2017, nodes running it rejected any block that did not signal for SegWit. SegWit then met its own threshold with 2,016 of 2,016 blocks, locked in on August 9 and activated at block 481,824 on August 24, 2017. BIP 148's rule was already met when it took effect.

## Why Taproot's threshold was 90 percent

[BIP 8](/glossary/bip-8), begun in February 2017, says that depending on near-unanimous signaling "may be impractical and result in veto by a small minority of non-signalling hashrate". Its text recommends 1,815 blocks, or 90%.

A February 2021 proposal for Taproot gave two reasons for that number: "High enough to ensure the Taproot chain always has a lead ahead of any invalid chains", and "Low enough to avoid a sudden malicious stall of activation by rented or unknown miners."

Taproot's activation used [Speedy Trial](/glossary/speedy-trial): BIP 9 signaling at a 90 percent threshold over about three months, plus a minimum activation height so node operators had time to upgrade. Had miners not signaled, it would have failed within months. Miners reached 1,815 at block 687,284 on June 12, 2021, in the third period tried, and Taproot activated at block 709,632 that November.

## BIP 9, BIP 8 and Speedy Trial compared

| | Threshold | Window | If the threshold is never met |
|---|---|---|---|
| BIP 9 | 1,916 of 2,016 (95%) | Set by time | The deployment fails at its timeout |
| BIP 8 | 1,815 of 2,016 (90%) recommended | Set by block height | It fails, unless `lockinontimeout` is set: then blocks must signal in the final period |
| Speedy Trial | 1,815 of 2,016 (90%) | Set by time, about three months | It fails |

## Questions people ask

### What is a soft fork activation threshold?

It is the number of blocks, out of the 2,016 in one retarget period, that must carry a deployment's signal bit before the soft fork locks in. BIP 9 set it at 1,916 (95%), and Taproot's deployment used 1,815 (90%).

### Why was the threshold 95 percent?

BIP 9 took the figure from BIP 34 of 2012, which rejected old-version blocks once 950 of the last 1,000 were new. A high bar means nearly all mining power has said it will enforce the rule, which protects nodes that have not upgraded.

### Why was Taproot's threshold 90 percent?

SegWit had shown that at 95% a small share of miners could stall an upgrade. The 2021 proposal called 90% high enough to keep the Taproot chain ahead of any invalid chain and low enough to avoid a sudden stall. BIP 341 records the change as BIP 9 "modified to use a lower threshold".

### What happens if the threshold is not reached?

The soft fork does not activate. Under BIP 9 a deployment that has not locked in by its timeout is marked as failed. SegWit's deployment would have expired on November 15, 2017, and Taproot's on August 11, 2021.

See [The BIP Process](/rabbit-hole/bip-process) for how these mechanisms came about, [The Block Size War](/rabbit-hole/block-size-war) for the SegWit standoff and [How Taproot Actually Works](/rabbit-hole/how-taproot-works) for the 2021 activation.

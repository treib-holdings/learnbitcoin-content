---
title: "BIP 148 (UASF)"
searchTitle: "BIP 148: Mandatory Activation of SegWit (UASF), Explained"
searchDescription: "BIP 148 was the 2017 user-activated soft fork: from August 1, its nodes would reject blocks that did not signal for SegWit. What a UASF is and what happened."
slug: bip-148-uasf
draft: false
updated: "2026-12-22"
shortDefinition: "The 2017 user-activated soft fork (UASF): from August 1, nodes running it would reject any block that did not signal for SegWit."
keyTakeaways:
  - "A UASF is a soft fork that nodes start enforcing on a date set in advance, however few miners have signaled"
  - "From August 1, 2017, nodes running it would reject blocks that did not signal for SegWit"
  - "Miners made SegWit signaling mandatory first, through BIP-91, so its rule was already met when it took effect"
  - "Bitcoin did not split over it; Bitcoin Cash left the same day through a separate hard fork"
  - "Supporters see it as proof that nodes, not miners, have the final say on the rules"
sources:
  - { label: "BIP 148 - Mandatory activation of segwit deployment, by Shaolin Fry (header date March 12, 2017): from midnight August 1, 2017, by median time past, blocks that do not signal for SegWit on bit 1 are rejected, until SegWit locks in; it hopes miners will activate SegWit before then", url: "https://github.com/bitcoin/bips/blob/master/bip-0148.mediawiki" }
  - { label: "BIP 141 - Segregated Witness, deployment (BIP-9 bit 1, signaling from November 15, 2016)", url: "https://github.com/bitcoin/bips/blob/master/bip-0141.mediawiki" }
  - { label: "BIP 9 - Version bits (threshold 1,916 of 2,016 blocks, 95%)", url: "https://github.com/bitcoin/bips/blob/master/bip-0009.mediawiki" }
  - { label: "Bitcoin Magazine - BIP91: The SegWit Activation Kludge That Should Keep Bitcoin Whole (Aaron van Wirdum, June 16, 2017): only some 30 percent of hash power signals for SegWit; SegWit2x pairs SegWit with a hard fork to 2 MB; if BIP148 lacks majority hash power support, the chain could split in two", url: "https://bitcoinmagazine.com/technical/bip91-segwit-activation-kludge-should-keep-bitcoin-whole" }
  - { label: "Mike Belshe - Segwit2x Final Steps (bitcoin-segwit2x list, November 8, 2017, archived): SegWit had 30% support among miners in May; the organizers say Segwit2x broke the deadlock", url: "https://www.learnbitcoin.com/archive/lists/segwit2x/t/2017/segwit2x-final-steps#m-e7b6eb8c" }
  - { label: "Bitcoin Magazine - Breaking Down Bitcoin's AsicBoost Scandal (Aaron van Wirdum, April 12, 2017): covert AsicBoost is largely incompatible with SegWit; Bitmain says its chips support AsicBoost but denies using it on the main chain", url: "https://bitcoinmagazine.com/technical/breaking-down-bitcoins-asicboost-scandal" }
  - { label: "BIP 91 - Reduced threshold Segwit MASF (activates once 269 of 336 blocks, 80%, signal on bit 4; while active, blocks that do not signal for SegWit on bit 1 are rejected)", url: "https://github.com/bitcoin/bips/blob/master/bip-0091.mediawiki" }
  - { label: "mempool.space - block 476,784 (02:53 UTC, July 21, 2017), first block of BIP 91's locked-in period; 284 of the previous 336 blocks signaled bit 4", url: "https://mempool.space/block/000000000000000000b01b490a1c1f383e10feabefbe0afda46e185b42928ab5" }
  - { label: "mempool.space - block 477,120 (04:46 UTC, July 23, 2017), first block with BIP 91 active; it and every block after it up to SegWit's lock-in signal bit 1", url: "https://mempool.space/block/0000000000000000015411ca4b35f7b48ecab015b14de5627b647e262ba0ec40" }
  - { label: "mempool.space - block 479,808 (12:36 UTC, August 9, 2017), first block of SegWit's locked-in period", url: "https://mempool.space/block/0000000000000000012e6060980c6475a9a8e62a1bf44b76c5d51f707d54522c" }
  - { label: "mempool.space - block 481,824 (01:57 UTC, August 24, 2017), the first block under SegWit rules", url: "https://mempool.space/block/0000000000000000001c8018d9cb3b742ef25114f27563e3fc4a1902167f9893" }
  - { label: "Bitcoin Cash UAHF technical specification (a block size hard fork; default activation 12:20 UTC, August 1, 2017; the fork block must be over 1 MB)", url: "https://github.com/bitcoincashorg/bitcoincash.org/blob/master/spec/uahf-technical-spec.md" }
  - { label: "BIP 8 - Version bits with lock-in by height, by Shaolin Fry and Luke Dashjr: all consensus rules are ultimately enforced by full nodes; with lockinontimeout set to true, blocks are required to signal in the final period", url: "https://github.com/bitcoin/bips/blob/master/bip-0008.mediawiki" }
  - { label: "Braiins - Anniversary of the BIP148 UASF (August 1, 2020), a retrospective that celebrates it: says the UASF put Bitcoin's future in the hands of users, not miners, and that August 1, 2017 proved the rules can be decided by the community; says SegWit signaling had plateaued at about 30%", url: "https://braiins.com/blog/3-year-anniversary-bip148-uasf" }
  - { label: "shaolinfry - Moving towards user activated soft fork activation (bitcoin-dev list, February 25, 2017, archived): miner signaling gives a small share of hash rate 'a natural veto' and is 'widely misinterpreted' as a vote; soft fork rules 'are actually always enforced by the nodes, not the miners'; proposes 'flag day activation' in which nodes begin enforcement at a predetermined time", url: "https://www.learnbitcoin.com/archive/t/2017/moving-towards-user-activated-soft-fork-activation#m-ab7dc56b" }
  - { label: "shaolinfry - Flag day activation of segwit (bitcoin-dev list, March 12, 2017, archived): the first draft of what became BIP 148, with the flag day at October 1, 2017; if the economic majority runs code that rejects non-signaling blocks, existing SegWit nodes see miners trigger the BIP 9 activation", url: "https://www.learnbitcoin.com/archive/t/2017/flag-day-activation-of-segwit#m-c128d7f3" }
  - { label: "Greg Maxwell - I do not support the BIP 148 UASF (bitcoin-dev list, April 14, 2017, archived): the forced signaling 'almost guarantees' some disruption; he does 'not oppose the general concept of a UASF'; UASFs 'are the original kind of soft-fork and were the only kind of fork practiced by Satoshi'; P2SH was activated based on a date", url: "https://www.learnbitcoin.com/archive/t/2017/i-do-not-support-the-bip-148-uasf#m-60f1263e" }
  - { label: "James Hilliard - User Activated Soft Fork Split Protection (bitcoin-dev list, June 7, 2017, archived): BIP 91's author proposes a faster variant so that miners can 'prevent a chain split ahead of the Aug 1st BIP148 activation date'", url: "https://www.learnbitcoin.com/archive/t/2017/user-activated-soft-fork-split-protection#m-54f20b61" }
  - { label: "BIP 16 - Pay to Script Hash, by Gavin Andresen: the new rules apply only to blocks with timestamps of April 1, 2012 or later, a date written into the software", url: "https://github.com/bitcoin/bips/blob/master/bip-0016.mediawiki" }
  - { label: "LearnBitcoin - BIP 148 on the bitcoin-dev list: the archived threads that discussed the proposal, from April 2017 on, among them the Taproot activation threads of 2021 such as 'Yesterday's Taproot activation meeting on lockinontimeout (LOT)'", url: "https://www.learnbitcoin.com/archive/bips/148" }
  - { label: "LearnBitcoin - The Block Size War (rabbit hole), section The users set a deadline: the UASF proposed in February 2017 and written up in March as BIP 148; BIP 91 enforced from block 477,120 on July 23; the deadline set in March, the agreement signed in May, mandatory signaling in July, nine days before the deadline", url: "https://www.learnbitcoin.com/rabbit-hole/block-size-war" }
relatedTerms:
  - bip-bitcoin-improvement-proposal
  - bip-9-versionbits
  - bip-91
  - segwit-segregated-witness-bip-141
  - bip-144-segwit-relay
  - bitcoin-core
  - deployment-threshold-soft-fork
  - locked-period-soft-fork
  - soft-fork
  - chain-flag-day
  - bip-8
  - miner-signaling
  - chain-split
  - bitcoin-cash
  - segwit2x
  - block-size-war
sameAs:
  - "https://github.com/bitcoin/bips/blob/master/bip-0148.mediawiki"
  - "https://en.bitcoin.it/wiki/BIP_0148"
  - "https://en.bitcoin.it/wiki/Softfork"
liveWidget: ~
---

[BIP 148](https://github.com/bitcoin/bips/blob/master/bip-0148.mediawiki) was a proposal under which Bitcoin nodes would, from August 1, 2017, reject any block that did not signal support for [SegWit](/glossary/segwit-segregated-witness-bip-141). It is the best-known UASF, or user-activated soft fork: a rule change that nodes start enforcing on a set date instead of waiting for miners to approve it. Miners made SegWit signaling mandatory among themselves nine days before the deadline, so the rule never had a block to reject, and SegWit went live on August 24, 2017.

## What a UASF is

A [soft fork](/glossary/soft-fork) tightens Bitcoin's rules, and something has to decide when the new rule starts to count. Under [BIP 9](/glossary/bip-9-versionbits), the method in use in 2017, the rule waited until 95% of the blocks in a 2,016-block period carried a signal. In a user-activated soft fork, the people running nodes pick a [flag day](/glossary/chain-flag-day) in advance, and from then on their nodes enforce the rule however few miners have signaled.

A pseudonymous developer, Shaolin Fry, put the term forward on the bitcoin-dev mailing list on February 25, 2017. Miner signaling, the post argued, was "widely misinterpreted" as a vote and gave a small share of the hash rate "a natural veto" over upgrades. It held that soft fork rules "are actually always enforced by the nodes, not the miners."

The idea was older than the name. Pay-to-script-hash was switched on in 2012 by a date written into the software.

## What BIP 148 said

Miners had been able to signal for SegWit since November 15, 2016. In May and early June 2017, only about 30% of blocks signaled for it, and the deadlock lasted about eight months. Many miners wanted a block size increase as part of any deal, which the SegWit2x agreement of May 2017 offered. Some suspected another motive: a covert way of using the mining optimization [AsicBoost](/glossary/asicboost), which Bitmain's chips supported, would mostly stop working under SegWit. Bitmain said it had not used AsicBoost on the main chain.

BIP 148 was one short rule laid on top of that deployment, which was due to expire on November 15, 2017. From midnight UTC on August 1, measured by [median time past](/glossary/mtp-median-time-past), a node running it would *reject* any block that didn't signal for SegWit, and would keep doing so until SegWit locked in.

On a chain where every block signals, the 95% threshold is met, and nodes that already supported SegWit would see it activate without installing anything new. The BIP's stated hope was that miners would activate SegWit before that date.

## The risk

A flag day works only if enough of the network enforces it. If miners didn't signal, and most hash power stayed off BIP 148, the chain could split in two.

That prospect divided people who all wanted SegWit. Greg Maxwell, credited in the SegWit BIP with many of its ideas, titled his April 14 post "I do not support the BIP 148 UASF". Forcing the existing deployment to activate, he wrote, "almost guarantees" some disruption. He did "not oppose the general concept of a UASF", which he called "the original kind of soft-fork".

## What happened

- **Miners moved first.** They adopted [BIP 91](/glossary/bip-91), which locked in on July 21, 2017 (UTC). From block 477,120 on July 23, nodes running it rejected any block that did not signal for SegWit, and every block from then until SegWit locked in signaled. Its author, James Hilliard, had the flag day in view, and on June 7 offered miners a faster variant to "prevent a chain split ahead of the Aug 1st BIP148 activation date."
- **BIP 148 was never put to the test.** Its rule applied from August 1 until SegWit locked in on August 9, and every block in that time already signaled, so BIP 148 nodes had no main-chain block to reject. SegWit activated at block 481,824 on August 24, 2017.
- **The chain didn't split over BIP 148.** [Bitcoin Cash](/glossary/bitcoin-cash) did split off on August 1, 2017, through a separate hard fork to bigger blocks, but Bitcoin itself remained one chain.

## What it proved

What it proved is disputed. Its supporters hold that nodes, not miners, have the final say on Bitcoin's rules: miners can refuse to signal, but they can't make nodes accept blocks those nodes reject. The SegWit2x organizers credited their own agreement instead, writing that it broke the deadlock.

[BIP 8](/glossary/bip-8), by the same author with Luke Dashjr, later made the flag day a setting called `lockinontimeout`, which was argued over again before Taproot's activation in 2021.

## Questions people ask

### What is a UASF?

UASF stands for user-activated soft fork. It is a soft fork that nodes begin to enforce on a date fixed in advance, whether or not miners have signaled for it. A miner-activated soft fork takes effect only after a set share of recent blocks signal.

### What was BIP 148?

A proposal by the pseudonymous developer Shaolin Fry, first posted on March 12, 2017 and merged as BIP 148 on March 20. From August 1, nodes running it would reject any block that did not signal for SegWit. The aim was to activate SegWit's existing deployment before it expired that November.

### What happened on August 1, 2017?

BIP 148's rule came into force and found nothing to reject. BIP 91 had required every block to signal for SegWit since July 23. On the same day a different group left through a hard fork to bigger blocks and started Bitcoin Cash.

### Did the UASF activate SegWit?

Not by itself. SegWit activated on August 24, 2017, through its original miner-signaled deployment, and the rule that made signaling mandatory was BIP 91, which miners adopted. UASF supporters say the approaching flag day is what made them do it. The SegWit2x organizers say their agreement broke the deadlock.

See [The Block Size War](/rabbit-hole/block-size-war) for the two-year fight behind it, and the [archive page for BIP 148](https://www.learnbitcoin.com/archive/bips/148) for the mailing-list threads that argued it out.

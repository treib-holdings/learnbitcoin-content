---
title: "Bitcoin Cash"
searchTitle: "Bitcoin Cash (BCH): What It Is and Why It Split From Bitcoin"
searchDescription: "Bitcoin Cash is a separate coin that split from Bitcoin on August 1, 2017. What happened that day, which rules changed, and how the two differ."
slug: bitcoin-cash
draft: false
updated: "2026-12-21"
shortDefinition: "A separate cryptocurrency that split from Bitcoin on August 1, 2017, to allow much bigger blocks. It shares Bitcoin's history up to block 478,558."
keyTakeaways:
  - "Split from Bitcoin on August 1, 2017; block 478,558 is the last block the two chains share"
  - "The rule that changed: blocks over 1 MB were allowed (at least 8 MB at first, raised to 32 MB in May 2018), and SegWit was left out"
  - "Anyone holding bitcoin at the split held the same amount of Bitcoin Cash under the same keys"
  - "A separate network with its own coin, BCH; on this site Bitcoin means BTC"
  - "Bitcoin Cash split again in November 2018 (Bitcoin SV) and in November 2020"
sources:
  - { label: "Bitcoin Cash - UAHF Technical Specification v1.6 (July 24, 2017): default activation time 1501590000, Tuesday August 1, 2017, 12:20 UTC, measured by the median time past of the chain tip; the fork block must be larger than 1,000,000 bytes, which enforces the hard fork from the original 1MB chain and prevents a re-organization back to it; clients must be set to accept blocks of at least 8 MB; only transactions signed with SIGHASH_FORKID are accepted, for strong protection against replay; REQ-7 cuts difficulty by 20 percent when six blocks have taken 12 hours or more", url: "https://github.com/bitcoincashorg/bitcoincash.org/blob/master/spec/uahf-technical-spec.md" }
  - { label: "US Internal Revenue Service - Chief Counsel Advice 202114020 (dated March 22, 2021, released April 9, 2021): block 478,558, mined at 13:16 UTC on August 1, 2017, was the last common block of the Bitcoin and Bitcoin Cash ledgers; holders of Bitcoin received Bitcoin Cash 1:1 for the shared history, blocks 1 through 478,558; Bitcoin Cash transactions have no effect on Bitcoin holdings; Coinbase began supporting Bitcoin Cash on December 19, 2017", url: "https://www.irs.gov/pub/irs-wd/202114020.pdf" }
  - { label: "Blockchair API - Bitcoin Cash block 478,559, the first block after the split: time 2017-08-01 18:12:41 UTC, size 1,915,175 bytes", url: "https://api.blockchair.com/bitcoin-cash/dashboards/block/478559" }
  - { label: "mempool.space API - Bitcoin block 478,558: timestamp 1501593374 (13:16:14 UTC on August 1, 2017)", url: "https://mempool.space/api/block/0000000000000000011865af4122fe3b144e2cbeea86142e8ff2fb4107352d43" }
  - { label: "BIP-141 - Segregated Witness (Consensus layer): blocks were limited to 1,000,000 bytes total size; the new rule is block weight of at most 4,000,000, where block weight is base size times 3 plus total size, so witness data counts for less", url: "https://github.com/bitcoin/bips/blob/master/bip-0141.mediawiki" }
  - { label: "BIP-148 - Mandatory activation of segwit deployment: active from midnight August 1, 2017 (epoch time 1501545600); blocks that do not signal for SegWit are rejected", url: "https://github.com/bitcoin/bips/blob/master/bip-0148.mediawiki" }
  - { label: "Bitcoin Cash - May 2018 Hardfork Specification v1.1 (April 9, 2018): the blocksize hard capacity limit is increased to 32MB (32,000,000 bytes) once median time past reaches 1526400000, which is May 15, 2018", url: "https://github.com/bitcoincashorg/bitcoincash.org/blob/master/spec/may-2018-hardfork.md" }
  - { label: "Bitcoin Cash - November 13th Bitcoin Cash Hardfork Technical Details v1.3 (November 7, 2017): a replacement for the emergency difficulty adjustment, which sets difficulty at every block from the work of about the last 144 blocks", url: "https://github.com/bitcoincashorg/bitcoincash.org/blob/master/spec/nov-13-hardfork-spec.md" }
  - { label: "LearnBitcoin - The Block Size War (rabbit hole): the two camps and what each wanted over about two years; BIP-91 made SegWit signaling mandatory from July 23, 2017 and SegWit went live at block 481,824 on August 24, 2017; Bitcoin Cash forked off on August 1, 2017, the date the UASF had set, rejected SegWit and raised the limit to 8 MB and later 32 MB; the original chain kept the overwhelming majority of the mining power and the name Bitcoin; Bitcoin Cash split again in November 2018 into Bitcoin Cash and Bitcoin SV", url: "https://www.learnbitcoin.com/rabbit-hole/block-size-war" }
  - { label: "LearnBitcoin - The Time Warp (rabbit hole), section When a difficulty rule did fail: miners learned to play the emergency rule; the rule that replaced it was itself replaced in November 2020, and the minority chain of that year's split, Bitcoin ABC's, was later renamed eCash", url: "https://www.learnbitcoin.com/rabbit-hole/time-warp" }
  - { label: "LearnBitcoin - Rat Poison, Tulips and a Pet Rock (rabbit hole): on December 20, 2017, Bitcoin Cash was worth about 24 percent as much as bitcoin; a later figure is given there with its date", url: "https://www.learnbitcoin.com/rabbit-hole/bitcoin-is-dead" }
relatedTerms:
  - airdrop-btc-fork
  - altcoin
  - bitcoin-core
  - fork
  - fork-detection
  - fork-watcher
  - block-size-war
  - block-size
  - segwit-segregated-witness-bip-141
  - bip-148-uasf
  - replay-attack
  - emergency-difficulty-adjustment-eda
  - bitcoin-sv-bsv
  - chain-split
liveWidget: ~
---

Bitcoin Cash (BCH) is a separate cryptocurrency that split off from Bitcoin on August 1, 2017. Its record is a copy of Bitcoin's up to block 478,558, and after that block it follows rules of its own, the main one being a much higher limit on the size of a block. Despite the name it is not Bitcoin: it runs on its own network, and its coin trades under its own name.

## What happened on August 1, 2017

Bitcoin Cash began as a [hard fork](/glossary/fork): new software with rules the existing network would not accept, and a start time written in, 12:20 UTC on August 1, 2017. Once the median timestamp of the last eleven blocks passed that moment, the next block had to follow the new rules.

Block 478,558, mined at 13:16 UTC, is the last block the two chains have in common. The first Bitcoin Cash block, 478,559, arrived at 18:12 UTC and was about 1.9 MB. The size was deliberate: the fork's specification required that first block to be larger than 1,000,000 bytes, the most a Bitcoin block could then hold, so that Bitcoin nodes would reject it and the two chains could never rejoin.

Because the new chain kept the whole record up to the split, everyone who held bitcoin at block 478,558 held the same amount of Bitcoin Cash, under the same [private keys](/glossary/private-key). People whose bitcoin sat at an exchange had to wait: a US tax memo on the fork notes one exchange that did not support Bitcoin Cash until December 19, 2017.

## The rules that changed

**Bigger blocks.** Bitcoin Cash allowed blocks over 1 MB from its first block, and its software had to be set to accept blocks of at least 8 MB. A later hard fork, in May 2018, raised the limit to 32 MB.

**No SegWit.** Bitcoin added capacity another way, with [SegWit](/glossary/segwit-segregated-witness-bip-141), which Bitcoin Cash rejected. Live on Bitcoin since block 481,824 on August 24, 2017, SegWit replaced the 1 MB limit with a limit of 4 million units of block weight, a measure in which signature data counts for less.

**A new signature format.** Every Bitcoin Cash transaction had to be signed in a new way and carry a marker called SIGHASH_FORKID, so a transaction signed for Bitcoin was not valid on Bitcoin Cash. The rule was written to prevent a [replay attack](/glossary/replay-attack), in which a payment made on one chain is copied onto the other.

**An emergency difficulty rule.** Bitcoin Cash launched with an [emergency difficulty adjustment](/glossary/emergency-difficulty-adjustment-eda) that cut mining difficulty by 20 percent whenever six blocks had taken twelve hours or more. Miners learned to play the rule, and it was replaced on November 13, 2017, a story told in [The Time Warp](/rabbit-hole/time-warp).

## Why it split

The split came near the end of the block size war, an argument of about two years over how Bitcoin should carry more transactions. One side wanted to raise the 1 MB limit, so that everyday payments could stay on the chain at low fees. The other wanted to keep blocks small, so that running a [full node](/glossary/full-node) stayed cheap, and to add capacity through SegWit and through payment systems built on top, such as the [Lightning Network](/glossary/lightning-network). Both sides wanted Bitcoin to scale. They disagreed about how, and about who should get to make the call.

By late July 2017 SegWit was on its way to activating on Bitcoin. The group that wanted bigger blocks and no SegWit left on August 1, the date that node operators backing [BIP 148](/glossary/bip-148-uasf) had set as their own deadline for SegWit.

## After the split

Both chains continue to exist today; both call themselves the "real Bitcoin" by some definition, but the market has long since picked sides. The original chain kept the name Bitcoin and the overwhelming majority of the mining power. On December 20, 2017, Bitcoin Cash was worth about 24 percent as much as bitcoin, and the rabbit hole [Rat Poison, Tulips and a Pet Rock](/rabbit-hole/bitcoin-is-dead) gives a later figure with its date.

Bitcoin Cash went on to split twice more. In November 2018 it divided into Bitcoin Cash and [Bitcoin SV](/glossary/bitcoin-sv-bsv). In November 2020 it split again, and the minority chain was later renamed eCash.

On this site, "Bitcoin" without qualification means BTC. Bitcoin Cash is a separate network with its own community and engineering choices; we cover it as relevant history rather than as a peer chain.

## Questions people ask

### Is Bitcoin Cash the same as Bitcoin?

No. Bitcoin Cash is a separate network with its own coin, BCH. The two share every block up to number 478,558, mined on August 1, 2017, and nothing after it. A transaction on one has no effect on the other.

### Why did Bitcoin Cash split from Bitcoin?

Its backers wanted bigger blocks, so that more payments could fit on the chain at low fees, and they did not want SegWit, the upgrade Bitcoin was about to activate. They left on August 1, 2017, and most of the mining power stayed with Bitcoin.

### What happened on August 1, 2017?

Bitcoin's record split in two. Block 478,558, mined at 13:16 UTC, was the last shared block, and the first Bitcoin Cash block followed at 18:12 UTC. Bitcoin carried on under its existing rules, and holders kept their bitcoin along with an equal balance on the new chain.

### How is Bitcoin Cash different from Bitcoin?

The main difference is block size. Bitcoin Cash raised its limit to 32 MB in May 2018, and SegWit lifted Bitcoin's to roughly double the old 1 MB. Bitcoin Cash has no SegWit, uses its own signature format and sets mining difficulty by a different rule. It grows by making blocks bigger, where Bitcoin sends everyday payments to layers such as Lightning.

The argument behind the split is told in [The Block Size War](/rabbit-hole/block-size-war).

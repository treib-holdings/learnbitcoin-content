---
title: "Chain Split"
searchTitle: "Chain Split: When One Bitcoin Blockchain Becomes Two"
searchDescription: "A chain split is when Bitcoin's nodes stop agreeing on one chain of blocks and follow two. How it happens, the times it has happened, and what it does to coins."
slug: chain-split
draft: false
updated: "2026-12-21"
shortDefinition: "When Bitcoin's nodes stop agreeing on one chain of blocks and follow two. A bug can cause it by accident, a contested rule change on purpose."
keyTakeaways:
  - "Nodes that enforce different rules accept different blocks and end up on two chains with a shared past"
  - "Accidental splits in 2010, 2013 and 2015 healed within a day, when one chain was abandoned"
  - "Bitcoin Cash, on August 1, 2017, was a deliberate split and a permanent one"
  - "Coins held before a lasting split exist on both chains, under the same keys"
  - "While a split is unresolved, confirmations on the chain that loses disappear"
sources:
  - { label: "BIP 50 - March 2013 Chain Fork Post-Mortem (Gavin Andresen, 2013; 0.8 swapped Berkeley DB for LevelDB, older nodes hit the BDB lock limit, the 0.8 chain held about 60% of the hash power, and, by the BIP's account, BTCGuild and Slush downgraded to 0.7; the chat log shows Slush's pool ran a patched 0.8)", url: "https://github.com/bitcoin/bips/blob/master/bip-0050.mediawiki" }
  - { label: "bitcoin.org - 11/12 March 2013 Chain Fork Information (the notice as updated May 16, 2013)", url: "https://bitcoin.org/en/alert/2013-03-11-chain-fork" }
  - { label: "mempool.space - block 225,455 (06:20 UTC, March 12, 2013), where the chain every version could follow overtook the abandoned 25-block chain", url: "https://mempool.space/block/000000000000016924f85069603be8164578eedf113f44d60bf0438cba047c7f" }
  - { label: "Bitcoin Cash - UAHF technical specification (GitHub, 2017; activation at Unix time 1501590000, August 1, 2017, 12:20 UTC; the fork block must exceed 1 MB; blocks of at least 8 MB; signature digest revised for a non-SegWit deployment)", url: "https://github.com/bitcoincashorg/bitcoincash.org/blob/master/spec/uahf-technical-spec.md" }
  - { label: "Bitcoin SV - release 0.1.0 notes (GitHub, October 2018; support for the November 2018 upgrade that split it from Bitcoin Cash, 128 MB blocks)", url: "https://github.com/bitcoin-sv/bitcoin-sv/releases/tag/v0.1.0" }
  - { label: "Blockchair - Bitcoin Cash chain stats (JSON; October 13, 2026: 24-hour hash rate 3.2 EH/s against 1,069 EH/s on the matching Bitcoin endpoint, api.blockchair.com/bitcoin/stats)", url: "https://api.blockchair.com/bitcoin-cash/stats" }
  - { label: "bitcoin.org - Potential network disruption (network alert of July 12, 2017, last updated July 21): a chain split 'is when a portion of Bitcoin's nodes run software that another portion of nodes are not fully compatible with'; a payment received during the event can disappear from a wallet however many confirmations it shows; try not to send payments; software claiming to split coins can also steal them", url: "https://bitcoin.org/en/alert/2017-07-12-potential-split" }
  - { label: "bitcoin.org - Some Miners Generating Invalid Blocks (network alert of July 4, 2015, updated to July 15): once BIP66's 95% threshold was reached a miner that had not upgraded mined an invalid block, and roughly half the network hash rate, mining without fully validating blocks, built on top of it; forks of 6 blocks on July 4 and 3 blocks on July 5", url: "https://bitcoin.org/en/alert/2015-07-04-spv-mining" }
  - { label: "BIP 66 - Strict DER signatures, by Pieter Wuille (assigned January 10, 2015; status Deployed): changes the transaction validity rules to restrict signatures to strict DER encoding", url: "https://github.com/bitcoin/bips/blob/master/bip-0066.mediawiki" }
  - { label: "BIP 99 - Motivation and deployment of consensus rule changes, by Jorge Timon (assigned June 20, 2015): defines consensus fork, softfork and hardfork; hardforks require all users to upgrade; users who validate two different rulesets 'will end up following 2 different chains for at least some time, maybe forever'; while two chains coexist they can be considered two different currencies", url: "https://github.com/bitcoin/bips/blob/master/bip-0099.mediawiki" }
  - { label: "Satoshi Nakamoto - Bitcoin: A Peer-to-Peer Electronic Cash System (2008), section 5: when two nodes broadcast different versions of the next block, 'The tie will be broken when the next proof-of-work is found and one branch becomes longer', and the nodes on the other branch then switch to the longer one", url: "https://www.learnbitcoin.com/bitcoin.pdf" }
  - { label: "US Internal Revenue Service - Chief Counsel Advice 202114020 (dated March 22, 2021): after the August 1, 2017 hard fork a holder with sole control of a private key held 1 unit of Bitcoin and 1 unit of Bitcoin Cash at the same address; a customer whose coins sat in an exchange's hosted wallet could not buy, sell, send or receive Bitcoin Cash until the exchange supported it; 'persistent chain splits' is one of the terms in use", url: "https://www.irs.gov/pub/irs-wd/202114020.pdf" }
  - { label: "LearnBitcoin - The Inflation Bug Postmortem (rabbit hole), section The Reorg: 53 Blocks: block 74,638 created 184 billion BTC on August 15, 2010; patched clients mined a new chain from block 74,637 while miners who had not upgraded kept extending the bad one; about 15 hours later the patched chain passed it at block 74,691 and 53 blocks were rolled back", url: "https://www.learnbitcoin.com/rabbit-hole/inflation-bug-postmortem" }
  - { label: "LearnBitcoin - The 2013 Chain Fork (rabbit hole): the network split in two for seven hours and forty-one minutes on March 11 and 12, 2013, followed from the public chat log; the advice to stop trusting confirmations until a split is resolved", url: "https://www.learnbitcoin.com/rabbit-hole/2013-chain-fork" }
  - { label: "LearnBitcoin - The Block Size War (rabbit hole): BIP-148's rule was already met when August 1, 2017 arrived and the split it threatened never came; Bitcoin Cash forked off that day and kept the transaction history up to the split; the original chain kept the overwhelming majority of the mining power and the name Bitcoin; the SegWit2x hard fork was suspended on November 8, 2017", url: "https://www.learnbitcoin.com/rabbit-hole/block-size-war" }
  - { label: "Mike Belshe - Segwit2x Final Steps (bitcoin-segwit2x list, November 8, 2017, archived): 'we are suspending our plans for the upcoming 2MB upgrade', for lack of sufficient consensus", url: "https://www.learnbitcoin.com/archive/lists/segwit2x/t/2017/segwit2x-final-steps#m-e7b6eb8c" }
relatedTerms:
  - airdrop-btc-fork
  - bitcoin-cash
  - chain-flag-day
  - fork
  - fork-detection
  - fork-watcher
  - reorg-reorganization
  - soft-fork
  - double-spend
  - replay-attack
  - bip-50
  - bip-66
  - bip-148-uasf
  - segwit2x
  - bitcoin-sv-bsv
  - block-size-war
sameAs:
  - "https://en.wikipedia.org/wiki/Fork_(blockchain)"
  - "https://www.wikidata.org/wiki/Q48893562"
  - "https://en.wikipedia.org/wiki/Bitcoin_Cash"
liveWidget: ~
---

A chain split is what happens when Bitcoin's nodes stop agreeing on one chain of blocks and start following two. Both chains share every block up to the point of disagreement and nothing after it. A software bug can cause a split by accident, and a rule change that only part of the network accepts can cause one on purpose.

## How a split happens

Every [node](/glossary/node) checks each new block against the rules it enforces and ignores any block that fails. A split begins when one group of nodes accepts a block that another group rejects. Miners in the first group build on that block, miners in the second build on the block before it, and there are now two chains. A bitcoin.org notice of July 2017 described it as "when a portion of Bitcoin's nodes run software that another portion of nodes are not fully compatible with."

The short forks of normal operation are a different thing. Two miners find a block at nearly the same moment, nobody disagrees about the rules, and nodes on the shorter branch soon switch over in a [reorg](/glossary/reorg-reorganization). In a chain split, a node that rejects a block will not follow the chain built on it, however long that chain grows.

## Splits by accident

Three accidental splits stand out, and all three healed.

- **August 2010.** [A bug](/rabbit-hole/inflation-bug-postmortem) let block 74,638 create 184 billion BTC. Patched nodes started a new chain without that block, and about 15 hours later it passed the bad one, rolling back 53 blocks.
- **March 2013.** Version 0.8 replaced the database under the node software and, without anyone knowing, removed a limit that older versions had been enforcing. One large block split old nodes from new for 7 hours 41 minutes. Miners with most of the hash power then abandoned their own 25-block chain so that the chain older nodes could follow would overtake it.
- **July 2015.** A new rule on signature encoding, [BIP 66](/glossary/bip-66), had just come into force when a miner that had not upgraded produced a block that broke it. Roughly half of the network's hash rate was mining without fully checking blocks and built on top of it. The invalid chain reached six blocks before the valid one overtook it.

## Splits on purpose

A [hard fork](/glossary/fork) that only part of the network adopts produces a split meant to last. Users who validate two different sets of rules, says [BIP 99](https://github.com/bitcoin/bips/blob/master/bip-0099.mediawiki), "will end up following 2 different chains for at least some time, maybe forever."

[Bitcoin Cash](/glossary/bitcoin-cash) is the best-known case. It left on August 1, 2017, at the end of the [block size war](/glossary/block-size-war), to allow much bigger blocks. Its specification required the first block after the fork to be larger than 1,000,000 bytes, which the original chain's 1 MB limit did not allow, so the new chain could never reorganize back onto the old one. The original chain kept the overwhelming majority of the mining power and the name Bitcoin. Today BCH still exists as a separate network with a few tenths of a percent of Bitcoin's hash rate. In November 2018 Bitcoin Cash split in its turn, when [Bitcoin SV](/glossary/bitcoin-sv-bsv) left it with 128 MB blocks.

Two other splits were feared in 2017 and never came. The rule in [BIP 148](/glossary/bip-148-uasf) was already being met when its deadline arrived, and the [SegWit2x](/glossary/segwit2x) hard fork was called off that November.

## What happens to your coins

A split that lasts copies the whole record up to the fork, so anyone who held bitcoin before it holds the same amount on both chains, under the same [private keys](/glossary/private-key). A US tax memo on the 2017 fork describes a holder whose address then held 1 bitcoin and 1 Bitcoin Cash, and an exchange customer who could do nothing with the new coins until the exchange chose to support them.

A transaction that is valid on both chains can be copied from one to the other in a [replay attack](/glossary/replay-attack), and Bitcoin Cash required a new signature format to prevent that.

While a split is unresolved, confirmations mean little. The bitcoin.org notice warned that a payment "can disappear from your wallet at any point up until the situation is resolved," however many confirmations it shows, and that "software claiming to split your coins can also steal them." In the 2013 split a confirmed payment was [double-spent](/glossary/double-spend) when its chain was abandoned.

## Questions people ask

### What is a chain split?

It is the point where Bitcoin's nodes stop following one chain of blocks and follow two, because they disagree about which blocks are valid. Some splits end within hours when one chain is abandoned, and a deliberate one can be permanent.

### What is the difference between a chain split and a fork?

"Fork" is the broader word. It can mean a change to the rules, either a [soft fork](/glossary/soft-fork) or a hard fork, or any moment when the chain briefly has two tips. A chain split is one possible result: two chains that both keep going because their nodes enforce different rules.

### Has Bitcoin ever split?

Yes. Accidents split it briefly in August 2010, March 2013 and July 2015, and each time one chain was abandoned within a day. On August 1, 2017, a group left on purpose and started Bitcoin Cash, a split that never closed. On August 8, 2026, nodes running the Bitcoin Knots releases that enforce BIP-110 rejected block 961,632 and split off onto a chain of their own, which stalled; the [Bitcoin Knots](/glossary/bitcoin-knots) entry has the account.

### What happens to my coins in a chain split?

Coins you held before the split exist on both chains if both survive, and the same keys control them. If a custodian holds your coins, the custodian decides whether you get the new ones. While it is going on, do not trust confirmations, because a payment on the chain that loses is undone.

[The 2013 Chain Fork](/rabbit-hole/2013-chain-fork) follows an accidental split hour by hour, and [The Block Size War](/rabbit-hole/block-size-war) tells the story behind Bitcoin Cash.

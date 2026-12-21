---
title: "Inflation Bug"
searchTitle: "Inflation Bug: CVE-2018-17144 and the 2010 Value Overflow"
searchDescription: "An inflation bug is a software flaw that lets someone create bitcoin the rules do not allow. The 2010 overflow, CVE-2018-17144, and how nodes audit supply."
slug: inflation-bug
draft: false
updated: "2026-12-21"
shortDefinition: "A flaw in Bitcoin node software that would let someone create coins the rules do not allow. One was used in 2010 and undone; one was fixed unused in 2018."
keyTakeaways:
  - "An inflation bug lets someone create bitcoin outside the issuance schedule, because nodes fail to reject the block that does it"
  - "On August 15, 2010, block 74,638 created about 184 billion BTC; a fix came out within hours and the chain holding those coins was abandoned the next day"
  - "CVE-2018-17144, fixed in September 2018, could have let a miner spend one coin twice inside a single transaction; no attempt to use it is known"
  - "Anyone with a full node can audit the supply: gettxoutsetinfo adds up every unspent coin"
sources:
  - { label: "Inflation Bug Postmortem rabbit hole", url: "https://www.learnbitcoin.com/rabbit-hole/inflation-bug-postmortem" }
  - { label: "Bitcoin Core - Disclosure of CVE-2018-17144 (September 20, 2018)", url: "https://bitcoincore.org/en/2018/09/20/notice/" }
  - { label: "NVD - CVE-2018-17144", url: "https://nvd.nist.gov/vuln/detail/CVE-2018-17144" }
  - { label: "Bitcoin Core 0.15.2 release notes - the older-branch patch (September 28, 2018)", url: "https://bitcoincore.org/en/releases/0.15.2/" }
  - { label: "NVD - CVE-2010-5139, the 2010 value overflow", url: "https://nvd.nist.gov/vuln/detail/CVE-2010-5139" }
  - { label: "Bitcoin Core 0.16.3 release notes (September 18, 2018): 'A denial-of-service vulnerability exploitable by miners has been discovered in Bitcoin Core versions 0.14.0 up to 0.16.2'; the fix is listed as 'Fix crash bug with duplicate inputs within a transaction'", url: "https://bitcoincore.org/en/releases/0.16.3/" }
  - { label: "Bitcoin Core 0.14.0 release notes - published March 8, 2017, the first version with the flaw", url: "https://bitcoincore.org/en/releases/0.14.0/" }
  - { label: "Bitcoin Core 0.15.0 release notes - published September 14, 2017, the first version in which the flaw could create coins", url: "https://bitcoincore.org/en/releases/0.15.0/" }
  - { label: "awemany - 600 Microseconds (September 21, 2018, Wayback Machine): the account of 'the Bitcoin Cash and Bitcoin Unlimited developer who discovered CVE-2018-17144', who came across it in the Bitcoin ABC code base and traced it to Bitcoin Core", url: "https://web.archive.org/web/20181225025216/https://medium.com/@awemany/600-microseconds-b70f87b0b2a6" }
  - { label: "BitcoinTalk - Strange block 74638, opened by Jeff Garzik (August 15, 2010): the block as first reported, with two outputs of about 92.2 billion BTC", url: "https://bitcointalk.org/index.php?topic=822.0" }
  - { label: "BitcoinTalk - overflow bug SERIOUS (August 15, 2010): 'It uses an integer overflow to make a negative total transaction'; Satoshi Nakamoto's draft of the fix, which rejects an output or a total above 21 million BTC", url: "https://bitcointalk.org/index.php?topic=823.0" }
  - { label: "BitcoinTalk - Satoshi Nakamoto, Version 0.3.10 - block 74638 overflow PATCH! (August 15, 2010, last edited August 16): 'Version 0.3.10 patches the block 74638 overflow bug'; 'The good block chain has overtaken the bad block chain'", url: "https://bitcointalk.org/index.php?topic=827.0" }
  - { label: "Bitcoin source, SVN rev 132 - fix for block 74638 overflow output transaction (Satoshi Nakamoto, August 15, 2010): adds MAX_MONEY, 21 million BTC, and rejects an output or a transaction total above it", url: "https://github.com/bitcoin/bitcoin/commit/d4c6b90ca3f9b47adb1b2724a0c3514f80635c84" }
  - { label: "Bitcoin Wiki - Value overflow incident: the name the August 2010 event goes by", url: "https://en.bitcoin.it/wiki/Value_overflow_incident" }
  - { label: "Bitcoin Core source - src/consensus/tx_check.cpp: the checks for overflow output values ('see CVE-2010-5139') and for duplicate inputs ('see CVE-2018-17144'), whose absence 'will result in either a crash or an inflation bug'", url: "https://github.com/bitcoin/bitcoin/blob/master/src/consensus/tx_check.cpp" }
  - { label: "Bitcoin Core source - src/consensus/tx_verify.cpp, CheckTxInputs: inputs must exist and be unspent (bad-txns-inputs-missingorspent) and must be worth at least the outputs (bad-txns-in-belowout)", url: "https://github.com/bitcoin/bitcoin/blob/master/src/consensus/tx_verify.cpp" }
  - { label: "Bitcoin Core source - src/validation.cpp: GetBlockSubsidy starts at 50 BTC and halves every 210,000 blocks; a coinbase that claims more than the fees plus the subsidy is rejected as bad-cb-amount", url: "https://github.com/bitcoin/bitcoin/blob/master/src/validation.cpp" }
  - { label: "ChainQuery - gettxoutsetinfo, from the Bitcoin Core node powering ChainQuery (snapshot of December 21, 2026, 18:07 UTC, at block 981,094: total_amount 20,128,191.69143629 BTC, total_unspendable_amount 230.18356371 BTC), with Bitcoin Core's help text for each field", url: "https://chainquery.com/rpc/gettxoutsetinfo" }
  - { label: "BIP 42 - A finite monetary supply for Bitcoin, by Pieter Wuille (assigned April 1, 2014): the subsidy code as written would have repeated its cycle every 64 halvings", url: "https://github.com/bitcoin/bips/blob/master/bip-0042.mediawiki" }
relatedTerms:
  - bip-42
  - block-reward
  - block-subsidy
  - disinflation
  - halving-halvening
  - inflation
  - mining-subsidy
  - double-spend
  - chain-split
  - reorg-reorganization
  - full-node
  - utxo-unspent-transaction-output
liveWidget: ~
---

An inflation bug is a flaw in Bitcoin's node software that would let someone create coins the rules do not allow. Bitcoin's supply follows a schedule that every node enforces, and a bug of this kind is a hole in that enforcement. There have been two serious ones. In August 2010 a transaction created about 184 billion BTC before the chain holding it was abandoned, and in September 2018 a second flaw was fixed before anyone is known to have used it.

## What the rules are meant to stop

New bitcoin is supposed to come from one place: the [block subsidy](/glossary/block-subsidy), paid to miners on a fixed schedule. Nodes hold that line with checks on every block: a transaction may not pay out more than it takes in, a coin may be spent only once, and a miner may claim no more than the subsidy plus the block's fees. An inflation bug is a case where one of those checks fails and nodes accept a block they should have refused.

## August 2010: the value overflow incident

On August 15, 2010, block 74,638 carried a transaction with two outputs of 92,233,720,368.54 BTC each, about 184 billion BTC in all. The software added up a transaction's outputs in a number format with a ceiling, and these two pushed the sum past it, so that it wrapped around to a negative number. The total was only compared with what the transaction took in, and a negative total passed.

About an hour later Jeff Garzik posted the block on the BitcoinTalk forum under the title "Strange block 74638". Satoshi Nakamoto posted a draft fix that evening and announced version 0.3.10 a few hours later. The fix rejects any output, and any transaction total, above 21 million BTC. Nodes running it refused block 74,638 and built a new chain from the block before it. The next day that chain overtook the other, and the 184 billion coins went with the abandoned one.

The flaw is catalogued as CVE-2010-5139, and the check Satoshi added is still in Bitcoin Core.

## September 2018: CVE-2018-17144

The second bug concerned a transaction that lists the same coin as an input twice, a [double spend](/glossary/double-spend) inside one transaction. Nodes had tested for that since 2012. A speed-up in version 0.14 (March 2017) dropped the test from block validation, and a node that met such a block crashed. Version 0.15 (September 2017) changed the code again, and from then until version 0.16.2 a node would accept the block if the coin being spent twice came from an earlier block. Bitcoin Core's disclosure says: "This could allow a miner to inflate the supply of Bitcoin as they would be then able to claim the value being spent twice."

It was reported on September 17, 2018, as a bug that crashed nodes, to developers of Bitcoin Core and of two Bitcoin Cash node projects. The reporter was a Bitcoin Cash developer who later wrote about it under the name awemany. Within three hours the Bitcoin Core developers had worked out that it could also create coins, and version 0.16.3 came out the next day. Its release notes speak only of a "denial-of-service vulnerability exploitable by miners". The developers held back the worse half to give people time to upgrade and published the full account on September 20, when they believed more than half of the hash rate was on patched nodes. The disclosure adds: "We are unaware of any attempts to exploit this vulnerability."

## How anyone would notice

Every [full node](/glossary/full-node) re-checks every block, which catches an invalid block unless the check itself is broken. For that case there is a second test: count the coins. Bitcoin Core's [`gettxoutsetinfo`](https://chainquery.com/rpc/gettxoutsetinfo) command adds up every unspent output the node holds.

On December 21, 2026, at block 981,094, the Bitcoin Core node powering ChainQuery reported 20,128,191.69143629 BTC in unspent outputs and a further 230.18356371 BTC permanently excluded from that set, such as rewards miners never claimed and outputs that can never be spent. The two figures add up to 20,128,421.875 BTC, exactly what the subsidy schedule allows for the 981,095 blocks up to that height. Coins created outside the schedule would make the sum come out too high.

## Questions people ask

### What is an inflation bug?

It is a software flaw that lets someone create bitcoin outside the issuance schedule, because nodes wrongly accept the block that does it. It has nothing to do with the planned release of new coins to miners, or with [inflation](/glossary/inflation) in prices.

### Has Bitcoin ever had an inflation bug?

Yes, two that mattered. In August 2010 one was used, and the chain holding the coins it created was abandoned the next day. In 2018 one was found and fixed with no known attempt to use it. A third, which would have restarted the subsidy schedule after 64 halvings, was removed in 2014 by [BIP 42](/glossary/bip-42).

### What was CVE-2018-17144?

It was a bug in Bitcoin Core versions 0.14.0 to 0.16.2 that let a block contain a transaction spending the same coin twice. From version 0.15.0 a miner could have used it to create coins. It was reported on September 17, 2018, and fixed in version 0.16.3 the next day.

### What was the value overflow incident?

It is the name given to the events of August 15, 2010, when block 74,638 created about 184 billion BTC through an arithmetic overflow. A fixed version was released within hours, and nodes running it built a new chain without the block.

### How would anyone notice an inflation bug?

In 2010 a person noticed, by reading a block and seeing an impossible amount. Any node can also add up all unspent coins with `gettxoutsetinfo` and compare the total with what the schedule allows at that height.

[The Inflation Bug Postmortem](/rabbit-hole/inflation-bug-postmortem) follows the August 2010 incident hour by hour, and [The Supply Schedule](/rabbit-hole/supply) explains the cap those checks protect.

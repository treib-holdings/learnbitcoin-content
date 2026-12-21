---
title: "Fee Rate Escalation"
searchTitle: "Bitcoin Fee Spikes: Why Fees Jump and What You Can Do"
searchDescription: "Why Bitcoin transaction fees spike, when they were highest (December 2017 and April 2024), how long past spikes lasted, and what to do when fees are high."
slug: fee-rate-escalation
draft: false
updated: "2026-12-21"
shortDefinition: "This glossary's label for a fee spike: a sharp rise in Bitcoin fee rates when more transactions are waiting than the next blocks can hold."
keyTakeaways:
  - "Fee rate escalation is this glossary's label; the usual words are fee spike"
  - "A spike starts when transactions arrive faster than blocks can take them, or when blocks slow down"
  - "The two highest days on record are April 20, 2024 and December 22, 2017, at about 9.7 BTC of fees per block"
  - "Past spikes lasted from hours to weeks"
  - "During one you can wait, bump a stuck payment with RBF or CPFP, batch payments, or pay over Lightning"
sources:
  - { label: "Bitcoin Core 31 - chainparams.cpp (mainnet target block spacing 10 * 60 seconds)", url: "https://github.com/bitcoin/bitcoin/blob/31.x/src/kernel/chainparams.cpp" }
  - { label: "BIP 141 - Segregated Witness (block weight must be at most 4,000,000)", url: "https://github.com/bitcoin/bips/blob/master/bip-0141.mediawiki" }
  - { label: "mempool.space - block sizes and weights chart (blocks averaged 1.58 MB over the year to October 10, 2026)", url: "https://mempool.space/graphs/mining/block-sizes-weights#1y" }
  - { label: "mempool.space - block 500,521 (December 22, 2017), median fee rate about 1,403 sat/vB", url: "https://mempool.space/block/0000000000000000000bfa75b9bc2ecd104386e7b6877a5fedd8a791469f3a99" }
  - { label: "mempool.space - block 679,911 (April 20, 2021), median fee rate about 297 sat/vB", url: "https://mempool.space/block/000000000000000000070952c63ed60c8df6026314571123bdd655bd73d57049" }
  - { label: "ordinals.com - inscription 0, the first inscription (block 767,430, December 14, 2022)", url: "https://ordinals.com/inscription/0" }
  - { label: "ord pull request 1342 - Update inscriptions guide for mainnet (merged January 23, 2023)", url: "https://github.com/ordinals/ord/pull/1342" }
  - { label: "ordinals.com - block 788,763 (May 8, 2023): 2,494 inscriptions among 4,293 transactions", url: "https://ordinals.com/block/788763" }
  - { label: "mempool.space - block 788,763 (May 8, 2023), median fee rate about 683 sat/vB", url: "https://mempool.space/block/00000000000000000000a2ebd1f41ec71b7864162216279406c47c6429783f01" }
  - { label: "Ordinals docs - Runes specification (activates on block 840,000)", url: "https://docs.ordinals.com/runes/specification.html" }
  - { label: "mempool.space - block 840,002, first block over 500 sat/vB median after the April 20, 2024 halving", url: "https://mempool.space/block/00000000000000000002c0cc73626b56fb3ee1ce605b0ce125cc4fb58775a0a9" }
  - { label: "mempool.space - block 840,064 (11:00 UTC April 20, 2024), last of the run over 500 sat/vB", url: "https://mempool.space/block/00000000000000000001289854c5bbc59c15dc0d0e73ba477222aa8f7da90e04" }
  - { label: "mempool.space API - average fees per block, one point per UTC day since 2009 (read December 21, 2026): the two highest days are April 20, 2024, avgFees 967,473,419 sats, and December 22, 2017, avgFees 965,126,760 sats; April 19, 21 and 25, 2024: 77,445,463, 245,768,234 and 73,908,933 sats; every day from December 19 to December 30, 2017 is above 470,000,000 sats, and every day from then to January 18, 2018 above 300,000,000", url: "https://mempool.space/api/v1/mining/blocks/fees/all" }
  - { label: "ChainQuery - getblockstats, run against the Bitcoin Core node powering ChainQuery for blocks 840,000 to 840,070 (read December 21, 2026, 21:53 UTC): the 50th-percentile fee rate was 100 sat/vB in block 840,001 and 543 in 840,002, stayed above 500 in every block through 840,064 (555) and was 495 in 840,065; the highest was 2,879, in block 840,005 (01:00 UTC); also block 500,521: 1,403; block 679,911: 297; block 788,763: 682", url: "https://chainquery.com/rpc/getblockstats" }
  - { label: "mempool.space API - the block at a given time: block 679,422 was the last before 00:00 UTC on April 16, 2021, and block 680,066 the last before 00:00 UTC on April 22 (the same call with timestamp 1619049600), which is 644 blocks in six days", url: "https://mempool.space/api/v1/mining/blocks/timestamp/1618531200" }
  - { label: "ChainQuery - getblock for block 788,763, run against the Bitcoin Core node powering ChainQuery (read December 21, 2026): 2,494 of the block's 4,293 transactions carry an ord inscription envelope in a witness", url: "https://chainquery.com/rpc/getblock" }
  - { label: "Michael Folkson - bitcoin-dev list, May 8, 2023 (archived), in the thread on rejecting non-standard Taproot transactions: 'Fee spikes aren't fun especially for some Lightning use cases'; closing a Lightning channel during a protracted fee spike means paying an on-chain fee", url: "https://www.learnbitcoin.com/archive/t/2023/should-we-as-developers-reject-non-standard-taproot-transactions-from-full-nodes#m-0c111038" }
  - { label: "Bitcoin Core 31 - node/miner.cpp (the block assembler adds mempool groups from the highest fee rate down)", url: "https://github.com/bitcoin/bitcoin/blob/31.x/src/node/miner.cpp" }
  - { label: "Bitcoin Optech - Replace-by-fee (topic page): a node policy that lets an unconfirmed transaction be replaced by one that spends at least one of the same inputs and pays a higher fee", url: "https://bitcoinops.org/en/topics/replace-by-fee/" }
  - { label: "Bitcoin Core - doc/policy/mempool-replacements.md: 'Full replace-by-fee is the default policy as of v28.0'", url: "https://github.com/bitcoin/bitcoin/blob/master/doc/policy/mempool-replacements.md" }
  - { label: "Bitcoin Core 28.0 release notes (October 2, 2024): the default of -mempoolfullrbf changed from 0 to 1", url: "https://bitcoincore.org/en/releases/28.0/" }
  - { label: "Bitcoin Optech - Child pays for parent (topic page): a user spends an output of a low-feerate unconfirmed transaction in a child with a high feerate, to encourage miners to include both", url: "https://bitcoinops.org/en/topics/cpfp/" }
  - { label: "Bitcoin Optech - Payment batching (topic page): several payments in one transaction split its cost, 'reducing the average cost per payment'", url: "https://bitcoinops.org/en/topics/payment-batching/" }
  - { label: "BOLT 0 - Lightning is 'a layer-2 protocol for off-chain bitcoin transfer by mutual cooperation, relying on on-chain transactions for enforcement if necessary'; a channel holds bitcoin locked up on the Bitcoin network", url: "https://github.com/lightning/bolts/blob/master/00-introduction.md" }
  - { label: "Bitcoin Optech - Transaction size calculator (one input and two outputs: 140.5 vbytes with P2WPKH, 154 with P2TR, 226 bytes with P2PKH)", url: "https://bitcoinops.org/en/tools/calc-size/" }
  - { label: "LearnBitcoin - Who Pays the Miners? (rabbit hole): block 840,000 collected 37.6 BTC in fees, and for 104 blocks in a row from the halving the fees were larger than the new coins", url: "https://www.learnbitcoin.com/rabbit-hole/who-pays-the-miners" }
relatedTerms:
  - absolute-fee
  - accelerator
  - bip-125-replace-fee
  - estimated-confirmation-blocks
  - fee-bumping
  - fee-estimation
  - fee-floor
  - fee-sniping
  - replace-fee-rbf
  - transaction
  - transaction-fee
  - full-rbf
  - mempool
  - batch-transaction
  - inscriptions
  - lightning-network
liveWidget: ~
---

Fee rate escalation is this glossary's label for what is usually called a fee spike: a sharp rise in the [fee rate](/glossary/transaction-fee) a Bitcoin transaction has to pay to be confirmed soon. It happens when more transactions are waiting than the next blocks can hold, and senders in a hurry outbid one another. The phrase does not appear in the archive of the bitcoin-dev mailing list, where developers write "fee spike".

## Why fees spike

Bitcoin produces one block roughly every 10 minutes, with a ceiling of 4 million weight units per block. That ceiling is fixed by consensus and doesn't expand under load. In the year to October 2026, blocks averaged about 1.6 MB of transaction data. Miners fill each block from the highest fee rate down, so when transactions arrive faster than blocks can take them, the [mempool](/glossary/mempool) grows and the rate needed to get into the next block climbs.

Slow blocks do the same thing from the other side. In the six days from April 16 to April 21, 2021, miners found 644 blocks, about 107 a day where the ten-minute target implies 144. The median fee rate of block 679,911, on April 20, came close to 300 sat/vB.

## Spikes on record

- **December 2017.** At the peak, the median fee rate in some blocks passed 1,400 sat/vB (block 500,521 on December 22). Blocks that day collected 9.65 BTC in fees on average.
- **May 2023.** The first [inscription](/glossary/inscriptions) went into a block on December 14, 2022, and the ord software updated its inscription guide for mainnet in January 2023. Inscriptions then competed with payments for block space. On May 8, 2023, block 788,763 carried 2,494 inscriptions among its 4,293 transactions, and its median fee rate was about 680 sat/vB.
- **April 20, 2024.** The Runes token protocol switched on at block 840,000, the same block as the [halving](/glossary/halving-halvening). Two blocks later the median fee rate in mined blocks passed 500 sat/vB and stayed above it for nearly 11 hours straight, reaching 2,879 sat/vB in block 840,005. Blocks that day averaged 9.67 BTC in fees, the highest daily figure in mempool.space's record, just ahead of December 22, 2017.

## How long they last

It has ranged from hours to weeks. In April 2024, block medians stayed above 500 sat/vB for under 11 hours. Blocks averaged 9.67 BTC in fees that day, 2.46 the next and 0.74 five days after the spike, about what they had collected the day before it. December 2017 was slower to clear. The daily average stayed above 4.7 BTC per block for twelve days in a row, from December 19 to December 30, and above 3 BTC until January 19, 2018.

Nothing in those numbers says how long the next one will run.

## What you can do when fees are high

- **Wait, if the payment is not urgent.** Every spike listed above passed.
- **Bump a stuck payment.** With [replace-by-fee](/glossary/replace-fee-rbf) the sender swaps the transaction for one that pays more. Since version 28.0 (October 2024), Bitcoin Core nodes accept such a replacement by default whether or not the first version was marked replaceable, which is called [full RBF](/glossary/full-rbf). With child-pays-for-parent, someone who controls an output of the stuck transaction spends it at a high fee, and a miner has to confirm both to collect. [Fee bumping](/glossary/fee-bumping) covers the choice.
- **Batch.** Paying several people in [one transaction](/glossary/batch-transaction) splits its cost among them.
- **Use Lightning for small payments.** A payment inside an open channel is made off-chain. Opening or closing a channel still takes an on-chain transaction, and a spike is an expensive time for one.
- **Spend from a newer kind of address.** A payment with one input and two outputs takes 140.5 vB from a native SegWit address and 226 from a legacy one, so it costs over a third less at any fee rate.

## Questions people ask

### Why do Bitcoin fees spike?

The space in a block is fixed, while the number of people who want it changes from hour to hour. When more transactions are waiting than the next blocks can hold, miners take the best-paying first and everyone who wants in soon has to outbid the rest. The same happens when blocks arrive more slowly than usual.

### When were Bitcoin fees highest?

By fees collected per block, the two highest days on record are April 20, 2024, when blocks averaged 9.67 BTC, and December 22, 2017, at 9.65 BTC. The median fee rate reached 2,879 sat/vB in block 840,005 on the first of those days and 1,403 sat/vB in block 500,521 on the second.

### How long do fee spikes last?

There is no fixed length. The April 2024 spike held block medians above 500 sat/vB for under 11 hours, and five days later blocks were collecting no more in fees than before it. In December 2017 fees per block stayed above 4.7 BTC for twelve days and above 3 BTC for a month.

### What can I do when fees are high?

The cheapest answer is to wait, when the payment is not urgent. If it is already sent and stuck, raise its fee with replace-by-fee, or have the recipient spend the incoming coins at a higher fee. Small payments can go over Lightning if you already have a channel open.

[The Mempool](/rabbit-hole/mempool) shows the queue a spike builds up in, and [Who Pays the Miners?](/rabbit-hole/who-pays-the-miners) counts the fees of April 20, 2024 block by block. ChainQuery's [fee pressure report](https://chainquery.com/reports/fee-pressure) shows the rates right now.

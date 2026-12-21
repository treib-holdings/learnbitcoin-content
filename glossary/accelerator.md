---
title: "Accelerator"
searchTitle: "What Is a Bitcoin Transaction Accelerator? Do They Work?"
searchDescription: "A transaction accelerator pays a mining pool to confirm a stuck Bitcoin transaction. How it works, what it costs, and how to raise the fee yourself first."
slug: accelerator
draft: false
updated: "2026-12-21"
shortDefinition: "A service that takes payment to get a stuck Bitcoin transaction confirmed sooner, by paying a mining pool directly to include it in the pool's next block."
keyTakeaways:
  - "A transaction confirms sooner only when a miner is paid more, in the transaction's own fee or on the side"
  - "An accelerator pays one mining pool on the side, so it helps only when that pool finds a block"
  - "Replace-by-fee and child-pays-for-parent raise the fee in the open, where every miner sees it"
  - "An accelerator needs only the transaction ID, never seed words or private keys"
sources:
  - { label: "Bitcoin Optech - Out-of-band fees (topic page): payments made directly to a specific miner, or group of miners, in exchange for confirming one or more transactions, as against the in-band fee implied by the difference between a transaction's input and output value; the example of Alice, unable to use either RBF or CPFP, who contacts a miner directly and pays them; paying miners who control 55% of hashrate gives a 99% chance of confirmation within 6 blocks, 1 - (1 - 0.55)**6; consistent use of out-of-band fees weakens Bitcoin's censorship resistance, because small miners do not get the same opportunity to earn fees as large ones", url: "https://bitcoinops.org/en/topics/out-of-band-fees/" }
  - { label: "ChainQuery - prioritisetransaction, the help text of the Bitcoin Core RPC call: 'Accepts the transaction into mined blocks at a higher (or lower) priority'; its arguments are a transaction id and a fee_delta in satoshis; 'The fee is not actually paid, only the algorithm for selecting transactions into a block considers the transaction as it would have paid a higher (or lower) fee'", url: "https://chainquery.com/rpc/prioritisetransaction" }
  - { label: "Bitcoin Optech Newsletter #250 (May 10, 2023), Bitcoin Core PR Review Club: one reason a miner might prioritize a transaction is to account for an out-of-band transaction fee payment; the transaction is then treated as if it has a higher fee when the miner chooses what to include in its block template", url: "https://bitcoinops.org/en/newsletters/2023/05/10/" }
  - { label: "Bitcoin Optech Newsletter #284 (January 10, 2024): with fees paid inside transactions, a miner with 10% of total hashrate has a 10% chance of capturing a next-block fee and a miner with 1% has a 1% chance; fees paid directly to miners break that property", url: "https://bitcoinops.org/en/newsletters/2024/01/10/" }
  - { label: "Messias, Alzayat, Chandrasekaran, Gummadi, Loiseau and Mislove - Selfish & Opaque Transaction Ordering in the Bitcoin Blockchain: The Case for Chain Neutrality (ACM IMC '21, November 2021), section 5.4 and appendix G: many large mining pool operators take side-channel payments on their websites from users who want to 'accelerate' a confirmation; the acceleration services of 5 large mining pools examined; for 23,341 of the 26,332 unconfirmed transactions in a mempool snapshot of November 24, 2020, one pool's acceleration fee was on average 566.3 times and on median 116.64 times higher than the transaction fees; had users put the acceleration fee into the public fee, every miner would have included the transaction with the highest priority; a pool keeps the fee even if another miner mines the transaction", url: "https://arxiv.org/pdf/2110.11740" }
  - { label: "Bitcoin Core documentation - Mempool Replacements (doc/policy/mempool-replacements.md): a replacement must pay an absolute fee of at least the sum paid by the transactions it replaces, plus enough to pay for its own bandwidth at the incremental relay feerate; full replace-by-fee is the default policy as of v28.0, and signaling is no longer required", url: "https://github.com/bitcoin/bitcoin/blob/master/doc/policy/mempool-replacements.md" }
  - { label: "Bitcoin Core 28.0 release notes (published October 2, 2024): the default value of the -mempoolfullrbf option changed from 0 to 1; transactions with a feerate that is too low are opportunistically paired with their child transactions and submitted as a package", url: "https://bitcoincore.org/en/releases/28.0/" }
  - { label: "ChainQuery - bumpfee, the help text of the Bitcoin Core wallet RPC call: 'Bumps the fee of a transaction T, replacing it with a new transaction B'; the additional fee is paid by reducing change outputs or adding inputs", url: "https://chainquery.com/rpc/bumpfee" }
  - { label: "Bitcoin Core 31 - src/qt/transactionview.cpp: the right-click menu of the wallet's transaction list has the entry 'Increase transaction fee', which calls the fee bump", url: "https://github.com/bitcoin/bitcoin/blob/31.x/src/qt/transactionview.cpp" }
  - { label: "Bitcoin Optech - Child pays for parent (CPFP) (topic page): a user spends an output of a low-feerate unconfirmed transaction in a child transaction with a high feerate, to encourage miners to include both in a block; the parent must appear in the chain before the child", url: "https://bitcoinops.org/en/topics/cpfp/" }
  - { label: "Bitcoin Core documentation - Package Mempool Accept (doc/policy/packages.md): package feerate is the total fees divided by the total virtual size of the transactions in the package; with a mempool minimum of 5 sat/vB, a 1 sat/vB parent with a high-feerate child may be accepted if submitted as a package, 'CPFP within a package'", url: "https://github.com/bitcoin/bitcoin/blob/master/doc/policy/packages.md" }
  - { label: "Bitcoin Core 31 - src/kernel/mempool_options.h: DEFAULT_MEMPOOL_EXPIRY_HOURS is 336, the default for -mempoolexpiry, the expiration time for mempool transactions in hours", url: "https://github.com/bitcoin/bitcoin/blob/31.x/src/kernel/mempool_options.h" }
  - { label: "LearnBitcoin - The Mempool (rabbit hole): a miner earns the most by including the highest-fee-per-byte transactions first; a transaction is unconfirmed until a miner includes it in a block; the coins a dropped transaction tried to spend stay unspent and under the same keys; CPFP needs whoever controls an output of the stuck transaction, the recipient or the sender through a change output", url: "https://www.learnbitcoin.com/rabbit-hole/mempool" }
relatedTerms:
  - fee-bumping
  - fee-estimation
  - fee-rate-escalation
  - fee-sniping
  - replace-fee-rbf
  - transaction
  - transaction-fee
  - mempool
  - mining-pool
  - full-rbf
  - bip-125-replace-fee
liveWidget: ~
---

A Bitcoin transaction accelerator is a service that takes payment to get a stuck transaction confirmed sooner. The money goes to a mining pool, which agrees to put the transaction in the next block it finds. Nothing else makes a transaction confirm faster: a miner has to be paid more, either through a higher fee that every miner can see or through a payment on the side.

## Why a transaction gets stuck

A [transaction](/glossary/transaction) waits in nodes' [mempools](/glossary/mempool) until a miner puts it in a block. Miners earn the most by taking the transactions that pay the highest [fee](/glossary/transaction-fee) for the space they use, so one with a low fee rate can sit unconfirmed for as long as better-paying ones keep arriving. Until a block includes it, the coins stay where they were.

## How an accelerator works

Developers call the side payment an out-of-band fee. Bitcoin Optech describes such fees as "payments made directly to a specific miner (or group of miners) in exchange for confirming one or more transactions".

You give the service the transaction's ID and pay what it asks. The pool then tells its own node to rank the transaction as if it paid more. Bitcoin Core has a command for this, [`prioritisetransaction`](https://chainquery.com/rpc/prioritisetransaction), whose help text reads: "The fee is not actually paid, only the algorithm for selecting transactions into a block considers the transaction as it would have paid a higher (or lower) fee."

Only the pool that was paid moves the transaction up. Every other miner still sees the original fee. So the payment helps only when that pool finds a block, and a pool's chance of finding the next one matches its share of the network's hash rate. In Optech's example, paying miners with 55% of the hash rate gives a 99% chance of confirmation within six blocks. By the same formula, a pool with 10% manages it a little under half the time.

## What it costs

A 2021 study of the acceleration services of five large mining pools looked up what one pool would charge for each of more than 23,000 transactions waiting in a mempool on November 24, 2020. The price was on average 566 times higher than the transaction's own fee, and 117 times higher at the median. Its authors point out that if users had put the same money into the public fee, "every miner would have included the transaction with the highest priority." It adds that a pool keeps the acceleration fee even when another miner confirms the transaction first.

## What to try first with your own wallet

A higher fee paid in the open reaches every miner at once. There are two standard ways to add one afterwards, together called [fee bumping](/glossary/fee-bumping).

- **[Replace-by-fee](/glossary/replace-fee-rbf) (RBF).** The sender signs a new version of the payment that pays more in total, and nodes swap it in for the old one. Bitcoin Core's wallet has it as "Increase transaction fee", or the command [`bumpfee`](https://chainquery.com/rpc/bumpfee). Since version 28.0 (October 2024), Bitcoin Core nodes accept a replacement by default whether or not the first transaction was marked as replaceable.
- **Child pays for parent (CPFP).** Whoever controls an output of the stuck transaction spends it in a new transaction with a high fee. A miner can collect that fee only by confirming both. The recipient can do this, and so can a sender who got change back. Bitcoin Core can weigh the pair as a package, so the child's fee counts for both.

You can also wait. By default a Bitcoin Core node drops a transaction that has been in its mempool for 336 hours (two weeks). Its coins stay unspent, and the payment can be made again at a better rate.

An accelerator is for the case that is left, where the sender cannot replace the transaction and nobody can spend its outputs.

## What to watch out for

- **It needs only the transaction ID.** Acceleration never requires seed words, private keys or a connection to your wallet, and a site that asks for any of them is after your coins.
- **Only a miner can put a transaction in a block.** A service that is not a mining pool and does not pay one can only send your transaction to the network again, which leaves its fee as it was.
- **It favors the biggest pools.** Optech warns that regular use of out-of-band fees "weakens Bitcoin's censorship resistance", because the payments go to large miners and small ones miss that income.

## Questions people ask

### What is a Bitcoin transaction accelerator?

A service that charges to get an unconfirmed transaction into a block sooner. The payment goes to a mining pool, which treats the transaction as if it carried a higher fee.

### Do transaction accelerators work?

A paid one can, if a mining pool is behind it. The transaction moves to the front at that pool only, so how soon it confirms depends on how often the pool finds blocks. In the study above, the price was far more than the transaction's own fee.

### How can I speed up a stuck Bitcoin transaction?

If you sent it, use your wallet's fee-bump feature, which replaces the transaction with one that pays more. If you are being paid, spend the unconfirmed coins to yourself with a high fee. Otherwise you can wait: by default a Bitcoin Core node drops the transaction after two weeks, and the coins can be sent again.

### Are free transaction accelerators a scam?

Being free does not make one a scam, but a free service can do little. Unless a mining pool includes your transaction for nothing, its fee and its place in the queue stay the same. Treat any accelerator that asks for seed words or private keys as an attempt at theft.

The [Mempool rabbit hole](/rabbit-hole/mempool) explains how transactions queue by fee rate and what happens to one that waits too long.

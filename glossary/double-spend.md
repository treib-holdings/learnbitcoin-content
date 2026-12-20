---
title: "Double Spend"
searchTitle: "Double Spend: The Problem Bitcoin Was Designed to Solve"
searchDescription: "A double spend is paying the same bitcoin to two recipients. How Bitcoin prevents it, how many confirmations are enough, and the one that got through in 2013."
slug: double-spend
draft: false
updated: "2026-12-20"
shortDefinition: "Spending the same bitcoin twice. Nodes refuse a second spend of a coin, and each confirmation makes a payment harder to reverse."
keyTakeaways:
  - "Every full node rejects a transaction that spends an output already spent on the chain"
  - "Of two conflicting unconfirmed transactions, only the one that gets into a block counts"
  - "Each confirmation cuts the odds that an attacker with a minority of the hash rate can reverse a payment"
  - "An unconfirmed payment can still be replaced by its sender"
sources:
  - { label: "Meni Rosenfeld - Analysis of hashrate-based double spending (2012), Table 1: 0.059% for a 10% attacker and 15.6% for a 30% attacker at six confirmations; section 5 adds that there is nothing special about six confirmations, a figure that assumes an attacker with no more than 10% of the hashrate and an acceptable risk under 0.1%, that six are overkill for casual attackers and powerless against one with much more than 10%, and that no number of confirmations helps against an attacker with more hashrate than the honest network", url: "https://arxiv.org/abs/1402.2009" }
  - { label: "Satoshi Nakamoto - Bitcoin whitepaper (2008), abstract and sections 2, 5 and 11: 'We propose a solution to the double-spending problem using a peer-to-peer network'; the usual answer was a trusted central authority, or mint, that checks every transaction for double spending; the earliest transaction is the one that counts; nodes accept a block only if all transactions in it are valid and not already spent; the chance that an attacker catches up drops exponentially with the number of blocks", url: "https://www.learnbitcoin.com/bitcoin.pdf" }
  - { label: "Bitcoin Core source - src/consensus/tx_verify.cpp, CheckTxInputs: a transaction whose inputs are missing or already spent is rejected with the error bad-txns-inputs-missingorspent", url: "https://github.com/bitcoin/bitcoin/blob/master/src/consensus/tx_verify.cpp" }
  - { label: "Bitcoin Core source - src/qt/transactionrecord.h: 'Number of confirmation recommended for accepting a transaction', RecommendedNumConfirmations, is 6", url: "https://github.com/bitcoin/bitcoin/blob/master/src/qt/transactionrecord.h" }
  - { label: "BIP-125 - Opt-in Full Replace-by-Fee Signaling: replacement lets spenders adjust previously sent transactions to deal with unexpected confirmation delays; a recipient may choose not to treat a replaceable transaction as payment until it has confirmed", url: "https://github.com/bitcoin/bips/blob/master/bip-0125.mediawiki" }
  - { label: "Bitcoin Core documentation - Mempool Replacements: a transaction conflicts with one in the mempool if they spend one or more of the same inputs; a replacement must pay a higher absolute fee; full replace-by-fee is the default policy as of v28.0, and signaling is no longer required", url: "https://github.com/bitcoin/bitcoin/blob/master/doc/policy/mempool-replacements.md" }
  - { label: "Bitcoin Core 28.0 release notes (published October 2, 2024): the default value of the -mempoolfullrbf option changed from 0 to 1", url: "https://bitcoincore.org/en/releases/28.0/" }
  - { label: "LearnBitcoin - The 2013 Chain Fork (rabbit hole), section The double spend: 211.9093 BTC, about $10,000, sent to OKPay and confirmed on the chain that was later abandoned; two replacement transactions confirmed on the surviving chain, in block 225,446; the sender reported the money returned and OKPay wrote 'Yes we resolved this situation'", url: "https://www.learnbitcoin.com/rabbit-hole/2013-chain-fork" }
  - { label: "BIP-50 - March 2013 Chain Fork Post-Mortem: 'at least one large double spend' during the fork; it succeeded most likely because the memory pools were cleared when the mining pool nodes were downgraded", url: "https://github.com/bitcoin/bips/blob/master/bip-0050.mediawiki" }
  - { label: "Bitcoin Core - Disclosure of CVE-2018-17144 (September 20, 2018): a missing check let a block double-spend an output within a single transaction, which a miner could have used to inflate the supply; fixed in 0.16.3 on September 18; 'We are unaware of any attempts to exploit this vulnerability'", url: "https://bitcoincore.org/en/2018/09/20/notice/" }
relatedTerms:
  - bip-30
  - bip-34
  - difficulty
  - double-spend-relay
  - energy-fud
  - full-validation
  - race-attack
  - reorg-reorganization
  - replay-attack
  - spv-simplified-payment-verification
  - transaction-finality
  - transaction
  - utxo-unspent-transaction-output
  - mempool
  - replace-fee-rbf
  - full-rbf
  - proof-work-pow
  - chain-split
  - blockchain
liveWidget: ~
---

A double spend is paying the same bitcoin to two different recipients. A digital coin is only data, and data can be copied, so any electronic cash needs a way to stop its owner from spending one coin twice. It is the central problem Bitcoin was invented to solve: the [whitepaper](/bitcoin.pdf)'s summary describes the system as "a solution to the double-spending problem using a peer-to-peer network."

## How it was handled before Bitcoin

Earlier digital cash projects (DigiCash, e-gold, others) handled double spending by routing every transaction through a central server that maintained a single authoritative ledger. The whitepaper calls that server a mint, "a trusted central authority, or mint, that checks every transaction for double spending," and names its weakness: "the fate of the entire money system depends on the company running the mint."

## How Bitcoin prevents it

Bitcoin replaces the mint with a public record that everyone can check. Every full node keeps the set of unspent outputs ([UTXOs](/glossary/utxo-unspent-transaction-output)) and tests each new transaction against it. Once a UTXO has been spent, no other transaction can use it. A second spend is rejected by every honest node it reaches, and Bitcoin Core's name for the error is `bad-txns-inputs-missingorspent`.

That settles anything already in a block. The harder case is two conflicting transactions that are both unconfirmed, sitting in [mempools](/glossary/mempool). The network needs one agreed order, and the order that counts is the order of the blocks. Whichever of the two a miner includes becomes part of the record, and the other becomes invalid at that moment.

## What confirmations buy

A payment in a block has one confirmation, and every later block adds one. After six confirmations (about an hour), an attacker would have to secretly build a longer replacement chain faster than the honest network extends the real one. Meni Rosenfeld's 2012 analysis puts the odds at about 1 in 1,700 for an attacker with 10% of the global hash rate and about 1 in 6 for one with 30%, and an attacker with more than half is sure to win eventually. Below half, the odds shrink exponentially with each extra confirmation. That is the practical shape of [transaction finality](/glossary/transaction-finality) on Bitcoin.

Six is a convention. Bitcoin Core's graphical wallet has 6 written into its code as the number of confirmations recommended for accepting a transaction, and Rosenfeld writes that there is "nothing special" about the figure: it assumes an attacker with no more than 10% of the hash rate and treats a risk under 0.1% as acceptable.

## Before the first confirmation

An unconfirmed payment has none of that protection. Its sender can sign a second transaction that spends the same coins, pay a higher fee, and have it replace the first in nodes' mempools. This is [replace-by-fee](/glossary/replace-fee-rbf), a feature meant for fixing payments stuck on a low fee. Since version 28.0 (October 2024), Bitcoin Core nodes accept such a replacement by default whether or not the first transaction was marked as replaceable. A merchant who hands over goods on an unconfirmed payment is trusting the customer. Abusing that trust is called a [race attack](/glossary/race-attack).

## The double spend of March 2013

The best-known double spend of a confirmed payment came during the chain fork of March 11 and 12, 2013, when the network was split into two chains for seven hours and forty-one minutes. A BitcoinTalk user had sent 211.9093 BTC, about $10,000 at the time, to the payment processor OKPay, and the payment confirmed on one of the chains. By his own account he sent it before he knew anything was wrong. After reading about the fork he made two new transactions sending the coins to an address of his own, and those confirmed on the other chain. When the first chain was abandoned, the payment to OKPay went with it. He reported the next morning that the money had been returned.

## Questions people ask

### How does Bitcoin prevent double spending?

Every full node tracks which outputs are unspent and rejects any transaction that spends one a second time. When two unconfirmed transactions conflict, only the one that gets into a block counts. Proof-of-work then makes that block expensive to replace: an attacker would have to out-mine the rest of the network.

### Has Bitcoin ever been double-spent?

A confirmed payment has been undone at least once. In March 2013, during a chain fork, a 211.9093 BTC payment to OKPay confirmed on a chain that was later abandoned, while the same coins went to the sender's own address on the chain that survived. A bug fixed in September 2018 (CVE-2018-17144) could have let a miner spend one output twice inside a single transaction, and Bitcoin Core's disclosure says: "We are unaware of any attempts to exploit this vulnerability."

### How many confirmations are enough?

It depends on the amount and on who might attack. Six, about an hour, is the long-standing convention, and by Meni Rosenfeld's 2012 analysis it holds an attacker with 10% of the hash rate to about 1 chance in 1,700. During a chain split no count is safe, because confirmations on the chain that loses disappear.

### Is an unconfirmed payment safe to accept?

Treat it as a promise. Until a block includes it, the sender can replace it with a transaction that pays the same coins elsewhere. Since version 28.0 (October 2024), Bitcoin Core nodes accept such a replacement by default for any unconfirmed transaction. For an amount you would mind losing, wait for at least one confirmation.

Bitcoin's security against double spends is what proof-of-work buys, and the [Mining](/rabbit-hole/mining) rabbit hole explains what that costs. [The 2013 Chain Fork](/rabbit-hole/2013-chain-fork) follows the night a double spend got through, with the transactions still checkable.

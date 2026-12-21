---
title: "Eltoo"
searchTitle: "What Is Eltoo? Lightning Channels Without Penalties"
searchDescription: "Eltoo is a proposed design for Lightning channels in which a newer state replaces an older one. How it works, why it needs a soft fork, and whether it is live."
slug: eltoo
draft: false
updated: "2026-12-21"
shortDefinition: "A proposed design for Lightning channels in which the newest state replaces any older one, with no penalty. It needs a soft fork that has not happened."
keyTakeaways:
  - "Proposed in 2018 by Christian Decker, Rusty Russell and Olaoluwa Osuntokun; also called LN-Symmetry"
  - "Any later channel state can replace any earlier one on the chain, so nobody is punished for publishing an old one"
  - "Both sides hold the same transactions and need to keep only the latest state"
  - "Needs a soft fork: the original design relies on a new kind of signature, SIGHASH_ANYPREVOUT (BIP 118)"
  - "Not in use: BIP 118 was still a draft on December 21, 2026"
sources:
  - { label: "Christian Decker, Rusty Russell, Olaoluwa Osuntokun - eltoo: A Simple Layer2 Protocol for Bitcoin (2018): the central issue of layer 2 is 'guaranteeing that an old state may not be committed once it has been replaced'; update and settlement transactions, state numbers and floating transactions; Lightning's replaced states are 'toxic information' and its asymmetry limits it to two participants; the safety assumptions; appendix A proposes SIGHASH_NOINPUT and names Joseph Poon and Thaddeus Dryja as its original inventors", url: "https://blockstream.com/eltoo.pdf" }
  - { label: "Christian Decker - eltoo: A Simplified update Mechanism for Lightning and Off-Chain Contracts (bitcoin-dev mailing list, April 30, 2018), with the replies: 'a drop-in replacement for the penalty based invalidation mechanism'; a symmetric scheme in which 'all participants share an identical set of transactions'; no need to estimate fees ahead of time; Jim Posen's reply of the same day on the longer time limits HTLCs would need", url: "https://www.learnbitcoin.com/archive/m/874ljsitvx.fsf%40gmail.com" }
  - { label: "BIP 118 - SIGHASH_ANYPREVOUT for Taproot Scripts (Christian Decker, Anthony Towns; Layer: Consensus (soft fork); Status: Draft, read December 21, 2026): signatures that do 'not commit to the exact UTXO being spent'", url: "https://github.com/bitcoin/bips/blob/master/bip-0118.mediawiki" }
  - { label: "BOLT 5 - Recommendations for On-chain Transaction Handling, section Revoked Transaction Close Handling: if a node broadcasts an outdated commitment transaction, the other node 'can use its revocation private key to claim all the funds from the channel's original funding transaction'", url: "https://github.com/lightning/bolts/blob/master/05-onchain.md" }
  - { label: "Bitcoin Optech - Eltoo topic page (also covering LN-Symmetry): any later channel state can replace any earlier one; eltoo can be used with a penalty but does not need one; publishing an old state costs only transaction fees; safer restores from backup, channels of three or more parties, and nodes that store only the latest state", url: "https://bitcoinops.org/en/topics/eltoo/" }
  - { label: "Bitcoin Optech - SIGHASH_ANYPREVOUT topic page: an updated version of SIGHASH_NOINPUT in which the identifier of the UTXO being spent is not signed; a noinput-style sighash is necessary for eltoo", url: "https://bitcoinops.org/en/topics/sighash_anyprevout/" }
  - { label: "Bitcoin Optech Newsletter #157 (July 14, 2021) - BIPs #943 updates BIP 118 to build on Taproot and tapscript and renames it from SIGHASH_NOINPUT to SIGHASH_ANYPREVOUT", url: "https://bitcoinops.org/en/newsletters/2021/07/14/" }
  - { label: "Bitcoin Optech Newsletter #28 (December 28, 2018), 2018 year in review, April: with eltoo neither party 'would lose anything but the transaction fees they paid'; its publication mechanism 'may not be reliably safe because current node relay policies allow transaction pinning'", url: "https://bitcoinops.org/en/newsletters/2018/12/28/" }
  - { label: "Bitcoin Optech - Transaction pinning topic page: 'a method for making fee bumping prohibitively expensive by abusing node protections'", url: "https://bitcoinops.org/en/topics/transaction-pinning/" }
  - { label: "Bitcoin Optech Newsletter #219 (September 28, 2022) - Anthony Towns describes Bitcoin Inquisition, a fork of Bitcoin Core that operates only on the default signet and enforces the rules of proposed soft forks, SIGHASH_ANYPREVOUT among those it names", url: "https://bitcoinops.org/en/newsletters/2022/09/28/" }
  - { label: "Gregory Sanders (instagibbs) - LN-Symmetry Project Recap (Delving Bitcoin, January 5, 2024): 'research-level quality software'; channel opens and closes broadcast on signet through Bitcoin Inquisition; 'Pinning is super hard to avoid'; HTLC expiry times longer than expected", url: "https://delvingbitcoin.org/t/ln-symmetry-project-recap/359" }
  - { label: "Bitcoin Optech Newsletter #284 (January 10, 2024) - Gregory Sanders's proof-of-concept implementation of LN-Symmetry ('originally called eltoo') on a software fork of Core Lightning; it requires a soft fork such as SIGHASH_ANYPREVOUT", url: "https://bitcoinops.org/en/newsletters/2024/01/10/" }
  - { label: "Bitcoin Optech Newsletter #348 (April 4, 2025) - discussions about a CTV+CSFS soft fork: OP_CHECKTEMPLATEVERIFY and OP_CHECKSIGFROMSTACK together can be used to implement a form of LN-Symmetry; Gregory Sanders notes that this version is not as featureful as the ANYPREVOUT version and requires making tradeoffs", url: "https://bitcoinops.org/en/newsletters/2025/04/04/" }
  - { label: "ChainQuery - getdeploymentinfo, run against the Bitcoin Core node powering ChainQuery (read December 21, 2026, at block 981,090: six deployments, bip34, bip66, bip65, csv, segwit and taproot, all active; no ANYPREVOUT)", url: "https://chainquery.com/rpc/getdeploymentinfo" }
relatedTerms:
  - anyprevout
  - htlc-hashed-time-locked-contract
  - lightning-channel
  - lightning-channel-splicing
  - lightning-network
  - payment-channel
  - penalty-transaction
  - lightning-network-penalty
  - sighash
  - soft-fork
  - checksequenceverify-csv
  - signet
  - taproot
  - checktemplateverify-ctv
liveWidget: ~
---

Eltoo is a proposed design for [Lightning](/glossary/lightning-network) channels in which the newest agreed balance can always replace an older one on the blockchain. Today's channels keep both sides honest with a penalty: publish an old balance and your partner can take everything in the channel. Eltoo does without the penalty, but it needs a change to Bitcoin's rules that has not been made, so no channel uses it today.

[Christian Decker](/people/christian-decker), Rusty Russell and Olaoluwa Osuntokun announced the design on April 30, 2018, in the paper "eltoo: A Simple Layer2 Protocol for Bitcoin". It is also called LN-Symmetry.

## The problem it answers

A [payment channel](/glossary/payment-channel) is a running balance between two people, kept off the chain. Every payment replaces it with a new version, and each version is a signed transaction that could be broadcast. An old version, from when you had more money, must never win. The eltoo paper calls this the central issue: "guaranteeing that an old state may not be committed once it has been replaced."

Lightning's answer is punishment. Its specification says that if a node broadcasts an outdated transaction, the other node "can use its revocation private key to claim all the funds from the channel's original funding transaction." The two sides hold different transactions, and the data about replaced states becomes what the paper calls "toxic information": leaking it "may result in funds being stolen." The same asymmetry limits a Lightning channel to two participants.

## How eltoo works

Every state is a pair of transactions. The update transaction carries the channel's money forward, and the settlement transaction pays out the balances. A settlement cannot be used until a waiting period has passed (a [relative timelock](/glossary/checksequenceverify-csv)). An update needs no wait, and a later update can spend the output of any earlier one.

Say the channel has reached state 20 and Bob broadcasts the update for state 5. Alice broadcasts update 20. It spends Bob's update before the wait is over, so only the settlement for state 20 can confirm. A state number in each transaction keeps this from running backwards.

Bob is out the fee he paid, and nothing else. In Decker's words the scheme is symmetric: "all participants share an identical set of transactions".

## Why it needs a soft fork

A Bitcoin signature normally commits to the exact output it spends. Update 20 must be able to spend update 5, or update 12, or the funding output, whichever is on the chain. So eltoo needs a signature that does not name the output being spent. The paper calls a transaction signed that way a "floating transaction".

The paper proposed a signature flag for this, SIGHASH_NOINPUT, crediting the idea to Joseph Poon and Thaddeus Dryja, the authors of the Lightning paper. It became BIP 118, which in 2021 was rebuilt on [Taproot](/glossary/taproot) and renamed [SIGHASH_ANYPREVOUT](/glossary/anyprevout), with Anthony Towns as co-author.

It is no longer the only route discussed. In 2025 developers examined a form of LN-Symmetry built on two other proposed opcodes, [OP_CHECKTEMPLATEVERIFY](/glossary/checktemplateverify-ctv) and OP_CHECKSIGFROMSTACK, with tradeoffs against the ANYPREVOUT version. Each route would be a [soft fork](/glossary/soft-fork).

## What it would change

- **Safer backups.** Publishing an old state by mistake, say after restoring from a backup, costs a fee instead of the channel.
- **Less to store.** A node needs only the latest state.
- **More than two people.** Three or more parties can share one channel, the basis of proposals such as channel factories.
- **Fees set at the end.** The fee is attached when a transaction is published, not guessed in advance.

## What to watch out for

Eltoo does not end the need to watch the chain. The paper's safety argument assumes the victim "can detect an attack in time to react to it", directly or through a third party.

On the day of the announcement Jim Posen pointed out that forwarded payments ([HTLCs](/glossary/htlc-hashed-time-locked-contract)) would need longer time limits, because they cannot be timed out until the settlement wait is over. Getting the newer update confirmed before the wait ends also runs into transaction pinning, where a counterparty abuses relay rules to make raising a fee too expensive. Gregory Sanders, who built a test version, wrote in 2024: "Pinning is super hard to avoid."

## Where it stands

Eltoo is not in use. BIP 118 still carried the status "Draft" when read on December 21, 2026. On the same day the Bitcoin Core node powering ChainQuery listed six soft forks as active, the newest of them Taproot ([`getdeploymentinfo`](https://chainquery.com/rpc/getdeploymentinfo)).

The idea has been tested. Bitcoin Inquisition, a fork of Bitcoin Core that Anthony Towns described in September 2022, enforces proposed soft forks on the [signet](/glossary/signet) test network. On January 5, 2024, Sanders reported on a proof of concept built on a fork of Core Lightning: "research-level quality software" that had opened and closed channels on signet.

## Questions people ask

### How is eltoo different from today's Lightning channels?

Today's channels punish: a node that publishes an outdated state can lose all the funds in the channel. In eltoo the latest state replaces the old one, both sides hold the same transactions, and publishing an old state costs a fee.

### What is SIGHASH_ANYPREVOUT, and why does eltoo need a soft fork?

SIGHASH_ANYPREVOUT is the kind of signature proposed in BIP 118, an updated version of the eltoo paper's SIGHASH_NOINPUT. It does not cover the identifier of the coin being spent, so one signed update can spend whichever earlier update is on the chain. Today's signatures cannot do that, and adding the new kind is a change to Bitcoin's consensus rules.

### Is eltoo live?

No. On December 21, 2026, BIP 118 was still a draft and not part of Bitcoin's active rules. Eltoo channels have run in test software on signet.

The [Lightning Routing](/rabbit-hole/lightning-routing) rabbit hole explains what a channel is and how a payment crosses several of them today.

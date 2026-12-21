---
title: "Fraud Proof"
searchTitle: "Fraud Proof: What It Is and Whether Bitcoin Has Them"
searchDescription: "A fraud proof is compact evidence that a block breaks the rules. What the whitepaper said about alerts, why fraud proofs are hard, and what Bitcoin has today."
slug: fraud-proof
draft: false
updated: "2026-12-21"
shortDefinition: "Compact evidence that a block or a claim breaks the rules, checkable by someone who has not verified everything. Bitcoin's light wallets do not have them."
keyTakeaways:
  - "A short proof that a specific block or claim is invalid, which anyone can check without trusting the sender"
  - "The whitepaper suggested that lightweight wallets accept alerts from full nodes about invalid blocks"
  - "Bitcoin never added them: some violations have no short proof, and a miner can withhold the data a proof would need"
  - "A full node needs none, because it checks every block itself"
  - "Designs built on top of Bitcoin, such as BitVM, and optimistic rollups on other chains do use fraud proofs"
sources:
  - { label: "Satoshi Nakamoto - Bitcoin: A Peer-to-Peer Electronic Cash System (2008), section 8, Simplified Payment Verification: the simplified method 'can be fooled by an attacker's fabricated transactions for as long as the attacker can continue to overpower the network'; 'One strategy to protect against this would be to accept alerts from network nodes when they detect an invalid block, prompting the user's software to download the full block and alerted transactions to confirm the inconsistency'", url: "https://www.learnbitcoin.com/bitcoin.pdf" }
  - { label: "BIP 141 - Segregated Witness (Consensus layer), by Eric Lombrozo, Johnson Lau and Pieter Wuille (assigned December 21, 2015), section Future extensions, Compact fraud proof for SPV nodes: the whitepaper's alerts could become a DoS vector because 'there is virtually no cost to generate a false alarm. An alarm must come with a compact, yet deterministic fraud proof'; three rules that cannot be proven compactly (excess coins in the coinbase, block size and sigop limits, spending a non-existing input); extra commitments 'could be included' through a soft fork", url: "https://github.com/bitcoin/bips/blob/master/bip-0141.mediawiki" }
  - { label: "Mike Hearn - Enforcing inflation rules for SPV clients (bitcoin-development list, June 24, 2012, archived): relays a proposal for good nodes to broadcast announcements of a rule-breaking block 'along with a proof that it did so'; the coinbase cannot be checked without the inputs of every transaction in the block", url: "https://www.learnbitcoin.com/archive/t/2012/enforcing-inflation-rules-for-spv-clients#m-b2c87712" }
  - { label: "Greg Maxwell - reply in the same thread (June 24, 2012, archived): he had proposed the same on the list; 'It's adequate that only one honest node wittness the lie because once it has the proof information is hard to suppress'; a double spend can be proven by showing the two conflicting transactions and the segments connecting them to the chain", url: "https://www.learnbitcoin.com/archive/t/2012/enforcing-inflation-rules-for-spv-clients#m-0063061c" }
  - { label: "Luke Dashjr - reply to 'Holdup on Block Alerts / Fraud Proofs ?' (bitcoin-dev list, July 31, 2016, archived): attackers can construct a block for which invalidity cannot be proven; 'you cannot show a proof that a block is not well-formed'; transactions can be withheld; making the wallet demand the full block 'makes it trivial to DoS Alice'", url: "https://www.learnbitcoin.com/archive/t/2016/holdup-on-block-alerts-fraud-proofs#m-acf8cc47" }
  - { label: "Luke Dashjr - Fraud proofs for block size/weight (bitcoin-dev list, March 22, 2017, archived): 'Despite the generalised case of fraud proofs being likely impossible', an oversized block can be proven; announces his draft BIP on the subject", url: "https://www.learnbitcoin.com/archive/t/2017/fraud-proofs-for-block-size-weight#m-d4eb0e76" }
  - { label: "BIP 180 - Block size/weight fraud proof, by Luke Dashjr (assigned March 17, 2017; status Closed): 'A fraud proof that enables light clients to detect oversized (or overweight) blocks'", url: "https://github.com/bitcoin/bips/blob/master/bip-0180.mediawiki" }
  - { label: "Ruben Somsen - Improving SPV security with PoW fraud proofs (bitcoin-dev list, April 15, 2019, archived): 'Simplified-Payment-Verification (SPV) is secure under the assumption that the chain with the most Proof-of-Work (PoW) is valid'; a later proposal to treat a competing block header as a signal to check a block", url: "https://www.learnbitcoin.com/archive/t/2019/improving-spv-security-with-pow-fraud-proofs#m-7c8e931b" }
  - { label: "Mustafa Al-Bassam, Alberto Sonnino and Vitalik Buterin - Fraud and Data Availability Proofs (arXiv 1809.09044, submitted September 24, 2018): light clients assume the majority of block producers are honest; fraud proofs from fully validating nodes, combined with probabilistic sampling to verify that all of the data in a block is available, 'can eliminate the honest-majority assumption'", url: "https://arxiv.org/abs/1809.09044" }
  - { label: "bitcoin.org - Some Miners Generating Invalid Blocks (network alert of July 4, 2015): 'Lightweight (SPV) wallet users should wait an additional 30 confirmations more than you would normally wait'; software that assumes blocks are valid is at risk of showing transactions as confirmed when they are not", url: "https://bitcoin.org/en/alert/2015-07-04-spv-mining" }
  - { label: "Greg Maxwell - Completing the retirement of the alert system (bitcoin-dev list, September 10, 2016, archived): 'The alert system was a centralized facility to allow trusted parties to send messages to be displayed in wallet software'; 'It has been removed completely in Bitcoin Core after being disabled for a while'", url: "https://www.learnbitcoin.com/archive/t/2016/completing-the-retirement-of-the-alert-system#m-c4b795ec" }
  - { label: "Robin Linus - BitVM: Compute Anything on Bitcoin (paper, dated December 12, 2023): 'This requires no changes to the network's consensus rules'; a prover makes a claim and, if it is false, 'the verifier can perform a succinct fraud proof and punish the prover'; on-chain execution is required only in case of a dispute", url: "https://bitvm.org/bitvm.pdf" }
  - { label: "ethereum.org developer documentation - Optimistic rollups (another chain's own description): after a batch is submitted there is a challenge period during which anyone can challenge it by computing a fraud proof; a batch that remains unchallenged after the period 'is deemed valid and accepted'", url: "https://ethereum.org/en/developers/docs/scaling/optimistic-rollups/" }
relatedTerms:
  - fraudulent-channel-close
  - htlc-hashed-time-locked-contract
  - merkle-inclusion-proof
  - merkle-proof
  - penalty-transaction
  - spv-simplified-payment-verification
  - full-node
  - full-validation
  - segwit-segregated-witness-bip-141
  - whitepaper
liveWidget: ~
---

A fraud proof is a short piece of evidence that a particular block, or a claim made inside a contract, breaks the rules. It is small enough that someone who has not checked everything can still verify the violation, without trusting whoever sent it. The idea goes back to the Bitcoin whitepaper, but Bitcoin has never added fraud proofs to its network. A [full node](/glossary/full-node) checks every block itself and needs none, and lightweight wallets go without.

## The idea in the whitepaper

Section 8 of the [whitepaper](/bitcoin.pdf) describes a wallet that keeps only block headers and checks that its own payments are inside a block, the method now called [SPV](/glossary/spv-simplified-payment-verification). Such a wallet cannot tell whether the rest of the block obeys the rules. Satoshi Nakamoto named the weakness, that the method "can be fooled by an attacker's fabricated transactions for as long as the attacker can continue to overpower the network," and offered a remedy: "One strategy to protect against this would be to accept alerts from network nodes when they detect an invalid block, prompting the user's software to download the full block and alerted transactions to confirm the inconsistency."

## From alerts to proofs

An alert by itself costs nothing to fake. BIP 141, the segregated witness proposal of 2015, put it this way: "there is virtually no cost to generate a false alarm. An alarm must come with a compact, yet deterministic fraud proof." The alert has to carry its own evidence, for instance two transactions that spend the same coin, each shown to be in the chain.

Developers were working on this by June 2012. On the development mailing list Mike Hearn relayed a proposal for honest nodes to announce a rule-breaking block "along with a proof that it did so." Greg Maxwell, who had proposed the same thing, replied that one honest witness would be enough, because "once it has the proof information is hard to suppress." Plain SPV relies on most of the mining power being honest, while a wallet that could receive fraud proofs would need only one honest full node watching.

## Why fraud proofs are hard

Two problems stand in the way.

Some violations have no short proof. BIP 141 lists them. A miner creating too many bitcoins cannot be shown "without showing the whole block itself and all input transactions." A block over the size limit cannot be shown without the whole block. Spending a coin that never existed cannot be shown "without showing all transaction IDs in the blockchain way back to the genesis block."

The other problem is withheld data. A miner can publish a block's header and keep back some of its transactions, and then there is nothing to point at. As Luke Dashjr wrote on the list in July 2016, "you cannot show a proof that a block is not well-formed." The only remedy he knew was for the wallet to demand the whole block, and anyone could then swamp it with false claims. A 2018 paper by Mustafa Al-Bassam, Alberto Sonnino and Vitalik Buterin pairs fraud proofs with a way of sampling a block for missing data for that reason.

## What exists in Bitcoin today

- **Full nodes need none.** They download every block and check it against the rules.
- **Light wallets do not have them.** BIP 141 filed compact fraud proofs under "Future extensions". A narrower proposal for proving that a block is too big, BIP 180, dates from 2017 and is marked Closed. A light wallet still assumes that the chain with the most proof-of-work is valid. In July 2015, when miners built on an invalid block, bitcoin.org told lightweight wallet users to wait 30 extra confirmations.
- **The old alert system was something else.** Greg Maxwell described it as "a centralized facility to allow trusted parties to send messages to be displayed in wallet software." By September 2016 it had been removed from Bitcoin Core.
- **A contract design uses them.** In BitVM, a 2023 paper by Robin Linus, one party makes a claim that the other can disprove on the chain: "the verifier can perform a succinct fraud proof and punish the prover." It needs no change to Bitcoin's rules.

Outside Bitcoin, the "optimistic rollups" on Ethereum are built on the idea. They accept a batch of transactions unless someone submits a fraud proof within a challenge period. Every such design depends on somebody watching. If no challenge arrives in time, the false claim stands.

## Questions people ask

### What is a fraud proof?

It is compact evidence that a specific block or claim breaks the rules, which anyone can verify without checking everything else. Two transactions that spend the same coin are a simple example.

### Does Bitcoin have fraud proofs?

Not in its network protocol. Full nodes check everything themselves, and lightweight wallets have no fraud-proof message to listen for. BIP 141 listed compact fraud proofs as a future extension in 2015, and they have not been added. Designs built on top of Bitcoin, such as BitVM, use fraud proofs inside contracts between the parties involved.

### What did the whitepaper say about alerts from full nodes?

Section 8 suggested that a lightweight wallet could "accept alerts from network nodes when they detect an invalid block," then download the block and check for itself. It is one sentence, with no design behind it. It is also unrelated to the alert system in early Bitcoin software, which broadcast messages to users.

### Why are fraud proofs hard?

Some violations cannot be shown without the whole block or the whole history, such as a miner paying itself too much. A miner can also withhold part of a block, and missing data cannot be proven missing. If a wallet had to download a full block whenever someone raised an alarm, anyone could flood it with false alarms.

A full node needs no fraud proofs. [Run Your Own Node](/rabbit-hole/run-your-own-node) explains what one checks and what it costs to run.

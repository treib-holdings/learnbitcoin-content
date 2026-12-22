---
title: "Lightning Network Penalty"
searchTitle: "Lightning Penalty (LN-Penalty): How Channels Punish Cheating"
searchDescription: "Publish an old Lightning channel state and your partner can take the whole channel with a penalty transaction. How revocation keys and watchtowers work."
slug: lightning-network-penalty
linkText:
  - "Lightning Network Penalty"
  - "Penalty Transaction"
draft: false
updated: "2026-12-22"
shortDefinition: "The rule that keeps Lightning channels honest: a channel partner who cheats by publishing an old, cancelled state is punished, because the other side can then take all the money in the channel."
keyTakeaways:
  - "Developers call the design LN-Penalty; the idea comes from the 2016 Lightning paper by Joseph Poon and Thaddeus Dryja"
  - "Each time the balance changes, both sides hand over a secret that revokes their previous state"
  - "A node that closes a channel alone waits a set number of blocks for its own money; a revoked state can be punished during that wait"
  - "The penalty takes everything and does not ask why: a node restored from an old backup is punished like a thief"
  - "A watchtower can broadcast the penalty transaction for a node that is offline"
sources:
  - { label: "Bitcoin Optech - LN-Penalty topic: 'a state protocol that penalizes a party who publishes a past state by allowing their funds to be seized by their counterparty'; developed by Joseph Poon and Tadge Dryja; its limitations (toxic waste, two parties only, fully penalized); the only fully developed protocol of its kind compatible with LN", url: "https://bitcoinops.org/en/topics/ln-penalty/" }
  - { label: "Joseph Poon and Thaddeus Dryja - The Bitcoin Lightning Network: Scalable Off-Chain Instant Payments (draft 0.5.9.2, January 14, 2016): broadcasting an older transaction violates the contract and all funds go to the other party as a penalty; the Breach Remedy Transaction; watching the blockchain or delegating a third party to do so; the risks of data loss and of not broadcasting in time", url: "https://lightning.network/lightning-network-paper.pdf" }
  - { label: "BOLT 0 - Introduction and Index, glossary: commitment transaction, revoked commitment transaction, commitment revocation private key, and penalty transaction, 'a transaction that spends all outputs of a revoked commitment transaction'", url: "https://github.com/lightning/bolts/blob/master/00-introduction.md" }
  - { label: "BOLT 2 - Peer Protocol for Channel Management: revoke_and_ack hands over the secret for the previous commitment transaction; to_self_delay; the channel reserve, 1% suggested, so each side 'always has something to lose'; a node that has fallen behind (restored from an old backup) must not broadcast its commitment transaction", url: "https://github.com/lightning/bolts/blob/master/02-peer-protocol.md" }
  - { label: "BOLT 3 - Bitcoin Transaction and Script Formats: the to_local output, spendable by its owner after to_self_delay or at once by the other party with the revocation private key; revocationpubkey derivation from one secret of each node; keys chosen so that watching for revoked transactions can be outsourced", url: "https://github.com/lightning/bolts/blob/master/03-transactions.md" }
  - { label: "BOLT 5 - Recommendations for On-chain Transaction Handling, Revoked Transaction Close Handling: after an outdated commitment transaction the other node 'can use its revocation private key to claim all the funds from the channel's original funding transaction'; which outputs it spends; the risk of a penalty transaction being pinned until the delay expires", url: "https://github.com/lightning/bolts/blob/master/05-onchain.md" }
  - { label: "LND - sample-lnd.conf, bitcoin.defaultremotedelay: the delay asked of a channel partner scales with channel size between 144 and 2016 blocks", url: "https://github.com/lightningnetwork/lnd/blob/master/sample-lnd.conf" }
  - { label: "LND documentation - Private Altruist Watchtowers: 'a second line of defense' when a node is offline at the time of a breach; the tower stores encrypted breach-remedy transactions ('aka. justice transactions') and can decrypt one only after a revoked state is broadcast", url: "https://github.com/lightningnetwork/lnd/blob/master/docs/watchtower.md" }
  - { label: "LND documentation - Recovering Funds From lnd, Off-Chain Recovery: static channel backups start the protocol's data loss protection, and the remote node closes the channel; copying channel.db as a backup 'can be dangerous as one never knows if they have the latest state of a channel or not'", url: "https://github.com/lightningnetwork/lnd/blob/master/docs/recovery.md" }
  - { label: "Bitcoin Optech - Watchtowers topic: watchtowers monitor the block chain and send a penalty transaction on a user's behalf; they 'are not entrusted with the funds they monitor'", url: "https://bitcoinops.org/en/topics/watchtowers/" }
  - { label: "Bitcoin Optech - Eltoo topic (also covering LN-Symmetry): a proposed mechanism in which any later channel state can replace any earlier one; it 'doesn't need the penalty mechanism in order to be secure'", url: "https://bitcoinops.org/en/topics/eltoo/" }
  - { label: "Bitcoin Optech Newsletter #284 (January 10, 2024) - a proof-of-concept implementation of LN-Symmetry ('originally called eltoo'), which is 'only possible with a soft fork protocol change such as SIGHASH_ANYPREVOUT'", url: "https://bitcoinops.org/en/newsletters/2024/01/10/" }
relatedTerms:
  - fraudulent-channel-close
  - htlc-hashed-time-locked-contract
  - lightning-channel
  - lightning-network
  - static-channel-backup-scb
  - eltoo
  - checksequenceverify-csv
  - payment-channel
  - time-locked-contract
liveWidget: ~
---

The Lightning Network penalty is the rule that keeps payment channels honest. If one side of a channel publishes an old balance that both sides have since cancelled, the other side can take all the money in the channel. Developers call the design LN-Penalty, and the transaction that carries out the punishment is the penalty transaction, also known as a justice transaction or a breach remedy transaction.

## Why a channel needs a penalty

A [Lightning channel](/glossary/lightning-channel) is bitcoin locked up jointly by two people. Every payment between them produces a new commitment transaction: a signed transaction that would pay out the current balances if it were broadcast. Someone who has since paid away most of their balance still holds an old transaction that gives the money back.

The Lightning paper by Joseph Poon and Thaddeus Dryja, in its draft of January 14, 2016, made using one a breach of contract: "Any broadcast of older transactions will cause a violation of the contract, and all funds are given to the other party as a penalty."

## How the revocation key works

Each side holds its own version of the commitment transaction. In your version, the output that pays you can be spent in two ways: by you after a waiting period, or at once by your partner with what the specification calls the revocation private key.

While a state is current, nobody has that key. BOLT 3 builds it from two secrets, one from each side, so that neither "can know the private key without the other node's secret." When the two sign a new state, each sends the other its secret for the previous one, in a message named `revoke_and_ack`. Each can now work out the revocation key for the other's old state. The old transactions can still be broadcast, but whoever broadcasts one has already given the other side the means to empty it.

## What happens when an old state is broadcast

A node that closes a channel alone has to wait for its own share, even when it uses the latest state. The wait is `to_self_delay` blocks, a number each side sets for the other when the channel opens. LND, one free implementation, asks by default for 144 blocks (about a day) on small channels, rising to 2,016 blocks (about two weeks) on the largest.

If the state was the latest one, nothing else happens. If it was a revoked one, BOLT 5 says the other node "can use its revocation private key to claim all the funds from the channel's original funding transaction." The old transaction already pays that node its own balance. With the key it also takes the publisher's balance and any payments in flight. Each side has to keep a reserve in the channel, with 1% suggested, so that it "always has something to lose."

## Watchtowers

The penalty works only if someone notices the old state and gets a penalty transaction confirmed before the delay ends. The 2016 paper said a user should watch the blockchain "or delegate a third party to do so." That third party is now called a watchtower. In Bitcoin Optech's words, watchtowers "are not entrusted with the funds they monitor; their only responsibility is monitoring the block chain and broadcasting transactions."

## What to watch out for

**Mistakes are punished like theft.** The rule cannot tell a thief from a node that lost its recent data. Bitcoin Optech lists this among LN-Penalty's limitations: a user loses everything if any of their old states is broadcast, which can happen "if their software resets to an earlier state". LND's documentation warns that copies of a node's channel database "can be dangerous as one never knows if they have the latest state of a channel or not."

The specification has a guard for a node restored from an old backup: on reconnecting it can detect that it has fallen behind, and it must not broadcast its commitment transaction, "which would lead to total loss of funds". Its partner closes the channel instead, and a [static channel backup](/glossary/static-channel-backup-scb) recovers funds through the same step.

**The limits of the design.** The penalty is always the publisher's whole balance, and Optech notes that the scheme only works well for two users. [Eltoo](/glossary/eltoo), also called LN-Symmetry, is a proposed design in which a newer state replaces an older one and nobody is punished. It depends on a change to Bitcoin's rules, and its entry says where that stands.

## Questions people ask

### What is the Lightning penalty?

It is the punishment built into Lightning channels for publishing an out-of-date balance. Whoever broadcasts a revoked state can lose all their money in the channel to the other side.

### What happens if someone broadcasts an old channel state?

The old transaction confirms, but the money it pays to its publisher is locked for a set number of blocks. During that time the other side, or a watchtower acting for it, can use the revocation key to take those funds with a penalty transaction. If nobody reacts before the delay ends, the publisher can spend what the old state gave them.

### Can I lose my funds by accident?

Yes. The penalty applies to whoever publishes a revoked state, whatever the reason, and a node restored from an out-of-date copy of its channel data may hold only revoked states. Safe recovery goes the other way: the restored node asks its partner to close the channel and broadcasts nothing itself.

### What is a watchtower?

A watchtower is a service that watches the blockchain for you and broadcasts a penalty transaction if your channel partner publishes a revoked state while your node is offline. It is not trusted with your funds, and it can act only once a revoked state has been broadcast.

The [Lightning Routing](/rabbit-hole/lightning-routing) rabbit hole explains what a channel is and how a payment crosses several of them.

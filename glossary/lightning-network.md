---
title: "Lightning Network"
searchTitle: "Lightning Network Explained: Bitcoin Payments Off-Chain"
searchDescription: "The Lightning Network sends bitcoin through payment channels instead of the blockchain. How channels and routing work, what it costs, and what can go wrong."
slug: lightning-network
draft: false
updated: "2026-12-21"
shortDefinition: "A network of payment channels on top of Bitcoin, for fast, low-fee payments. Only the opening and closing of a channel go on the blockchain."
keyTakeaways:
  - "Two parties lock bitcoin in a channel and pay each other by re-signing how it is split; only the opening and the closing go on the blockchain"
  - "A payment can cross several channels to reach someone you share no channel with, and no node in the middle has to be trusted"
  - "Routing fees are small but not zero, and opening or closing a channel costs an on-chain fee"
  - "The safeguards depend on your node, or a watchtower, watching the blockchain, and seed words alone may not restore channel funds"
  - "A wallet in which a company holds the keys is a custodial account, not a channel of your own"
sources:
  - { label: "BOLT #12 - Negotiation Protocol for Lightning Payments (offers)", url: "https://github.com/lightning/bolts/blob/master/12-offer-encoding.md" }
  - { label: "BOLTs PR #798 - Offers (merged September 2024)", url: "https://github.com/lightning/bolts/pull/798" }
  - { label: "Bitcoin Optech - Offers (topic page and implementation history)", url: "https://bitcoinops.org/en/topics/offers/" }
  - { label: "LND - release notes for v0.22.0-beta (released December 18, 2026): a node can now receive BOLT 12 offers; receive is off by default and is turned on with protocol.bolt12-offers and db.use-native-sql", url: "https://github.com/lightningnetwork/lnd/blob/v0.22.0-beta/docs/release-notes/release-notes-0.22.0.md" }
  - { label: "LNDK - standalone daemon that adds BOLT 12 offers to LND (experimental)", url: "https://github.com/lndk-org/lndk" }
  - { label: "Joseph Poon and Thaddeus Dryja - The Bitcoin Lightning Network: Scalable Off-Chain Instant Payments (January 14, 2016): the design is conditional on a signature change that addresses malleability; payments in channels 'are real bitcoin communicated and exchanged off-chain'; the recipient's disclosure of the hash input lets funds be pulled along the route; parties must be online and using private keys to sign", url: "https://lightning.network/lightning-network-paper.pdf" }
  - { label: "BIP 141 - Segregated Witness: fixes transaction malleability, which lets chains of unconfirmed transactions be built without trust, as the Lightning Network needs", url: "https://github.com/bitcoin/bips/blob/master/bip-0141.mediawiki" }
  - { label: "BOLT 0 - Lightning is a protocol for making fast payments with Bitcoin using a network of channels; a channel is bitcoin locked up and spendable only with both signatures; a conditional payment can be forwarded with a lower time limit, which chains channels into a network 'without trusting the intermediaries'", url: "https://github.com/lightning/bolts/blob/master/00-introduction.md" }
  - { label: "BOLT 2 - a mutual close, unlike a unilateral one, gives both nodes their funds immediately and can cost less in fees; to_self_delay is how long a node waits for its own funds after closing alone", url: "https://github.com/lightning/bolts/blob/master/02-peer-protocol.md" }
  - { label: "BOLT 5 - a node that publishes its own commitment transaction has to wait to claim its funds; if a node publishes an outdated one, the other node can claim all the funds in the channel; once a node has funds at stake, 'monitoring the blockchain is required'", url: "https://github.com/lightning/bolts/blob/master/05-onchain.md" }
  - { label: "LND - sample-lnd.conf: the delay it asks of a channel partner by default runs from 144 to 2,016 blocks, scaled to the size of the channel", url: "https://github.com/lightningnetwork/lnd/blob/master/sample-lnd.conf" }
  - { label: "LND documentation - watchtowers: a second line of defense when a node is offline or unable to respond at the time of a breach", url: "https://github.com/lightningnetwork/lnd/blob/master/docs/watchtower.md" }
  - { label: "LND documentation - recovery: getting funds back takes the 24-word seed and the channel backup file as well", url: "https://github.com/lightningnetwork/lnd/blob/master/docs/recovery.md" }
  - { label: "bLIP 52 (LSPS2) - a channel opened in response to an incoming payment lets a wallet with no channels start receiving, with the cost of the inbound liquidity deducted from the first payment received", url: "https://github.com/lightning/blips/blob/master/blip-0052.md" }
  - { label: "mempool.space API - Lightning network statistics: in its latest record, dated July 13, 2026, the median channel fee rate was 100 parts per million and the median base fee 100 millisatoshis, a tenth of a satoshi (read November 16, 2026; the record this address serves changed during that day)", url: "https://mempool.space/api/v1/lightning/statistics/latest" }
  - { label: "Lightning specification - extension BOLT, Simple Taproot Channels (merged May 4, 2026): the funding output becomes a taproot output with a MuSig2 key", url: "https://github.com/lightning/bolts/blob/master/bolt-simple-taproot.md" }
  - { label: "BOLT 4 - Onion Routing Protocol: nodes that forward a payment 'cannot learn which other nodes, besides their predecessor or successor, are part of the packet's route'", url: "https://github.com/lightning/bolts/blob/master/04-onion-routing.md" }
  - { label: "BOLT 7 - P2P Node and Channel Discovery: the fee a node asks for forwarding is fee_base_msat + ( amount_to_forward * fee_proportional_millionths / 1000000 ), a flat part and a part in proportion to the amount", url: "https://github.com/lightning/bolts/blob/master/07-routing-gossip.md" }
  - { label: "BOLT 11 - Invoice Protocol for Lightning Payments: an invoice carries the payment hash, and the preimage of that hash is the proof of payment", url: "https://github.com/lightning/bolts/blob/master/11-payment-encoding.md" }
  - { label: "Bitcoin Optech - Dual funding (topic page): 'receivers who open a new single funded channel can't use it to receive funds until they've spent funds'", url: "https://bitcoinops.org/en/topics/dual-funding/" }
  - { label: "ACINQ - eclair README: eclair 'follows the Lightning Network Specifications (BOLTs)'; 'Other implementations include core lightning, lnd, electrum, and ldk'", url: "https://github.com/ACINQ/eclair/blob/master/README.md" }
  - { label: "LearnBitcoin - Lightning Routing (rabbit hole): a channel's capacity is public and its balance is private; why payments fail, and how the sender retries on another route", url: "https://www.learnbitcoin.com/rabbit-hole/lightning-routing" }
relatedTerms:
  - atomic-multi-path-payment-amp
  - audiobook-model-lightning
  - autopilot-lightning
  - bolt
  - bolt-11
  - bridge-node-lightning
  - churn-lightning
  - core-lightning-c-lightning
  - custodial-lightning-wallet
  - delayed-payment-channel
  - eltoo
  - escrowed-lightning-channel
  - fraudulent-channel-close
  - gossip-protocol-lightning
  - htlc-hashed-time-locked-contract
  - htlc-invoice
  - htlc-preimage-manager
  - jamming-attack-ln
  - jammed-htlc-detector
  - lightning-channel
  - lightning-channel-capacity
  - lightning-channel-splicing
  - lightning-invoice
  - lightning-network-daemon-lnd
  - lightning-network-penalty
  - lightning-node
  - lightning-payment
  - lightning-probe
  - lightning-refund-invoice
  - lightning-routing
  - lightning-sphinx
  - liquidity
  - micropayment
  - off-chain
  - onion-routing-lightning
  - payment-channel
  - routing-node
  - submarine-swap
  - wumbo-channels-lightning
sameAs:
  - "https://en.wikipedia.org/wiki/Lightning_Network"
  - "https://www.wikidata.org/wiki/Q30325114"
  - "https://en.bitcoin.it/wiki/Lightning_Network"
liveWidget: ~
---

The Lightning Network is a network of payment channels built on top of Bitcoin. Two people lock some bitcoin into a channel and can then pay each other as often as they like without waiting for a block; only the channel's opening and closing go on the blockchain. Channels link up, so a payment can cross several to reach someone you share no channel with.

## How a channel works

1. **Open a [channel](/glossary/lightning-channel).** Two parties lock coins in an on-chain Bitcoin output that needs both their signatures (a 2-of-2 multisig in a standard channel, one combined key in a Taproot channel), funded by one or both.
2. **Pay [off-chain](/glossary/off-chain).** Each side holds a signed transaction that would pay out the current balances. To pay, the two sign a new one that splits the money differently and cancel the old one. These updates are not broadcast.
3. **Close the channel.** The normal close is one both parties sign, and it pays each side at once. Either party can also close alone at any time by broadcasting the latest signed state. That usually costs more in on-chain fees and locks the closer's own share for a delay agreed at the opening: from 144 blocks, about a day, to 2,016, about two weeks, in the defaults of LND, one common implementation.

## How a payment crosses several channels

The recipient's wallet makes up a secret and puts its hash in an [invoice](/glossary/lightning-invoice). The payer's wallet picks a route and offers the first node on it a conditional payment, an [HTLC](/glossary/htlc-hashed-time-locked-contract): the money is yours if you show the secret before a deadline. That node makes the same offer to the next, with an earlier deadline, and so on to the recipient.

The recipient collects by revealing the secret, which lets each node back along the route collect in turn. The whole payment succeeds, or none of it does, and no node in the middle has to be trusted. [Onion routing](/glossary/onion-routing-lightning) hides the rest of the route from each of them.

## What it costs

Opening and closing a channel are Bitcoin transactions and pay on-chain fees. Each node that forwards a payment charges a flat fee plus a share of the amount. Routing fees are small: by [mempool.space's network statistics](https://mempool.space/lightning) for mid-2026, the median fee rate among channels was 100 parts per million of the amount, a hundredth of one percent, and the median fixed fee a tenth of a satoshi. Wallets and service providers can charge on top of that.

## What can go wrong

- **Payments fail.** A channel can only route as much as it has on the relevant side, and those balances are not public. When a route lacks [liquidity](/glossary/liquidity), the wallet tries another.
- **Receiving needs room.** A new wallet has none: its first incoming payment needs a channel opened to it, and a service that opens one takes the cost out of that payment. It does not ask you to send money first.
- **Old states.** An older state can be broadcast too. The other side can then claim the whole channel, but only if it, or a watchtower acting for it, is watching in time. A node must be online to send, receive and keep watch.
- **Backups.** The seed words alone may not bring channel money back: LND needs its channel backup file as well.

## History and status

Joseph Poon and Thaddeus Dryja proposed Lightning in a paper whose draft is dated January 14, 2016. It made the design conditional on a fix for transaction malleability, which SegWit supplied. The rules are now public documents called [BOLTs](/glossary/bolt), followed by several implementations, among them LND, Core Lightning, eclair and LDK.

[BOLT-11](/glossary/bolt-11) invoices are single-use payment requests. BOLT-12 ("offers") is the reusable successor, merged into the Lightning specification in September 2024. As of November 2026 Core Lightning, eclair and LDK support offers natively. LND's version 0.22.0, released December 18, 2026, can receive payments to offers, with the feature off by default, and the separate LNDK project, still experimental, adds offers to an LND node.

## Questions people ask

### What is the Lightning Network?

It is a way to send bitcoin through payment channels instead of putting every payment on the blockchain. Two parties lock bitcoin in a shared output and pay each other by re-signing how it is split. Linked channels carry payments further.

### Is the Lightning Network safe?

You need not trust your channel partner or the nodes that forward a payment: a partner who publishes an old balance can lose the whole channel. That protection depends on your node, or a watchtower, watching the blockchain. In a custodial wallet, safety rests on the company.

### Are Lightning payments instant and free?

They are fast, because a payment does not wait for a block: the specification calls Lightning a protocol for "fast payments", and the paper that proposed it has "Instant Payments" in its title. They are not free. Nodes on the route charge small fees, and opening or closing a channel costs an on-chain fee.

### Do I need a channel to use Lightning?

To hold your own keys, yes: payments move through channels, and being paid takes one with room on the other side. Some wallets arrange one through a provider when your first payment arrives. A [custodial Lightning wallet](/glossary/custodial-lightning-wallet) needs no channel of yours: the company runs the node and holds the bitcoin, which trades self-custody for convenience.

### What is the difference between Lightning and on-chain Bitcoin?

An on-chain payment is a transaction broadcast to the whole network and recorded in a block for good. A Lightning payment is a signed update between two channel partners that is never broadcast; only the channel's opening and closing appear on the chain.

See [Lightning Channel](/glossary/lightning-channel) for the building block, [Lightning Routing](/rabbit-hole/lightning-routing) for how a payment finds its way, and [Where to Go Next](/journey/sovereignty) in the Journey.

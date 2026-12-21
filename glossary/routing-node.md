---
title: "Routing Node"
searchTitle: "What Is a Lightning Routing Node? Fees, Liquidity, Uptime"
searchDescription: "A routing node forwards other people's Lightning payments for a small fee. How the fee is set, what the node needs, and what is known about income."
slug: routing-node
draft: false
updated: "2026-12-21"
shortDefinition: "A Lightning node that forwards other people's payments through its channels and keeps a small fee from each one that goes through."
keyTakeaways:
  - "It takes a payment in on one channel and passes it out on another, using its own bitcoin, and sees only its two neighbours on the route"
  - "Its price is public: a base fee plus a share of the amount, announced for each channel in a channel_update message"
  - "It earns only on payments that complete; the fee is the difference between what comes in and what goes out"
  - "It needs bitcoin on the right side of each channel, a machine that stays online, and deadlines set with margin"
  - "This site has no current figure for routing income; a study of the network in early 2019 estimated yearly returns far below 5% for almost all the large nodes it examined"
sources:
  - { label: "BOLT 7 - P2P Node and Channel Discovery: in channel_update 'each side independently announces the fees and minimum expiry delta it requires to relay HTLCs through this channel'; the fields fee_base_msat, fee_proportional_millionths, cltv_expiry_delta, htlc_minimum_msat and htlc_maximum_msat; the disable bit; the fee formula under HTLC Fees and the worked routing example", url: "https://github.com/lightning/bolts/blob/master/07-routing-gossip.md" }
  - { label: "BOLT 4 - Onion Routing Protocol: intermediate nodes, called hops, learn only their predecessor and successor; amt_to_forward and the fee a forwarding node must be left with; the failure messages fee_insufficient, temporary_channel_failure and channel_disabled", url: "https://github.com/lightning/bolts/blob/master/04-onion-routing.md" }
  - { label: "BOLT 2 - Peer Protocol for Channel Management, Forwarding HTLCs: 'the outgoing HTLC cannot be redeemed unless the incoming HTLC can be redeemed'; cltv_expiry_delta Selection: a node is at risk if the gap between the two timeouts is too small, and at least 34 blocks is reasonable", url: "https://github.com/lightning/bolts/blob/master/02-peer-protocol.md" }
  - { label: "LND - sample-lnd.conf: default base fee of 1000 millisatoshi and fee rate of 1 for forwarded payments, 'basefee + (amount * feerate / 1000000)'; default CLTV delta of 80 blocks", url: "https://github.com/lightningnetwork/lnd/blob/master/sample-lnd.conf" }
  - { label: "Ferenc Beres, Istvan Andras Seres, Andras A. Benczur - A Cryptoeconomic Traffic Analysis of Bitcoin's Lightning Network (arXiv 1911.09432, submitted November 21, 2019, revised July 13, 2020): a traffic simulation on 40 daily snapshots of the public network from February and March 2019; 'the annual RoI is way below 5% for almost all relevant entities'; traffic or fees would have to rise by orders of magnitude for routing to be economically viable", url: "https://arxiv.org/pdf/1911.09432" }
  - { label: "Joseph Poon and Thaddeus Dryja - The Bitcoin Lightning Network: Scalable Off-Chain Instant Payments (draft 0.5.9.2, January 14, 2016), section 9.3: intermediary nodes must be online and sign automatically, so they are at risk and should not hold a substantial amount in a hot wallet", url: "https://lightning.network/lightning-network-paper.pdf" }
  - { label: "LearnBitcoin - Lightning Routing (rabbit hole): how a wallet picks a route, why payments fail, what each hop knows, and the fee market for routing, with fees in millisatoshis and parts per million", url: "https://www.learnbitcoin.com/rabbit-hole/lightning-routing" }
relatedTerms:
  - gossip-protocol-lightning
  - lightning-channel
  - lightning-network
  - lightning-routing
  - liquidity
  - node-operator
  - lightning-node
  - onion-routing-lightning
  - htlc-hashed-time-locked-contract
  - lightning-channel-capacity
  - balanced-channel-lightning
liveWidget: ~
---

A routing node is a Lightning node that forwards other people's payments. When a payment has to cross several channels to reach its recipient, each node in the middle takes it in on one channel, passes it out on another, and keeps a small fee. Any node with announced channels to two or more others can do this. The specification's own words for it are forwarding node and hop.

## What a routing node does

On Lightning the payer's wallet chooses the whole route. A routing node on that route receives a conditional payment, an [HTLC](/glossary/htlc-hashed-time-locked-contract), from the node before it and offers a matching one to the node after it. Both are locked to the same secret. When the next node claims its payment by revealing the secret, the routing node uses it to claim the incoming one.

The node does this with its own money. It pays out of its balance in one channel and is paid back, with its fee on top, in another. It learns little along the way: [onion routing](/glossary/onion-routing-lightning) hides who is paying and who is being paid.

## How a routing node earns fees

Each node sets a price for forwarding through each of its channels and announces it to the network in a `channel_update` message. Two fields defined in BOLT 7 carry the price:

- `fee_base_msat`: a flat fee per payment, in millisatoshis (thousandths of a satoshi).
- `fee_proportional_millionths`: a fee for each satoshi forwarded, in millionths. It is often quoted in parts per million (ppm).

The fee is `fee_base_msat + (amount_to_forward * fee_proportional_millionths / 1000000)`. BOLT 7 works an example: a node asking 200 millisatoshis plus 2,000 millionths forwards 4,999,999 millisatoshis, just under 5,000 satoshis, and earns 10,199 millisatoshis, about 10 satoshis. [LND](/glossary/lightning-network-daemon-lnd), one free implementation, ships with defaults of 1,000 millisatoshis and 1 millionth, which comes to 2 satoshis on a payment of a million satoshis.

The payer's wallet reads these prices and adds each hop's fee to the amount it sends. The routing node keeps the difference between what comes in and what it passes on. A payment that fails further along is cancelled at every hop and earns the node nothing.

## What a routing node needs

**Bitcoin on the right side of each channel.** A payment can leave through a channel only if the node's own balance there covers it. Every forward moves balance out of one channel and into another, so a busy node's channels drift to one side and stop carrying payments in that direction. The [liquidity](/glossary/liquidity) entry explains inbound and outbound balance and the ways of shifting it, each of which has a price.

**Uptime.** A channel is usable only while both of its nodes are connected. BOLT 7 lets a node flag a channel as disabled when its partner cannot be reached, and a payment sent to it fails.

**Deadlines with margin.** A third field, `cltv_expiry_delta`, is the number of blocks the node takes off a payment's deadline before passing it on. That gap is the time it has to settle on the blockchain if a neighbour stops responding. BOLT 2 warns that a node "is at risk" when the gap is too small and suggests at least 34 blocks. LND's default is 80.

**Keys that stay online.** Every forward needs a signature, so the node's keys sit on a machine that is always connected. The 2016 Lightning paper by Joseph Poon and Thaddeus Dryja said intermediary nodes "must be online and will likely be processing the transaction automatically", and advised against keeping a substantial amount in such a hot wallet.

## How much does a routing node make?

This site has no current figure for what routing nodes earn, and nothing on this page is a promise of income. The network keeps no public record of who forwarded what, so income can only be reported by operators themselves or estimated.

The one sourced estimate this entry can offer is old. Ferenc Beres, Istvan Andras Seres and Andras A. Benczur simulated traffic over snapshots of the public network from February and March 2019, and compared each large node's estimated yearly fee income with the bitcoin held in its channels. They found that "the annual RoI is way below 5% for almost all relevant entities" (RoI is return on investment). They concluded that traffic or fees would have to rise "by orders of magnitude to make payment routing economically viable." It was a simulation resting on assumptions, about a network that has changed since.

Opening each channel also has an on-chain cost, which the fee formula does not show.

## Questions people ask

### What is a Lightning routing node?

It is a Lightning node that forwards payments between other people. A payment that cannot go straight from payer to recipient crosses several channels, and each node in between passes it along and keeps a fee.

### How does a routing node earn fees?

It advertises a price for each of its channels: a flat base fee plus a share of the amount. The payer's wallet adds that fee to the payment, and the node keeps the difference between what it receives and what it forwards. It earns only on payments that complete.

### How much does a routing node make?

This site has no current, sourced figure and makes no promise of income. A simulation study of the network as it stood in early 2019 estimated yearly returns far below 5% of the bitcoin committed for almost all the large routing nodes it examined.

### What does a routing node need?

It needs channels with bitcoin on the right side, a machine that stays online with the node's keys on it, and forwarding deadlines set with enough margin.

The [Lightning Routing](/rabbit-hole/lightning-routing) rabbit hole follows a payment across several hops and covers the fee market for routing.

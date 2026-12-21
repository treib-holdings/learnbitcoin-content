---
title: "Loop In/Out"
searchTitle: "Loop In and Loop Out: Lightning Loop Swaps Explained"
searchDescription: "Lightning Loop is Lightning Labs' swap service. Loop Out moves channel balance to the chain and Loop In refills a channel. How it works and what it costs."
slug: loop-inout
draft: false
updated: "2026-12-21"
shortDefinition: "The two swaps of Lightning Loop, a Lightning Labs service. Loop Out moves channel balance to an on-chain address; Loop In refills a channel from the chain."
keyTakeaways:
  - "Lightning Loop is one company's service, built on a general technique called the submarine swap"
  - "Loop Out empties your side of a channel to the chain and makes room to receive; Loop In refills it so you can spend"
  - "The channel stays open and keeps its capacity; only the split between its two sides changes"
  - "Its makers call it non-custodial: the server cannot take the swap funds unless the swap completes"
  - "A swap costs a server fee, a miner fee and Lightning routing fees, quoted before you commit"
sources:
  - { label: "Lightning Labs docs - Loop: Loop Out sends Lightning funds to an on-chain address, Loop In sends on-chain bitcoin into a channel; Loop Out transactions are batched to save on fees (checked October 12, 2026)", url: "https://docs.lightning.engineering/lightning-network-tools/loop" }
  - { label: "Lightning Labs docs - The Loop CLI: fees are quoted per swap; worked example of a 1,000,000 sat Loop Out costing 3,260 sat to the server, 6,802 sat on-chain and 2,524 sat in routing fees, plus a 30,000 sat prepayment that counts toward the swap (checked October 12, 2026)", url: "https://docs.lightning.engineering/lightning-network-tools/loop/the-loop-cli" }
  - { label: "Lightning Labs docs - Loop, Get Started: Loop comes bundled with Lightning Terminal (litd) and requires LND (checked October 12, 2026)", url: "https://docs.lightning.engineering/lightning-network-tools/loop/get-started" }
  - { label: "lightninglabs/loop docs - FAQ: what the Loop Out and Loop In fee lines mean; the prepay is counted toward the swap amount if the swap completes (checked October 12, 2026)", url: "https://github.com/lightninglabs/loop/blob/master/docs/faqs.md" }
  - { label: "lightninglabs/loop README - non-custodial service; Loop Out converts outbound into inbound liquidity, Loop In refills depleted channels; requires lnd (checked October 12, 2026)", url: "https://github.com/lightninglabs/loop" }
  - { label: "lightninglabs/loop docs - Loop Architecture (docs/architecture.md): 'Lightning Loop's architecture for orchestrating submarine swaps is based on a client/server concept'; the client daemon loopd connects to a local lnd wallet; the server daemon is 'opaque', is not a trusted component and 'cannot access the swap funds unless the swap enters the complete phase'; the six phases of a Loop Out; a Loop In sends funds to an on-chain HTLC and the server then pays the client's Lightning invoice", url: "https://github.com/lightninglabs/loop/blob/master/docs/architecture.md" }
  - { label: "Lightning Labs - Announcing Lightning Loop Alpha: An Easier Way to Receive on Lightning, by Alex Bosworth (March 20, 2019): the initial release, with Loop Out only; channels 'are like tubes of money'; a seller whose channels have filled up loops out to receive again; the client software and protocol are open source and MIT-licensed", url: "https://lightning.engineering/posts/2019-03-20-loop/" }
  - { label: "Lightning Labs - Closing the Lightning Loop: Announcing Loop In, by Alex Bosworth (June 26, 2019): Loop In added; without it a user with an empty channel closes it and opens a new one", url: "https://lightning.engineering/posts/2019-06-25-loop-in/" }
  - { label: "Bitcoin Optech - Submarine swaps (topic page): 'trust-minimized atomic swaps of offchain bitcoins for onchain bitcoins'; a payment secured by an HTLC is routed over Lightning to a service provider who creates an on-chain output paying the same HTLC", url: "https://bitcoinops.org/en/topics/submarine-swaps/" }
  - { label: "Bitcoin Optech - Splicing (topic page): splicing transfers funds from on-chain outputs into a payment channel, or from a channel to independent on-chain outputs; splice in means adding funds to a channel", url: "https://bitcoinops.org/en/topics/splicing/" }
  - { label: "LearnBitcoin - Lightning Routing (rabbit hole), section 6, Why Payments Fail: insufficient liquidity, when a hop in the chosen route does not have enough balance on the outbound side", url: "https://www.learnbitcoin.com/rabbit-hole/lightning-routing" }
relatedTerms:
  - lightning-channel
  - lightning-channel-capacity
  - lightning-network
  - liquidity
  - liquidity-ads
  - submarine-swap
  - atomic-swap
  - htlc-hashed-time-locked-contract
  - lightning-channel-splicing
  - lightning-network-daemon-lnd
  - routing-node
liveWidget: ~
---

Loop In and Loop Out are the two swaps offered by Lightning Loop, a service that the company Lightning Labs runs for people who operate a Lightning node. A Loop Out sends bitcoin from a Lightning channel to an ordinary on-chain address, and a Loop In sends on-chain bitcoin into a channel. Both are [submarine swaps](/glossary/submarine-swap), a general technique that Loop packages as one company's service.

## Why move funds between a channel and the chain

A [Lightning channel](/glossary/lightning-channel) holds a fixed amount of bitcoin, split between its two sides. Lightning Labs' announcement of Loop compared channels to "tubes of money": payments push the money toward one end or the other, and the total stays the same. You can send only what sits on your side and receive only what sits on the other. That split is the channel's [liquidity](/glossary/liquidity).

- **Loop Out** is for a node that mostly receives. A seller's channels fill up with what customers have paid, until no more can come in. A Loop Out moves that balance to a Bitcoin address and leaves the channels open, with room to receive again.
- **Loop In** is for a node that mostly spends. When its side of a channel runs low, a Loop In refills it from on-chain bitcoin.

The alternative is to close the channel and open a new one. A swap keeps the channel and its capacity and changes only the split. A [splice](/glossary/lightning-channel-splicing) is a different tool, which adds funds to a channel or takes them out.

## How a Loop swap runs

Loop has two halves. The client, `loopd`, is open-source software that runs beside the operator's own LND node, and it works only with LND. The server belongs to Lightning Labs, and the project's architecture document calls it "opaque". Lightning Labs released Loop on March 20, 2019 with Loop Out alone, and added Loop In on June 26, 2019.

In a Loop Out, the client pays the server over Lightning, with the payment locked to the hash of a secret that only the client knows. The server then locks bitcoin on-chain to the same hash, in an [HTLC](/glossary/htlc-hashed-time-locked-contract). When the client takes the on-chain coins it reveals the secret, and the server uses the secret to collect the Lightning payment.

A Loop In runs the other way. The client locks bitcoin in an on-chain HTLC, and once that confirms, the server pays the client's Lightning invoice and collects the coins.

A swap that fails can still cost something. If a Loop In does not complete, the bitcoin stays locked in the on-chain contract for a number of blocks that the server states in its terms. A Loop Out begins with a small prepayment, and if the client never completes the swap, the server keeps it as what the documentation calls a "no show penalty".

## What it costs

A swap has three costs, and the client quotes them before the swap starts:

- a swap fee to the Loop server
- the miner fee for the on-chain transaction
- routing fees for the Lightning payment

The prepayment on a Loop Out counts toward the swap amount if the swap completes. Loop Out transactions are batched to save on miner fees, unless the operator asks for a fast swap.

## Questions people ask

### What are Loop In and Loop Out?

They are the two directions of Lightning Loop, a swap service from Lightning Labs for people who run an LND node. Loop Out moves balance from a channel to an on-chain address, which makes room to receive. Loop In moves on-chain bitcoin into a channel, which restores the ability to spend.

### How does a submarine swap work?

One side pays over Lightning and the other pays on-chain, and both payments are locked to the same secret. Claiming one of them reveals the secret that unlocks the other, so the two happen together or not at all. The [submarine swap](/glossary/submarine-swap) entry covers the technique, which is not Loop's alone.

### Is a Loop swap custodial?

Lightning Labs describes Loop as "a non-custodial service". Its architecture document says the server does not have to be trusted, because it "cannot access the swap funds unless the swap enters the 'complete' phase." The operator still depends on that one company for the service itself, including the smallest and largest swap it will do.

### What does a Loop swap cost?

A server fee, a miner fee and Lightning routing fees. All three depend on the server's terms and on fees at that moment, so the figure to trust is the one the client's `loop quote` command gives before the swap.

[Lightning Routing](/rabbit-hole/lightning-routing) follows a payment across several channels and shows what happens when one of them has too little balance on the sending side.

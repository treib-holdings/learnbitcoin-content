---
title: "Liquidity Ads"
slug: liquidity-ads
draft: false
updated: "2026-12-22"
shortDefinition: "A Lightning proposal that lets a node advertise a price for putting its own funds into a channel another node opens, so the buyer gets inbound capacity."
keyTakeaways:
  - "A node advertises a fee for adding its funds to a channel that another node opens; the buyer pays the fee as part of the channel open"
  - "Helps new merchants or heavy receivers get inbound liquidity"
  - "Still a proposal: not in the Lightning specification on December 22, 2026, with implementations in Core Lightning and Eclair"
sources:
  - { label: "Bitcoin Optech - Liquidity advertisements (topic page): 'an experimental feature of LN that allows a node to publicize its willingness to contribute funds (liquidity) to a new channel requested by a remote peer'; the buyer 'pays the lease fee using a dual-funded channel open'", url: "https://bitcoinops.org/en/topics/liquidity-advertisements/" }
  - { label: "lightning/bolts - pull request 878, option_will_fund: liquidity ads, by niftynei: a draft specification for adding liquidity ads to the dual-funding flow, opened June 7, 2021 and closed October 21, 2024 without being merged", url: "https://github.com/lightning/bolts/pull/878" }
  - { label: "lightning/bolts - pull request 1153, Extensible Liquidity Ads, by Bastien Teinturier, opened April 15, 2024 (still open on December 22, 2026): buyers 'connect to sellers and request liquidity, at one of the advertised rates'; 'Sellers should keep the channel open for at least a month, but there is no way to guarantee that'; 'Credits to @niftynei for the original design'", url: "https://github.com/lightning/bolts/pull/1153" }
  - { label: "Bitcoin Optech Newsletter (July 28, 2021): C-Lightning #4639 adds experimental support for the liquidity advertisements proposed in BOLTs #878; a node uses the gossip protocol to advertise its willingness to lease out its funds 'for a period of time'; there is 'no way to enforce that the advertising node actually routes payments'", url: "https://bitcoinops.org/en/newsletters/2021/07/28/" }
  - { label: "Bitcoin Optech Newsletter (October 4, 2024): Eclair #2848 implements extensible liquidity advertisements as specified in the proposed BOLTs #1153; usable 'when creating a dual-funded channel, or when adding additional liquidity to an existing channel via splicing'", url: "https://bitcoinops.org/en/newsletters/2024/10/04/" }
  - { label: "Core Lightning - funderupdate command reference: setting the lease options 'will activate channel leases for this node, and advertise these values via the lightning gossip network'; option_will_fund 'commits funds for 4032 blocks (~1mo)'; the lease fee is 'paid by the opening node'", url: "https://github.com/ElementsProject/lightning/blob/master/doc/schemas/funderupdate.json" }
  - { label: "Core Lightning - fundchannel command reference: request_amt is the amount of liquidity to lease from the peer, passed with the lease terms the buyer expects; if the terms the peer offers do not match, 'we will fail to open the channel'", url: "https://github.com/ElementsProject/lightning/blob/master/doc/schemas/fundchannel.json" }
relatedTerms:
  - lightning-channel
  - lightning-channel-capacity
  - liquidity
  - loop-inout
  - routing-node
liveWidget: ~
---

Liquidity ads are a way for a Lightning node to sell inbound capacity. The node announces a price for putting some of its own funds into a channel that another node opens with it. A node that needs to be able to receive payments picks an offer, opens the channel and pays the fee as part of the open. Bitcoin Optech describes them as "an experimental feature" of Lightning.

They are not part of the Lightning specification. A draft was proposed for it in June 2021, built on dual-funded channels (channels both sides pay into), and Core Lightning added experimental support the next month. That draft was closed in October 2024 without being merged. A second design, called extensible liquidity ads, was proposed in April 2024 and credits the first. It was still an open proposal on December 22, 2026. Eclair implements the second design, which also lets a buyer add capacity to a channel it already has.

What problem it solves. A node that has just opened its first channel can send through it but cannot receive, because all the funds sit on its own side. That matters most to merchants and services. Before liquidity ads the choices were:

- **Spend first** to free up inbound capacity. That needs something to spend on, and it frees only as much as you spend.
- **Find a peer by hand.** Ask around for someone willing to open a channel to you. Hit and miss, and it does not scale.
- **Buy from a company** that sells channels. It works, but it leaves the market for inbound capacity with a few providers.

With liquidity ads any node can advertise and any node can buy. Each seller sets its own price, and the terms are stated up front.

How it works in Core Lightning. The seller sets a flat fee and a fee in proportion to the amount requested, and commits to a ceiling on the routing fees it will charge over the channel. Those terms go out over Lightning's gossip network. The buyer opens a dual-funded channel, names the amount it wants and the terms it expects, and pays the fee in the same step. If the seller's terms no longer match, the channel does not open. The seller's funds are then committed for 4,032 blocks, about a month.

The limits are worth knowing. Nothing forces a seller to route payments once the channel exists. The newer design also drops the lock on the seller's funds: its text says sellers "should keep the channel open for at least a month, but there is no way to guarantee that", and leaves it to buyers to stay away from a seller who closes early.

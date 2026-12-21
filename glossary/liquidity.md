---
title: "Liquidity"
searchTitle: "What Is Liquidity in Bitcoin? Markets and Lightning Channels"
searchDescription: "Liquidity means two things in Bitcoin: how easily it trades without moving the price, and how much a Lightning channel can send or receive. Both explained."
slug: liquidity
draft: false
updated: "2026-12-21"
shortDefinition: "How easily bitcoin can be traded without moving its price. On Lightning, how much balance sits on each side of a channel to send or receive."
keyTakeaways:
  - "A liquid market lets you buy or sell quickly, in size, with little effect on the price"
  - "It is read from the bid-ask spread, the depth of the order book and how fast prices recover after a trade"
  - "Bitcoin trades around the clock on many separate venues, so liquidity differs from one to the next"
  - "On Lightning, outbound liquidity is what you can send and inbound liquidity is what you can receive"
  - "A channel you fund yourself starts with no inbound liquidity"
sources:
  - { label: "Lightning Labs docs - Loop: Loop Out sends Lightning funds to an on-chain address, Loop In sends on-chain bitcoin into a channel; emptying a channel acquires inbound capacity (checked October 12, 2026)", url: "https://docs.lightning.engineering/lightning-network-tools/loop" }
  - { label: "US Commodity Futures Trading Commission - CFTC Glossary: Liquid Market, 'A market in which selling and buying can be accomplished with minimal effect on price'; Bid-Ask Spread, the difference between the bid price and the ask or offer price", url: "https://www.cftc.gov/LearnAndProtect/AdvisoriesAndArticles/CFTCGlossary/index.htm" }
  - { label: "US Securities and Exchange Commission, Investor.gov glossary - Liquidity (or Marketability): liquid investments 'can be sold readily and without paying a hefty fee to get money when it is needed'; a stock's liquidity is 'how rapidly shares of a stock can be bought or sold without substantially impacting the stock price'; stocks with low liquidity 'may be difficult to sell and may cause you to take a bigger loss if you cannot sell the shares when you want to'", url: "https://www.investor.gov/introduction-investing/investing-basics/glossary/liquidity-or-marketability" }
  - { label: "Bank for International Settlements, Committee on the Global Financial System - Market Liquidity: Research Findings and Selected Policy Implications (May 1999), overview, as the Internet Archive saved it on August 11, 2025: 'a liquid market is a market where participants can rapidly execute large-volume transactions with a small impact on prices'; the three dimensions of tightness, depth and resiliency; 'The sharp evaporation of liquidity from some markets' following the Asian and Russian crises", url: "https://web.archive.org/web/20250811014606/https://www.bis.org/publ/cgfs11overview.pdf" }
  - { label: "US Securities and Exchange Commission - Release No. 34-99306 (January 10, 2024), footnote 36: 'The spot bitcoin market has grown since 2009 into a 24-hour, global marketplace. However, due to the unregulated and fragmented nature of the spot bitcoin market, there are no authoritative published figures for spot bitcoin trading'", url: "https://www.sec.gov/files/rules/sro/nysearca/2024/34-99306.pdf" }
  - { label: "BOLT 2 - Peer Protocol for Channel Management: funding_satoshis 'is the amount the sender is putting into the channel'; the channel reserve, 1% of the channel total suggested, kept so each side 'always has something to lose'; at first 'only one side has funds'; in the version 2 opening, the accepter may also contribute to the funding transaction; a splice adds to or removes from a channel balance", url: "https://github.com/lightning/bolts/blob/master/02-peer-protocol.md" }
  - { label: "BOLT 7 - P2P Node and Channel Discovery: a channel_announcement proves that the funding transaction pays to the two nodes' keys; a channel_update carries fees, an expiry delta and htlc_minimum_msat and htlc_maximum_msat, the last at most the channel capacity, and has no field for the balance", url: "https://github.com/lightning/bolts/blob/master/07-routing-gossip.md" }
  - { label: "BOLT 4 - Onion Routing Protocol: a forwarding node returns temporary_channel_failure on a transient error in the outgoing channel, 'e.g. channel capacity reached'; the error means 'The channel from the processing node was unable to handle this HTLC, but may be able to handle it, or others, later'", url: "https://github.com/lightning/bolts/blob/master/04-onion-routing.md" }
  - { label: "Lightning Labs docs - How to Get Inbound Capacity on the Lightning Network: Alice opens a 1,000,000-satoshi channel and has no inbound capacity; after paying 300,000 she can receive up to 300,000; 'Alice's inbound capacity = Bob's outbound capacity'; 'for every satoshi we spend, we gain one satoshi in inbound capacity'", url: "https://docs.lightning.engineering/the-lightning-network/liquidity/how-to-get-inbound-capacity-on-the-lightning-network" }
  - { label: "Lightning Labs docs - Understanding Liquidity: on Lightning, 'liquidity refers to the ability to move funds between participants on the network'; 'we should expect to be compensated for providing liquidity while paying others to provide us with liquidity'; a routing node needs both inbound and outbound capacity", url: "https://docs.lightning.engineering/the-lightning-network/liquidity/understanding-liquidity" }
  - { label: "Bitcoin Optech - Dual funding (topic page): 'receivers who open a new single funded channel can't use it to receive funds until they've spent funds'; dual funding is creating a channel where both parties can contribute funds", url: "https://bitcoinops.org/en/topics/dual-funding/" }
  - { label: "Bitcoin Optech - Liquidity advertisements (topic page): an experimental feature that lets a node publicize its willingness to contribute funds to a new channel requested by a remote peer, for a stated lease time and fee", url: "https://bitcoinops.org/en/topics/liquidity-advertisements/" }
  - { label: "LearnBitcoin - Lightning Routing (rabbit hole), section 6, Why Payments Fail: insufficient liquidity, when a hop in the chosen route does not have enough balance on the outbound side", url: "https://www.learnbitcoin.com/rabbit-hole/lightning-routing" }
relatedTerms:
  - balanced-channel-lightning
  - lightning-channel
  - lightning-channel-capacity
  - liquidity-ads
  - loop-inout
  - price-slippage
  - market-depth
  - volatility
  - submarine-swap
  - lightning-channel-splicing
  - routing-node
  - lightning-network
liveWidget: ~
---

Liquidity is how easily something can be traded or moved without delay and without shifting its price. In Bitcoin the word has two separate uses. In markets it describes how readily bitcoin can be bought or sold close to the quoted price, and on the Lightning Network it describes how much bitcoin sits on each side of a payment channel, which decides what you can send and receive.

## Market liquidity

The CFTC, the US commodities regulator, defines a liquid market as one "in which selling and buying can be accomplished with minimal effect on price." The SEC, the US securities regulator, says much the same of a stock, whose liquidity is "how rapidly shares of a stock can be bought or sold without substantially impacting the stock price."

A report by a group of central banks, published by the Bank for International Settlements in May 1999, describes three things to look at:

- **Tightness.** How far trades happen from the middle price, usually read from the bid-ask spread.
- **Depth.** How much can be traded without moving the price, or how many orders are waiting on the book.
- **Resiliency.** How quickly the price recovers after trades have pushed it.

A large order fills near the quoted price in a liquid market and suffers [slippage](/glossary/price-slippage) in a thin one. The SEC warns that stocks with low liquidity "may be difficult to sell and may cause you to take a bigger loss if you cannot sell the shares when you want to." Liquidity can also disappear. The report was written after what it called the "sharp evaporation of liquidity from some markets" that followed the Asian and Russian crises.

Bitcoin has no single market. In January 2024 the SEC described spot trading as "a 24-hour, global marketplace" that is "unregulated and fragmented," with "no authoritative published figures for spot bitcoin trading." So liquidity is a fact about one venue at one moment, and market-wide volume figures deserve caution.

## Lightning liquidity

A [Lightning channel](/glossary/lightning-channel) is an amount of bitcoin locked up jointly by two parties. The total is the channel's [capacity](/glossary/lightning-channel-capacity). What changes with every payment is how that total is divided between the two sides.

- **Outbound liquidity** is the balance on your side, which you can send.
- **Inbound liquidity** is the balance on your partner's side, which you can receive.

Lightning Labs' documentation gives a plain example. Alice opens a channel to Bob with 1,000,000 satoshis of her own. She can send up to that amount and receive nothing, since one more satoshi would push her balance past the channel's capacity. After she pays Bob 300,000 satoshis, she can receive up to 300,000. Her inbound capacity is always Bob's outbound capacity.

The Lightning specification shows why channels start lopsided. In the original channel opening of BOLT 2, the funding is "the amount the sender is putting into the channel," and at first "only one side has funds." Each side must also keep a reserve, with 1% of the channel suggested, so that it "always has something to lose" if it tries to cheat.

Under BOLT 7, a channel's owners announce it to the network with proof of its funding output, along with fees and limits. No field carries the balance, so a sender choosing a route cannot see whether a channel along the way has enough on the right side. When one does not, the payment fails at that hop and the sender tries another route.

## Getting inbound liquidity

Bitcoin Optech states the newcomer's problem: receivers who open a channel with their own funds "can't use it to receive funds until they've spent funds." The ways around it:

- **Spend.** Every satoshi you pay out becomes a satoshi you can receive.
- **Swap out.** A [submarine swap](/glossary/submarine-swap) sends Lightning balance out of the channel and returns it as on-chain bitcoin, which empties your side and makes room. [Loop Out](/glossary/loop-inout) is one such service.
- **Have the other side bring funds.** A dual-funded channel lets both parties contribute, a peer can lease funds to you through [liquidity ads](/glossary/liquidity-ads) (an experimental feature), and a [splice](/glossary/lightning-channel-splicing) lets either party add funds to a channel that is already open.

Each of these has a price. Lightning Labs' documentation puts it this way: "we should expect to be compensated for providing liquidity while paying others to provide us with liquidity."

## Questions people ask

### What is liquidity?

Liquidity is the ease of trading or moving an asset without delay and without changing its price. The CFTC calls a market liquid when "selling and buying can be accomplished with minimal effect on price." The SEC's investor glossary adds that liquid investments "can be sold readily and without paying a hefty fee to get money when it is needed."

### What does liquidity mean in Bitcoin?

It means two things. For bitcoin as an asset, it is how much can be bought or sold on a given exchange without moving the price. For the Lightning Network, it is how much balance sits on each side of a payment channel, which sets what the channel's owners can send and receive.

### Why does liquidity matter?

In a market it decides what a trade really costs, since thin liquidity means wide spreads and slippage, and it can dry up in a crisis. On Lightning it decides whether a payment goes through at all, because a channel without enough balance on the right side cannot carry it.

### What is inbound and outbound liquidity on Lightning?

Outbound liquidity is the balance on your side of your channels, which you can send. Inbound liquidity is the balance on the other side, which others can send to you. A channel you fund yourself starts with outbound liquidity only, and every satoshi you spend from it becomes a satoshi you can receive.

[Lightning Routing](/rabbit-hole/lightning-routing) follows a payment across several channels and shows where it fails for want of liquidity.

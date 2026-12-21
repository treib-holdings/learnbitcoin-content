---
title: "Price Slippage"
searchTitle: "What Is Slippage? Why a Trade Fills at a Different Price"
searchDescription: "Slippage is the gap between the price you expected and the price your order got. What causes it, how a limit order caps it, and how it can go in your favor."
slug: price-slippage
draft: false
updated: "2026-12-21"
shortDefinition: "The difference between the price you expected when you placed a trade and the price you got. Largest on big market orders and in fast markets."
keyTakeaways:
  - "Slippage is the change in price between placing an order and its execution"
  - "A market order takes the best prices on the order book first and then worse ones, so a large order slips more"
  - "A limit order cannot fill at a worse price than the one you named, but it may not fill at all"
  - "It can go either way: a US regulator penalized a dealer that kept the favorable kind for itself"
  - "It belongs to the markets where bitcoin is traded; a payment on the Bitcoin network moves an exact amount"
sources:
  - { label: "US Commodity Futures Trading Commission - In the Matter of Forex Capital Markets LLC, order of October 3, 2011: 'slippage (i.e., the change in price between order placement and execution)'; positive slippage is slippage in a customer's favor, negative slippage is not; customers were denied the benefit of any positive price slippage but forced to bear the consequences of any negative slippage; more than 57,000 customers and approximately $8,261,937; FXCM consented without admitting or denying the findings", url: "https://www.cftc.gov/sites/default/files/idc/groups/public/@lrenforcementactions/documents/legalpleading/enffxcmorder10032011.pdf" }
  - { label: "US Commodity Futures Trading Commission - Release 6119-11 (October 3, 2011): Forex Capital Markets LLC ordered to pay a $6 million civil monetary penalty and restitution of $8,261,937; more than 57,000 customer accounts", url: "https://www.cftc.gov/PressRoom/PressReleases/6119-11" }
  - { label: "National Futures Association - Interpretive Notice 9064, Compliance Rule 2-36: Requirements for Forex Transactions (adopted September 2, 2011; effective March 26, 2012): the price when an order reaches the dealer may differ from the price when the customer submitted it, and 'The difference between these two prices is commonly referred to as slippage'; a dealer 'must apply the slippage settings uniformly regardless of the direction in which the market has moved'", url: "https://www.nfa.futures.org/rulebooksql/rules.aspx?Section=9&RuleID=9064" }
  - { label: "US Commodity Futures Trading Commission - CFTC Glossary: Market Order ('at whatever price is obtainable at the time it is entered'), Limit Order, Bid, Offer, Bid-Ask Spread, Order Book, Hidden Quantity Order (also called Iceberg), Block Trade ('A large transaction that is negotiated off an exchange's centralized trading facility'); the National Futures Association, a self-regulatory organization responsible, under CFTC oversight, for certain aspects of the regulation of futures professionals", url: "https://www.cftc.gov/LearnAndProtect/AdvisoriesAndArticles/CFTCGlossary/index.htm" }
  - { label: "US Securities and Exchange Commission, Investor.gov - Types of Orders: a market order 'guarantees that the order will be executed, but does not guarantee the execution price' and generally executes at or near the current bid (for a sell order) or ask (for a buy order); 'A limit order is an order to buy or sell a security at a specific price or better'; when the stop price is reached, a stop order becomes a market order", url: "https://www.investor.gov/introduction-investing/investing-basics/how-stock-markets-work/types-orders" }
  - { label: "US Securities and Exchange Commission, Investor.gov glossary - Market Order: 'The disadvantage is the price you pay when your order is executed may not be the price you expected'", url: "https://www.investor.gov/introduction-investing/investing-basics/glossary/market-order" }
  - { label: "US Securities and Exchange Commission, Office of Investor Education and Advocacy - Investor Bulletin: Trading Basics, Understanding the Different Ways to Buy and Sell Stock (SEC Pub. No. 141, March 2011): a fast-moving market may cause parts of a large market order to execute at different prices; 'A limit order is an order to buy or sell a stock at a specific price or better'; 'A limit order is not guaranteed to execute'; the price received on a stop order 'can deviate significantly from the stop price in a fast-moving market'", url: "https://www.sec.gov/investor/alerts/trading101basics.pdf" }
  - { label: "US Securities and Exchange Commission - Trade Execution: What Every Investor Should Know (January 15, 2013): 'investors may not always receive the price they saw on their screen or the price their broker quoted over the phone'; price improvement is the opportunity, but not the guarantee, of a better price than the one quoted publicly", url: "https://www.sec.gov/reportspubs/investor-publications/investorpubstradexechtm.html" }
  - { label: "Bitcoin Developer Guide - Transactions: each output of a transaction 'has an amount in satoshis which it pays to a conditional pubkey script'", url: "https://developer.bitcoin.org/devguide/transactions.html" }
relatedTerms:
  - bull-market
  - clearing-price
  - dca-dollar-cost-averaging
  - exchange
  - futures
  - golden-cross
  - iceberg-order
  - market-capitalization
  - market-depth
  - price-discovery
  - price-floor-btc
  - volatility
  - liquidity
  - centralized-exchange-cex
liveWidget: ~
---

Slippage is the difference between the price you expected when you placed a trade and the price you actually got. It shows up mostly on market orders, which fill at whatever prices are available, and it grows with the size of the order and the speed of the market. It applies to any traded asset, bitcoin included.

## How an order slips

An exchange keeps an order book for each market: a list of bids (offers to buy) and asks (offers to sell), each for a stated quantity at a stated price. A market order, in the words of the US Commodity Futures Trading Commission (CFTC), is an order to buy or sell "at whatever price is obtainable at the time it is entered." It takes the best price on the book first. If the quantity waiting there is too small, the rest fills at the next best price, and so on.

Take a made-up order book for bitcoin in dollars. The best bid is for 0.5 BTC at $50,000, and behind it are bids for 1 BTC at $49,950 and 2 BTC at $49,900. A market order to sell 3 BTC fills in three parts:

- 0.5 BTC at $50,000
- 1 BTC at $49,950
- 1.5 BTC at $49,900

The seller receives $149,800, an average of about $49,933 per bitcoin against the $50,000 that was showing. That is slippage of about $67 per bitcoin, or 0.13%.

## The other cause is time

Prices also move between the sending of an order and its execution. The US Securities and Exchange Commission (SEC) tells stock investors that they "may not always receive the price they saw on their screen or the price their broker quoted over the phone." The CFTC's definition of slippage rests on that delay: "the change in price between order placement and execution." A stop order is especially exposed, because it becomes a market order once its trigger price is reached, and the SEC notes that the price received "can deviate significantly from the stop price in a fast-moving market."

## It can go in your favor

The price can also move your way before the order executes. The CFTC calls that positive slippage, and for stocks the SEC's term is price improvement.

On October 3, 2011 the CFTC ordered the currency dealer FXCM to pay a $6 million penalty and $8,261,937 in restitution. The Commission found that its platforms had passed negative slippage on to customers and kept the positive kind, across more than 57,000 accounts. FXCM settled without admitting or denying the findings. The National Futures Association, which regulates [futures](/glossary/futures) and currency dealers under CFTC oversight, now tells its members that a dealer "must apply the slippage settings uniformly regardless of the direction in which the market has moved."

## What limits it

A limit order names the worst price you will accept. The SEC defines it as "an order to buy or sell a stock at a specific price or better," so it cannot slip past the limit. The SEC states the cost: "A limit order is not guaranteed to execute." If the market never reaches the limit, the order does not trade.

Large traders have other tools. A big order can be split into pieces spread over time, which leaves it exposed to whatever the price does meanwhile. It can be shown to the market a part at a time, as an [iceberg order](/glossary/iceberg-order). Or it can be negotiated away from the order book as what the CFTC glossary calls a block trade, "a large transaction that is negotiated off an exchange's centralized trading facility."

## Slippage and Bitcoin

Slippage happens in the markets where bitcoin is bought and sold, and the Bitcoin network itself plays no part in it. Every output of a Bitcoin transaction "has an amount in satoshis," so a payment from one wallet to another delivers the amount that was signed.

It also differs from the bid-ask spread, the standing gap between the best bid and the best ask, which even a small order pays. How far a larger order slips depends on the [liquidity](/glossary/liquidity) and [market depth](/glossary/market-depth) of the venue at that moment.

## Questions people ask

### What is slippage in trading?

Slippage is the gap between the price you expected and the price at which your order was filled. The CFTC has defined it as "the change in price between order placement and execution." If you expected $50,000 and your order averaged $49,933, the slippage was $67, or 0.13%.

### What causes slippage?

An order larger than the quantity offered at the best price has to take worse prices to finish, and the price can change between the moment an order is sent and the moment it executes. A thin order book makes the first worse, and a fast market the second.

### How do traders limit slippage?

The main tool is the limit order, which cannot fill at a worse price than the one named. Large orders are also split into smaller ones over time, partly hidden, or negotiated away from the order book. A limit order "is not guaranteed to execute," so the protection comes with the risk of not trading.

### What is a limit order?

It is an order to buy or sell at a stated price or better. A buy limit order can fill only at the limit price or lower, and a sell limit order only at the limit price or higher. A market order does the opposite and fills at once at whatever prices are available.

For a first small purchase, the Journey chapter [If You Decide to Hold Some](/journey/using-bitcoin) walks through checking the total before you agree to it.

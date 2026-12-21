---
title: "Iceberg Order"
searchTitle: "What Is an Iceberg Order? How Hidden Order Size Works"
searchDescription: "An iceberg order shows the market only part of a large order and refills as it trades. How it works, why traders use one, and whether it is legal."
slug: iceberg-order
draft: false
updated: "2026-12-21"
shortDefinition: "A limit order that shows only part of its size on an exchange's order book and reveals more as each visible part trades."
keyTakeaways:
  - "Only a slice of the order, the peak, is displayed; when it trades, the next slice appears"
  - "Traders use it to buy or sell in size without showing the market how much they want"
  - "Also called a reserve order, a hidden quantity order or Max Show; exchanges write it into their rules"
  - "The hidden part generally waits behind displayed orders at the same price, and the refill pattern can be spotted"
  - "It belongs to exchange order books; the Bitcoin network has no order types"
sources:
  - { label: "US Commodity Futures Trading Commission - CFTC Glossary: Hidden Quantity Order, 'An order placed on an electronic trading system whereby only a portion of the order is visible to other market participants. As the displayed part of the order is filled, additional quantities become visible. Also called Iceberg, Max Show'; Limit Order, an order in which the customer specifies a minimum sale price or maximum purchase price; spoofing, entering bids and offers with the intent to cancel before execution, is a disruptive trading practice the Commodity Exchange Act prohibits", url: "https://www.cftc.gov/LearnAndProtect/AdvisoriesAndArticles/CFTCGlossary/index.htm" }
  - { label: "US Securities and Exchange Commission - Concept Release on Equity Market Structure, Release No. 34-61358 (January 14, 2010): 'a reserve order type will display part of the size of an order at a particular price, while holding the balance of the order in reserve and refreshing the displayed size as needed'; in general, displayed orders are given execution priority at any given price over fully undisplayed orders and the undisplayed size of reserve orders", url: "https://www.sec.gov/rules/concept/2010/34-61358.pdf" }
  - { label: "Commission Delegated Regulation (EU) 2017/587 of 14 July 2016 (Official Journal of the European Union, March 31, 2017), Article 8: a reserve order is 'a limit order consisting of a disclosed order relating to a portion of a quantity and a non-disclosed order relating to the remainder of the quantity where the non-disclosed quantity is capable of execution only after its release to the order book as a new disclosed order'", url: "https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32017R0587" }
  - { label: "Stefan Frey and Patrik Sandas - The Impact of Iceberg Orders in Limit Order Books, CFR Working Paper 09-06, University of Cologne (draft of May 17, 2009): a trader submitting an iceberg order specifies a price, a total order size and a peak; signalling trading intentions 'can both help and hurt'; in the 30 DAX stocks on Xetra from January 2 to March 31, 2004, iceberg orders averaged 9% of the shares submitted in non-marketable orders and 16% of the shares executed; the automatic display of a new peak 'creates a distinct pattern in the order book updates'", url: "https://www.econstor.eu/bitstream/10419/41392/1/605038759.pdf" }
  - { label: "Dmitry Zotikov and Anton Antonov - CME Iceberg Order Detection and Prediction (arXiv 1909.09495, September 20, 2019): 'an iceberg order is a limit order where only a fraction of the total order size (display quantity) is shown in the limit order book'; when the peak is executed, the next part of the hidden volume is displayed; CME supports two types of iceberg orders, native and synthetic", url: "https://arxiv.org/pdf/1909.09495" }
  - { label: "Chicago Mercantile Exchange Inc. - CFTC Regulation 40.6(a) certification, Submission No. 19-150 (filed April 10, 2019, hosted by the CFTC), Exhibit B, Market Regulation Advisory Notice RA1904-5 on Rule 575, Disruptive Practices Prohibited: 'The use of iceberg orders, in and of itself, is not considered a violation of Rule 575. However, a violation may exist if an iceberg order is used as part of a scheme to mislead other participants'", url: "https://www.cftc.gov/filings/orgrules/rule041119cmedcm001.pdf" }
  - { label: "US Commodity Futures Trading Commission - press release 7594-17 (July 26, 2017): order filing and settling charges against a New York trader for spoofing, 'bidding or offering with the intent to cancel the bid or offer before execution', with a $635,000 civil monetary penalty and a permanent trading ban; shortly after placing a large spoof order he placed smaller orders, or iceberg orders, on the opposite side of the market", url: "https://www.cftc.gov/PressRoom/PressReleases/7594-17" }
  - { label: "Chicago Mercantile Exchange Inc. - CFTC Regulation 40.2(a) certification, initial listing of the Bitcoin Futures contract, Submission No. 17-417 (December 1, 2017, filed with and hosted by the CFTC): listed for trading on the CME Globex electronic trading platform, effective Sunday, December 17, 2017, for trade date of Monday, December 18, 2017", url: "https://www.cftc.gov/sites/default/files/filings/ptc/17/12/ptc120117cmedcm001.pdf" }
  - { label: "Bitcoin Developer Guide - Transactions: each output of a transaction 'has an amount in satoshis which it pays to a conditional pubkey script'", url: "https://developer.bitcoin.org/devguide/transactions.html" }
relatedTerms:
  - exchange
  - golden-cross
  - price-discovery
  - price-slippage
  - liquidity
  - market-depth
  - futures
  - centralized-exchange-cex
liveWidget: ~
---
An iceberg order is a large order to buy or sell that shows the market only a small part of its size. The visible part sits on an exchange's order book like any other order, and each time it trades, another piece of the hidden remainder appears in its place. The term comes from stock and futures markets. It touches bitcoin only where bitcoin is traded on an [exchange](/glossary/exchange) that offers the order type.

## How it works

The US Commodity Futures Trading Commission (CFTC) lists it in its glossary as a hidden quantity order: "An order placed on an electronic trading system whereby only a portion of the order is visible to other market participants. As the displayed part of the order is filled, additional quantities become visible." The glossary adds the names Iceberg and Max Show, and stock-market rules call it a reserve order.

A trader placing one gives a price, a total size and a smaller display size, often called the peak. Take a made-up order to buy 100 BTC with a peak of 5 BTC:

1. The order book shows a bid for 5 BTC at the trader's price.
2. When sellers have filled those 5 BTC, the exchange's system displays the next 5 BTC at the same price.
3. This repeats until all 100 BTC have traded or the trader cancels what is left.

An iceberg is a limit order, so it never trades at a worse price than the one the trader set.

## Why traders hide the size

A trader with a large order has a problem, set out by the economists Stefan Frey and Patrik Sandas in a 2009 study of the German stock exchange: signaling the order to the market "can both help and hurt." It can draw in counterparties, and it "may also attract opportunistic traders who make the completion less likely or more costly."

An iceberg shows enough to signal interest and keeps the rest back. In the study's sample, the 30 stocks of Germany's DAX index from January 2 to March 31, 2004, icebergs made up about 9% of the shares submitted in orders that rested on the book, and about 16% of the shares executed. So the visible book understates what is on offer: displayed [market depth](/glossary/market-depth) leaves out the hidden part.

## What it costs

Hiding costs a place in the queue. The US Securities and Exchange Commission (SEC) wrote in 2010 that, in general, "displayed orders are given execution priority at any given price over fully undisplayed orders and the undisplayed size of reserve orders."

The hiding is also imperfect. A new peak that appears the moment the old one trades "creates a distinct pattern in the order book updates that is observable to any market participant who monitors the order book closely," Frey and Sandas write. A watcher who spots one still cannot see the total.

## Are iceberg orders legal?

Yes. Exchanges write them into their rules and regulators recognize them. A European Union regulation published in 2017 defined a reserve order as "a limit order consisting of a disclosed order relating to a portion of a quantity and a non-disclosed order relating to the remainder of the quantity." In guidance to traders filed with the CFTC in April 2019, the Chicago Mercantile Exchange (CME) wrote: "The use of iceberg orders, in and of itself, is not considered a violation of Rule 575," its rule against disruptive trading.

What matters is intent. An iceberg is a real order that its owner wants filled. Spoofing, which US law prohibits, is "bidding or offering with the intent to cancel the bid or offer before execution." In a settled order of July 26, 2017, the CFTC fined a New York trader $635,000 and banned him from its markets, finding that he had placed large orders he meant to cancel on one side of the market while smaller orders, icebergs among them, filled on the other.

## Iceberg orders and Bitcoin

The Bitcoin network has no order book and no order types. Every output of a Bitcoin transaction "has an amount in satoshis," and nothing about a payment is displayed in part. Iceberg orders belong to the exchanges where bitcoin is bought and sold. One documented example is CME: it supports iceberg orders, and its bitcoin futures were listed for trading on its Globex platform in December 2017. Spot exchanges differ, and each one's trading rules say whether it offers the type. A buyer of a small amount of bitcoin has no use for one.

## Questions people ask

### What is an iceberg order?

It is a limit order that displays only part of its size on the order book. As the displayed part is filled, more of the order becomes visible, until the whole amount has traded or the trader cancels. Reserve order and hidden quantity order are other names for it.

### Why do traders hide order size?

A large visible order tells the market that a big buyer or seller is present, and that can attract traders who make the order harder or costlier to complete. Showing a small part draws in counterparties without giving away the total.

### Are iceberg orders legal?

Yes. Regulators' glossaries and rules describe them, and CME's guidance says that using one is not in itself a violation of its rule on disruptive trading. It adds that a violation may exist where an iceberg is "used as part of a scheme to mislead other participants."

### Can you see an iceberg order?

You can see the displayed part, which looks like an ordinary order, and not the total. Traders who watch the book closely can often tell that an iceberg is there, because a new slice appears at the same price the moment the last one trades.

The entries on [slippage](/glossary/price-slippage) and [liquidity](/glossary/liquidity) explain what a large order does to a price, and the Journey chapter [If You Decide to Hold Some](/journey/using-bitcoin) covers a first small purchase.

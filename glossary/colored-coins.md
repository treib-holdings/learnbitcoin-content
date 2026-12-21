---
title: "Colored Coins"
searchTitle: "What Are Colored Coins? Tokens on Bitcoin, Explained"
searchDescription: "Colored coins were a 2012 idea for tracking shares, coupons and other assets on Bitcoin by marking certain coins. How they worked and what became of them."
slug: colored-coins
draft: false
updated: "2026-12-21"
shortDefinition: "A 2012 idea for issuing tokens on Bitcoin: mark certain coins as standing for an asset, and trace them from owner to owner by rules that wallets agree on."
keyTakeaways:
  - "An issuer marks certain bitcoin outputs as standing for an asset, and special wallets trace them from there"
  - "Bitcoin nodes see ordinary transactions; only color-aware software knows which coins are colored"
  - "The token is worth what the issuer's promise to redeem it is worth"
  - "Spent by a wallet that does not know the rules, a colored coin loses its color"
  - "Never took off widely, but the idea shaped later token designs on Bitcoin"
sources:
  - { label: "Yoni Assia - bitcoin 2.X (aka Colored Bitcoin) - initial specs (blog post, March 27, 2012): a Genesis transaction creates a new currency, and colored bitcoins are ordinary bitcoins whose history passes through it", url: "https://yoniassia.com/coloredbitcoin/" }
  - { label: "Meni Rosenfeld - Overview of Colored Coins (December 4, 2012; PDF, Wayback Machine copy of September 28, 2013): an issuer sets aside bitcoins and declares that they have a specific color; every output traced back to them belongs to the color; order-based coloring; colored transactions look normal to oblivious Bitcoin nodes; a transaction outside the colored format loses the color; the uses, from company stock to smart property", url: "https://web.archive.org/web/20130928003043/https://bitcoil.co.il/BitcoinX.pdf" }
  - { label: "Yoni Assia, Vitalik Buterin, Lior Hakim, Meni Rosenfeld and Rotem Lev - Colored Coins whitepaper (Google Docs): order-based coloring, 'the original, and simplest, coloring algorithm', pictured as colored water flowing from inputs to outputs; padding as a way around the dust limit; a secure light client is much less efficient with colored coins than with pure Bitcoin", url: "https://docs.google.com/document/d/1AnkP_cVZTCMLIzw4DvsW6M8Q2JC0lIzrTLuoWu2z1BE/edit" }
  - { label: "killerstorm on BitcoinTalk (September 7, 2012) - announcing a colored bitcoins proof-of-concept: 'I don't know who invented this originally', with a pointer to Yoni Assia's description", url: "https://bitcointalk.org/index.php?topic=106373.0" }
  - { label: "Jeff Garzik - Atomic coin swapping? (bitcoin-dev list, September 22, 2012, archived): asks whether a 1-satoshi colored coin can be traded for bitcoin as an atomic unit, all-or-none", url: "https://www.learnbitcoin.com/archive/t/2012/atomic-coin-swapping#m-6a345c13" }
  - { label: "Flavien Charlon - Open Assets Protocol specification (created December 12, 2013): assets are tokens called colored coins; the issuer attaches a formal or informal promise to redeem them; a marker output starting with OP_RETURN lists the asset quantity of every output", url: "https://github.com/OpenAssets/open-assets-protocol/blob/master/specification.mediawiki" }
  - { label: "Flavien Charlon and Mark Friedenbach - Feedback request: colored coins protocol (bitcoin-dev list, April 6, 2014, archived): a light client must backtrack to the issuing transaction to find an output's color; a million shares would need a capital of 54 BTC; Friedenbach answers that this is 'totally unacceptable' and that tagging information which is not validated 'just bloats the block chain'; Charlon compares his 9 bytes with what Mastercoin and Counterparty put on the chain", url: "https://www.learnbitcoin.com/archive/t/2014/feedback-request-colored-coins-protocol#m-4b8a88cb" }
  - { label: "Bitcoin Wiki - Colored Coins: 'a class of methods for representing and managing real world assets on top of the Bitcoin Blockchain'; value comes from the issuer's promise to redeem; describes the EPOBC, Open Assets, CoinSpark and Colu implementations", url: "https://en.bitcoin.it/wiki/Colored_Coins" }
  - { label: "Omni Layer - Omni Protocol Specification (version 0.7, June 1, 2020), appendix Relevant Omni History: 'Previously Mastercoin'", url: "https://github.com/OmniLayer/spec/blob/master/OmniSpecification.adoc" }
  - { label: "RGB FAQ - What does 'RGB' stand for?: the name was chosen because the project started as a 'better version of Colored Coins', then diverged during research in 2018", url: "https://www.rgbfaq.com/faq/what-does-rgb-stand-for" }
  - { label: "RGB FAQ - What is RGB?: client-side validation, where the data is held by a state owner, such as an asset's owner, and not by public consensus", url: "https://www.rgbfaq.com/faq/what-is-rgb" }
  - { label: "Olaoluwa Osuntokun - TAP: Taproot Assets Protocol (draft BIP, created December 10, 2021): assets on top of Bitcoin 'without bloating the base chain', in transactions indistinguishable from regular ones", url: "https://github.com/Roasbeef/bips/blob/bip-tap/bip-tap.mediawiki" }
  - { label: "Casey Rodarmor - Ordinal Numbers (draft BIP, created February 2, 2022): every sat is numbered in the order it is mined and the numbers pass from inputs to outputs first-in-first-out; 'For other colored coin proposals see the Bitcoin Wiki entry'", url: "https://github.com/ordinals/ord/blob/master/bip.mediawiki" }
  - { label: "Ordinal Theory Handbook - Inscriptions: inscriptions inscribe sats with arbitrary content, and the inscribed sats can then be transferred using bitcoin transactions", url: "https://docs.ordinals.com/inscriptions.html" }
  - { label: "LearnBitcoin - The Life of a Bitcoin (rabbit hole): one early coin followed through its payments by three different rules, first in, first out among them, and why the choice of rule decides what a traced coin means", url: "https://www.learnbitcoin.com/rabbit-hole/life-of-a-bitcoin" }
relatedTerms:
  - clawback-mechanism
  - coin-freeze
  - covenants
  - opreturn-based-tokens
  - opreturn
  - ordinals
  - inscriptions
  - dust-limit
  - fungibility
  - utxo-unspent-transaction-output
liveWidget: ~
---

Colored coins are ordinary bitcoins that have been marked to stand for something else: a share in a company, a coupon, a claim on gold in a vault. The idea, from 2012, was to issue and trade such assets on Bitcoin without changing Bitcoin, by agreeing on rules for which coins carry the mark and how it passes from one transaction to the next. The schemes built on it never took off widely, but the idea shaped later token designs on Bitcoin.

## How colored coins work

In Meni Rosenfeld's 2012 overview, an issuer sets aside some bitcoins, declares that they have "a specific color", and states what the issuer owes to the owners of coins of that color. What gets marked is one or more transaction outputs, and every output that can be traced back to them counts as the same color.

Tracing is the hard part. When a transaction has several inputs and several outputs, Bitcoin does not say which input paid which output, so colored-coin software has to supply a rule. The first was order-based coloring: line up the inputs and the outputs in order and let the color run straight across. Open Assets, a specification Flavien Charlon dated December 2013, instead writes the quantity of the asset held by each output into an [OP_RETURN](/glossary/opreturn) output that marks the transaction.

In Rosenfeld's words, colored transactions are "recognized as normal transactions by oblivious Bitcoin nodes", and only color-aware software applies the extra rules. To learn the color of a coin, that software follows its history back to the transaction that issued it.

## What they were for

Rosenfeld's list ran from company stock that could pay dividends in bitcoin to bonds, local currencies and "smart property", such as a car that responds only to the owner of its token. The attraction was that such tokens could be stored and transferred without a third party, on infrastructure Bitcoin already had. A colored coin could also be traded for plain bitcoin in one all-or-nothing transaction, a problem Jeff Garzik put to the developers' mailing list in September 2012.

## Why they stayed small

**The promise lives off the chain.** The Open Assets specification has the issuer attach "a formal or informal promise that he will redeem the coins". Bitcoin can show who holds a token. Handing over the share or the gold behind it is up to the issuer.

**Color can be lost.** A wallet that does not know the rules sees only bitcoin. Rosenfeld warned that when colored coins pass through a transaction that does not follow the colored format, "The color of these coins will be lost".

**Small outputs and extra data.** Every token needs some real bitcoin under it, and an output below the [dust limit](/glossary/dust-limit) is not relayed. On the bitcoin-dev list in April 2014, Charlon worked out that issuing a million shares under the proposed design would take a capital of 54 BTC. Mark Friedenbach replied that this was "totally unacceptable", and that tagging information which nodes do not validate "just bloats the block chain".

**Slow for light wallets.** A light wallet, Charlon wrote, "needs to backtrack up to the issuing transaction to find the color of an output".

**No single standard.** The Bitcoin Wiki describes four implementations, EPOBC, Open Assets, CoinSpark and Colu's, each with its own format.

## What came after

Mastercoin (later Omni) and Counterparty, two token projects of the same years, are covered under [OP_RETURN-based tokens](/glossary/opreturn-based-tokens).

The coloring idea came back in new forms. RGB got its name, its FAQ says, because the project started as a "better version of Colored Coins", though it soon went its own way. RGB and Taproot Assets both keep an asset's records with its owners, off the chain. [Ordinals](/glossary/ordinals), drafted in 2022, numbers every satoshi and passes the numbers from inputs to outputs first in, first out. Its draft specification points readers to "other colored coin proposals". [Inscriptions](/glossary/inscriptions) attach content to satoshis tracked that way.

As of 2026, colored-coin-style tokens on Bitcoin remain experimental and niche. The bulk of token activity happens on Ethereum, Solana and other smart-contract chains. The appeal of settling tokens on the most secure base layer persists, but fee costs, complexity and the effect on fungibility keep most token activity off Bitcoin. Bitcoin can host tokens, but it is not optimized for them, and most of the use cases work better elsewhere or don't work at all.

## Questions people ask

### What are colored coins?

They are bitcoins marked to represent another asset, such as a share or a coupon. The marking is a convention that special wallets follow, and Bitcoin's own rules know nothing about it. A token made this way is worth what its issuer's promise is worth.

### How do colored coins work?

An issuer declares that certain transaction outputs stand for an asset. Color-aware wallets follow those outputs through later transactions by an agreed rule, or read the asset quantities from a marker in each transaction. To check a coin, a wallet traces its history back to the issuing transaction.

### Who invented colored coins?

There is no single agreed inventor. An early write-up is a blog post by Yoni Assia dated March 27, 2012. A developer posting as killerstorm announced a proof-of-concept on BitcoinTalk that September, writing "I don't know who invented this originally" and pointing to Assia's description. Meni Rosenfeld's "Overview of Colored Coins" is dated December 4, 2012, and a later whitepaper carries five names: Assia, Vitalik Buterin, Lior Hakim, Rosenfeld and Rotem Lev.

### Are colored coins still used?

The first protocols never took off widely. The idea left its mark on newer designs: RGB began as a "better version of Colored Coins", and the Ordinals draft points its readers to "other colored coin proposals". Tokens of this kind on Bitcoin remain experimental and niche.

[The Life of a Bitcoin](/rabbit-hole/life-of-a-bitcoin) follows one early coin through its payments under three different tracing rules, the question every colored coin scheme has to settle.

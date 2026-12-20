---
title: "CoinJoin"
searchTitle: "What Is CoinJoin? Bitcoin Privacy by Joint Transaction"
searchDescription: "A CoinJoin is one transaction built by many users, so an observer cannot tell whose coins went where. How it works and where it stands today."
slug: coinjoin
draft: false
updated: "2026-12-20"
shortDefinition: "A Bitcoin transaction built by several people at once, with equal-sized outputs, so an observer cannot tell whose coins went where."
keyTakeaways:
  - "Several people sign one transaction; each signs only their own input, so nobody can take anyone else's coins"
  - "Equal-sized outputs hide which output belongs to which input, breaking the guess that all inputs share one owner"
  - "Everyone can see that a CoinJoin happened, and leftover change is not mixed"
  - "After the 2024 shutdowns, the options that remain are decentralized or independently run"
sources:
  - { label: "Gregory Maxwell - CoinJoin: Bitcoin privacy for the real world (Bitcointalk, August 22, 2013): needs no change to the Bitcoin protocol; signatures are independent, so users can each sign one joint transaction; uniform output size, with possible change outputs; a meeting-point server learns the mapping but cannot steal the coins; blind signatures can hide the mapping even from the server", url: "https://bitcointalk.org/index.php?topic=279249.0" }
  - { label: "US DOJ SDNY - Samourai Wallet founders sentenced (2025)", url: "https://www.justice.gov/usao-sdny/pr/founders-samourai-wallet-cryptocurrency-mixing-service-sentenced-five-and-four-years" }
  - { label: "Wasabi Wallet v2.0.8 release notes - coordinator selection as the zkSNACKs coordinator ends (June 2024)", url: "https://github.com/WalletWasabi/WalletWasabi/releases/tag/v2.0.8" }
  - { label: "JoinMarket - final release of the reference implementation before archiving (April 2026)", url: "https://github.com/JoinMarket-Org/joinmarket-clientserver/releases/tag/v0.9.12" }
  - { label: "joinmarket-ng - a newer JoinMarket implementation, wire-compatible with the reference one, so both share the same market", url: "https://github.com/joinmarket-ng/joinmarket-ng" }
  - { label: "Joinstr documentation - FAQ: rounds arranged over Nostr relays; no coordinator fee, only the shared mining fee; no change output", url: "https://docs.joinstr.xyz/faq/" }
  - { label: "BIP-78 - A Simple Payjoin Proposal: sender and receiver negotiate a coinjoin during a payment, which defeats the common-input ownership heuristic", url: "https://github.com/bitcoin/bips/blob/master/bip-0078.mediawiki" }
  - { label: "LearnBitcoin - Privacy on Bitcoin: What Works and What Doesn't (rabbit hole)", url: "https://www.learnbitcoin.com/rabbit-hole/bitcoin-privacy" }
relatedTerms:
  - address-clustering
  - address-reuse
  - chain-analysis
  - coin-control
  - joinmarket
  - joinstr
  - mixing-service
  - payjoin
  - shielded-coinjoin
  - stealth-address
  - wasabi-wallet
  - whirlpool-samourai
  - fungibility
  - silent-payments
sameAs:
  - "https://en.bitcoin.it/wiki/CoinJoin"
  - "https://bitcoinops.org/en/topics/coinjoin/"
liveWidget: ~
---

CoinJoin is a Bitcoin transaction that several people build and sign together, each paying in coins and each getting back an output of the same size. Because the outputs are identical, someone reading the blockchain cannot tell which output belongs to which person. It is the main on-chain tool Bitcoin users have for cutting the links that [chain analysts](/glossary/chain-analysis) use to follow coins from one owner to the next.

## Where the idea came from

Gregory Maxwell named and described CoinJoin in a Bitcointalk post on August 22, 2013. His starting point was an assumption analysts make about almost every transaction: when one transaction spends from several addresses, those addresses must share an owner. Usually that guess is right. Nothing in Bitcoin requires it, though, because every input carries its own signature, made independently of the others.

So several people can agree on a list of inputs and outputs, and each signs only their own input. The transaction is not valid until every signature is in, and nobody signs a version that does not pay them what was agreed. Maxwell's post puts the safety plainly: no risk of theft at any point. It also needed no change to Bitcoin at all.

## How a round works

Take the simplest case. Five people each put in 0.1 BTC, and the transaction pays out five outputs of 0.1 BTC to five fresh [addresses](/glossary/address), one controlled by each of them. An outsider sees five coins go in and five identical coins come out. The best guess for any one output is one in five, and the old common-owner guess now lumps five strangers together as one person.

Real rounds are messier. People rarely hold exactly the agreed amount, so a round can produce change outputs for the leftovers, and that change is not mixed. Running several rounds in a row makes the guessing harder.

Someone has to bring the participants together. In the simplest version that is a server, a meeting point where people send their inputs and outputs. Maxwell noted that such a server learns who owns what but still cannot steal the coins, and that cryptographic tricks such as blind signatures can hide even that mapping from it. The other choice is to arrange rounds with no central server at all, which is harder to build and has turned out to be harder to shut down.

## What it does not protect

CoinJoin helps your [fungibility](/glossary/fungibility) by separating coins from their history, but its protection has edges.

- **Heuristics still apply.** Uneven amounts, the order outputs are listed in, and how mixed coins are spent afterward can all give patterns away. Analysts can sometimes undo a mix.
- **Only the coins in the round are covered.** Your other [UTXOs](/glossary/utxo-unspent-transaction-output) stay linked unless they go through a round too. Spending leftover change together with mixed coins links them again.
- **The round itself is visible.** Observers can tell a CoinJoin took place, even if they cannot tell which output is yours. Some custodians treat CoinJoined coins as "tainted", which is fungibility eroding in practice.

## The landscape after 2024

The implementation landscape changed dramatically in 2024. **Wasabi's coordinator** (run by zkSNACKs) shut down in mid-2024 amid regulatory pressure. **Samourai Whirlpool** went offline in April 2024 when the US DOJ arrested its founders on money laundering and unlicensed money transmitting conspiracy charges; in 2025 they pleaded guilty to the money transmitting count only and were sentenced to five and four years. As of 2026, the options that still work include **JoinMarket** (peer-to-peer, no central operator; its original codebase was archived in April 2026, and development continues in the independent joinmarket-ng), **Joinstr** (rounds arranged over Nostr relays), and the **Wasabi** wallet (now used with independently run coordinators).

What the surviving options have in common is that no single company arranges the rounds. In [JoinMarket](/glossary/joinmarket), makers offer coins to join with, takers pay them a fee, and the taker builds the transaction. [Joinstr](/glossary/joinstr) posts rounds on Nostr relays and charges no coordinator fee, only the shared mining fee.

[PayJoin](/glossary/payjoin), specified in BIP 78, is a smaller-scale relative. The receiver of a payment adds one of their own inputs before the sender signs, so the transaction has inputs from two wallets but looks like an ordinary payment. That quietly breaks the common-owner guess without any batching.

Privacy on Bitcoin is achievable but takes deliberate effort. CoinJoin is one tool; address discipline, Tor, [Lightning](/glossary/lightning-network), and avoiding KYC choke points are others.

## Questions people ask

### What is CoinJoin, in plain words?

It is one Bitcoin transaction made by several people together, where everyone gets back an output of the same size. Because the outputs match, an observer cannot tell which person ended up with which coin. Each person signs only their own part, so nobody can take anyone else's coins.

### Is CoinJoin the same as a mixer?

It is often counted as a kind of [mixing service](/glossary/mixing-service), but not the custodial kind. A custodial mixer takes your coins and sends different ones back later, so you have to trust it with them. In a CoinJoin you never hand your coins to anyone. You sign a single transaction that only goes through if it pays you what was agreed.

### What happened to Wasabi's coordinators?

zkSNACKs, the company behind Wasabi Wallet, ended its default coordination service on June 1, 2024. The Wasabi release that announced it, version 2.0.8, added a setting where users paste the connection details of a coordinator they choose. Rounds now depend on whoever runs those coordinators.

### Is CoinJoin legal?

Laws differ from country to country, and this entry does not give legal advice. For the US case against the Samourai founders, the [privacy rabbit hole](/rabbit-hole/bitcoin-privacy) sets out what the charges were and what the court did and did not decide.

See [Privacy on Bitcoin](/rabbit-hole/bitcoin-privacy) for the full landscape after 2024: what CoinJoin does and does not protect, what the arrests changed, and what survived.

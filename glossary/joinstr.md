---
title: "Joinstr"
searchTitle: "What Is Joinstr? CoinJoin With No Coordinator, Over Nostr"
searchDescription: "Joinstr arranges CoinJoin rounds over Nostr relays, with no coordinator. How a round works, how it differs from JoinMarket and Wasabi, and where it stands."
slug: joinstr
linkText:
  - "Joinstr"
draft: false
published: "2026-07-13"
updated: "2026-12-21"
shortDefinition: "A CoinJoin design that coordinates rounds over Nostr relays, with no coordinator to run, pay, or seize. It began as a 2022 proof of concept; by 2026 it ships as an Electrum plugin, an Android app, and an Umbrel app with mainnet supported, and its usage is still small and hard to measure."
keyTakeaways:
  - "Announced on bitcoin-dev in August 2022 by the pseudonymous developer /dev/fd0 (also 1440000bytes) as an explicit proof of concept; pools are advertised as Nostr events of kind 2022 and joined over encrypted direct messages"
  - "Shipping software as of September 2026: Electrum plugin 0.4.1, Android app 0.2.0, an Umbrel app added in July 2026, a headless daemon and CLI, a fork of Sparrow Wallet, and a Rust library with no tagged release"
  - "Ring signatures against denial of service arrived in June 2026 and optional sybil resistance in July 2026; pools that do not opt in have none, and there is no public count of completed rounds"
  - "Every output in a pool is the same size and there is no change output; nobody is paid a coordinator fee, and the participants share the mining fee"
  - "The project's own documentation names the costs: a pool needs enough people at the same time, and people who join and never sign can stall a round"
sources:
  - { label: "bitcoin-dev mailing list - joinstr announcement (2022, LearnBitcoin's archive): a post of August 20, 2022, signed /dev/fd0, 'I have written a python script as proof of concept'; in the replies Max Hillebrand raises a denial-of-service weakness and the author answers that the README warns not to use it on mainnet", url: "https://www.learnbitcoin.com/archive/t/2022/joinstr-coinjoin-implementation-using-nostr#m-bb2a9437" }
  - { label: "Bitcoin Optech Newsletter #214 (August 24, 2022): 1440000bytes developed joinstr, 'a proof of concept coinjoin implementation using the nostr protocol, a public key based relay network with no central server'", url: "https://bitcoinops.org/en/newsletters/2022/08/24/" }
  - { label: "Bitcoin Optech Newsletter #308 - Electrum plugin (June 21, 2024): 'Coinjoin software joinstr added an electrum plugin'", url: "https://bitcoinops.org/en/newsletters/2024/06/21/" }
  - { label: "Joinstr documentation - FAQ (read December 21, 2026): 'Can I use joinstr on mainnet?' is answered 'Yes', with the advice 'Try a round on Mutinynet or signet first to learn the flow'; a coin has to be worth the denomination plus 500 to 5000 sats 'because there is no change output'; 'There is no coordinator fee'; Tor is the default", url: "https://docs.joinstr.xyz/faq/" }
  - { label: "Joinstr protocol document (Nostr kind 2022, DoS and sybil mitigations)", url: "https://gitlab.com/invincible-privacy/joinstr/-/blob/main/NIP.md" }
  - { label: "Joinstr source repository (plugin, daemon, CLI, web UI)", url: "https://gitlab.com/invincible-privacy/joinstr" }
  - { label: "Umbrel app store - Joinstr", url: "https://apps.umbrel.com/app/joinstr" }
  - { label: "Joinstr Rust library (rust-joinstr organization, 2026)", url: "https://github.com/rust-joinstr/joinstr" }
  - { label: "Joinstr documentation - How it works (read December 21, 2026): the six phases of a round (announce, join and credentials, output registration, input registration, combine and check, broadcast); 'Nobody runs a coordinator'; each input is signed with SIGHASH_ALL|ANYONECANPAY once all outputs are known; every participant checks and broadcasts the same transaction", url: "https://docs.joinstr.xyz/how-it-works/" }
  - { label: "Joinstr documentation - Concepts: a pool is 'A single coinjoin round'; the creator 'makes a new nostr key pair for the pool and hands its private key to every peer who joins'; the signature 'commits to all outputs and to the one input being signed, but not to the other inputs'", url: "https://docs.joinstr.xyz/getting-started/concepts/" }
  - { label: "Joinstr documentation - Comparison (the project's own table against JoinMarket, Whirlpool and WabiSabi): coordinator, who sets a round, fees and fidelity bonds; trade-offs: 'Pools need enough peers at the same time. A coordinator or a market of makers can fill rounds faster'; 'Peers who join and never sign can stall a round'", url: "https://docs.joinstr.xyz/how-it-works/comparison/" }
  - { label: "Joinstr documentation - Fees: the worked example, a pool of 0.001 BTC with 5 peers at 10 sat/vB, with a fee share of 1,000 sats per peer; 'everything your input holds above your output goes to the miners'", url: "https://docs.joinstr.xyz/how-it-works/fees/" }
  - { label: "Joinstr documentation - Privacy: each message goes out on a new Tor circuit, so the relay cannot match a participant's output to their input; 'A pool with two peers hides you among two'; if the other participants are all one person, they know which output is yours", url: "https://docs.joinstr.xyz/how-it-works/privacy/" }
  - { label: "Joinstr documentation - Sybil resistance: the optional aut-ct proof 'raises the cost, it does not remove the attack'", url: "https://docs.joinstr.xyz/how-it-works/sybil-resistance/" }
  - { label: "bitcoin-dev mailing list - Coinjoin with less steps using ALL|ANYONECANPAY (May 22 and 23, 2023, LearnBitcoin's archive): the Joinstr developer proposes registering outputs first and signing with ALL|ANYONECANPAY, 'I plan to use this in joinstr if there are no major drawbacks'; Ben Carman replies that a signer 'cannot verify beforehand that the other inputs are the inputs you want added to the transaction'; Lucas Ontivero replies that registering inputs first lets a coordinator ban an input whose owner refuses to sign", url: "https://www.learnbitcoin.com/archive/t/2023/coinjoin-with-less-steps-using-all-anyonecanpay#m-37a78206" }
  - { label: "Nostr - NIP-01, Basic protocol flow description: the only object type is the event, signed with the user's key and carrying a kind number that tells clients how to read it", url: "https://github.com/nostr-protocol/nips/blob/master/01.md" }
  - { label: "Nostr - NIP-04, Encrypted Direct Message (kind 4), the message type Joinstr's protocol document uses inside a pool; the Nostr specifications mark it 'unrecommended: deprecated in favor of NIP-17'", url: "https://github.com/nostr-protocol/nips/blob/master/04.md" }
  - { label: "LearnBitcoin - Privacy on Bitcoin: What Works and What Doesn't (rabbit hole): what CoinJoin protects, what the 2024 arrests changed and what survived", url: "https://www.learnbitcoin.com/rabbit-hole/bitcoin-privacy" }
relatedTerms:
  - coinjoin
  - joinmarket
  - wasabi-wallet
  - whirlpool-samourai
  - mixing-service
  - payjoin
  - chain-analysis
  - sighashanyonecanpay
  - psbt
  - fidelity-bond
  - anti-sybil-mechanism
liveWidget: ~
---

Joinstr is free software for making a [CoinJoin](/glossary/coinjoin) with no coordinator. People who want to mix find each other through Nostr relays, the servers of a messaging network that has no central server, and build the joint transaction among themselves. Nobody runs a service for the round or collects a fee for arranging it, and nobody holds anyone else's coins.

## How a round works

A round is called a pool. A participant who wants to mix publishes a pool as a Nostr event, kind 2022, on a relay: the denomination, the number of peers wanted, and how to reach it. Others find it by reading the relay and ask to join over encrypted direct messages, each under a new key. The pool's creator hands every joiner the pool's own key, and from then on the pool's messages are encrypted to it.

Each participant then registers a fresh output address. Once all the outputs are known, each builds a transaction with every output and their own single input and signs it with [`SIGHASH_ALL|ANYONECANPAY`](/glossary/sighashanyonecanpay), a signature that covers all the outputs and only the signer's own input. The signed inputs are merged into one transaction, which every participant checks and broadcasts.

Every output in a pool is the same size and there is no change, so each participant brings a coin worth the denomination plus 500 to 5,000 sats. Nobody collects a coordinator fee. The cost is the shared mining fee: in the project's own example, a five-person pool of 0.001 BTC at 10 sat/vB takes 1,000 sats from each participant, plus whatever their coin holds above the denomination. Messages go over Tor by default, each on a new circuit, so that the relay cannot match a participant's output to their input.

## How it differs from other CoinJoin designs

After 2024, having no coordinator became the whole point. Prosecutors seized [Samourai's](/glossary/whirlpool-samourai) coordinator in April 2024, and zkSNACKs shut down [Wasabi's](/glossary/wasabi-wallet) within weeks; a coordinator is an operator who can be charged. A mixing round arranged over public relays by pseudonymous participants offers no such handle.

[JoinMarket](/glossary/joinmarket) has no coordinator either, but it works as a market: makers offer coins, and the taker pays them a fee and builds the transaction. In Joinstr anyone can open a pool and nobody is paid. The project's documentation names what that costs: "Pools need enough peers at the same time. A coordinator or a market of makers can fill rounds faster." It also notes that people who join and never sign can stall a round.

The signing order was the developer's own proposal, made on the bitcoin-dev list in May 2023. In reply, Ben Carman noted that a signer "cannot verify beforehand that the other inputs are the inputs you want added to the transaction", and Lucas Ontivero that designs which register inputs first can ban a coin whose owner refuses to sign.

## Where the project stands

The project stopped being only a proof of concept in 2024. The Electrum plugin shipped as pre-alpha in June 2024, dropped the label within a few releases, added ring signatures against denial-of-service in June 2026 and optional sybil resistance in July 2026, and reached version 0.4.1 in August 2026. An Android app has supported mainnet since October 2024 and reached 0.2.0 in June 2026. An Umbrel app was added to that store in July 2026. A headless daemon and a command-line client exist, and a fork of Sparrow Wallet with Joinstr built in, maintained largely by Joinstr's own developer, shipped its first non-prerelease in August 2026; upstream Sparrow carries no Joinstr code. The Rust library moved to a new repository in February 2026, where the old warning against mainnet use was removed and work continued through July 2026; it has no tagged release. The documentation says mainnet is supported, and the pseudonymous developer who wrote the 2022 announcement still maintains most of it.

What nobody can show is how much it is used. There is no public count of completed rounds, Bitcoin Optech has not covered it since January 2025, and the pool announcements on the relays are the only observable trace. A query of the default relay in mid-September 2026 found a few hundred pool announcements over the preceding ten months, most of them two-person pools of 0.001 BTC over Tor, and an announcement is not a completed CoinJoin. Pools that do not opt into the sybil-resistance feature have none, which the protocol document says outright. It is working software with a small user base, and its main property, coordination over relays that anyone can run and that exist for other purposes, has not been tested by anyone trying to shut it down.

## Questions people ask

### What is Joinstr?

It is free software for CoinJoin that needs no coordinator. Participants announce and join rounds through Nostr relays, each signs only their own input, and the result is one transaction with equal-sized outputs. It began as a proof of concept in August 2022.

### How is Joinstr different from JoinMarket and Wasabi?

Wasabi's rounds are arranged by a central coordinator. JoinMarket has none, but a taker pays makers a fee for joining. In Joinstr any participant opens a pool on a relay, nobody is paid beyond the mining fee, and outputs are registered before anyone signs.

### Is Joinstr ready to use?

The project says it runs on mainnet. Its FAQ, read on December 21, 2026, answers "Can I use joinstr on mainnet?" with "Yes" and advises trying a round on a test network first. The same documentation says that a pool of two hides a participant among two, and that the optional sybil protection "raises the cost, it does not remove the attack". No public figure shows how much the software is used.

See [Privacy on Bitcoin](/rabbit-hole/bitcoin-privacy) for the whole 2024 story and where CoinJoin stands now.

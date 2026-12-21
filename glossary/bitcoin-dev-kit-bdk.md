---
title: "Bitcoin Dev Kit (BDK)"
searchTitle: "What Is the Bitcoin Dev Kit (BDK)? A Wallet Library in Rust"
searchDescription: "The Bitcoin Dev Kit (BDK) is a set of free Rust libraries that developers use to build Bitcoin wallets. What it does, why it uses descriptors, who maintains it."
slug: bitcoin-dev-kit-bdk
draft: false
updated: "2026-12-21"
shortDefinition: "A set of free software libraries, written in Rust, that developers use to build Bitcoin wallets. It is a toolkit for programmers and not a wallet itself."
keyTakeaways:
  - "BDK is a library for programmers: people meet it only inside wallets and other software built with it"
  - "A BDK wallet is defined by output descriptors, so the same library can run many kinds of wallet"
  - "It builds transactions as PSBTs, the standard format for handing a transaction to its signers"
  - "The code is written in Rust, with bindings for Kotlin and Swift, under a choice of the MIT or Apache 2.0 license"
  - "The BDK Foundation, a US non-profit, is the project's steward"
sources:
  - { label: "Bitcoin Dev Kit - Built With BDK, the project's own list of software built on the library, sorted into mobile, desktop, infrastructure, hardware, exchanges and web (44 entries when read on December 21, 2026)", url: "https://bitcoindevkit.org/adoption/all/" }
  - { label: "BDK on GitHub - suite of Rust libraries for descriptor-based wallets, with Esplora, Electrum and Bitcoin Core (bitcoind RPC) chain sources; the libraries 'aim to provide well engineered and reviewed components for Bitcoin wallets and other applications'; licensed under either Apache 2.0 or MIT", url: "https://github.com/bitcoindevkit/bdk" }
  - { label: "bdk_wallet README - Wallet type built on miniscript descriptors; creates and signs transactions; two keychains, external and internal; wallet changes can be stored in a SQLite database", url: "https://github.com/bitcoindevkit/bdk_wallet" }
  - { label: "bdk_wallet source - coin_selection.rs: largest-first, oldest-first and branch-and-bound (default) coin selection", url: "https://github.com/bitcoindevkit/bdk_wallet/blob/master/src/wallet/coin_selection.rs" }
  - { label: "bdk_wallet source - tx_builder.rs: building a transaction returns a PSBT per BIP 174", url: "https://github.com/bitcoindevkit/bdk_wallet/blob/master/src/wallet/tx_builder.rs" }
  - { label: "bdk_wallet source - wallet/mod.rs: 'The wallet only keeps the public descriptors'; 'Secret keys are never persisted'", url: "https://github.com/bitcoindevkit/bdk_wallet/blob/master/src/wallet/mod.rs" }
  - { label: "bdk-ffi README - Kotlin (Android) and Swift (iOS, macOS) bindings, plus separately maintained Python, Dart, Kotlin JVM and TypeScript (React Native) bindings built on the same code", url: "https://github.com/bitcoindevkit/bdk-ffi" }
  - { label: "rust-esplora-client source (used by bdk_esplora) - get_fee_estimates fetches fee-rate estimates from an Esplora server", url: "https://github.com/bitcoindevkit/rust-esplora-client/blob/master/src/blocking.rs" }
  - { label: "Bitcoin Dev Kit - home page: 'a suite of software libraries that allow you to build secure, feature-rich, and cross-platform bitcoin-based applications'", url: "https://bitcoindevkit.org/" }
  - { label: "Bitcoin Dev Kit - Hello World!, by Alekos Filini (December 18, 2020): the library's design goals, among them 'Generalized, meaning that it supports different types of Bitcoin scripts and wallets through the use of descriptors'; external addresses are handed out and internal ones receive change", url: "https://bitcoindevkit.org/blog/2020/12/18/hello-world/" }
  - { label: "Bitcoin Dev Kit Foundation - About Us: a US 501(c)(6) non-profit whose main work is 'stewardship of free and open source (FOSS) tools such as the BDK suite of libraries'; a board of five unpaid directors", url: "https://bitcoindevkit.org/foundation/about/" }
  - { label: "BDK on GitHub - release wallet-1.0.0 (December 19, 2024): 'This is the final bdk_wallet 1.0.0 release', the project's first major release", url: "https://github.com/bitcoindevkit/bdk/releases/tag/wallet-1.0.0" }
  - { label: "Bitcoin Dev Kit - 2024 Q4 Code Audit, by Steve Myers (December 3, 2024): an audit of the 1.0.0-beta code led by Antoine Poinsot found no critical defects and a potential denial of service or performance issue; it assumed the Electrum or Esplora servers a wallet connects to are not malicious", url: "https://bitcoindevkit.org/blog/2024/12/03/2024-q4-code-audit/" }
  - { label: "BIP 380 - Output Script Descriptors General Operation, by Pieter Wuille and Ava Chow: 'a simple language which can be used to describe collections of output scripts'; with private keys alone a restored wallet cannot know which scripts and addresses to produce", url: "https://github.com/bitcoin/bips/blob/master/bip-0380.mediawiki" }
  - { label: "BIP 383 - Multisig Output Script Descriptors: multi() and sortedmulti() (BIPs 381 to 386 each add script types to the language of BIP 380)", url: "https://github.com/bitcoin/bips/blob/master/bip-0383.mediawiki" }
  - { label: "BIP 386 - tr() Output Script Descriptors: a key and optionally a tree of scripts produce a Taproot (P2TR) output script", url: "https://github.com/bitcoin/bips/blob/master/bip-0386.mediawiki" }
  - { label: "BIP 174 - Partially Signed Bitcoin Transaction Format, by Ava Chow: a format that carries what a signer needs to produce signatures; the signer can be offline", url: "https://github.com/bitcoin/bips/blob/master/bip-0174.mediawiki" }
  - { label: "Lightning Dev Kit homepage - Bitcoin Dev Kit, the on-chain companion to LDK", url: "https://lightningdevkit.org/" }
  - { label: "LDK rust-lightning README - LDK is a Rust library for building a Lightning node", url: "https://github.com/lightningdevkit/rust-lightning" }
  - { label: "LDK Node README - a ready-to-go Lightning node library built using LDK and BDK, with an integrated on-chain wallet", url: "https://github.com/lightningdevkit/ldk-node" }
relatedTerms:
  - bitcoin-core
  - bitcoin-script
  - deterministic-wallet
  - hd-wallet-hierarchical-deterministic-wallet
  - hierarchical-deterministic-wallet
  - wallet
  - output-descriptor
  - psbt
  - coin-selection
  - multisig
sameAs:
  - "https://github.com/bitcoindevkit/bdk"
  - "https://bitcoindevkit.org"
liveWidget: ~
---

The Bitcoin Dev Kit (BDK) is a set of free software libraries that programmers use to build Bitcoin wallets and other Bitcoin applications. It is written in Rust. BDK is a toolkit and not a wallet: nobody installs it on its own, and people meet it only inside the software built with it.

## What it does

Every wallet has the same few jobs. It has to work out which addresses are its own, find its coins on the chain, and build and sign transactions. BDK supplies those parts so that each new wallet does not have to write them again. Its README says the libraries "aim to provide well engineered and reviewed components for Bitcoin wallets and other applications."

The central piece is a library named `bdk_wallet`. A developer gives it descriptors and blockchain data. It generates addresses, finds the outputs that belong to the wallet, and creates and signs transactions. Around it:

- **Chain data.** Companion libraries fetch blockchain data from an Electrum server, an Esplora server or a Bitcoin Core node, and can ask an Esplora server for fee estimates.
- **Coin selection.** Choosing which coins to spend is called [coin selection](/glossary/coin-selection). BDK's default is a Branch and Bound search with a random draw as its fallback, and largest-first and oldest-first are included too. A developer can supply another.
- **PSBTs.** A new transaction comes out of the builder as a [PSBT](/glossary/psbt), the standard format (BIP 174) for handing a transaction to its signers, who can be offline.
- **Storage.** Wallet state can be kept in a SQLite database. Secret keys stay out of it: the code's documentation says "Secret keys are never persisted".
- **Other languages.** The project publishes bindings for Kotlin on Android and Swift on iOS and macOS. Bindings for Python, Dart, Kotlin on the JVM and TypeScript (React Native) are maintained separately.

## Why descriptors

An [output descriptor](/glossary/output-descriptor) is a line of text that states exactly which scripts, and therefore which addresses, a wallet uses. BIP 380 calls descriptors "a simple language which can be used to describe collections of output scripts", and names the problem they solve: "Given just the private keys, it is not possible for restored wallets to know which kinds of output scripts and addresses to produce."

BDK was designed around them. The project's first blog post, dated December 18, 2020, lists among its goals a library that is "Generalized, meaning that it supports different types of Bitcoin scripts and wallets through the use of descriptors". A BDK wallet has two sets of addresses, one to hand out and one for change, and a descriptor defines each. What kind of wallet it is depends on what those descriptors say.

BIP 380 gives the general rules of the language. BIPs 381 to 386 add the script types, among them [multisig](/glossary/multisig) in BIP 383 and Taproot in BIP 386.

## Who maintains it

BDK is open source, under a choice of the MIT or Apache 2.0 license. The BDK Foundation, a US non-profit, describes its main work as "stewardship of free and open source (FOSS) tools such as the BDK suite of libraries". Its board of five directors is unpaid.

Version 1.0.0 of `bdk_wallet` was released on December 19, 2024, and its notes call it "this first major release". Earlier that month the project had published the result of an outside audit of the 1.0 beta code, led by Antoine Poinsot. The project's summary says "no critical defects were identified", and reports one possible denial-of-service problem.

## What to keep in mind

Finding BDK inside a wallet tells you about one layer of that wallet. The screens, the backup scheme, the place the keys are stored and the servers it talks to are all the wallet maker's work. The 2024 audit, for one, assumed that the Electrum or Esplora servers a wallet connects to "are not malicious".

The project's website keeps a list called "Built With BDK". On December 21, 2026, it had 44 entries, sorted into mobile, desktop, infrastructure, hardware, exchanges and web. It shows who uses the library, and a place on it is not a review of the product.

BDK's Lightning counterpart is LDK, the Lightning Dev Kit, also written in Rust, which calls BDK its on-chain companion. LDK Node, a ready-made Lightning node library, is built on both.

## Questions people ask

### What is the Bitcoin Dev Kit?

The Bitcoin Dev Kit, or BDK, is a set of open-source libraries for building Bitcoin wallets. It handles the parts every wallet needs, such as generating addresses, tracking coins and building transactions. It is made for software developers, and ordinary users never run it directly.

### What is BDK used for?

Developers use it as the engine of a wallet or of other Bitcoin software, and write the rest themselves: the interface, the key storage, the backups. It can serve a single-key wallet or a more complex one, because the wallet's rules are handed to it as descriptors.

### What language is BDK written in?

Rust. The project also publishes bindings that let Kotlin and Swift programs use it, which covers Android, iOS and macOS.

### What are descriptors, and why does BDK use them?

A descriptor is a short text that spells out the scripts and keys behind a wallet's addresses. BIP 380 and its companion BIPs define the language, so that a backup can state the exact scripts and keys to produce. BDK uses descriptors so that one library can serve many kinds of wallet.

### Who maintains BDK?

The BDK Foundation, a US 501(c)(6) non-profit, is the project's steward. The code is public and is licensed under either the MIT or the Apache 2.0 license, at the user's choice.

For how a wallet decides which coins to spend, see the rabbit hole [Which Coins Does Your Wallet Spend?](/rabbit-hole/coin-selection). The [Wallet](/glossary/wallet) entry covers wallets from the user's side.

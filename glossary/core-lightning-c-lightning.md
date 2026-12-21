---
title: "Core Lightning (c-lightning)"
searchTitle: "Core Lightning (CLN): What It Is and How It Differs From LND"
searchDescription: "Core Lightning, once called c-lightning, is free software for running a Lightning node. What it does, how its plugins work, and how it compares with LND."
slug: core-lightning-c-lightning
draft: false
updated: "2026-12-21"
shortDefinition: "Free software for running a Lightning Network node, written in C and maintained by Blockstream. It was called c-lightning until 2022."
keyTakeaways:
  - "Core Lightning (CLN) is a Lightning node program written in C, developed and maintained by Blockstream"
  - "It was called c-lightning until March 31, 2022"
  - "Plugins, separate programs the node starts and talks to, add commands and features to it"
  - "It is built to the same BOLT specification as LND and eclair, so it works on the same network"
  - "BOLT 12 offers have been switched on by default since version 24.11 (December 2024)"
sources:
  - { label: "Core Lightning README - 'Core Lightning (previously c-lightning)', a lightweight, highly customizable and standard compliant implementation in C, developed and maintained by Blockstream; in production use on the Bitcoin mainnet since early 2018; works on Linux and macOS and requires a bitcoind, version 25.0 or above, that is fully caught up; a JSON-RPC 2.0 interface over a Unix Domain socket, reached with lightning-cli", url: "https://github.com/ElementsProject/lightning" }
  - { label: "Core Lightning LICENSE - the code is covered by the BSD-MIT license; 'Copyright Rusty Russell (Blockstream) 2015-2024'", url: "https://github.com/ElementsProject/lightning/blob/master/LICENSE" }
  - { label: "Core Lightning docs - Plugin development: plugins are subprocesses that extend lightningd (modular architecture)", url: "https://github.com/ElementsProject/lightning/blob/master/doc/developers-guide/plugin-development.md" }
  - { label: "Core Lightning docs - A day in the life of a plugin: 'A plugin may be written in any language'; it talks to lightningd over its stdin and stdout and may call the node's JSON-RPC interface", url: "https://docs.corelightning.org/docs/a-day-in-the-life-of-a-plugin" }
  - { label: "Core Lightning docs - Plugins: reckless is a plugin manager for Core Lightning that installs and uninstalls plugins with a single command", url: "https://docs.corelightning.org/docs/plugins" }
  - { label: "Core Lightning CHANGELOG - experimental offers (v0.9.3, January 2021), BOLT 12 on by default (v24.11, December 2024), experimental-splicing (v23.08, August 2023), splicing enabled by default (v26.04, April 2026), askrene, renepay and bookkeeper plugins; also 'This marks the name change to core-lightning' (0.11.0.1) and the Reckless plugin manager (22.11, November 30, 2022)", url: "https://github.com/ElementsProject/lightning/blob/master/CHANGELOG.md" }
  - { label: "lightningd/plugins - community plugins for Core Lightning, including rebalance, circular, sling and watchtower-client", url: "https://github.com/lightningd/plugins" }
  - { label: "Core Lightning source - plugins/spender/splice.c: the bundled spender plugin defines the splicein, spliceout and dev-splice commands, which call lightningd's splice_init, splice_update and splice_signed (October 2026)", url: "https://github.com/ElementsProject/lightning/blob/master/plugins/spender/splice.c" }
  - { label: "Blockstream - c-lightning Is Now Core Lightning (March 31, 2022): 'From today, c-lightning will be known as Core Lightning (CLN)'; the name is meant to communicate a focus on interoperability, specification work and a reference implementation with priority on correctness and robustness", url: "https://blog.blockstream.com/en-c-lightning-is-now-core-lightning/" }
  - { label: "Core Lightning on GitHub - release v0.11.0: 'This release is the first under the rebranded Core Lightning name' (binaries labelled v0.11.0.1)", url: "https://github.com/ElementsProject/lightning/releases/tag/v0.11.0.1" }
  - { label: "Core Lightning on GitHub - Releases: the newest release when read on December 21, 2026 was v26.12.1, published December 16, 2026", url: "https://github.com/ElementsProject/lightning/releases" }
  - { label: "Core Lightning docs - REST APIs: CLNRest is a built-in plugin (from v23.08) that turns RPC calls into a REST service", url: "https://docs.corelightning.org/docs/rest" }
  - { label: "Core Lightning docs - gRPC APIs: since v0.11.0 the cln-grpc plugin offers a gRPC interface; the JSON-RPC 'was exposed only locally over a Unix-domain socket'", url: "https://docs.corelightning.org/docs/grpc" }
  - { label: "Core Lightning docs - Backup your wallet: the hsm_secret recovers on-chain funds and is necessary but insufficient for funds in channels, which also need the emergency.recover file or the database", url: "https://docs.corelightning.org/docs/backup" }
  - { label: "Core Lightning docs - Securing keys: the hsm_secret can be encrypted, but lightningd always needs access to the wallet's keys, so the wallet is not locked", url: "https://docs.corelightning.org/docs/securing-keys" }
  - { label: "BOLTs - How to Modify the Specification: protocol changes require two independent implementations which successfully inter-operate", url: "https://github.com/lightning/bolts/blob/master/CONTRIBUTING.md" }
  - { label: "lnd README - Lightning Network Daemon, with two primary RPC interfaces, an HTTP REST API and a gRPC service", url: "https://github.com/lightningnetwork/lnd" }
  - { label: "lnd docs - Installation: lnd is written in Go", url: "https://github.com/lightningnetwork/lnd/blob/master/docs/INSTALL.md" }
  - { label: "Lightning Labs docs - LND is Lightning Labs' implementation of a Lightning Network node", url: "https://docs.lightning.engineering/lightning-network-tools/lnd" }
  - { label: "ACINQ eclair README - 'a Scala implementation of the Lightning Network' under the Apache 2.0 license; it follows the BOLTs and lists Core Lightning, lnd, electrum and ldk as other implementations", url: "https://github.com/ACINQ/eclair" }
  - { label: "LDK rust-lightning README - LDK is a generic library for building a Lightning node", url: "https://github.com/lightningdevkit/rust-lightning" }
relatedTerms:
  - atomic-multi-path-payment-amp
  - audiobook-model-lightning
  - autopilot-lightning
  - bolt
  - bolt-11
  - bridge-node-lightning
  - churn-lightning
  - gossip-protocol-lightning
  - lightning-channel
  - lightning-channel-capacity
  - lightning-network
  - lightning-network-daemon-lnd
  - lightning-node
  - lightning-routing
  - lightning-invoice
  - lightning-channel-splicing
  - routing-node
liveWidget: ~
---

Core Lightning (CLN) is free software for running a node on the [Lightning Network](/glossary/lightning-network). It is written in C and maintained by Blockstream, and until March 2022 it was called c-lightning. A node running it opens payment channels and sends, receives and forwards Lightning payments, alongside nodes running other software built to the same specification.

## What it is

Core Lightning is a program named `lightningd` that runs next to a Bitcoin node. Its README describes it as "a lightweight, highly customizable and standard compliant implementation of the Lightning Network protocol". The standard is the set of documents called [BOLTs](/glossary/bolt). It works on Linux and macOS, and it needs a `bitcoind`, version 25.0 or above, that is fully caught up with the network.

The operator runs it from the command line: a tool called `lightning-cli` sends commands to the node over a local socket. Programs on other machines can reach the node through two plugins that come with it, one offering a REST interface and one gRPC.

The code is published under the BSD-MIT license, whose copyright line reads "Rusty Russell (Blockstream) 2015-2024". The README says it has been "in production use on the Bitcoin mainnet since early 2018".

## Plugins

Core Lightning is built to be extended with plugins. A plugin is a separate program that `lightningd` starts and exchanges messages with. It can add commands and settings of its own, be told when something happens on the node, and step into some of the node's decisions to change them. The documentation says a plugin "may be written in any language".

Some plugins are included with the software. [Splicing](/glossary/lightning-channel-splicing) ships with CLN itself. Its everyday commands, splicein and spliceout, come from spender, a plugin bundled with CLN, which calls lower-level splice commands built into the daemon. Splicing was an experimental option from August 2023 until version 26.04 (April 2026) switched it on by default.

Others are written by outside developers and gathered in a community repository, among them tools for rebalancing channels. Since version 22.11 (November 2022) a plugin manager named Reckless can install one with a single command. A plugin can call the node's own commands, so install one with the care you would give any program that can move your money.

## From c-lightning to Core Lightning

Blockstream announced the new name on March 31, 2022: "From today, c-lightning will be known as Core Lightning (CLN)." The same post gave the reason: "We hope the refreshed name better communicates CLN's focus on interoperability, specification work, and the on-going aim to provide a reference implementation with priority on correctness and robustness." Version 0.11.0 was the first release under the new name.

On December 21, 2026, the newest release on the project's releases page was version 26.12.1, published on December 16, 2026.

## Core Lightning and the other implementations

Several teams have written Lightning node software to the same BOLTs, and the rules for changing that specification require "two independent implementations which successfully inter-operate". A Core Lightning node can therefore share channels with nodes running other software. Three run as standalone node programs:

| Software | Language | License | Maintained by |
|---|---|---|---|
| Core Lightning | C | BSD-MIT | Blockstream |
| [LND](/glossary/lightning-network-daemon-lnd) | Go | MIT | Lightning Labs |
| eclair | Scala | Apache 2.0 | ACINQ |

A fourth, LDK, is a library that developers build into their own programs. Its README says LDK "isn't, in itself, a node".

One documented difference between Core Lightning and LND is how other software talks to them. LND's README lists two primary interfaces, "an HTTP REST API, and a gRPC service". Core Lightning's native interface is the local socket, and REST and gRPC are supplied by plugins.

## Before you run it

A Lightning node keeps its keys on a machine that is online. Core Lightning stores its root secret in a file named `hsm_secret`. Encrypting that file protects a stolen copy, but it does not lock a running node: in the documentation's words, "lightningd always needs to access keys from the wallet which is thus not locked".

Backups take more than the secret: "Recovery of the hsm_secret is sufficient to recover any onchain funds. Recovery of the hsm_secret is necessary, but insufficient, to recover any in-channel funds." Getting channel money back also takes a file named `emergency.recover` or the node's database.

## Questions people ask

### What is Core Lightning?

Core Lightning, or CLN, is a program for running a Lightning Network node. It is free software written in C, and Blockstream develops and maintains it. It was called c-lightning until 2022.

### What is the difference between Core Lightning and LND?

Both are Lightning nodes built to the same specification, so they work on the same network. Core Lightning is written in C and maintained by Blockstream, while LND is written in Go and maintained by Lightning Labs. LND's REST and gRPC interfaces are part of the daemon, and Core Lightning supplies them through plugins.

### Why was c-lightning renamed?

Blockstream renamed it Core Lightning on March 31, 2022. The announcement said the company hoped the new name "better communicates CLN's focus on interoperability, specification work," and the aim of providing a reference implementation.

### What are Core Lightning plugins?

They are separate programs that the node starts and exchanges messages with. A plugin can add commands, react to events and change how the node behaves, and it can be written in any language. Some ship with Core Lightning and others come from a community repository.

### Does Core Lightning support BOLT 12?

Yes. BOLT 12 offers, the reusable payment requests described in the [Lightning Invoice](/glossary/lightning-invoice) entry, arrived as an experimental option in version 0.9.3 (January 2021). They have been on by default since version 24.11 (December 2024).

The [Lightning Node](/glossary/lightning-node) entry covers what running a node of any kind asks of you, and the [Lightning Routing rabbit hole](/rabbit-hole/lightning-routing) follows a payment from one node to the next.

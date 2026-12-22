---
title: "Bitcoin Client"
searchTitle: "What Is a Bitcoin Client? Software, Node and Wallet"
searchDescription: "A Bitcoin client is software that speaks the Bitcoin protocol. How a client differs from a node and a wallet, the first client, and full versus light clients."
slug: bitcoin-client
draft: false
updated: "2026-12-21"
shortDefinition: "Any program that implements the Bitcoin protocol. Bitcoin Core is the original client; a full client checks every block, a light client relies on full nodes."
keyTakeaways:
  - "The client is the program, a node is a computer running it, and a wallet is the part that keeps keys"
  - "The first client was Satoshi Nakamoto's release of January 8, 2009, renamed Bitcoin Core in 2014"
  - "A full client checks every block itself, and a light client keeps the headers and relies on full nodes for the rest"
  - "Most nodes run Bitcoin Core, so any other client has to match its consensus behavior exactly"
sources:
  - { label: "Bitcoin Knots - official site (names Luke Dashjr as lead maintainer)", url: "https://bitcoinknots.org/" }
  - { label: "Bitcoin Knots README as it stood from September 3, 2025 (development generally takes place as part of Bitcoin Core and is merged into Knots for each release)", url: "https://github.com/bitcoinknots/bitcoin/blob/40ef015e02111ac9fa4ea7fb2fde4c6a6c39f06c/README.md" }
  - { label: "Bitcoin Knots 29.3.knots20260507 source, policy.h (Knots-only relay settings such as -rejectparasites and -datacarrierfullcount, both on by default)", url: "https://github.com/bitcoinknots/bitcoin/blob/v29.3.knots20260507/src/policy/policy.h" }
  - { label: "Bitcoin Knots v29.3.knots20260507 release notes (May 8, 2026) - this version does not support BIP-110", url: "https://github.com/bitcoinknots/bitcoin/releases/tag/v29.3.knots20260507" }
  - { label: "Bitcoin Knots v29.3.knots20260508 release notes (May 9, 2026) - this version applies BIP-110 (RDTS) after the user confirms", url: "https://github.com/bitcoinknots/bitcoin/releases/tag/v29.3.knots20260508" }
  - { label: "BIP-110 - Reduced Data Temporary Softfork (temporarily limits data fields; blocks 961,632 to 963,647 that do not signal bit 4 are rejected)", url: "https://github.com/bitcoin/bips/blob/master/bip-0110.mediawiki" }
  - { label: "bitcoin/bips PR #2245 - BIP 110 status changed to Closed (opened August 9, 2026); notes Knots released it on mainnet and on August 8 its nodes began rejecting non-signaling blocks, split to a new chain and stalled", url: "https://github.com/bitcoin/bips/pull/2245" }
  - { label: "Bitcoin Knots v29.4.1 release notes (September 2, 2026) - dates the split to August 8 and ships a backward-incompatible switch to a BLAKE2b proof of work", url: "https://github.com/bitcoinknots/bitcoin/releases/tag/v29.4.1.knots20260508" }
  - { label: "bitcoin-blake2b.org, the page Knots' v29.4.1 release notes link for more information (nodes enforcing BIP-110 stopped accepting non-signaling blocks on August 8, 2026; proof of work later changed to BLAKE2b)", url: "https://bitcoin-blake2b.org/" }
  - { label: "Bitcoin Core - About (an open-source project and a direct descendant of the original Bitcoin client released by Satoshi Nakamoto; a large developer community)", url: "https://bitcoincore.org/en/about/" }
  - { label: "Luke Dashjr - Bitcoin node software chart, listening nodes plus his estimate of non-listening ones (at 15:00 UTC on October 10, 2026: Bitcoin Core 87% and Bitcoin Knots 13% of about 106,000; its per-version list puts about 7,900 of about 13,700 Knots nodes on builds that enforce BIP-110)", url: "https://luke.dashjr.org/programs/bitcoin/files/charts/software.html" }
  - { label: "btcd README (an alternative full node Bitcoin implementation written in Go)", url: "https://github.com/btcsuite/btcd" }
  - { label: "lnd README (pluggable chain back ends: btcd, a full node; bitcoind; and Neutrino, a light client)", url: "https://github.com/lightningnetwork/lnd" }
  - { label: "Libbitcoin Node on GitHub (Bitcoin full node built on the Libbitcoin development library)", url: "https://github.com/libbitcoin/libbitcoin-node" }
  - { label: "Satoshi Nakamoto - Bitcoin: A Peer-to-Peer Electronic Cash System, section 8, Simplified Payment Verification (keep only block headers and get the Merkle branch for a transaction)", url: "https://www.learnbitcoin.com/bitcoin.pdf" }
  - { label: "BIP-157 - Client Side Block Filtering (a light client protocol in which full nodes serve compact block filters)", url: "https://github.com/bitcoin/bips/blob/master/bip-0157.mediawiki" }
  - { label: "Neutrino README (a Bitcoin light client that uses compact block filters)", url: "https://github.com/lightninglabs/neutrino" }
  - { label: "Bitcoin Fork Monitor (forkmonitor.info) - on October 10, 2026 it runs several versions of Bitcoin Core plus btcd and bcoin side by side and compares their chain tips", url: "https://forkmonitor.info/" }
  - { label: "Satoshi Nakamoto - Bitcoin v0.1 released, Cryptography Mailing List (January 8, 2009): 'Announcing the first release of Bitcoin'; 'Windows only for now. Open source C++ code is included'; 'turn on Options->Generate Coins to run a node and generate blocks'", url: "https://www.metzdowd.com/pipermail/cryptography/2009-January/014994.html" }
  - { label: "BIP-14 - Protocol Version and User Agent (2011): 'Bitcoin as a protocol began life with the Satoshi client'; alternative clients with their own codebases were appearing in other languages; a user agent string lets clients distinguish themselves on the network", url: "https://github.com/bitcoin/bips/blob/master/bip-0014.mediawiki" }
  - { label: "Bitcoin Core version 0.9.0 release notes (March 19, 2014): 'To reduce confusion between Bitcoin-the-network and Bitcoin-the-software we have renamed the reference client to Bitcoin Core'", url: "https://bitcoin.org/en/release/v0.9.0" }
  - { label: "Bitcoin Core source - src/clientversion.cpp (v32.1): the name of the client reported in the version message is still Satoshi, the same for bitcoind and bitcoin-qt", url: "https://github.com/bitcoin/bitcoin/blob/v32.1/src/clientversion.cpp" }
  - { label: "Bitcoin Core README (v32.1): Bitcoin Core connects to the peer-to-peer network to download and fully validate blocks and transactions; it also includes a wallet and graphical user interface, which can be optionally built", url: "https://github.com/bitcoin/bitcoin/blob/v32.1/README.md" }
  - { label: "Bitcoin Core documentation - doc/README.md (v32.1): 'Bitcoin Core is the original Bitcoin client and it builds the backbone of the network'", url: "https://github.com/bitcoin/bitcoin/blob/v32.1/doc/README.md" }
  - { label: "Bitcoin Core documentation - Unix build notes (v32.1), Disable-wallet mode: Bitcoin Core can be built without a wallet when the intention is to run only a P2P node", url: "https://github.com/bitcoin/bitcoin/blob/v32.1/doc/build-unix.md" }
  - { label: "Bitcoin Optech Newsletter #222 (October 19, 2022) - Block parsing bug affecting BTCD and LND: on October 9, 2022 a taproot transaction with a witness of nearly a thousand signatures, valid under the consensus rules, left btcd nodes unable to provide the most recent blocks that Bitcoin Core nodes had", url: "https://bitcoinops.org/en/newsletters/2022/10/19/" }
  - { label: "btcd pull request 1896 - wire: remove erroneous witness size check in wire parsing (merged October 10, 2022): fixes a bug that left nodes unable to parse a given block from the wire", url: "https://github.com/btcsuite/btcd/pull/1896" }
  - { label: "LearnBitcoin - Run Your Own Node (rabbit hole): what a wallet asks someone else's computer when you have no node, and how to install a full client and point a wallet at it", url: "https://www.learnbitcoin.com/rabbit-hole/run-your-own-node" }
relatedTerms:
  - bitcoin-core
  - bitcoin-core-rpc
  - bitcoin-knots
  - node
  - node-operator
  - node-synchronization
  - spv-simplified-payment-verification
  - full-node
  - wallet
  - neutrino
  - fork-watcher
  - gui-wallet
  - satoshi-nakamoto
liveWidget: ~
---

A Bitcoin client is any software that implements the Bitcoin protocol: it connects to the peer-to-peer network, and depending on its kind it checks blocks and transactions, relays them, or keeps a wallet's keys. "Client" is the umbrella word, and each implementation has a name of its own. The most widely used is [Bitcoin Core](/glossary/bitcoin-core), which its documentation calls "the original Bitcoin client".

## Client, node and wallet

The three words overlap. The client is the program. A [node](/glossary/node) is a computer running one as part of the network. A [wallet](/glossary/wallet) is the part that keeps keys and signs payments. Bitcoin Core is a client with both inside: its README says it connects to the network "to download and fully validate blocks and transactions", and that it "also includes a wallet". Built without the wallet, it is still a client and still a node.

## The first client

Satoshi Nakamoto announced "the first release of Bitcoin" on January 8, 2009: "Windows only for now. Open source C++ code is included." It was a node, a wallet and a miner in one program, with a menu item, "Options->Generate Coins", to "run a node and generate blocks". A 2011 proposal, BIP 14, calls it the Satoshi client and notes that "alternative clients with their own codebases" were appearing. Version 0.9.0, in March 2014, renamed it Bitcoin Core "to reduce confusion between Bitcoin-the-network and Bitcoin-the-software". The old name lingers in the software: Bitcoin Core still announces itself to other nodes as "Satoshi".

## The clients in use

The major implementations as of 2026:

- **Bitcoin Core.** A direct descendant of the original Bitcoin software that Satoshi Nakamoto released, maintained as an open-source project with a large developer community. Luke Dashjr's node estimate put about 87% of nodes on it in October 2026.
- **Bitcoin Knots.** A fork of Bitcoin Core whose lead maintainer is Luke Dashjr, with extra relay-policy options and different defaults. Releases up to May 8, 2026 do not include BIP-110. Releases from May 9, 2026 on enforce BIP-110, a temporary limit on data in transactions, and nodes running them left Bitcoin's main chain on August 8, 2026. In September 2026 Knots shipped a hard fork that gave that split-off chain a different proof of work, BLAKE2b. The same estimate put about 13% of nodes on Knots, more than half of them on the newer releases.
- **btcd.** A separately written full node in the Go language. The lnd Lightning node can use it as its link to the blockchain.
- **Libbitcoin.** A separately written Bitcoin development library, with a full node built on it.

## Full clients and light clients

A full client downloads every block and checks it against the rules for itself. Many wallets check their own payments without validating every block. The Bitcoin [white paper](/bitcoin.pdf) describes [simplified payment verification](/glossary/spv-simplified-payment-verification): keep only the block headers and get proof that a transaction sits in a block. BIP-157 describes a newer light-client protocol in which full nodes serve compact block filters, and Neutrino is a light client that uses such filters. Either way, the wallet relies on full nodes for the data it does not check itself.

The white paper does not hide the cost. The user of such a wallet "can't check the transaction for himself", and the method "is reliable as long as honest nodes control the network, but is more vulnerable if the network is overpowered by an attacker."

## One client or many

Separate implementations are a safety margin. A validation bug in one program need not exist in another written from scratch, and [fork watcher](/glossary/fork-watcher) sites such as forkmonitor.info run several implementations side by side and compare the chains they follow. Independent teams also keep any single group from becoming a chokepoint for the software.

The risk runs the other way too. Most nodes run Bitcoin Core, so another implementation has to match its consensus behavior exactly to stay on the same chain. On October 9, 2022, a transaction carrying nearly a thousand signatures was valid under Bitcoin's rules, but btcd could not read the block that held it. Its nodes could not follow the chain past that block until they were upgraded with a fix, merged on October 10. For most users, "the Bitcoin client" effectively means Bitcoin Core.

## Questions people ask

### Is a Bitcoin client the same as a node or a wallet?

Not quite. The client is the software, a node is a computer running it on the network, and a wallet is the part that holds keys. One program can be all three at once, as Bitcoin Core is when its wallet is in use.

### What was the first Bitcoin client?

The program Satoshi Nakamoto released on January 8, 2009, for Windows, with its source code. Bitcoin Core describes itself as a direct descendant of that original client, and has carried its present name since 2014.

### What is the difference between a full client and a light client?

A full client downloads every block and checks it against Bitcoin's rules for itself. A light client keeps only the block headers, about 80 bytes each, and asks full nodes for proof that its own payments are in a block. That is the method in section 8 of the Bitcoin white paper, and it relies on full nodes to have checked everything else.

### Which client do most Bitcoin nodes run?

Bitcoin Core. Luke Dashjr's node estimate put about 87% of nodes on it in October 2026, and nearly all the rest on [Bitcoin Knots](/glossary/bitcoin-knots), which is built from Bitcoin Core's code. The figure is an estimate, because it adds a guess at the nodes that accept no incoming connections to the ones a crawler can reach.

[Run Your Own Node](/rabbit-hole/run-your-own-node) shows how to install a full client and point a wallet at it. [Node](/glossary/node) and [Full Node](/glossary/full-node) cover what the software does once it is running.

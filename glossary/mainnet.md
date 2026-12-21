---
title: "Mainnet"
searchTitle: "What Is Mainnet? Bitcoin's Main Network vs. Testnet"
searchDescription: "Mainnet is the live Bitcoin network, where coins have real value. How it differs from testnet, signet and regtest, and how to tell which one you are on."
slug: mainnet
draft: false
updated: "2026-12-21"
shortDefinition: "Bitcoin's main network, the one where coins have real value. Testnet, signet and regtest are separate test networks whose coins are worth nothing."
keyTakeaways:
  - "Short for 'main network': the live Bitcoin chain that goes back to the genesis block of January 3, 2009"
  - "The default: Bitcoin Core joins mainnet unless it is told to use another chain"
  - "Testnet, signet and regtest have their own first blocks, ports and address formats, and coins with no value"
  - "Mainnet addresses start with 1, 3 or bc1; an address starting with tb1 or bcrt1 belongs to a test network"
  - "A mainnet payment can't be undone, and test coins can't be turned into bitcoin"
sources:
  - { label: "mempool.space API - daily network hash rate since 2009 (June to August 2026 average about 9.1 x 10^20 H/s)", url: "https://mempool.space/api/v1/mining/hashrate/all" }
  - { label: "Bitcoin Core - src/kernel/chainparams.cpp: the settings of each network. Mainnet is the 'Main network on which people trade goods and services', with default port 8333, message start bytes f9 be b4 d9 ('designed to be unlikely to occur in normal data'), address prefix bc, the genesis block with the Times headline of 03/Jan/2009, and the minimum-difficulty exception switched off; testnet is a 'public test network which is reset from time to time' (ports 18333 and 48333, prefix tb); signet uses port 38333 and prefix tb; regtest is 'intended for private networks only', with 'minimal difficulty to ensure that blocks can be found instantly', port 18444 and prefix bcrt", url: "https://github.com/bitcoin/bitcoin/blob/master/src/kernel/chainparams.cpp" }
  - { label: "Bitcoin Core - src/chainparamsbase.cpp: the -chain option, 'default: main', and the -testnet, -testnet4, -signet and -regtest options that select the other chains", url: "https://github.com/bitcoin/bitcoin/blob/master/src/chainparamsbase.cpp" }
  - { label: "Bitcoin Core documentation - doc/files.md: everything in the data directory except bitcoin.conf is chain-specific; mainnet (-chain=main, the default) uses the data directory itself, and testnet3, testnet4, signet and regtest each get a subdirectory", url: "https://github.com/bitcoin/bitcoin/blob/master/doc/files.md" }
  - { label: "bitcoin.org Developer Glossary - Mainnet: 'The original and main network for Bitcoin transactions, where satoshis have real economic value'; not to be confused with testnet or regtest", url: "https://developer.bitcoin.org/glossary.html" }
  - { label: "bitcoin.org Developer Reference - P2P Network, Constants and Defaults: default ports and start strings for mainnet, testnet and regtest, taken from Bitcoin Core's chainparams.cpp; start strings appear at the start of all messages sent on the Bitcoin network", url: "https://developer.bitcoin.org/reference/p2p_networking.html" }
  - { label: "bitcoin.org Developer Examples - Testing Applications: with no arguments all Bitcoin Core programs default to mainnet; on testnet the satoshis spent have no real-world value; in regtest mode you choose when to create new blocks", url: "https://developer.bitcoin.org/examples/testing.html" }
  - { label: "BIP 94 - Testnet 4 (assigned 2024-05-27, status Deployed): a new test network with the goal to replace Testnet 3; the same consensus rules as mainnet with three exceptions, among them the 20-minute rule that enables CPU mining on testnet; quotes Jameson Lopp that testnet3 was used for scammy airdrops and its coins were bought and sold", url: "https://github.com/bitcoin/bips/blob/master/bip-0094.mediawiki" }
  - { label: "BIP 325 - Signet (assigned 2019-03-20): a test network where signatures are used in addition to proof of work for block progress; the goal is a predictable amount of unreliability; regtest is not suitable for long tests between independent parties because creating blocks costs nothing", url: "https://github.com/bitcoin/bips/blob/master/bip-0325.mediawiki" }
  - { label: "BIP 173 - Base32 address format for native v0-16 witness outputs: the human-readable part is 'bc' for mainnet and 'tb' for testnet, and software must verify it", url: "https://github.com/bitcoin/bips/blob/master/bip-0173.mediawiki" }
  - { label: "Bitcoin Core 28.0 release notes (October 2, 2024): support for Testnet4 as specified in BIP94 added, selected with -testnet4; the intention is to phase out support for Testnet3 in an upcoming version", url: "https://bitcoincore.org/en/releases/28.0/" }
  - { label: "Bitcoin Wiki - Testnet: testnet coins are never supposed to have any value; a different address version ensures no testnet addresses work on the production network; testnet2 was the first reset, because people were starting to trade testnet coins for real money", url: "https://en.bitcoin.it/wiki/Testnet" }
  - { label: "Bitcoin Wiki - List of address prefixes: version 0 addresses start with 1 and version 5 with 3 on mainnet; versions 111 and 196 start with m or n and with 2 on testnet; Bech32 addresses start with bc1 on mainnet and tb1 on testnet", url: "https://en.bitcoin.it/wiki/List_of_address_prefixes" }
  - { label: "BitcoinTalk, Gavin Andresen, April 14, 2011 - 'I worry about people starting to trade testnet coins, giving them real value.'", url: "https://bitcointalk.org/index.php?topic=5819.msg85930#msg85930" }
  - { label: "ChainQuery - getblockchaininfo, run against the Bitcoin Core node powering ChainQuery (read December 21, 2026: chain 'main', at block 981,074)", url: "https://chainquery.com/rpc/getblockchaininfo" }
relatedTerms:
  - bitcoin-core
  - chain-split
  - consensus-parameter
  - full-node
  - genesis-block
  - signet
  - testnet
  - address
  - bitcoin-faucet
  - difficulty
liveWidget: ~
---

Mainnet is short for "main network": the live Bitcoin network, where coins have real value and a payment can't be taken back. Every block on it belongs to the chain that stretches back to the [genesis block](/glossary/genesis-block) of January 3, 2009. Bitcoin's other networks, [testnet](/glossary/testnet), [signet](/glossary/signet) and regtest, run the same software on separate chains whose coins are meant to be worth nothing, so that people can test without risking money.

## The network people mean by "Bitcoin"

When you "use Bitcoin," you're using mainnet. When you "run a Bitcoin node," it's a mainnet node unless you explicitly configured it otherwise. When you read about hash rate, supply, fees, or any number on this site, it's about mainnet.

Bitcoin Core treats mainnet as the default. The comment above its mainnet settings reads "Main network on which people trade goods and services", and the help text for the option that picks a chain says "default: main". To see which network a node is on, ask it with [`getblockchaininfo`](https://chainquery.com/rpc/getblockchaininfo). On December 21, 2026, the Bitcoin Core node powering ChainQuery answered `"chain": "main"`.

## What sets mainnet apart

- **Real economic value.** BTC on mainnet has market price. Bugs and mistakes here cost real money.
- **Real proof-of-work.** In mid-2026 (June to August) mainnet was secured by about 910 EH/s of hash power on average. The test networks are built to be cheap to mine. Regtest, says Bitcoin Core's source, has "minimal difficulty to ensure that blocks can be found instantly".
- **No exceptions to the rules.** Testnet lets a block through at the minimum difficulty when more than 20 minutes have passed since the last one, a rule that, in the words of the testnet4 specification, "enables CPU mining on testnet". In mainnet's settings that allowance is switched off.

## How the networks are kept apart

Each network starts from its own first block. Mainnet's genesis block carries a headline from The Times of January 3, 2009, and the test networks each begin with a different block, so their chains can never join mainnet's.

Nodes also mark their traffic. Every message a node sends begins with four bytes that say which network it belongs to, and mainnet's are `f9 be b4 d9`. Each network also has its own default port and, in Bitcoin Core, its own data folder.

The part a user sees is the address:

| Network | Coins | Default port | Addresses start with |
|---|---|---|---|
| Mainnet | Real bitcoin | 8333 | 1, 3 or bc1 |
| Testnet | Test coins, no value | 18333 (testnet3), 48333 (testnet4) | m, n, 2 or tb1 |
| Signet | Test coins, no value | 38333 | m, n, 2 or tb1 |
| Regtest | Test coins you create yourself | 18444 | m, n, 2 or bcrt1 |

Wallet software checks that prefix, which is why a wallet set to testnet refuses a mainnet address and the other way round. Testnet and signet share their prefixes, so an address alone doesn't tell those two apart.

This site has a private practice network of its own as well, with coins that are worth nothing. The Journey's first chapter, [What Bitcoin Is](/journey/what-bitcoin-actually-is), has you make a wallet on it and receive a payment.

## What to watch out for

**Mainnet has no undo.** Nobody can reverse a mainnet payment for you, and no [faucet](/glossary/bitcoin-faucet) will refill a mistake. If someone tells you to send real BTC to test something, you're on mainnet. Be careful. Before anything risky, look at the address your wallet shows: one that starts with bc1, 1 or 3 means real money.

**Test coins are not bitcoin.** They are given away, and they can't be moved to mainnet. Bitcoin Core's source calls testnet a "public test network which is reset from time to time". People have traded test coins anyway. Gavin Andresen wrote in April 2011: "I worry about people starting to trade testnet coins, giving them real value." The testnet4 proposal quotes Jameson Lopp's complaint that testnet3 was "being actively used for scammy airdrops". Treat an offer to sell you test coins, or to pay you in them, as a scam.

## Questions people ask

### What does mainnet mean?

It is short for "main network". For Bitcoin it means the original, live network, as opposed to the networks built for testing. The bitcoin.org developer glossary defines it in one line: "The original and main network for Bitcoin transactions, where satoshis have real economic value."

### What is the difference between mainnet and testnet?

Mainnet coins are bitcoin and have a price, while testnet coins are free and meant to be worthless. The two run on separate chains with different first blocks, ports and address formats, so coins can't cross from one to the other. Testnet also bends a rule that mainnet never does: when more than 20 minutes pass without a block, the next one may be mined at the minimum difficulty.

### Are testnet coins worth anything?

They are not supposed to be. The Bitcoin Wiki says testnet coins "are never supposed to have any value", and faucets give them away. They have been bought and sold all the same, and the wiki gives that as the reason for the first testnet reset. The newest generation, testnet4, was added to Bitcoin Core in version 28.0 (October 2024).

### What are signet and regtest?

Two more test networks. Signet adds a signature requirement to every block, and BIP 325, which defines it, says the aim is "a predictable amount of unreliability" for long tests between several parties. Regtest, short for regression test, is a private chain on your own computer where, as the bitcoin.org developer guide puts it, "you choose when to create new blocks". Neither has coins of any value.

The Journey starts you on practice coins and reaches real bitcoin, on mainnet, in [If You Decide to Hold Some](/journey/using-bitcoin). To check mainnet's rules for yourself, see [Run Your Own Node](/rabbit-hole/run-your-own-node).

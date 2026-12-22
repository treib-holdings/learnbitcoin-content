---
title: "Node Operator"
searchTitle: "What Is a Bitcoin Node Operator? What the Job Involves"
searchDescription: "A node operator is whoever runs a Bitcoin node. What the job involves, what an operator decides, what it takes, and why the protocol pays nothing for it."
slug: node-operator
draft: false
updated: "2026-12-21"
shortDefinition: "The person or organization that runs a Bitcoin node: picks its software and settings, keeps it running and updated, and so decides which rules it enforces."
keyTakeaways:
  - "Anyone can become one: there is nothing to register for, and nodes can leave and rejoin the network at will"
  - "The operator chooses the software and its settings, and the node enforces the rules of the program it runs"
  - "The protocol pays nothing for running a node; a block's new coins and fees go to whoever creates the block"
  - "Bitcoin Core 32.1 stores at least 911 GB in full, or about 16 GB with pruning at its default setting"
  - "The job goes on after setup: updates, a correct clock, disk space and bandwidth"
sources:
  - { label: "Bitcoin Core 31 - intro.cpp (the setup screen adds the two figures and says at least 870 GB of data will be stored)", url: "https://github.com/bitcoin/bitcoin/blob/31.x/src/qt/intro.cpp" }
  - { label: "Bitcoin Core 31 - chainparams.cpp (mainnet disk guidelines 856 and 14, which the setup screen adds up to 870 GB)", url: "https://github.com/bitcoin/bitcoin/blob/31.x/src/kernel/chainparams.cpp" }
  - { label: "btcd README (an alternative full node Bitcoin implementation written in Go)", url: "https://github.com/btcsuite/btcd" }
  - { label: "Bitcoin Knots README as it stood from September 3, 2025 (development generally takes place as part of Bitcoin Core and is merged into Knots for each release)", url: "https://github.com/bitcoinknots/bitcoin/blob/40ef015e02111ac9fa4ea7fb2fde4c6a6c39f06c/README.md" }
  - { label: "Bitcoin Knots v29.3.knots20260508 release notes (May 9, 2026) - this version applies BIP-110 (RDTS) after the user confirms", url: "https://github.com/bitcoinknots/bitcoin/releases/tag/v29.3.knots20260508" }
  - { label: "bitcoin/bips PR #2245 - BIP 110 status changed to Closed (opened August 9, 2026); notes Knots released it on mainnet and on August 8 its nodes began rejecting non-signaling blocks, split to a new chain and stalled", url: "https://github.com/bitcoin/bips/pull/2245" }
  - { label: "Satoshi Nakamoto - Bitcoin: A Peer-to-Peer Electronic Cash System (2008): nodes 'can leave and rejoin the network at will' (abstract); 'Nodes accept the block only if all transactions in it are valid and not already spent' (section 5); 'the first transaction in a block is a special transaction that starts a new coin owned by the creator of the block', and 'The incentive can also be funded with transaction fees' (section 6)", url: "https://www.learnbitcoin.com/bitcoin.pdf" }
  - { label: "Bitcoin Core 32.1 - validation.cpp: a block's reward is its fees plus the subsidy, and a block whose first transaction pays out more is invalid (bad-cb-amount); the code assigns nothing to nodes that check or relay", url: "https://github.com/bitcoin/bitcoin/blob/v32.1/src/validation.cpp" }
  - { label: "Bitcoin Core - Download (latest version 32.1 on December 21, 2026): verifying the download 'ensures that you have not downloaded an unexpected or tampered version of Bitcoin'; after the first download, 'a further 5-10GB per month'", url: "https://bitcoincore.org/en/download/" }
  - { label: "Bitcoin Core 32.1 - doc/policy/packages.md: 'Node operators are free to set their mempool policies however they please'", url: "https://github.com/bitcoin/bitcoin/blob/v32.1/doc/policy/packages.md" }
  - { label: "Bitcoin Core - Software Life Cycle: 'We recommend running the latest maintenance release of the most recent major version you are able to upgrade to'; 32.x released October 27, 2026; 27.x released April 16, 2024", url: "https://bitcoincore.org/en/lifecycle/" }
  - { label: "Bitcoin Core 27.0 release notes: network-adjusted time is removed from consensus code and replaced with system time, which 'increases the importance of the node operator ensuring their system time is (and stays) correct to not fall out of consensus with the network'", url: "https://github.com/bitcoin/bitcoin/blob/master/doc/release-notes/release-notes-27.0.md" }
  - { label: "Bitcoin Core 32.1 - doc/reduce-traffic.md: 'Some node operators need to deal with bandwidth caps imposed by their ISPs'; 'A major component of the traffic is caused by serving historic blocks to other nodes'; settings to cap uploads (-maxuploadtarget), stop listening (-listen=0), limit connections or turn off transaction relay", url: "https://github.com/bitcoin/bitcoin/blob/v32.1/doc/reduce-traffic.md" }
  - { label: "Bitcoin Wiki - Full node (last edited August 12, 2026): 'If a transaction or block violates the consensus rules, then it is absolutely rejected, even if every other node on the network thinks that it is valid'", url: "https://en.bitcoin.it/wiki/Full_node" }
  - { label: "BIP 148 - Mandatory activation of segwit deployment, by Shaolin Fry (header date March 12, 2017): active from midnight August 1st 2017; 'Blocks that do not signal as required will be rejected'", url: "https://github.com/bitcoin/bips/blob/master/bip-0148.mediawiki" }
  - { label: "Bitcoin Wiki - Clearing Up Misconceptions About Full Nodes (written March 2016), under the heading 'Myth: There is no incentive to run nodes so the network relies on altruism': it is in a user's 'rational self interest to run a full node and use it as their wallet'", url: "https://en.bitcoin.it/wiki/Clearing_Up_Misconceptions_About_Full_Nodes" }
  - { label: "Bitcoin Core 32.1 - kernel/chainparams.cpp (mainnet disk guidelines: m_assumed_blockchain_size 897 and m_assumed_chain_state_size 14, in GB)", url: "https://github.com/bitcoin/bitcoin/blob/v32.1/src/kernel/chainparams.cpp" }
  - { label: "Bitcoin Core 32.1 - qt/intro.cpp (the setup screen adds the two figures: 'At least %1 GB of data will be stored in this directory, and it will grow over time', 911 GB; with pruning, 'Approximately %1 GB', the prune target plus the 14 GB chain state)", url: "https://github.com/bitcoin/bitcoin/blob/v32.1/src/qt/intro.cpp" }
  - { label: "Bitcoin Core 32.1 - qt/guiconstants.h (DEFAULT_PRUNE_TARGET_GB is 2, so about 16 GB in all with pruning)", url: "https://github.com/bitcoin/bitcoin/blob/v32.1/src/qt/guiconstants.h" }
  - { label: "Bitcoin Core 32.1 release notes, Compatibility: 'supported and tested on the following operating systems or newer: Linux Kernel 3.17, macOS 14, and Windows 10 (version 1903)'", url: "https://bitcoincore.org/en/releases/32.1/" }
  - { label: "LearnBitcoin - Run Your Own Node (rabbit hole): a node enforces the rules of the program it runs; it pays nothing; two ready-made node systems, each run from a web page, are described as examples; the software should follow the same record as the people who pay you", url: "https://www.learnbitcoin.com/rabbit-hole/run-your-own-node" }
relatedTerms:
  - bitcoin-knots
  - bitcoin-satellite
  - dedicated-ip-nodes
  - full-node
  - headless-node
  - hidden-service-node
  - i2p-invisible-internet-project
  - node
  - node-autoban
  - node-headcount
  - node-synchronization
  - node-uptime
  - bitcoin-core
  - bitcoin-client
  - pruning-mode
  - miner
  - bip-148-uasf
liveWidget: ~
---

A node operator is whoever runs a Bitcoin [node](/glossary/node): the person or organization that installs the software, keeps it running, and decides how it is set up. Nobody appoints operators and nobody pays them. What an operator gets is a computer of their own that checks every block and transaction against Bitcoin's rules.

## Becoming one

There is no registration and no permission to ask for. You download [Bitcoin Core](/glossary/bitcoin-core) (or btcd, a separate implementation written in Go), point it at some disk, let it download and check the chain, and you're a node operator. Bitcoin Knots, a modified version of Core, works the same way in releases made before May 9, 2026; later Knots releases follow a chain that split off from Bitcoin's main chain on August 8, 2026.

Leaving is as free as joining. The whitepaper's summary says nodes "can leave and rejoin the network at will".

## What the job involves

The node does the checking. The operator's part is a few decisions and some upkeep.

- **Choosing the software.** A node enforces the rules of the program it runs, so this choice matters most. Bitcoin Core's download page asks operators to verify the file they fetched, a step that "ensures that you have not downloaded an unexpected or tampered version".
- **Choosing the settings.** The operator decides whether to keep every block or [prune](/glossary/pruning-mode), whether to accept incoming connections, and which unconfirmed transactions to pass on. Bitcoin Core's documentation says in passing that "Node operators are free to set their mempool policies however they please".
- **Keeping it current.** The project recommends "running the latest maintenance release of the most recent major version you are able to upgrade to".
- **Keeping the clock right.** Since version 27.0 (April 2024), Bitcoin Core trusts the computer's own clock, which its release notes say "increases the importance of the node operator ensuring their system time is (and stays) correct".
- **Watching disk and bandwidth.** The chain keeps growing, and a node that others can reach also sends old blocks to nodes that are catching up. The documentation lists settings that cap uploads or stop incoming connections.

## What an operator decides

An operator's node rejects any block that breaks the rules of its software, in the Bitcoin Wiki's words "even if every other node on the network thinks that it is valid". A new rule is therefore enforced only by the nodes whose operators have installed software that carries it. In 2017 that was used on purpose: [BIP 148](/glossary/bip-148-uasf) asked operators to run software that, from August 1, would reject blocks not signaling for SegWit. [The Block Size War](/rabbit-hole/block-size-war) tells that story.

The same freedom cuts the other way. Software with different rules follows a different chain, so an operator's choice has to match that of the people they trade with.

## Why it pays nothing

You don't earn money for running a node. Block rewards belong to [miners](/glossary/miner). The whitepaper's incentive is the first transaction in each block, which "starts a new coin owned by the creator of the block", plus the fees. A node that only checks and relays creates no blocks, so the protocol pays it nothing.

What you get is independence. You stop trusting a third party to tell you the truth about your own balance, your own transactions, or whether a block is valid. If you use Bitcoin and don't run a node, you're trusting someone else's. That's a defensible choice for mobile or casual use.

## What it takes

Hardware requirements in 2026 are modest. A 2 TB SSD (Bitcoin Core 31's setup screen asks for at least 870 GB), a quad-core CPU, 4-8 GB RAM, decent internet. A Raspberry Pi 5 or any old laptop runs a node comfortably.

Bitcoin Core's own figures move with each release. Version 32.1, released in October 2026, says on its setup screen that at least 911 GB will be stored, or approximately 16 GB with pruning at its default setting. Its release notes list Linux, macOS 14 and Windows 10, or newer, and the download page counts "a further 5-10GB per month" of data after the first download. Ready-made node systems set all of this up from a web page, and the [Run Your Own Node](/rabbit-hole/run-your-own-node) rabbit hole describes two.

## Questions people ask

### What is a node operator?

A node operator is the person or organization running a Bitcoin node. The operator picks the software and its settings and keeps the machine online and updated. Anyone with a suitable computer can become one.

### What does running a Bitcoin node do?

The node downloads every block, checks it against the rules of its software, then keeps up with new blocks and transactions and passes the valid ones on. Its operator's wallet can then ask a machine at home about payments, where it would otherwise ask a stranger's server.

### Do node operators get paid?

No. A block's new coins and its fees go to whoever creates the block, which is the miner's job. Nothing in Bitcoin's rules pays for checking or relaying blocks.

### What does it take to run a Bitcoin node?

A computer that can stay on, a large disk or pruning, and a connection without a tight data cap. Bitcoin Core 32.1 (October 2026) says a full copy stores at least 911 GB, and a pruned node about 16 GB at the default setting. After that the work is upkeep.

[Node](/glossary/node) and [Full Node](/glossary/full-node) describe the machine itself, and [Run Your Own Node](/rabbit-hole/run-your-own-node) walks through becoming an operator step by step.

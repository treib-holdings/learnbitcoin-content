---
title: "BIP 152 (Compact Blocks)"
searchTitle: "BIP 152: Compact Block Relay, Explained"
searchDescription: "Compact blocks let a Bitcoin node pass on a new block as a header and short transaction IDs. How BIP 152 works, its two modes, and what it is not."
slug: bip-152-compact-blocks
draft: false
updated: "2026-12-21"
shortDefinition: "A way for Bitcoin nodes to pass on a new block as its header plus a 6-byte ID per transaction, since peers already hold most of the transactions."
keyTakeaways:
  - "A compact block is the 80-byte header, a 6-byte short ID for each transaction, and a few transactions sent whole, such as the coinbase"
  - "The receiver rebuilds the block from its own mempool and asks only for the transactions it lacks"
  - "In high-bandwidth mode up to three peers push compact blocks unasked; in low-bandwidth mode the node asks after an announcement"
  - "In Bitcoin Core since version 0.13.0 (August 23, 2016), switched on automatically between compatible peers"
  - "Not the same thing as compact block filters (BIP 157 and BIP 158), which serve light wallets"
sources:
  - { label: "BIP 152 - Compact Block Relay, by Matt Corallo (assigned April 27, 2016; status Deployed): every transaction in a block was relayed even though peers already held most of them; the cmpctblock message with an 80-byte header, an 8-byte nonce and 6-byte short IDs; short IDs made with SipHash-2-4 keyed from the header and nonce; high-bandwidth mode for at most three peers and low-bandwidth mode; relay 'without the extra getblocktxn/blocktxn RTT around 90% of the time' in testing; failure to rebuild at most one block in 281,474; version 2 uses the wtxid", url: "https://github.com/bitcoin/bips/blob/master/bip-0152.mediawiki" }
  - { label: "Bitcoin Core 0.13.0 release notes - Compact Block support (BIP 152) (August 23, 2016): 'The primary goal is reducing the bandwidth spikes at relay time, though in many cases it also reduces propagation delay. It is automatically enabled between compatible peers'; a block with many transactions a node discourages is relayed slower and may lose a stale block race", url: "https://bitcoincore.org/en/releases/0.13.0/" }
  - { label: "Bitcoin Core 0.14.0 release notes (March 8, 2017): 'In some cases, compact blocks are now relayed before being fully validated as per BIP152'", url: "https://bitcoincore.org/en/releases/0.14.0/" }
  - { label: "Bitcoin Core - doc/bips.md: BIP 152 compact block transfer used as of v0.13.0; BIP 157 and 158 compact block filters can be indexed as of v0.19.0 and served to peers as of v0.21.0", url: "https://github.com/bitcoin/bitcoin/blob/master/doc/bips.md" }
  - { label: "Bitcoin Core source - src/net_processing.cpp: MAX_CMPCTBLOCK_DEPTH of 5, with a regular block sent for anything older; 'we only get 3 of our peers to announce blocks using compact encodings'; no high-bandwidth requests in -blocksonly mode, because the mempool 'will not contain the transactions necessary to reconstruct the compact block'; 'Only support compact block relay with witnesses'", url: "https://github.com/bitcoin/bitcoin/blob/master/src/net_processing.cpp" }
  - { label: "Bitcoin Core source - src/blockencodings.cpp: a compact block is built with one prefilled transaction, the coinbase, and a short ID for every other transaction, worked out from its witness hash", url: "https://github.com/bitcoin/bitcoin/blob/master/src/blockencodings.cpp" }
  - { label: "Bitcoin Core - doc/reduce-traffic.md, on -blocksonly: 'It makes block propagation slower because compact block relay can only be used when transaction relay is enabled'", url: "https://github.com/bitcoin/bitcoin/blob/master/doc/reduce-traffic.md" }
  - { label: "Bitcoin Core source - src/rpc/net.cpp, getpeerinfo: bip152_hb_to, 'Whether we selected peer as (compact blocks) high-bandwidth peer', and bip152_hb_from, 'Whether peer selected us as (compact blocks) high-bandwidth peer'", url: "https://github.com/bitcoin/bitcoin/blob/master/src/rpc/net.cpp" }
  - { label: "BIP 157 - Client Side Block Filtering, by Olaoluwa Osuntokun, Alex Akselrod and Jim Posen (assigned May 24, 2017): light clients 'obtain compact probabilistic filters of block content from full nodes and download full blocks if the filter matches relevant data'", url: "https://github.com/bitcoin/bips/blob/master/bip-0157.mediawiki" }
  - { label: "BIP 158 - Compact Block Filters for Light Clients, by Olaoluwa Osuntokun and Alex Akselrod: 'a structure for compact filters on block data, for use in the BIP 157 light client protocol'", url: "https://github.com/bitcoin/bips/blob/master/bip-0158.mediawiki" }
relatedTerms:
  - bip-bitcoin-improvement-proposal
  - bitcoin-core
  - block
  - block-header
  - block-height
  - block-propagation
  - block-time
  - blockchain
  - mempool
  - stale-block
  - bip-158
  - bip-339-wtxid-relay
  - node-synchronization
  - resource-exhaustion-attack
sameAs:
  - "https://github.com/bitcoin/bips/blob/master/bip-0152.mediawiki"
  - "https://en.bitcoin.it/wiki/BIP_0152"
  - "https://bitcoinops.org/en/topics/compact-block-relay/"
liveWidget: ~
---

Compact blocks are a way for Bitcoin nodes to pass a newly mined block to one another without sending the whole block. A node that has been following the network already holds most of the block's transactions in its [mempool](/glossary/mempool), so the sender transmits the block's header and a short ID for each transaction, and the receiver rebuilds the block from what it has. The method is specified in [BIP 152](https://github.com/bitcoin/bips/blob/master/bip-0152.mediawiki), written by Matt Corallo in 2016, and Bitcoin Core has used it since version 0.13.0.

## The problem it solves

Before compact blocks, a node sent a new block to its peers in full, although, as BIP 152 puts it, "a large number of the transactions in a given block are already available to nodes before the block is relayed."

Saving bandwidth was the goal. The BIP says the work is "explicitly not" aimed at moving blocks faster and does so anyway "as a side effect". Speed matters to miners, because a slow block can lose a race and end up a [stale block](/glossary/stale-block); see [block propagation](/glossary/block-propagation).

## What a compact block contains

A compact block travels in a message called `cmpctblock`. It holds:

- the block's 80-byte [header](/glossary/block-header);
- an 8-byte number the sender picks, used in making the short IDs;
- a 6-byte short ID for each transaction;
- a few transactions sent whole. Bitcoin Core sends one, the coinbase transaction that pays the miner.

The receiver works out the short ID of every transaction in its mempool and compares them with the list. If some are missing, it asks for exactly those with a `getblocktxn` message and the sender answers with `blocktxn`. The rebuilt block is checked like any other.

## Short transaction IDs

A normal transaction ID is a 256-bit hash, 32 bytes. BIP 152 cuts that to 6. The sender hashes the block header together with the 8-byte number it picked, uses the result as the key for a fast keyed hash function called SipHash, runs each transaction ID through it, and keeps 6 bytes of the output.

Six bytes are too few to stop someone from deliberately building two transactions with the same short ID, if short IDs could be worked out in advance. Because the key comes from the block's header, the BIP says, "an attacker cannot predict what keys will be used".

Accidental collisions happen. By the BIP's arithmetic, with blocks of up to 10,000 transactions and mempools of up to 100,000, a block fails to rebuild at most once in 281,474 times, and the node then fetches it the usual way.

## Two modes

**High-bandwidth mode.** A node picks up to three peers and asks them to send a compact block as soon as they have one, unasked. Those peers may send it "possibly even before fully validating the block", once they have checked the header and its proof of work. The receiving node still validates the whole block.

**Low-bandwidth mode.** Every other peer announces a new block first, after validating it fully, and the node can then ask for it in compact form. That takes one more round trip. The BIP stops at three high-bandwidth peers because more "encourages wasting outbound bandwidth across the network".

## Compact blocks in Bitcoin Core

Bitcoin Core added compact blocks in version 0.13.0, released August 23, 2016. Its release notes say the feature "is automatically enabled between compatible peers", so there is nothing to switch on. A second version of the protocol, written for SegWit, makes short IDs from the wtxid (the hash that also covers witness data), and current Bitcoin Core speaks only that one.

In today's code and documentation:

- Only blocks within five of the chain tip are served in compact form. A peer asking for older blocks gets them in full, so a node doing its [first sync](/glossary/node-synchronization) receives full blocks.
- A node run with `-blocksonly` relays no unconfirmed transactions, so its mempool lacks what it would need to rebuild blocks. The documentation says the setting "makes block propagation slower".
- The [`getpeerinfo`](https://chainquery.com/rpc/getpeerinfo) call shows which peers are in high-bandwidth mode (`bip152_hb_to` and `bip152_hb_from`).

A block full of transactions a node has never seen takes longer to rebuild. The 0.13.0 notes warn miners that a block with many transactions "discouraged by your node will be relayed slower than one with only transactions already in your memory pool."

## Questions people ask

### How do compact blocks speed up block relay?

Most of a block is transactions the receiving node already has, so there is far less to send. In high-bandwidth mode a peer also pushes the compact block unasked. In tests reported in the BIP, nodes rebuilt a block with no further request "around 90% of the time".

### What is a short transaction ID?

It is a 6-byte stand-in for a transaction's 32-byte ID, used only inside compact block messages. It is made with a keyed hash whose key comes from the block header and a number the sender picks, so nobody can work it out before the block exists.

### What is the difference between high-bandwidth and low-bandwidth mode?

In high-bandwidth mode a peer sends compact blocks unasked, and a node may ask at most three peers to do this. In low-bandwidth mode the peer announces the block after validating it, and the node then requests the compact block.

### Are compact blocks the same as compact block filters?

No. Compact blocks (BIP 152) are how full nodes relay new blocks to each other. Compact block filters come from BIP 157 and [BIP 158](/glossary/bip-158): a full node builds a small filter of each block's contents, and a light wallet downloads the filters to decide which blocks it needs. Bitcoin Core has served such filters to peers since version 0.21.0.

[Run Your Own Node](/rabbit-hole/run-your-own-node) covers what a node does with the blocks it receives, and [The Mempool](/rabbit-hole/mempool) the transactions they are rebuilt from.

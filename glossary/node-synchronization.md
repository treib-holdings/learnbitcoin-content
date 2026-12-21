---
title: "Node Synchronization"
searchTitle: "Initial Block Download (IBD): How a Bitcoin Node Syncs"
searchDescription: "Initial block download is a new Bitcoin node fetching and checking every block. How headers-first sync works, how long it takes, and what assumevalid skips."
slug: node-synchronization
draft: false
updated: "2026-12-21"
shortDefinition: "How a Bitcoin node catches up with the chain: it downloads every block it lacks and checks it. On a new node this is called initial block download (IBD)."
keyTakeaways:
  - "A new node downloads the block headers first, then the blocks, and checks each block against the rules"
  - "The first sync takes from several hours to a few days, depending on the computer and its connection"
  - "assumevalid skips script and signature checks for old blocks; the other checks still run"
  - "A pruned node does the same work, then deletes old blocks to save disk"
  - "After the first sync a node only has to keep up with new blocks"
sources:
  - { label: "mempool.space - block explorer (chain tip at block 970,676 on October 9, 2026)", url: "https://mempool.space" }
  - { label: "Bitcoin Core 31 - intro.cpp (with pruning on, the setup screen estimates the prune target plus the chain state)", url: "https://github.com/bitcoin/bitcoin/blob/31.x/src/qt/intro.cpp" }
  - { label: "Bitcoin Core 31 - chainparams.cpp (mainnet chain state guideline 14 GB)", url: "https://github.com/bitcoin/bitcoin/blob/31.x/src/kernel/chainparams.cpp" }
  - { label: "Bitcoin Core 31 - guiconstants.h (default GUI prune target 2 GB, so about 16 GB in all)", url: "https://github.com/bitcoin/bitcoin/blob/31.x/src/qt/guiconstants.h" }
  - { label: "Bitcoin developer guide - P2P Network, Initial Block Download: before a full node can validate new transactions and blocks it must download and validate all blocks from block 1 to the tip of the best block chain, 'the Initial Block Download (IBD) or initial sync'; the method is also used when a node has been offline for a long time, and Bitcoin Core uses it whenever its last block's header time is more than 24 hours in the past; headers-first, used from Bitcoin Core 0.10.0, downloads the headers, partially validates them, then downloads the blocks in parallel", url: "https://developer.bitcoin.org/devguide/p2p_network.html" }
  - { label: "Bitcoin Core version 0.10.0 released (bitcoin.org, 16 February 2015), section Faster synchronization: 'Bitcoin Core now uses headers-first synchronization'; block headers are fetched and validated first, and because the whole chain is then known in advance 'the blocks can be downloaded in parallel from all available peers'", url: "https://bitcoin.org/en/release/v0.10.0" }
  - { label: "Bitcoin Core 31 - net_processing.cpp: MAX_BLOCKS_IN_TRANSIT_PER_PEER is 16, the 'Number of blocks that can be requested at any given time from a single peer'", url: "https://github.com/bitcoin/bitcoin/blob/31.x/src/net_processing.cpp" }
  - { label: "Bitcoin Core 31 - net_processing.h: MAX_HEADERS_RESULTS is 2000, the 'Number of headers sent in one getheaders result'", url: "https://github.com/bitcoin/bitcoin/blob/31.x/src/net_processing.h" }
  - { label: "Bitcoin developer reference - Block Chain, Block Headers: 'Block headers are serialized in the 80-byte format'", url: "https://developer.bitcoin.org/reference/block_chain.html" }
  - { label: "Satoshi Nakamoto - Bitcoin: A Peer-to-Peer Electronic Cash System (2008), section 8, Simplified Payment Verification: a user can verify payments without running a full network node by keeping only a copy of the block headers of the longest proof-of-work chain", url: "https://www.learnbitcoin.com/bitcoin.pdf" }
  - { label: "ChainQuery - getblockchaininfo, run against the Bitcoin Core node powering ChainQuery: 'blocks' is the height of the most-work fully-validated chain, 'size_on_disk' the estimated size of the block and undo files on disk, 'initialblockdownload' an estimate of whether the node is in Initial Block Download mode (read December 21, 2026, 17:03 UTC: blocks 981090, headers 981090, size_on_disk 902791419750, initialblockdownload false)", url: "https://chainquery.com/rpc/getblockchaininfo" }
  - { label: "Bitcoin Core 0.14.0 release notes (March 8, 2017), Introduction of assumed-valid blocks: 'A significant portion of the initial block download time is spent verifying scripts/signatures'; the new assumevalid option does not force the use of a particular chain; the software ships with a default value adjusted to match the chain shortly before release, which -assumevalid=0 disables", url: "https://bitcoincore.org/en/releases/0.14.0/" }
  - { label: "Bitcoin Core 31 - init.cpp, help text: -assumevalid ('If this block is in the chain assume that it and its ancestors are valid and potentially skip their script verification', 0 to verify all); -dbcache ('Maximum database cache size'); -prune ('Reduce storage requirements by enabling pruning (deleting) of old blocks'); -maxtipage ('Maximum tip age in seconds to consider node in initial block download')", url: "https://github.com/bitcoin/bitcoin/blob/31.x/src/init.cpp" }
  - { label: "Bitcoin Core 31 - validation.cpp: script verification is skipped when connecting blocks under the assumevalid block, while block merkle hashes are still computed and checked; the setting 'doesn't force the selection of any particular chain'", url: "https://github.com/bitcoin/bitcoin/blob/31.x/src/validation.cpp" }
  - { label: "Bitcoin Core 31 - kernel/chainstatemanager_opts.h: DEFAULT_MAX_TIP_AGE is 24h", url: "https://github.com/bitcoin/bitcoin/blob/31.x/src/kernel/chainstatemanager_opts.h" }
  - { label: "Bitcoin Core 31 - doc/reduce-memory.md: -dbcache is the UTXO database cache size; 'A lower -dbcache makes initial sync time much longer'", url: "https://github.com/bitcoin/bitcoin/blob/31.x/doc/reduce-memory.md" }
  - { label: "Bitcoin Core 31 - intro.ui, the setup screen's text: 'This initial synchronisation is very demanding, and may expose hardware problems with your computer that had previously gone unnoticed'; each time the program runs 'it will continue downloading where it left off'; with pruning 'the historical data must still be downloaded and processed, but will be deleted afterward'", url: "https://github.com/bitcoin/bitcoin/blob/31.x/src/qt/forms/intro.ui" }
  - { label: "Bitcoin Core 26.0 release notes (December 6, 2023): the new loadtxoutset RPC loads a UTXO snapshot into a second chainstate that syncs to the network's tip while the original chainstate completes the initial block download in the background; 'a usable bitcoind instance that is current with the network tip in a matter of minutes rather than hours'", url: "https://bitcoincore.org/en/releases/26.0/" }
  - { label: "Bitcoin Core 28.0 release notes (published October 2, 2024): AssumeUTXO mainnet parameters added for height 840,000, so the loadtxoutset RPC can be used on mainnet with the matching UTXO set", url: "https://bitcoincore.org/en/releases/28.0/" }
  - { label: "Bitcoin Core documentation - Assumeutxo Usage (doc/assumeutxo.md): 'There is currently no canonical source for snapshots, but any downloaded snapshot will be checked against a hash that's been hardcoded in source code'", url: "https://github.com/bitcoin/bitcoin/blob/master/doc/assumeutxo.md" }
  - { label: "bitcoin.org - Running A Full Node, Initial Block Download(IBD): the process where nodes synchronize themselves to the network by downloading blocks that are new to them; during it 'a node does not accept incoming transactions nor request mempool transactions'; a wallet does not see a new transaction until the client has caught up to the block containing it", url: "https://bitcoin.org/en/full-node" }
  - { label: "Start9 - Bitcoin Core on StartOS, instructions: 'A full Initial Block Download takes anywhere from several hours to a few days depending on your hardware, disk, and network'", url: "https://github.com/Start9Labs/bitcoin-core-startos/blob/31.x/instructions.md" }
  - { label: "Jameson Lopp - 2025 Bitcoin Node Performance Tests (December 30, 2025): 'Full validation sync of Bitcoin Core 30.0 to block 928,000 took my benchmark machine 12 hours 7 minutes', with assumevalid=0 and dbcache=24000, syncing from a node on his local network; the machine 'was high-end off-the-shelf hardware back in 2018', and a newer computer should be 'significantly faster'", url: "https://blog.lopp.net/2025-bitcoin-node-performance-tests/" }
  - { label: "LearnBitcoin - Run Your Own Node (rabbit hole): a node tests every block against the rules (how many new coins, no coin spent twice, a valid signature on every payment); the shortcut for old blocks skips running each payment's spending conditions, where signatures are checked, and every other check is still made; the disk and the processor matter as much as the connection", url: "https://www.learnbitcoin.com/rabbit-hole/run-your-own-node" }
relatedTerms:
  - bitcoin-knots
  - bitcoin-satellite
  - corrupted-chain-state
  - dedicated-ip-nodes
  - full-node
  - full-validation
  - headless-node
  - hidden-service-node
  - node
  - node-autoban
  - node-headcount
  - node-operator
  - node-uptime
  - pruning-mode
  - block-header
  - bitcoin-core
  - utxo-unspent-transaction-output
  - spv-simplified-payment-verification
liveWidget: ~
---

Node synchronization is how a Bitcoin node catches up with the network: it downloads the blocks it is missing and checks each one against Bitcoin's rules. On a new node that means the whole chain from the first block, and the process is called initial block download (IBD). It takes hours or days, and once it is done the node only has to keep up with new blocks.

## How a node syncs

[Bitcoin Core](/glossary/bitcoin-core) has used a method called headers-first since version 0.10.0 (February 2015). In 2026 the steps roughly are:

1. Connect to peers and download the full header chain (about 970,000 headers as of October 2026). A [block header](/glossary/block-header) is 80 bytes, and peers send up to 2,000 at a time.
2. Validate the header chain: proof-of-work, ancestry, difficulty adjustments.
3. Download all block bodies and validate every transaction in every block. The node asks many peers at once, up to 16 blocks from each.
4. Settle into "tip mode": only process new blocks as they arrive.

The 0.10.0 release notes give the reason: "as we already know about the whole chain in advance, the blocks can be downloaded in parallel from all available peers."

On December 21, 2026, the Bitcoin Core node powering ChainQuery was at block 981,090 and held about 903 GB of block files and undo data ([`getblockchaininfo`](https://chainquery.com/rpc/getblockchaininfo)).

## Why it is slow

The node checks every block as it goes: how many new coins it creates, that no coin is spent twice, that every payment has a valid signature. So the disk and the processor matter as much as the connection. Bitcoin Core's setup screen warns that the first sync "is very demanding, and may expose hardware problems with your computer that had previously gone unnoticed."

## The settings that change it

- **assumevalid.** Each release ships with the hash of a recent block, and the node may skip script verification, which is where signatures are checked, for the blocks before it. Everything else still gets checked. Bitcoin Core added it in version 0.14.0 (March 2017), whose notes say "a significant portion of the initial block download time is spent verifying scripts/signatures." `-assumevalid=0` verifies them all.
- **dbcache.** `-dbcache=<MB>` sets the memory for the node's cache of unspent coins, the [UTXO](/glossary/utxo-unspent-transaction-output) set. Bitcoin Core's notes warn that a lower value "makes initial sync time much longer".
- **Pruning** (`-prune=<MB>`) discards old block data after validation, at the cost of not being able to serve historical blocks. Bitcoin Core 31 puts disk use at about 16 GB with its default GUI prune target. A [pruned](/glossary/pruning-mode) node still downloads and processes the whole history first.
- **assumeUTXO.** Since version 26.0 (December 2023) a node can load a snapshot of the UTXO set with [`loadtxoutset`](https://chainquery.com/rpc/loadtxoutset) and be "current with the network tip in a matter of minutes rather than hours", while it checks the earlier blocks in the background. The snapshot must match a hash written into the software. The main network got its first, at block 840,000, in version 28.0 (October 2024).

## How long it takes

One maker of node packages says a full initial block download "takes anywhere from several hours to a few days depending on your hardware, disk, and network." In a December 2025 test, Jameson Lopp synced Bitcoin Core 30.0 to block 928,000 in 12 hours 7 minutes with every signature checked, on a computer that was high-end in 2018, fed by a second node on its local network. Lopp adds that a newer computer should be "significantly faster".

## After the first sync

The full download happens once. After that, the node just keeps up with the chain tip at ~10-minute intervals, which costs almost nothing. A node that has been switched off resumes where it stopped. If its newest block is more than 24 hours old when it starts, Bitcoin Core counts itself as in initial block download again. While that lasts it "does not accept incoming transactions nor request mempool transactions" (bitcoin.org's guide), and a wallet connected to it will not show a payment until the node reaches the block that holds it.

A [light wallet](/glossary/spv-simplified-payment-verification) skips all of this. It keeps only the block headers and relies on full nodes for the rest.

## Questions people ask

### What is initial block download?

Initial block download (IBD) is the first sync of a new node. Before it can check new transactions and blocks, the node has to download and validate every block from the first to the current tip of the chain. It also runs after a node has been offline for a long time.

### How long does a Bitcoin node take to sync?

From several hours to a few days, depending on the disk, processor, memory and connection. In one December 2025 test, a 2018 desktop synced Bitcoin Core 30.0 in about 12 hours with every signature checked.

### What is headers-first sync?

The node downloads the chain of block headers first and checks their proof of work, then fetches the full blocks. Because it already knows which blocks it needs, it can ask many peers at once. Bitcoin Core has synced this way since version 0.10.0.

### What is assumevalid?

A Bitcoin Core setting that names a block and lets the node skip script and signature checks for the blocks before it. The other checks still run, and the setting does not decide which chain the node follows. `-assumevalid=0` turns it off.

### What is assumeUTXO?

A way to use a new node before its full sync has finished. The node loads a snapshot of the UTXO set, checks it against a hash built into the software, syncs from there to the tip, and validates the older blocks in the background.

The [Run Your Own Node](/rabbit-hole/run-your-own-node) rabbit hole walks through a first sync step by step. [Node](/glossary/node) and [Full Node](/glossary/full-node) cover what a synced node does.

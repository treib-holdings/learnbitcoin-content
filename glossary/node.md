---
title: "Node"
searchTitle: "What Is a Bitcoin Node? What It Does and Who Runs One"
searchDescription: "A Bitcoin node is a computer that checks every block and transaction against the rules. What nodes do, the kinds there are, and why people run one."
slug: node
draft: false
updated: "2026-12-20"
shortDefinition: "A computer running Bitcoin software that checks blocks and transactions against Bitcoin's rules and passes valid ones on to other nodes."
keyTakeaways:
  - "A node checks every block and transaction it receives against the rules and relays the valid ones"
  - "Full and pruned nodes check everything; light clients check block headers and trust full nodes for the rest"
  - "Mining machines only hash; the block they work on is assembled by a node"
  - "Nobody knows exactly how many nodes there are: crawlers can only count the ones that accept connections"
sources:
  - { label: "Bitcoin whitepaper (Satoshi Nakamoto, 2008) - section 5: nodes accept a block only if all transactions in it are valid; section 7: a block header is about 80 bytes, 4.2 MB a year; section 8: simplified payment verification keeps only the headers and checks a transaction with its Merkle branch", url: "https://www.learnbitcoin.com/bitcoin.pdf" }
  - { label: "Bitcoin Core 31 - validation.cpp (a block whose coinbase pays more than the subsidy plus fees is invalid: bad-cb-amount)", url: "https://github.com/bitcoin/bitcoin/blob/31.x/src/validation.cpp" }
  - { label: "Bitcoin Core 32.1 - kernel/chainparams.cpp (mainnet disk guidelines: m_assumed_blockchain_size 897 and m_assumed_chain_state_size 14, in GB)", url: "https://github.com/bitcoin/bitcoin/blob/v32.1/src/kernel/chainparams.cpp" }
  - { label: "Bitcoin Core 32.1 - qt/intro.cpp (the setup screen adds the two figures and says at least 911 GB of data will be stored)", url: "https://github.com/bitcoin/bitcoin/blob/v32.1/src/qt/intro.cpp" }
  - { label: "Bitcoin Core 32.1 - init.cpp (the -prune option deletes old blocks; a target of 550 MiB or more prunes automatically; incompatible with -txindex)", url: "https://github.com/bitcoin/bitcoin/blob/v32.1/src/init.cpp" }
  - { label: "Bitcoin Core 32.1 - validation.h (MIN_DISK_SPACE_FOR_BLOCK_FILES is 550 MiB)", url: "https://github.com/bitcoin/bitcoin/blob/v32.1/src/validation.h" }
  - { label: "BIP 157 - Client Side Block Filtering (light clients download compact filters from full nodes; the older BIP 37 Bloom filter method has known flaws that weaken clients' security and privacy)", url: "https://github.com/bitcoin/bips/blob/master/bip-0157.mediawiki" }
  - { label: "BIP 22 - getblocktemplate (the whole block structure is sent to mining software, instead of a simple block header for hashing)", url: "https://github.com/bitcoin/bips/blob/master/bip-0022.mediawiki" }
  - { label: "Stratum V2 specification - Abstract (in the current version of the protocol only the pool operators can determine a new block's transaction set; V2 adds transaction selection by miners)", url: "https://github.com/stratum-mining/sv2-spec/blob/main/00-Abstract.md" }
  - { label: "BTC Nodes API - snapshots from a crawler rebuilt from the Bitnodes code and run by Rodrigo Martinez, who also holds the bitnodes.io domain; not affiliated with the original Bitnodes project (23 snapshots on November 16, 2026 UTC, between 17,827 and 19,925 reachable addresses)", url: "https://btcnodes.io/api/v1/snapshots/" }
  - { label: "BTC Nodes API - snapshot of November 16, 2026, 22:24 UTC (19,439 entries, each one address and port: 8,637 Tor, 4,715 I2P, 5,481 IPv4 and 606 IPv6; each checked against block 970,000 to be on Bitcoin's main chain; newest block 976,189)", url: "https://btcnodes.io/api/v1/snapshots/1794867852/" }
  - { label: "Luke Dashjr - Bitcoin node count history chart and its data file (listening plus estimated non-listening nodes: 100,236 at 00:00 UTC on November 16, 2026; the series it labels RDTS and BLAKE2b stood at 3,712 and 5,256 nodes)", url: "https://luke.dashjr.org/programs/bitcoin/files/charts/historical.html" }
  - { label: "Luke Dashjr - Bitcoin node software chart (its per-version list puts about 7,900 nodes on Knots builds that enforce BIP-110, about 5,000 of them on 29.4.1 or 29.4.2, on October 10, 2026)", url: "https://luke.dashjr.org/programs/bitcoin/files/charts/software.html" }
  - { label: "Bitcoin Knots - official site (names Luke Dashjr as lead maintainer)", url: "https://bitcoinknots.org/" }
  - { label: "Bitcoin Knots v29.4.1 release notes (September 2, 2026) - dates the split to August 8; backward-incompatible change to a BLAKE2b proof of work", url: "https://github.com/bitcoinknots/bitcoin/releases/tag/v29.4.1.knots20260508" }
  - { label: "Run Your Own Node rabbit hole (a node pays nothing; pruning needs about 16 GB; a crawler counts each address a node listens on, so a node on several networks is counted once for each)", url: "https://www.learnbitcoin.com/rabbit-hole/run-your-own-node" }
relatedTerms:
  - bitcoin-client
  - bitcoin-core
  - bitcoin-knots
  - bitcoin-satellite
  - dedicated-ip-nodes
  - eclipse-attack
  - full-node
  - full-validation
  - headless-node
  - hidden-service-node
  - i2p-invisible-internet-project
  - node-autoban
  - node-headcount
  - node-operator
  - node-synchronization
  - node-uptime
  - pruning-mode
  - spv-simplified-payment-verification
  - bip-158
  - bip-22-getblocktemplate
  - mining-pool
sameAs:
  - "https://en.wikipedia.org/wiki/Node_(networking)"
  - "https://www.wikidata.org/wiki/Q173106"
liveWidget: ~
---

A Bitcoin node is a computer running Bitcoin software that takes part in Bitcoin's peer-to-peer network. It receives [transactions](/glossary/transaction) and [blocks](/glossary/block) from other nodes, checks each one against Bitcoin's rules, and passes the valid ones on.

## What a node does

A node keeps its own record of which coins exist and who can spend them, built by checking every block itself. When a new transaction arrives, the node checks that the coins it spends exist, have not already been spent, and are unlocked by valid signatures. A new block gets the same check for every transaction in it, plus the block's own rules, such as how much new bitcoin the miner may pay itself.

This is how Bitcoin enforces its rules. Miners propose blocks, and nodes accept or reject them. A block that breaks a rule (too much subsidy, an invalid signature, a malformed transaction) is ignored by every node that checks it, however much work went into it. Proof of work only decides between blocks that are valid. Which blocks count as valid is up to each node.

## The kinds of node

- **[Full node](/glossary/full-node).** Downloads and checks every block from the [genesis block](/glossary/genesis-block) onward and enforces every rule itself. By default Bitcoin Core also keeps every block, which lets it hand old blocks to new nodes that are catching up.
- **Pruned node.** Checks every block exactly as a full node does, then deletes old ones to save disk. In Bitcoin Core this is the `-prune` setting, which can keep as little as 550 MiB of block files. A pruned node enforces the same rules, but it cannot hand deleted blocks to other nodes, and a wallet that falls behind the pruned point may need a reindex. It can also prune by hand with [`pruneblockchain`](https://chainquery.com/rpc/pruneblockchain).
- **Light client.** A wallet that does not check the blocks itself. Section 8 of the Bitcoin whitepaper describes the idea, simplified payment verification (SPV): keep only the block headers and ask full nodes for proof that a transaction is in a block. Each block header is 80 bytes, about 4.2 MB a year, so the headers for the roughly 976,000 blocks mined by mid-November 2026 come to about 78 MB. Bitcoin Core 32.1's setup screen, by contrast, says a full node will store at least 911 GB. The catch is that a light client trusts full nodes to have checked the rules. How it asks matters too: BIP 157 replaces the older Bloom filter method, which weakened clients' security and privacy, with compact block filters checked on the client's side.

Some wallets are thinner still and ask a server run by someone else about their addresses, and that server can see which addresses are yours. The [Run Your Own Node](/rabbit-hole/run-your-own-node) rabbit hole explains what that gives away.

## Mining node versus node

In the whitepaper every node also mined. Today the two jobs are usually split. A mining machine only hashes. The block it works on is put together by a node, often through the [`getblocktemplate`](https://chainquery.com/rpc/getblocktemplate) command defined in BIP 22. When a miner joins a pool, the pool's node normally picks the transactions: the Stratum V2 specification notes that in the original Stratum protocol only pool operators can choose a block's transactions, and V2 adds a way for miners to choose their own.

Running a node is not mining, and it earns nothing. Bitcoin pays the miner who makes a block, not the nodes that check it.

## How many nodes are there?

Nobody can count them all. A crawler finds nodes by connecting to them, so it sees only the ones that accept incoming connections. Nodes behind home routers that refuse them stay invisible. Crawlers also count addresses, so a node that listens on both the ordinary internet and Tor can be counted twice.

BTC Nodes, an independent rebuild of the Bitnodes crawler, counted about 19,000 reachable addresses on November 16, 2026, more than two thirds of them on Tor or I2P. It counts only the ones it has checked to be on Bitcoin's main chain. Many more don't accept incoming connections, so a crawler can't reach them to count them. Luke Dashjr's counter adds an estimate for those and put the total at about 100,000 on November 16, 2026. Dashjr maintains Bitcoin Knots, and his total includes several thousand Knots nodes on versions that have left the main chain. That distributed enforcement is the real backbone of Bitcoin's security model.

## Questions people ask

### What is a Bitcoin node?

A Bitcoin node is a computer running Bitcoin software, such as Bitcoin Core, that connects to other nodes, checks every transaction and block against Bitcoin's rules, and relays the valid ones. Any block that breaks the rules is rejected by every node that checks it, whoever mined it.

### How do I run a Bitcoin node?

Install a full node program, most often Bitcoin Core, on a computer that can stay on, and let it download and check the whole chain, which can take hours or days. A full copy needs a large drive; with pruning on, about 16 GB is enough. Then point your wallet at your own node so it stops asking someone else's server. The [Run Your Own Node](/rabbit-hole/run-your-own-node) rabbit hole walks through each step.

### How many Bitcoin nodes are there?

No one knows exactly. Crawlers count only nodes that accept incoming connections, and the many that don't can only be estimated, so published figures differ widely and depend on what each counter includes. Check whether a figure counts reachable nodes only, adds an estimate for the rest, or includes nodes off Bitcoin's main chain.

### Does running a Bitcoin node earn money?

No. Bitcoin pays miners for making blocks and nothing for checking them. A node's value goes to its owner, whose payments it checks and whose addresses it keeps private.

See [Full Node](/glossary/full-node) for what running one looks like in practice, the [Run Your Own Node](/rabbit-hole/run-your-own-node) rabbit hole for the full walkthrough, and [Where to Go Next](/journey/sovereignty) for why you might want to.

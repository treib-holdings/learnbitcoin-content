---
title: "Blockchain"
searchTitle: "What Is a Blockchain? Bitcoin's Chain of Blocks, Explained"
searchDescription: "A blockchain is a record built in blocks, each carrying a fingerprint of the one before. How Bitcoin's works, who keeps it, and why it is hard to change."
slug: blockchain
draft: false
updated: "2026-12-20"
shortDefinition: "A record built in blocks, each carrying the hash of the block before it. Bitcoin's holds every bitcoin transaction since January 3, 2009."
keyTakeaways:
  - "Each block's header carries the hash of the block before it, back to January 3, 2009"
  - "Rewriting an old block means redoing its proof-of-work and that of every block after it"
  - "Every full node checks the whole chain for itself; nobody keeps a master copy"
  - "The record is public: anyone can read every transaction in it"
sources:
  - { label: "Satoshi Nakamoto - Bitcoin whitepaper (2008), abstract and sections 3, 4, 5 and 10: the network timestamps transactions by hashing them into an ongoing chain of hash-based proof-of-work; the timestamp server it starts from is credited to papers of 1991 to 1999 (references 2 to 5); changing a block means redoing its proof-of-work and that of all blocks after it; nodes accept a block only if all transactions in it are valid and not already spent; if two nodes broadcast different versions of the next block at once, the tie is broken when the next proof-of-work is found; the word 'blockchain' does not appear, 'chain of blocks' does once", url: "https://www.learnbitcoin.com/bitcoin.pdf" }
  - { label: "Bitcoin Core source - src/primitives/block.h: the block header's six fields (version, previous block hash, Merkle root, time, bits, nonce), 80 bytes in all, and the comment that a solved block 'is added to the block chain'", url: "https://github.com/bitcoin/bitcoin/blob/master/src/primitives/block.h" }
  - { label: "Bitcoin Core source - src/kernel/chainparams.cpp: the genesis block's timestamp, 1231006505 (January 3, 2009, 18:15:05 UTC); a target spacing of ten minutes and a retarget period of two weeks, which is 2,016 blocks", url: "https://github.com/bitcoin/bitcoin/blob/master/src/kernel/chainparams.cpp" }
  - { label: "Bitcoin Core source - src/pow.cpp: a block fails the proof-of-work check if its hash is above the target, and the target changes only once per difficulty adjustment interval", url: "https://github.com/bitcoin/bitcoin/blob/master/src/pow.cpp" }
  - { label: "ChainQuery - getblockchaininfo, run on the Bitcoin Core node powering ChainQuery (read December 20, 2026: blocks 980,984; size_on_disk 902,592,300,896 bytes, which the call's help text defines as the estimated size of the block and undo files on disk; 'blocks' is the height of the most-work fully-validated chain)", url: "https://chainquery.com/rpc/getblockchaininfo" }
  - { label: "mempool.space - block sizes and weights (about 82.5 GB of blocks mined from October 2025 to October 2026)", url: "https://mempool.space/graphs/mining/block-sizes-weights" }
  - { label: "Bitcoin Core 0.11.0 release notes - block file pruning (a fully validating node that does not keep a copy of the raw blocks)", url: "https://github.com/bitcoin/bitcoin/blob/master/doc/release-notes/release-notes-0.11.0.md" }
  - { label: "LearnBitcoin - The Inflation Bug Postmortem (rabbit hole): block 74,638 created 184 billion BTC through a bug; it and the 52 blocks built on it, 53 in all, were rolled back on August 16, 2010", url: "https://www.learnbitcoin.com/rabbit-hole/inflation-bug-postmortem" }
  - { label: "LearnBitcoin - The 2013 Chain Fork (rabbit hole): 25 blocks were abandoned on March 12, 2013; the abandoned chain had about 60 percent of the mining power, and the people running it concluded that the other chain was the only one every user could follow", url: "https://www.learnbitcoin.com/rabbit-hole/2013-chain-fork" }
relatedTerms:
  - bip-152-compact-blocks
  - block
  - block-explorer
  - block-header
  - block-height
  - block-propagation
  - block-size
  - block-time
  - fork-detection
  - genesis-block
  - reorg-reorganization
  - stale-block
  - proof-work-pow
  - hash
  - full-node
  - pruning-mode
  - longest-chain-rule
  - transaction
  - double-spend
sameAs:
  - "https://en.wikipedia.org/wiki/Blockchain"
  - "https://www.wikidata.org/wiki/Q20514253"
liveWidget: ~
---

A blockchain is a record book built in batches called blocks, in which every block carries a fingerprint of the block before it. Change anything in an old block and its fingerprint no longer matches, which breaks the link to every block after it, so the tampering shows to anyone holding a copy. Bitcoin's blockchain is the record of every bitcoin transaction since January 3, 2009. Anyone can download it and check it, and no company or government keeps a master version.

## Where the word comes from

The Bitcoin [whitepaper](/bitcoin.pdf) never uses the word "blockchain". Its summary says the network timestamps transactions "by hashing them into an ongoing chain of hash-based proof-of-work, forming a record that cannot be changed without redoing the proof-of-work." Later it speaks of a "chain of blocks", and a comment in Bitcoin Core's source code spells it as two words: a solved block "is added to the block chain."

Chaining records by their fingerprints was not new. The whitepaper credits timestamping papers of the 1990s for it. What Bitcoin added was [proof-of-work](/glossary/proof-work-pow), which lets a network of strangers keep such a chain with no trusted party running it.

## How the chain is built

Every [block](/glossary/block) starts with an 80-byte [header](/glossary/block-header) of six fields: a version number, the [hash](/glossary/hash) of the previous block's header, a [Merkle root](/glossary/merkle-root) that fingerprints every transaction in the block, a timestamp, a difficulty target and a nonce.

The second field makes the chain. Block 800,000 names block 799,999 by its hash, 799,999 names 799,998, and so on back to the [genesis block](/glossary/genesis-block). Change one byte of an old block and its hash changes, so the next block no longer points to it.

A hash by itself is cheap to recompute. The cost comes from proof-of-work: a block counts only if the hash of its header is at or below a target, and finding one takes an enormous number of guesses. The target is reset every 2,016 blocks to keep blocks about ten minutes apart. Anyone rewriting an old block would have to redo its proof-of-work and that of every block since, then overtake the miners still extending the real chain.

## Who keeps it

Nobody holds an official copy. A [full node](/glossary/full-node) downloads every block and checks each one against the rules for itself. Miners add blocks, but nodes accept a block, in the whitepaper's words, "only if all transactions in it are valid and not already spent." A block that breaks a rule is refused however much work went into it. Where two valid chains compete, nodes follow the one with the most work behind it.

A node does not have to keep everything it has checked. Since version 0.11.0, Bitcoin Core can [prune](/glossary/pruning-mode): it deletes old block files once it has validated them, and still enforces every rule.

## What to keep in mind

- **It is public.** Anyone can read every transaction. The record shows addresses and amounts but no names, and [Privacy on Bitcoin](/rabbit-hole/bitcoin-privacy) covers how far that protects you.
- **The newest blocks are the least settled.** Two miners sometimes find a block at nearly the same moment, and one of the two is dropped when the next block arrives. That is why a payment counts as safer with each confirmation.

## Questions people ask

### Is blockchain the same as Bitcoin?

No. Bitcoin is the whole system: the coins, and the network of nodes and miners that enforce the rules. The blockchain is the record that system keeps, a list of every transaction in the order the network accepted them. The word is also used for other databases that link their records the same way; without proof-of-work and independent nodes behind one, whoever runs it can rewrite it.

### How does a blockchain work?

On Bitcoin, new transactions are broadcast to the network. Miners gather them into a block and compete to find a proof-of-work for it. When one succeeds, the other nodes check the block and, if it is valid, add it to their copy. The next block is then built on that block's hash, which is what links the two.

### Can the Bitcoin blockchain be changed or hacked?

Replacing a confirmed block takes a competing chain with more proof-of-work, which means out-mining the rest of the network from that block onward. The deepest replacement on record is 53 blocks, on August 16, 2010, when the network abandoned a chain holding a block that had created 184 billion bitcoin through a bug. The next deepest, 25 blocks, ended the chain fork of March 2013. Stolen coins are a different matter: a thief who has someone's private key signs a valid transaction, and the chain records it like any other.

### Who controls the Bitcoin blockchain?

No company or administrator does. Miners propose blocks, and every full node decides for itself whether a block follows the rules. In March 2013 the chain with about 60 percent of the mining power was the one abandoned, after the people running it concluded that the other chain was the only one every user could follow. [The 2013 Chain Fork](/rabbit-hole/2013-chain-fork) tells that story.

### How big is the Bitcoin blockchain?

On December 20, 2026, the Bitcoin Core node powering ChainQuery reported block 980,984 as the newest and about 903 GB of block files on disk, a figure that includes the undo data a node stores beside the blocks. The chain grows by roughly 80 GB a year. Run [getblockchaininfo](https://chainquery.com/rpc/getblockchaininfo) to see the numbers now.

For why the chain is so expensive to rewrite, read the [Mining](/rabbit-hole/mining) rabbit hole. [Block](/glossary/block) covers what is inside each link.

---
title: "Bloom Filter"
searchTitle: "What Is a Bloom Filter? How It Works and How Bitcoin Used It"
searchDescription: "A Bloom filter answers 'is this item in the set?' using very little memory. How it works, why Bitcoin wallets used one, and what replaced it."
slug: bloom-filter
draft: false
updated: "2026-12-21"
shortDefinition: "A small data structure that tests whether an item is in a set. It can give a false yes but never a false no. Bitcoin light wallets once relied on it."
keyTakeaways:
  - "Answers 'is this item in the set?' from a short row of bits, without keeping the full list"
  - "A no is always right; a yes can be wrong, at a rate the builder of the filter chooses"
  - "BIP 37 (2012) let a light wallet hand a full node a filter of its addresses, which could give much of the list away"
  - "Bitcoin Core has left that service off by default since version 0.19.0.1 (November 2019)"
  - "BIP 157 and 158 replaced it: the node builds a filter per block and the wallet checks it privately"
sources:
  - { label: "Burton H. Bloom - Space/Time Trade-offs in Hash Coding with Allowable Errors, Communications of the ACM, volume 13, number 7 (July 1970), DOI 10.1145/362686.362692: the paper that introduced the filter; the hash area is a row of bits all first set to 0, each stored item sets several of them to 1, and a tested item is accepted if all of its bits are 1 and rejected if any is zero; allowing a few items to be falsely identified as members permits a much smaller hash area; the hyphenation example (copy hosted by Princeton University's computer science department)", url: "https://www.cs.princeton.edu/courses/archive/spr05/cos598E/bib/p422-bloom.pdf" }
  - { label: "BIP 37 - Connection Bloom filtering, by Mike Hearn and Matt Corallo: a Bloom filter can have false positives but not false negatives; the client picks the false-positive rate, trading bandwidth against privacy; before it, SPV clients downloaded whole blocks 'only to throw away the vast majority of the transactions'; Bloom filters are append-only, so an element cannot be removed without rebuilding the filter (assigned October 2012)", url: "https://github.com/bitcoin/bips/blob/master/bip-0037.mediawiki" }
  - { label: "Bitcoin developer guide - Operating Modes, sections Bloom Filters and Application Of Bloom Filters: a filter starts as an array of bits all set to 0, adding an element sets the bits its hash functions point to, and removal means re-creating the filter from scratch; an SPV client sends its filter with the filterload message and full nodes then send merkle blocks", url: "https://developer.bitcoin.org/devguide/operating_modes.html" }
  - { label: "Gervais, Karame, Gruber and Capkun - On the Privacy Provisions of Bloom Filters in Lightweight Bitcoin Clients: a wallet with fewer than 20 addresses can reveal almost all of them, and more filters from the same wallet leak more (2014)", url: "https://eprint.iacr.org/2014/763" }
  - { label: "BIP 111 - NODE_BLOOM service bit: lets nodes signal Bloom filter support so operators can switch it off, citing the privacy problem ('has been shown to provide little to no privacy') and denial-of-service risk (assigned August 2015)", url: "https://github.com/bitcoin/bips/blob/master/bip-0111.mediawiki" }
  - { label: "Bitcoin Core 0.13.0 release notes - NODE_BLOOM can be disabled through -peerbloomfilters=0 (2016)", url: "https://bitcoincore.org/en/releases/0.13.0/" }
  - { label: "Bitcoin Core 0.19.0.1 release notes - the default for -peerbloomfilters is changed to false to remove denial-of-service vectors; operators can set it back to true (November 2019)", url: "https://bitcoincore.org/en/releases/0.19.0.1/" }
  - { label: "Bitcoin Core - 0.19.0 release announcement: the download is version 0.19.0.1 (November 24, 2019)", url: "https://bitcoincore.org/en/2019/11/24/release-0.19.0/" }
  - { label: "Bitcoin Core source - net_processing.h: DEFAULT_PEERBLOOMFILTERS is false (October 2026)", url: "https://github.com/bitcoin/bitcoin/blob/master/src/net_processing.h" }
  - { label: "Bitcoin Core source - init.cpp: the -peerbloomfilters option still turns Bloom filter support on (October 2026)", url: "https://github.com/bitcoin/bitcoin/blob/master/src/init.cpp" }
  - { label: "Bitcoin Core source - net_processing.cpp: rolling Bloom filters track which transactions and addresses a peer already knows, to avoid announcing them again (October 2026)", url: "https://github.com/bitcoin/bitcoin/blob/master/src/net_processing.cpp" }
  - { label: "BIP 157 - Client Side Block Filtering: full nodes build the filters and clients match them locally; blocks can come from any peer, picked at random, so no one peer learns everything", url: "https://github.com/bitcoin/bips/blob/master/bip-0157.mediawiki" }
  - { label: "BIP 158 - Compact Block Filters: Golomb-coded sets, chosen over Bloom filters because they are smaller", url: "https://github.com/bitcoin/bips/blob/master/bip-0158.mediawiki" }
  - { label: "Neutrino README - compact-block-filter light client designed for mobile Lightning clients", url: "https://github.com/lightninglabs/neutrino" }
  - { label: "Blixt Wallet README - mobile Lightning wallet with embedded lnd and Neutrino", url: "https://github.com/smolcars/blixt-wallet" }
  - { label: "PostgreSQL documentation - bloom: an index access method based on Bloom filters", url: "https://www.postgresql.org/docs/current/bloom.html" }
  - { label: "RocksDB wiki - RocksDB Bloom Filter: each data file can carry a Bloom filter to skip files that lack a key", url: "https://github.com/facebook/rocksdb/wiki/RocksDB-Bloom-Filter" }
relatedTerms:
  - bip-37
  - bip-158
  - merkle-block
  - merkle-tree-merkle-root
  - merkle-proof
  - merkle-root
  - spv-simplified-payment-verification
  - neutrino
  - full-node
sameAs:
  - "https://en.wikipedia.org/wiki/Bloom_filter"
  - "https://www.wikidata.org/wiki/Q885373"
liveWidget: ~
---

A Bloom filter is a compact way for a program to answer one question about a set of items: is this one in it? It keeps a short row of bits where the full list would be, and it answers either "definitely not" or "probably yes", so the only mistake it can make is a false yes. Burton Bloom described the idea in 1970, and a 2012 proposal, BIP 37, brought it to Bitcoin so that phone wallets could ask a [full node](/glossary/full-node) for only the transactions that might be theirs.

## How a Bloom filter works

The filter starts as a row of bits, all set to 0. To add an item, the program runs it through several hash functions. Each one turns the item into a position in the row, and the bits at those positions are set to 1. To test an item later, the program looks at the same positions. If any of those bits is still 0, the item was never added. If all of them are 1, it probably was, though other items may have set those bits between them.

So a Bloom filter has no false negatives: it never says no about an item that is in the set. It does have false positives, and whoever builds the filter decides how often, by choosing how many bits and hash functions to use. Items cannot be taken out again without rebuilding the whole filter.

Bloom's own example was a program that hyphenates English words. Suppose simple rules handle 90 percent of words and the other 10 percent need a dictionary too big for memory, kept on a slow disk. A small filter of the hard words, held in memory, tells the program which words need the disk, and an occasional false yes costs one wasted lookup. Databases such as RocksDB and PostgreSQL use the idea the same way today, to skip data that cannot hold what a query is looking for.

## How Bitcoin used it: BIP 37

In Bitcoin, Bloom filters were introduced by [BIP-37](https://github.com/bitcoin/bips/blob/master/bip-0037.mediawiki) (2012), written by Mike Hearn and Matt Corallo, as a way for [SPV](/glossary/spv-simplified-payment-verification) clients to request only transactions that might match their addresses. Until then, the BIP says, such a wallet downloaded whole blocks "only to throw away the vast majority of the transactions".

The workflow:

1. The wallet builds a Bloom filter that encodes its addresses, made deliberately fuzzy with false positives.
2. It sends the filter to a full node.
3. The node sends back only the transactions that match the filter, some unrelated false-positive matches among them. Confirmed ones come with a [Merkle block](/glossary/merkle-block) tying them to their block's header.
4. The wallet checks each result itself to see which are real matches.

The wallet picks the false-positive rate. A loose filter pulls in more unrelated transactions, which costs bandwidth but gives the wallet more cover, and a tight filter does the reverse.

## Why it leaked

The privacy flaw is in step 2. The node holding the filter can test addresses against it and work out, with good odds, which ones the wallet cares about. The false positives were supposed to provide cover, but a 2014 study by Gervais, Karame, Gruber and Capkun found that a wallet with fewer than 20 addresses risked revealing almost all of them, and that the leak grew when a node saw more than one filter from the same wallet.

Serving these filters also turned out to be a denial-of-service risk for the node doing the work. BIP-111 (2015) gave nodes a way to say whether they offer Bloom filtering at all, so operators could switch it off. In Bitcoin Core the switch is the `-peerbloomfilters` setting. It stayed on by default, so operators had to opt out, until version 0.19.0.1 (November 2019) changed the default to off. As of October 2026 it is still off by default, and an operator can turn it back on.

## What replaced it: compact block filters

The successor is [BIP-158](/glossary/bip-158) compact block filters, where the *full node* generates the filter and the *client* downloads and queries it locally, so the wallet never hands its addresses to anyone. It still has to fetch each block that matches, and BIP-157 suggests getting those from peers picked at random so no single node sees the whole picture. The filter itself is a close cousin of a Bloom filter (a Golomb-coded set, chosen because it's smaller). Some mobile wallets work this way instead of using BIP-37, such as Blixt, which runs lnd with the [Neutrino](/glossary/neutrino) light client.

Bitcoin Core still uses Bloom filters internally, to keep track of which transactions and addresses each peer already knows about so it doesn't announce them again.

## Questions people ask

### What is a false positive in a Bloom filter?

A false positive is the filter answering "probably yes" for an item that was never added. It happens when other items have, between them, already set every bit the tested item points to. A bigger filter does it less often. A Bloom filter never errs the other way.

### Why were Bloom filters a privacy problem for Bitcoin wallets?

Under BIP 37 a wallet gave its filter to a stranger's node, and the filter said too much. A 2014 study found that a wallet with fewer than 20 addresses risked revealing almost all of them. BIP 111, written the next year, says the scheme "has been shown to provide little to no privacy".

### What replaced Bloom filters in Bitcoin?

Compact block filters, defined in BIP 157 and BIP 158. A full node builds one small filter for each block, and the wallet downloads the filters, checks them on its own device, and fetches only the blocks that match. The wallet never sends anyone a filter of its addresses.

[Privacy on Bitcoin](/rabbit-hole/bitcoin-privacy) covers what a light wallet tells the server it asks, and [Run Your Own Node](/rabbit-hole/run-your-own-node) shows how to point a wallet at your own node.

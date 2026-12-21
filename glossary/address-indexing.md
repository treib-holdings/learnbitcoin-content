---
title: "Address Indexing"
searchTitle: "Address Index: How Any Bitcoin Address Is Looked Up"
searchDescription: "An address index lists every transaction that touched each Bitcoin address. Why Bitcoin Core has none, which programs build one, and what it costs in disk."
slug: address-indexing
draft: false
updated: "2026-12-21"
shortDefinition: "A database listing, for each Bitcoin address, every transaction that paid it or spent from it. Explorers and Electrum servers build one; Bitcoin Core has none."
keyTakeaways:
  - "The chain is stored block by block, so finding one address's history means reading all of it or keeping an index"
  - "Bitcoin Core has no address index: its wallet follows only its own addresses, and scantxoutset can total the unspent coins at any address"
  - "Electrum servers such as electrs and Fulcrum, and the software behind block explorers, build the index beside a full node"
  - "Asking someone else's index about an address tells its operator which addresses interest you"
  - "Size depends on the design: electrs documents 56 GB (July 2026), the index behind Blockstream's explorer 610 GB (June 2020)"
sources:
  - { label: "Bitcoin Core 32.1 - doc/files.md, the data directory layout: the optional indexes are indexes/txindex/ ('used if -txindex=1'), indexes/txospenderindex/, indexes/blockfilter/basic/ and indexes/coinstatsindex/; none is kept by address", url: "https://github.com/bitcoin/bitcoin/blob/v32.1/doc/files.md" }
  - { label: "Bitcoin Core 32.1 - src/init.cpp, help text: -txindex ('Maintain a full transaction index, used by the getrawtransaction rpc call'), -txospenderindex ('Maintain a transaction output spender index, used by the gettxspendingprevout rpc call'), -blockfilterindex ('Maintain an index of compact filters by block'), -coinstatsindex ('Maintain coinstats index used by the gettxoutsetinfo RPC')", url: "https://github.com/bitcoin/bitcoin/blob/v32.1/src/init.cpp" }
  - { label: "Bitcoin Core 32.1 - src/rpc/blockchain.cpp, help text: scantxoutset 'Scans the unspent transaction output set for entries that match certain output descriptors', among them addr(<address>), and returns total_amount, 'The total amount of all found unspent outputs'; scanblocks returns 'relevant blockhashes for given descriptors (requires blockfilterindex)'; gettxoutsetinfo 'Returns statistics about the unspent transaction output set'", url: "https://github.com/bitcoin/bitcoin/blob/v32.1/src/rpc/blockchain.cpp" }
  - { label: "ChainQuery - scantxoutset, Bitcoin Core RPC: in Bitcoin Core since 0.17.0; marked 'Expensive RPC. CPU- or scan-heavy'; the page documents the call and does not run it for the public", url: "https://chainquery.com/rpc/scantxoutset" }
  - { label: "Bitcoin Core 0.17.0 release notes, Low-level RPC changes: the new RPC scantxoutset scans the UTXO set for entries that match output descriptors; 'This call is similar to listunspent but does not use a wallet'", url: "https://bitcoincore.org/en/releases/0.17.0/" }
  - { label: "Bitcoin Core 32.1 - src/wallet/rpc/coins.cpp: getreceivedbyaddress 'Returns the total amount received by the given address', and for an address the wallet does not hold the error is 'Address not found in wallet'", url: "https://github.com/bitcoin/bitcoin/blob/v32.1/src/wallet/rpc/coins.cpp" }
  - { label: "Bitcoin Core 32.1 - src/wallet/rpc/backup.cpp, help text for importdescriptors: importing 'will trigger a rescan of the blockchain'; 'This call can take over an hour to complete if using an early timestamp'; 'The rescan is significantly faster if block filters are available (using startup option \"-blockfilterindex=1\")'", url: "https://github.com/bitcoin/bitcoin/blob/v32.1/src/wallet/rpc/backup.cpp" }
  - { label: "bitcoin/bitcoin pull request 2802 - Add an address-based transaction index, by Pieter Wuille (opened June 27, 2013; closed unmerged October 21, 2013): 'I hate making it easy to build infrastructure that relies on a fully-indexed blockchain (which shouldn't be necessary), as it may remove the incentive to build more scalable solutions'; the index with -txindex was then about 2.7 GiB; closed with 'I want to have watch-only wallet support before this, as it is a much more scalable solution for many problems that you would use an address-based index for'", url: "https://github.com/bitcoin/bitcoin/pull/2802" }
  - { label: "bitcoin/bitcoin pull request 3652 - Adds transaction index by address (opened February 11, 2014; closed unmerged September 15, 2015): 'This branch updates the original transaction index by address patch by sipa in #2802 to work with the current master'", url: "https://github.com/bitcoin/bitcoin/pull/3652" }
  - { label: "bitcoin/bitcoin pull request 6835 - Add address-based index (opened October 15, 2015; closed unmerged May 25, 2016): 'Update of #3652 (which is an update of #2802), to latest master'", url: "https://github.com/bitcoin/bitcoin/pull/6835" }
  - { label: "bitcoin/bitcoin pull request 14053 - Add address-based index (attempt 4?), by Marcin Jachymiak (opened August 24, 2018; closed by its author January 4, 2021): John Newbery, November 25, 2019, 'The main argument against adding an address index to Bitcoin Core is that people/services will come to rely on them, and they're not scalable long term'; the author, July 15, 2020, 'The total size of the address index right now is 223GB'; in December 2020 Pieter Wuille ('concept -0'), James O'Beirne ('leaning slightly against') and Jonas Schnelli ('slightly towards NACK') weighed in; closing note, 'all of the practical use-cases are covered by existing features and some lightweight alternatives'", url: "https://github.com/bitcoin/bitcoin/pull/14053" }
  - { label: "Electrum Protocol documentation (version 1.7.x): 'The Electrum Protocol is a client-server JSON-RPC protocol. The primary use case is a light self-custodial Bitcoin wallet keeping track of its onchain history'", url: "https://electrum-protocol.readthedocs.io/en/latest/index.html" }
  - { label: "Electrum Protocol documentation - Protocol Basics, Script Hashes: 'A script hash is the hash of the binary bytes of the locking script (scriptPubKey)'; its example turns the address in the genesis block into its P2PKH script and then into a script hash", url: "https://electrum-protocol.readthedocs.io/en/latest/protocol-basics.html" }
  - { label: "electrs - README (Roman Zeyde's Electrum Server in Rust): 'The server indexes the entire Bitcoin blockchain, and the resulting index enables fast queries for any given user wallet'; running it at home means 'there is no need for the wallet to communicate with external Electrum servers'; 'optimized for personal/small-scale (family/friends) usage'; index storage overhead about 10%, 'relying on a local full node for transaction retrieval'; txindex not required", url: "https://github.com/romanz/electrs/blob/master/README.md" }
  - { label: "electrs - doc/usage.md: 'First index sync should take ~2 hours for ~800GB .bitcoin/blocks/ @ July 2026'; the listing shows 802G of block files and a 56G index database; 'the final DB size should be ~7% of the blocks/*.dat files'", url: "https://github.com/romanz/electrs/blob/master/doc/usage.md" }
  - { label: "electrs - doc/config.md: 'Pruning must be disabled for electrs to work (-prune=0)'; 'txindex is allowed but unnecessary'", url: "https://github.com/romanz/electrs/blob/master/doc/config.md" }
  - { label: "Fulcrum - README (Calin Culianu's server, compatible with the Electrum protocol): for Bitcoin it needs Bitcoin Core v0.17.0 or later; 'The node must have txindex enabled'; 'The node must not be a pruning node'; recommended hardware includes '133GB for BTC (as of Aug 2023)'", url: "https://github.com/cculianu/Fulcrum/blob/master/README.md" }
  - { label: "Blockstream/electrs - README, 'Esplora - Electrs backend API': 'A block chain index engine and HTTP API written in Rust based on romanz/electrs', used as the backend for the Esplora block explorer; 'The indexes require 610GB of storage after running compaction (as of June 2020)', with about double that free during compaction; with its extra indexes 'bitcoind is no longer queried to serve user requests'", url: "https://github.com/Blockstream/electrs/blob/new-index/README.md" }
  - { label: "Blockstream/electrs - doc/schema.md, Index Schema: 'After the indexing is completed, both funding and spending are indexed as independent rows under H{scripthash}, so that they can be queried in-order in one go'", url: "https://github.com/Blockstream/electrs/blob/new-index/doc/schema.md" }
  - { label: "Blockstream/esplora - README: 'Block explorer web interface based on the esplora-electrs HTTP API'; among its features, 'Explore blocks, transactions and addresses'", url: "https://github.com/Blockstream/esplora/blob/master/README.md" }
  - { label: "Electrum documentation, FAQ source - Does Electrum trust servers?: the client subscribes to its own addresses on one main server, which means 'the server can now reasonably guess that all these addresses belong to the same entity'", url: "https://github.com/spesmilo/electrum-docs/blob/master/faq.rst" }
  - { label: "Bitcoin Wiki - Privacy, Blockchain explorer websites: 'the queries to their website reveal that the transaction or address is of interest to somebody'", url: "https://en.bitcoin.it/wiki/Privacy#Blockchain_explorer_websites" }
  - { label: "LearnBitcoin - Run Your Own Node (rabbit hole), 'Point your wallet at it': a wallet can ask Bitcoin Core directly or go through an Electrum server, a program that sits beside the node and indexes the whole record so it can answer any wallet at once", url: "https://www.learnbitcoin.com/rabbit-hole/run-your-own-node" }
relatedTerms:
  - address
  - address-clustering
  - address-derivation-path
  - address-reuse
  - transaction-index-txindex
  - block-explorer
  - utxo-unspent-transaction-output
  - full-node
  - pruning-mode
  - bip-158
  - chain-analysis
  - watch-only-wallet
  - output-descriptor
  - bitcoin-core-rpc
liveWidget: ~
---

An address index is a database that lists, for every Bitcoin [address](/glossary/address), the transactions that paid it and the ones that spent from it. It is how a [block explorer](/glossary/block-explorer) can show the balance and history of any address the moment you type it in. Bitcoin Core does not build one. Separate programs that run beside a [full node](/glossary/full-node) do, such as Electrum servers.

## Why an index is needed

Bitcoin's record is kept block by block, and nothing in it is filed under an address. The coins at one address are separate [outputs](/glossary/utxo-unspent-transaction-output), scattered through years of blocks. To say what an address has received and spent, a program must read every block or keep a table made ahead of time.

That table is the index. The program reads the whole chain once and writes a row for every output created or spent, filed under a hash of the output's locking script, the form an address takes inside a transaction. One explorer's notes say a script's rows can then be read "in-order in one go".

## What Bitcoin Core has instead

Bitcoin Core's wallet follows its own addresses and no others. Ask [`getreceivedbyaddress`](https://chainquery.com/rpc/getreceivedbyaddress) about someone else's and the answer is "Address not found in wallet". For those it has narrower tools:

- **[`scantxoutset`](https://chainquery.com/rpc/scantxoutset)**, in Bitcoin Core since version 0.17.0, reads through the set of unspent outputs and returns those locked to an address you name, with their total. That is the balance right now. Spent outputs have left the set, so it shows no history.
- **[`importdescriptors`](https://chainquery.com/rpc/importdescriptors)** adds an address to a wallet to be watched. The node then rescans old blocks for it, which the help text warns "can take over an hour".
- **Four optional indexes** in version 32.1, none by address. `-txindex` finds a transaction by its ID ([Transaction Index](/glossary/transaction-index-txindex)). `-blockfilterindex` keeps a compact filter per block ([BIP 158](/glossary/bip-158)), which speeds up a rescan. `-coinstatsindex` keeps statistics on the unspent set, and `-txospenderindex` records which transaction spent an output.

## Why Bitcoin Core left it out

Pieter Wuille opened a pull request for an address index in June 2013 and wrote in it: "I hate making it easy to build infrastructure that relies on a fully-indexed blockchain". Wuille closed it that October, calling watch-only wallets "a much more scalable solution" for many of the same problems.

Others brought the code up to date in 2014 and 2015, and a new attempt followed in August 2018. By July 2020 its index took 223 GB. John Newbery, a reviewer who favored it, gave the main argument against: "people/services will come to rely on them, and they're not scalable long term". Several reviewers leaned against merging, and the author closed the request in January 2021, writing that the practical uses were "covered by existing features".

## Who builds one

**Electrum servers.** Electrum is a wallet program, and its protocol is made for "a light self-custodial Bitcoin wallet keeping track of its onchain history": the wallet asks a server about its scripts, and the server answers from an index. Free server programs include electrs and Fulcrum. The electrs README says it "indexes the entire Bitcoin blockchain" and is meant for personal use.

**Block explorers.** Esplora, the explorer software published by Blockstream, runs on a modified electrs that its README calls "a block chain index engine and HTTP API".

electrs and Fulcrum each need a node that has kept every block, so a [pruned](/glossary/pruning-mode) node will not do. Fulcrum also needs the node's `-txindex` switched on.

## What to watch out for

An index only rearranges public data, but the rearranging matters: whoever holds one can read an address's whole past in a moment. That is why [address reuse](/glossary/address-reuse) costs so much privacy, and it is where [chain analysis](/glossary/chain-analysis) starts.

A lookup also tells the index's operator which addresses you care about. Electrum's documentation says its server "can now reasonably guess that all these addresses belong to the same entity". Running the index yourself, beside your own node, keeps those questions at home.

The price is disk. The electrs usage guide, dated July 2026, shows a 56 GB index beside 802 GB of block files. Blockstream's README puts its larger explorer index at 610 GB as of June 2020.

## Questions people ask

### How do I look up the balance of any Bitcoin address?

Type it into a block explorer, which answers from its own address index and sees which address you asked about. On your own Bitcoin Core node, `scantxoutset` with the descriptor `addr(<address>)` adds up the address's unspent outputs without an index. It reads the entire unspent set each time, so it is a heavy call, and it gives a balance but no history.

### Does Bitcoin Core have an address index?

No, not as of version 32.1. Its optional indexes work by transaction ID, by block and by output, never by address. Pull requests to add an address index were opened in 2013 and again in 2018, and both were closed without being merged.

### What is an Electrum server?

It is a program that sits beside a full node, indexes the whole chain by script, and answers wallets that speak the Electrum protocol. A wallet connected to one gets its balance and history at once. Run your own and the wallet's questions stay at home. Use a public one and its operator can guess that your addresses belong together.

### How much disk space does an address index take?

It depends on the program. By their own documentation: electrs, 56 GB in July 2026; Fulcrum, 133 GB in August 2023; the index behind Blockstream's Esplora explorer, 610 GB in June 2020. That comes on top of the node's own copy of the chain.

[Run Your Own Node](/rabbit-hole/run-your-own-node) shows how to point a wallet at your own node or Electrum server, and [Privacy on Bitcoin](/rabbit-hole/bitcoin-privacy) covers what a public server learns.

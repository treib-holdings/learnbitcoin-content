---
title: "OP_RETURN"
searchTitle: "What Is OP_RETURN? Bitcoin's Data Output and Its Size Limit"
searchDescription: "OP_RETURN marks a Bitcoin output as unspendable so it can carry a little data. How it works, the 80-byte relay limit, and what Bitcoin Core 30 changed."
slug: opreturn
draft: false
updated: "2026-12-21"
shortDefinition: "A Script opcode that makes an output unspendable. People use such outputs to attach a small piece of data to a Bitcoin transaction."
keyTakeaways:
  - "An output whose script begins with OP_RETURN can never be spent, so nodes do not keep it among the spendable coins"
  - "Size limits are relay policy, not consensus: Bitcoin Core relayed up to 80 bytes for a decade, then lifted the default cap in version 30.0 (2025)"
  - "Used for timestamping, token protocols such as Omni, Counterparty and Runes, and commitments from other chains"
  - "Whether nodes should filter such data is disputed, and this entry gives each side's argument"
sources:
  - { label: "Bitcoin Core 0.9.0 release notes - OP_RETURN outputs relayed as standard", url: "https://bitcoin.org/en/release/v0.9.0" }
  - { label: "Bitcoin Core 0.9.0 source - src/main.cpp, IsStandardTx: 'only one OP_RETURN txout is permitted' in a standard transaction", url: "https://github.com/bitcoin/bitcoin/blob/v0.9.0/src/main.cpp" }
  - { label: "bitcoin/bitcoin PR #3737 - standard OP_RETURN relay limit set to 40 bytes", url: "https://github.com/bitcoin/bitcoin/pull/3737" }
  - { label: "Bitcoin Core 0.11.0 release notes - default maximum OP_RETURN size raised to 80 bytes (#5286)", url: "https://bitcoincore.org/en/releases/0.11.0/" }
  - { label: "Bitcoin Core 0.12.0 release notes (February 23, 2016) - any sequence of data pushes is allowed after OP_RETURN, and the limit now applies to the whole scriptPubKey: 83 bytes by default, 'the previous 80 byte default plus three bytes overhead'", url: "https://bitcoincore.org/en/releases/0.12.0/" }
  - { label: "Bitcoin Core 30.0 release notes - datacarriersize default 100,000 bytes, multiple OP_RETURN outputs relayed", url: "https://bitcoincore.org/en/releases/30.0/" }
  - { label: "Bitcoin Core source - src/script/interpreter.cpp: on reaching OP_RETURN the interpreter stops with the error SCRIPT_ERR_OP_RETURN", url: "https://github.com/bitcoin/bitcoin/blob/master/src/script/interpreter.cpp" }
  - { label: "Bitcoin Core source - src/script/script.h, IsUnspendable: a script that begins with OP_RETURN is 'guaranteed to fail at execution, regardless of the initial stack', which 'allows outputs to be pruned instantly when entering the UTXO set'", url: "https://github.com/bitcoin/bitcoin/blob/master/src/script/script.h" }
  - { label: "Bitcoin Core source - src/coins.cpp, AddCoin: an output whose script is unspendable is not added to the set of unspent coins", url: "https://github.com/bitcoin/bitcoin/blob/master/src/coins.cpp" }
  - { label: "Bitcoin Core source - src/policy/policy.cpp: the file 'includes only local node policy logic'; IsStandardTx refuses a transaction whose OP_RETURN scripts exceed the data carrier limit, with the reason 'datacarrier'; an unspendable output has a dust threshold of 0", url: "https://github.com/bitcoin/bitcoin/blob/master/src/policy/policy.cpp" }
  - { label: "Bitcoin Core source - src/policy/policy.h: MAX_OP_RETURN_RELAY, the default for -datacarriersize, is MAX_STANDARD_TX_WEIGHT (400,000) divided by the witness scale factor, which comes to 100,000", url: "https://github.com/bitcoin/bitcoin/blob/master/src/policy/policy.h" }
  - { label: "Bitcoin Core - doc/policy/README.md: policy is the node's own set of rules for unconfirmed transactions, 'local to the node and configurable', and 'is *not* applied to transactions in blocks'", url: "https://github.com/bitcoin/bitcoin/blob/master/doc/policy/README.md" }
  - { label: "bitcoin/bitcoin PR #32406 - policy: uncap datacarrier by default, by instagibbs (opened May 2, 2025; merged June 9, 2025)", url: "https://github.com/bitcoin/bitcoin/pull/32406" }
  - { label: "Antoine Poinsot, bitcoin-dev - Relax OP_RETURN standardness restrictions (April 17, 2025): the rule 'aims to mildly deter data storage'; a project now works around it with unspendable Taproot outputs; 'the nudge is ineffective'; he proposes to drop the restrictions. LearnBitcoin's archive", url: "https://www.learnbitcoin.com/archive/t/2025/relax-op-return-standardness-restrictions#m-fc21ef4d" }
  - { label: "Sjors Provoost, bitcoin-dev, same thread (April 18, 2025): 'there's no consensus limit on the size of an OP_RETURN'; a single one is limited only by the maximum standard transaction size", url: "https://www.learnbitcoin.com/archive/t/2025/relax-op-return-standardness-restrictions#m-c8601716" }
  - { label: "Luke Dashjr, bitcoin-dev, same thread (April 26, 2025): against the proposal; 'No spam filtration solution needs to be perfect. Every little bit helps.'", url: "https://www.learnbitcoin.com/archive/t/2025/relax-op-return-standardness-restrictions#m-872eae78" }
  - { label: "Jason Hughes, bitcoin-dev, same thread (April 28, 2025): against the proposal; 'Bitcoin is not file storage'; without the limit, data would sit in plain form on the disk of everyone running a node, some of it likely illegal where they live", url: "https://www.learnbitcoin.com/archive/t/2025/relax-op-return-standardness-restrictions#m-c90f327f" }
  - { label: "bitcoin/bitcoin PR #32359 - Remove arbitrary limits on OP_Return (datacarrier) outputs, by Peter Todd (opened April 27, 2025; closed): the limits 'are easily bypassed' by direct submission to miners; in the discussion, data in unspendable outputs 'is undetectable'", url: "https://github.com/bitcoin/bitcoin/pull/32359" }
  - { label: "Bitcoin Core - Bitcoin Core development and transaction relay policy (statement signed by contributors, June 6, 2025): refusing to relay transactions that miners would include anyway 'forces users into alternate communication channels'; 'This is not endorsing or condoning non-financial data usage'", url: "https://bitcoincore.org/en/2025/06/06/relay-statement/" }
  - { label: "BIP-110 - Reduced Data Temporary Softfork, by Dathon Ohm (assigned December 3, 2025; layer: consensus, soft fork): during a one-year deployment an output script that begins with OP_RETURN is valid up to 83 bytes; Motivation: 'data storage competes unfairly with payments'", url: "https://github.com/bitcoin/bips/blob/master/bip-0110.mediawiki" }
  - { label: "Bitcoin Knots - official site: names Luke Dashjr as lead maintainer of Bitcoin Knots", url: "https://bitcoinknots.org/" }
  - { label: "Bitcoin Knots README as it stood from September 3, 2025 (development generally takes place as part of Bitcoin Core and is merged into Knots for each release)", url: "https://github.com/bitcoinknots/bitcoin/blob/40ef015e02111ac9fa4ea7fb2fde4c6a6c39f06c/README.md" }
  - { label: "Bitcoin Knots 21.2.knots20210629 source, script/standard.h (MAX_OP_RETURN_RELAY 42 bytes)", url: "https://github.com/bitcoinknots/bitcoin/blob/v21.2.knots20210629/src/script/standard.h" }
  - { label: "Bitcoin Knots 29.2.knots20251010 source, policy.h (MAX_OP_RETURN_RELAY still 42 bytes: 40 bytes of data, +1 for OP_RETURN, +1 for the pushdata opcode)", url: "https://github.com/bitcoinknots/bitcoin/blob/v29.2.knots20251010/src/policy/policy.h" }
  - { label: "Bitcoin Knots v29.2.knots20251110 release notes (November 10, 2025) - the default datacarriersize increased to allow 83 bytes", url: "https://github.com/bitcoinknots/bitcoin/releases/tag/v29.2.knots20251110" }
  - { label: "Bitcoin Knots 29.3.knots20260507 source, policy.h (default data-carrier limit of 83 bytes, 80 bytes of data, applied by default to all known data-carrier methods)", url: "https://github.com/bitcoinknots/bitcoin/blob/v29.3.knots20260507/src/policy/policy.h" }
  - { label: "Bitcoin Knots 29.3.knots20260507 source, init.cpp (-acceptnonstddatacarrier: relay and mine non-OP_RETURN datacarrier injection)", url: "https://github.com/bitcoinknots/bitcoin/blob/v29.3.knots20260507/src/init.cpp" }
  - { label: "Bitcoin Knots 29.3.knots20260507 source, kernel/mempool_options.h (DEFAULT_ACCEPT_NON_STD_DATACARRIER false: that setting is off by default)", url: "https://github.com/bitcoinknots/bitcoin/blob/v29.3.knots20260507/src/kernel/mempool_options.h" }
  - { label: "Bitcoin Knots 29.3.knots20260507 source, validation.cpp (with that setting off, a transaction carrying data outside OP_RETURN outputs is refused as txn-datacarrier-nonstandard)", url: "https://github.com/bitcoinknots/bitcoin/blob/v29.3.knots20260507/src/validation.cpp" }
  - { label: "Bitcoin Knots 29.3.knots20260507 source, script.cpp (counts the bytes inside an OP_FALSE OP_IF envelope as data carried outside an OP_RETURN output)", url: "https://github.com/bitcoinknots/bitcoin/blob/v29.3.knots20260507/src/script/script.cpp" }
  - { label: "Bitcoin Knots v29.3.knots20260508 release notes (May 9, 2026) - this release includes the RDTS soft fork, BIP-110", url: "https://github.com/bitcoinknots/bitcoin/releases/tag/v29.3.knots20260508" }
  - { label: "bitcoin/bips PR #2245 - BIP 110 status changed to Closed (opened August 9, 2026); notes Knots released it on mainnet and on August 8 its nodes began rejecting non-signaling blocks, split to a new chain and stalled", url: "https://github.com/bitcoin/bips/pull/2245" }
  - { label: "Bitcoin Wiki - Script: OP_RETURN 'Marks transaction as invalid'; since 0.9 the standard way to attach extra data is a zero-value output of OP_RETURN followed by data", url: "https://en.bitcoin.it/wiki/Script" }
  - { label: "OpenTimestamps server source - otsserver/stamper.py: the timestamp transaction carries its commitment in a zero-value OP_RETURN output", url: "https://github.com/opentimestamps/opentimestamps-server/blob/master/otsserver/stamper.py" }
  - { label: "Counterparty protocol specification - data in multisig, OP_RETURN or fake pubkeyhash outputs", url: "https://docs.counterparty.io/docs/advanced/protocol/" }
  - { label: "Blockchain Research Lab - Dominating OP Returns: The Impact of Omni and Veriblock on Bitcoin (2020)", url: "https://www.blockchainresearchlab.org/wp-content/uploads/2020/03/BRL-Working-Paper-No-7-Dominating-OP-Returns.pdf" }
  - { label: "VeriBlock Proof-of-Proof white paper (2018)", url: "https://www.veriblock.org/wp-content/uploads/2018/03/PoP-White-Paper.pdf" }
  - { label: "Ordinals documentation - Runes: runestones are OP_RETURN outputs", url: "https://docs.ordinals.com/runes.html" }
  - { label: "LearnBitcoin - The Mempool (rabbit hole), section Mempool Policy Is Not Consensus: a transaction can be valid by consensus and still be refused by a node's relay policy", url: "https://www.learnbitcoin.com/rabbit-hole/mempool" }
  - { label: "ChainQuery - OP_RETURN: Bitcoin's Data Layer", url: "https://chainquery.com/stories/op-return" }
relatedTerms:
  - bitcoin-script
  - op-code-operation-code
  - opreturn-based-tokens
  - script
  - inscriptions
  - bitcoin-knots
  - dust
  - burn-address
  - colored-coins
  - mempool
  - utxo-unspent-transaction-output
  - chain-split
liveWidget: ~
---

OP_RETURN is an instruction in Bitcoin's [Script](/glossary/script) language that makes a script fail the moment it is reached. An output whose script begins with it can never be spent, so people use such outputs to attach a small piece of data to a transaction. How much data nodes should relay this way has been argued over since 2014.

## How it works

Every output carries a script that must run successfully before its coins can move. `OP_RETURN` ends that run as a failure whatever the spender supplies, so Bitcoin Core treats an output of the form `OP_RETURN <data>` as "guaranteed to fail at execution". The data after it is never run as code.

Bitcoin Core does not add such an output to the UTXO set, the list of spendable coins every full node keeps. The output usually carries zero satoshis, since nothing can ever spend it, and the [dust](/glossary/dust) limit does not apply to it.

## Why it was made standard

Before 2014, people put data in the chain by disguising it as ordinary outputs, with the data where a public key or its hash should be. Nodes cannot tell such an output from a real payment and must keep it in the UTXO set for good. Bitcoin Core 0.9.0 (March 2014) began relaying one small `OP_RETURN` output per transaction as the less harmful route. Its release notes said: "This change is not an endorsement of storing data in the blockchain."

## The size limit is relay policy

Consensus rules decide whether a block is valid. Relay policy, also called standardness, is each node's own choice of which unconfirmed transactions to accept and pass on, and it is not applied to transactions already in a block. No consensus rule limits the size of an `OP_RETURN` output; the limits people quote are all policy.

Bitcoin Core started relaying OP_RETURN outputs with up to 40 bytes of data in version 0.9 (2014) and raised that to 80 bytes in 0.11 (2015), counted from version 0.12 as 83 bytes of script. Version 30.0 (October 2025) raised the default to 100,000 bytes, which leaves the transaction size limit as the real cap, and started relaying transactions with more than one OP_RETURN output. An operator can still set `-datacarriersize` back to 83.

[Bitcoin Knots](/glossary/bitcoin-knots), node software built from Core's code, is stricter by default. For years it relayed only 40 bytes of OP_RETURN data, and a November 2025 release raised that to 80. By default it also won't relay transactions that carry data outside OP_RETURN outputs, such as inscriptions. Nodes running Knots releases from May 9, 2026 on left Bitcoin's main chain in August 2026. Miners have always been free to put larger OP_RETURN outputs in their own blocks.

## What it is used for

- **Timestamping.** A document's hash in an `OP_RETURN` output shows the document existed by that block. OpenTimestamps anchors its proofs this way.
- **[Token protocols](/glossary/opreturn-based-tokens).** The Omni Layer, where Tether first issued USDT, and Runes carry their token messages in OP_RETURN outputs. Counterparty uses them for smaller messages.
- **Commitments from other chains.** VeriBlock's miners published that chain's state in Bitcoin OP_RETURN outputs to borrow Bitcoin's proof of work.

[Inscriptions](/glossary/inscriptions) use Taproot witness data instead, and the 80-byte limit never applied to them.

## The argument over the limit

On April 17, 2025, Bitcoin Core contributor Antoine Poinsot proposed on the bitcoin-dev list to drop the limit. His case was that it no longer deterred data and was pushing projects toward unspendable ordinary outputs, the practice `OP_RETURN` was meant to replace. A statement signed by Bitcoin Core contributors that June added that refusing to relay transactions miners will include anyway sends them to miners by private routes. It also said: "This is not endorsing or condoning non-financial data usage".

Opponents hold that Bitcoin is for payments and that filters are worth keeping even when some data gets past them. Luke Dashjr, lead maintainer of Bitcoin Knots, answered on the list: "No spam filtration solution needs to be perfect." Jason Hughes warned that without the limit, files in plain form, some of them illegal to possess, would sit on every node operator's disk.

Both positions are defensible; the live argument in 2024-2026 is *which* node relay policy is appropriate. The protocol itself accepts OP_RETURN; node-level policy is where the contest happens. One proposal went further: BIP-110, assigned in December 2025, proposed to make the cap a consensus rule for one year, at 83 bytes. The [Bitcoin Knots](/glossary/bitcoin-knots) entry has the account.

## Questions people ask

### How much data can an OP_RETURN output hold?

Since Bitcoin Core 30.0, a default node relays up to 100,000 bytes across all the `OP_RETURN` outputs of a transaction, which is as large as a standard transaction may be anyway. From 2015 to 2025 the default was 80 bytes of data in one output. Consensus sets no limit of its own.

### What changed in Bitcoin Core 30?

Two relay defaults changed. The limit on `OP_RETURN` scripts went from 83 bytes to 100,000, and a transaction may now carry more than one such output. Consensus rules did not change.

### Is OP_RETURN spam?

That is the disputed question. Those who say yes hold that block space is for payments and that data storage makes payments cost more. Those who lifted the limit said they were not endorsing data storage, and argued that the limit was easy to get around and pushed data into forms that burden nodes more.

### Why can't an OP_RETURN output be spent?

Spending an output means running its script to a successful end, and `OP_RETURN` ends the script as a failure. No signature or other data can change that.

[The Mempool](/rabbit-hole/mempool) explains how relay policy differs from consensus. For the full history, with the RPC calls to find OP_RETURN outputs in a block yourself, read ChainQuery's [OP_RETURN: Bitcoin's Data Layer](https://chainquery.com/stories/op-return).

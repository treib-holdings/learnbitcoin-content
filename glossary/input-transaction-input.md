---
title: "Input (Transaction Input)"
searchTitle: "Bitcoin Transaction Input: What It Is and What It Contains"
searchDescription: "A transaction input points to one earlier output and proves the right to spend it. What an input contains, what a witness is, and why more inputs cost more."
slug: input-transaction-input
draft: false
updated: "2026-12-21"
shortDefinition: "The part of a transaction that spends an earlier coin: it points to one unspent output and carries the signature that unlocks it."
keyTakeaways:
  - "Each input spends exactly one earlier output (a UTXO), named by transaction ID and position"
  - "It carries the proof of the right to spend: a signature script, or a witness for SegWit and Taproot coins"
  - "An input states no amount; nodes read the amount from the output it points to"
  - "Each input adds 57.5 to 148 virtual bytes, so a payment built from many small coins pays more in fees"
sources:
  - { label: "Bitcoin Core source - src/primitives/transaction.h: COutPoint, 'a combination of a transaction hash and an index n into its vout'; CTxIn, which 'contains the location of the previous transaction's output that it claims and a signature that matches the output's public key', with the fields prevout, scriptSig, nSequence and scriptWitness; SEQUENCE_FINAL; the smallest input is 41 bytes, 'its prevout (36 bytes), an empty scriptSig (1), and its nSequence (4)'; IsCoinBase", url: "https://github.com/bitcoin/bitcoin/blob/master/src/primitives/transaction.h" }
  - { label: "Satoshi Nakamoto - Bitcoin whitepaper (2008), section 9, Combining and Splitting Value: 'transactions contain multiple inputs and outputs', normally 'a single input from a larger previous transaction or multiple inputs combining smaller amounts'; section 10, Privacy: multi-input transactions 'necessarily reveal that their inputs were owned by the same owner'", url: "https://www.learnbitcoin.com/bitcoin.pdf" }
  - { label: "BIP 141 - Segregated Witness (Consensus layer), assigned December 21, 2015: it defines a new structure called a witness; scripts and signatures move into it; each input has a witness field; signature data is no longer part of the transaction hash; a native witness input's scriptSig must be exactly empty; a P2WPKH witness is a signature and a public key; transaction weight and virtual size", url: "https://github.com/bitcoin/bips/blob/master/bip-0141.mediawiki" }
  - { label: "Bitcoin developer reference - Raw Transaction Format: TxIn (a 36-byte outpoint, the signature script, a 4-byte sequence number) and Outpoint (a 32-byte TXID and a 4-byte output index, the first output being 0)", url: "https://developer.bitcoin.org/reference/transactions.html" }
  - { label: "Bitcoin Core source - src/consensus/tx_verify.cpp, CheckTxInputs: 'are the actual inputs available?' (bad-txns-inputs-missingorspent); the input amounts are read from the coins being spent; their total may not be less than the outputs (bad-txns-in-belowout)", url: "https://github.com/bitcoin/bitcoin/blob/master/src/consensus/tx_verify.cpp" }
  - { label: "Bitcoin Core source - src/validation.cpp, CheckInputScripts: the script checks are 'computationally intensive' and 'should only be called after the cheap sanity checks in CheckTxInputs passed'", url: "https://github.com/bitcoin/bitcoin/blob/master/src/validation.cpp" }
  - { label: "Bitcoin Core source - src/consensus/tx_check.cpp, CheckTransaction: a transaction with no inputs is invalid (bad-txns-vin-empty), and so is one that lists the same output twice (bad-txns-inputs-duplicate)", url: "https://github.com/bitcoin/bitcoin/blob/master/src/consensus/tx_check.cpp" }
  - { label: "Bitcoin developer guide - Transactions: 'Each input spends the satoshis paid to a previous output'; an input identifies the output by txid and output index and has a signature script that satisfies the conditions in the pubkey script", url: "https://developer.bitcoin.org/devguide/transactions.html" }
  - { label: "Bitcoin Optech - Transaction size calculator: the fields of an input and their sizes (outpoint 36, nSequence 4, a P2PKH scriptSig of 107, witness items of 27 vbytes for P2WPKH and 16.5 for P2TR); witness data counts in vbytes as its size in bytes divided by four (the input totals of 148, 68 and 57.5 and the output sizes of 31 to 43 are sums of the listed fields)", url: "https://bitcoinops.org/en/tools/calc-size/" }
  - { label: "BIP 68 - Relative lock-time using consensus-enforced sequence numbers: the sequence number can keep an input invalid 'for a defined period of time after confirmation of its corresponding outpoint'", url: "https://github.com/bitcoin/bips/blob/master/bip-0068.mediawiki" }
  - { label: "ChainQuery - decoderawtransaction help: the 'vin' list, with txid, vout, scriptSig, txinwitness and sequence for each input", url: "https://chainquery.com/rpc/decoderawtransaction" }
  - { label: "LearnBitcoin - UTXOs (rabbit hole): every unspent output is a value gated by a locking script", url: "https://www.learnbitcoin.com/rabbit-hole/utxos" }
  - { label: "LearnBitcoin - Which Coins Does Your Wallet Spend? (rabbit hole): twenty native-segwit coins merged into one cost 1,402 sats at 1 sat/vB, against 136,000 sats in input fees to spend them at 100 sat/vB", url: "https://www.learnbitcoin.com/rabbit-hole/coin-selection" }
relatedTerms:
  - bitcoin-script
  - coinbase-transaction
  - nsequence
  - output-transaction-output
  - segwit-segregated-witness-bip-141
  - transaction
  - utxo-unspent-transaction-output
  - transaction-fee
  - double-spend
  - coin-selection
  - consolidation-transaction
  - script
  - coin-control
liveWidget: ~
---

A transaction input is the part of a Bitcoin transaction that says which earlier coin is being spent and proves the spender has the right to spend it. Each input points to exactly one unspent output of an earlier transaction, a [UTXO](/glossary/utxo-unspent-transaction-output), and carries the signature that unlocks it. A [transaction](/glossary/transaction) that gathers three coins to make one payment has three inputs.

## What an input contains

Bitcoin Core's code sums an input up in one sentence: "It contains the location of the previous transaction's output that it claims and a signature that matches the output's public key." In the data that comes to four parts:

- **The outpoint.** The ID of the earlier transaction, 32 bytes, and the position of the output in that transaction's list, 4 bytes, counted from zero. Together they name one coin.
- **The signature script**, or `scriptSig`. The data that satisfies the output's locking [script](/glossary/script). For a legacy (P2PKH) address that is a signature and a public key.
- **The sequence number.** Four bytes. At its maximum on every input it switches off the transaction's lock time, and since BIP 68 a lower value can keep an input invalid until the coin it spends has reached a set age. The [nSequence](/glossary/nsequence) entry has the details.
- **The witness.** For native SegWit and Taproot coins the signature data goes here, and the signature script is left empty.

An input states no amount. The amount belongs to the output it points to, and a node looks it up there.

To see the inputs of a real transaction, ChainQuery's [`decoderawtransaction`](https://chainquery.com/rpc/decoderawtransaction) lists them under `vin`, with a `txid`, a `vout` (the position), a `scriptSig`, a `txinwitness` and a `sequence` for each.

## The witness

[SegWit](/glossary/segwit-segregated-witness-bip-141), defined in BIP 141, added "a new structure called a 'witness'" to transactions and moved scripts and signatures into it. Every input has its own witness, a short list of data items. For a single-key native SegWit address it holds two: a signature and a public key.

Two things follow. The transaction ID no longer covers the signatures, so a change to how a transaction was signed no longer changes its ID. And witness bytes count for a quarter as much as other bytes when a transaction's size is worked out for the fee.

## What a node checks

A transaction must have at least one input, and it may not list the same output twice. Every output it points to must be in the node's set of unspent outputs. If one is missing or already spent, the transaction is refused, and that is the check that stops a [double spend](/glossary/double-spend). The inputs together must be worth at least as much as the outputs. What is left over is the [fee](/glossary/transaction-fee).

Only then does the node run the script for each input and check its signature. Bitcoin Core's comments call that step "computationally intensive" and say it should come "after the cheap sanity checks". If a single input fails, the whole transaction is invalid.

## Why the number of inputs matters

Your wallet decides how many inputs a payment needs, and the choice shows in two places. The fee grows with every input, as the last question below works out. And the whitepaper noted that transactions with several inputs "necessarily reveal that their inputs were owned by the same owner", so a payment that combines coins tells anyone reading the chain that they belong together. [Coin control](/glossary/coin-control) means choosing the inputs yourself.

## The coinbase exception

The [coinbase transaction](/glossary/coinbase-transaction) that starts each block has one input, and it points at no previous output at all: an all-zero transaction ID and an index of all ones. It has nothing to spend, because the new coins it pays out are created by the block and the fees come from the block's other transactions.

## Questions people ask

### What is a transaction input?

It is a reference to one earlier output, together with the signature data that proves the spender may spend it. A transaction's inputs are the coins it uses up, and its outputs are the new coins it creates.

### What does an input contain?

Four things: the outpoint (the ID of an earlier transaction and the position of one of its outputs), a signature script, a sequence number, and a witness. It does not contain an amount or an address. Those belong to the output being spent.

### What is the difference between an input and an output?

An output creates a coin. It states an amount and the condition for spending it. An input uses a coin up, by pointing to an existing output and supplying what that condition asks for. A coin is created by an output and, later, spent by an input.

### What is a witness?

It is the part of a SegWit or Taproot input that holds the signature data. It is stored apart from the rest of the transaction's data, is left out of the transaction ID, and counts at a quarter of its size toward the fee.

### Why do more inputs make a transaction cost more?

Fees are charged by size, and every input adds to it: 36 bytes for the outpoint, 4 for the sequence number, and a signature. By Bitcoin Optech's size calculator an input takes 148 virtual bytes for a legacy address, 68 for native SegWit and 57.5 for Taproot. An output takes 31 to 43. A payment that gathers ten small coins is therefore several times the size of one that spends a single coin, which is why people [consolidate](/glossary/consolidation-transaction) small coins while fee rates are low.

The [UTXOs](/rabbit-hole/utxos) rabbit hole follows coins from output to input, and [Which Coins Does Your Wallet Spend?](/rabbit-hole/coin-selection) covers how a wallet chooses its inputs. To send a practice payment and see what it spent, go to [How a Payment Works](/journey/how-bitcoin-works).

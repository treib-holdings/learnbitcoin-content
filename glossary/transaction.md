---
title: "Transaction"
searchTitle: "Bitcoin Transactions Explained: Inputs, Outputs, Signatures"
searchDescription: "A Bitcoin transaction spends earlier outputs and creates new ones. What is inside one, how the fee works, how long it takes, and whether it can be undone."
slug: transaction
draft: false
updated: "2026-12-20"
shortDefinition: "A signed message that spends earlier bitcoin outputs and creates new ones. Once a block includes it, nobody can cancel it."
keyTakeaways:
  - "Inputs spend earlier outputs whole; outputs pay the recipient and return change to the sender"
  - "The fee is whatever the inputs hold beyond what the outputs pay, and it goes to the miner"
  - "Every input needs a valid signature, or the whole transaction is refused"
  - "Unconfirmed, a transaction can still be replaced; confirmed, it is harder to undo with every block"
sources:
  - { label: "Satoshi Nakamoto - Bitcoin whitepaper, sections 2, 6 and 9 (2008): a coin is a chain of digital signatures; if a transaction's output value is less than its input value, the difference is a transaction fee; transactions carry multiple inputs and outputs, normally one for the payment and one returning change to the sender; also section 1 (transactions that are computationally impractical to reverse would protect sellers from fraud), section 6 (the first transaction in a block is a special one that starts a new coin owned by the block's creator) and section 7 (blocks supposed to be generated every 10 minutes)", url: "https://www.learnbitcoin.com/bitcoin.pdf" }
  - { label: "Bitcoin developer reference - Raw transaction format: the serialized transaction is SHA256(SHA256()) hashed to create the txid; the fields are version, inputs, outputs and lock time", url: "https://developer.bitcoin.org/reference/transactions.html" }
  - { label: "Bitcoin developer guide - Transactions: the full value of the included UTXOs must be spent or given to a miner as a fee, so most transactions include a change output paying the surplus back to the spender", url: "https://developer.bitcoin.org/devguide/transactions.html" }
  - { label: "BIP-141 - Segregated Witness: the txid remains the double SHA256 of the traditional serialization without witness data, and a separate wtxid covers the witness; block weight may not exceed 4,000,000, and virtual transaction size is transaction weight divided by 4", url: "https://github.com/bitcoin/bips/blob/master/bip-0141.mediawiki" }
  - { label: "Bitcoin Core source - src/primitives/transaction.h: an input 'contains the location of the previous transaction's output that it claims and a signature that matches the output's public key'; an outpoint is a transaction hash and an index; an output is an amount and a script; a transaction is inputs, outputs, a version and a lock time", url: "https://github.com/bitcoin/bitcoin/blob/master/src/primitives/transaction.h" }
  - { label: "Bitcoin Core source - src/consensus/tx_verify.cpp, CheckTxInputs: a transaction whose inputs are missing or spent is invalid (bad-txns-inputs-missingorspent), and so is one whose outputs add up to more than its inputs (bad-txns-in-belowout)", url: "https://github.com/bitcoin/bitcoin/blob/master/src/consensus/tx_verify.cpp" }
  - { label: "Bitcoin Core source - src/consensus/amount.h: amounts are counted in satoshis, 100,000,000 to one BTC", url: "https://github.com/bitcoin/bitcoin/blob/master/src/consensus/amount.h" }
  - { label: "Bitcoin Core source - src/kernel/chainparams.cpp: the target spacing between blocks is ten minutes (nPowTargetSpacing = 10 * 60)", url: "https://github.com/bitcoin/bitcoin/blob/master/src/kernel/chainparams.cpp" }
  - { label: "Bitcoin Core source - src/kernel/mempool_options.h: by default a node drops a transaction that has waited in its mempool for 336 hours (DEFAULT_MEMPOOL_EXPIRY_HOURS)", url: "https://github.com/bitcoin/bitcoin/blob/master/src/kernel/mempool_options.h" }
  - { label: "Bitcoin Core documentation - Mempool Replacements: a replacement must pay a higher absolute fee than the transactions it replaces; full replace-by-fee is the default policy as of v28.0, and signaling is no longer required", url: "https://github.com/bitcoin/bitcoin/blob/master/doc/policy/mempool-replacements.md" }
  - { label: "Bitcoin Core 28.0 release notes (published October 2, 2024): the default value of the -mempoolfullrbf option changed from 0 to 1", url: "https://bitcoincore.org/en/releases/28.0/" }
  - { label: "BIP-125 - Opt-in Full Replace-by-Fee Signaling: lets spenders adjust previously sent transactions to deal with unexpected confirmation delays", url: "https://github.com/bitcoin/bips/blob/master/bip-0125.mediawiki" }
  - { label: "mempool.space - the first payment, in block 170 (January 12, 2009): one input of 50 BTC, two outputs of 10 BTC and 40 BTC, fee 0", url: "https://mempool.space/tx/f4184fc596403b9d638783cf57adfe4c75c605f6356fbc91338530e9831e9e16" }
  - { label: "LearnBitcoin - The Life of a Bitcoin (rabbit hole): the first payment, block 170, turned the 50 BTC reward of block 9 into 10 BTC to Hal Finney and 40 BTC back to Satoshi", url: "https://www.learnbitcoin.com/rabbit-hole/life-of-a-bitcoin" }
  - { label: "LearnBitcoin - The Mempool (rabbit hole): a broadcast transaction reaches most mempools within roughly 5 to 10 seconds; miners fill blocks by fee rate in sat/vB; a stuck transaction can be replaced (RBF) or pulled along by a high-fee child that spends one of its outputs (CPFP)", url: "https://www.learnbitcoin.com/rabbit-hole/mempool" }
relatedTerms:
  - absolute-fee
  - accelerator
  - batch-transaction
  - change-output
  - psbt
  - coin-age
  - coin-control
  - coinbase-transaction
  - consolidation-transaction
  - double-spend
  - double-spend-relay
  - fee-bumping
  - fee-estimation
  - fee-floor
  - fee-rate-escalation
  - fee-sniping
  - full-rbf
  - input-transaction-input
  - nlocktime
  - nsequence
  - output-transaction-output
  - replace-fee-rbf
  - satoshi-unit
  - transaction-chaining
  - transaction-fee
  - transaction-index-txindex
  - utxo-unspent-transaction-output
  - mempool
  - block
  - blockchain
  - transaction-finality
sameAs:
  - "https://en.wikipedia.org/wiki/Bitcoin_protocol"
  - "https://www.wikidata.org/wiki/Q17001427"
  - "https://en.bitcoin.it/wiki/Transaction"
liveWidget: ~
---

A Bitcoin transaction is a signed message that moves bitcoin. It spends coins the sender received in earlier transactions and creates new ones that belong to the recipient. Nodes across the network check it and a miner puts it in a block. No bank approves it, and nobody can cancel it once it has confirmed.

## What is inside one

A transaction has four parts: a version number, a list of inputs, a list of outputs, and a lock time that can hold it back until a set block or date.

Each [**input**](/glossary/input-transaction-input) points to one output of an earlier transaction, by that transaction's ID and the output's position in it, and carries a signature showing that the spender holds the right key. Each [**output**](/glossary/output-transaction-output) states an amount and the condition for spending it next, which in practice means the address being paid. Amounts are counted in satoshis, 100,000,000 to the bitcoin.

The chain stores no balances. An output that has not been spent yet is a [UTXO](/glossary/utxo-unspent-transaction-output), and a wallet's balance is the sum of the UTXOs its keys can spend. An output is spent whole, so most payments create two new ones: the amount for the recipient and the rest back to the sender as [change](/glossary/change-output).

The first payment on the chain shows the pattern. On January 12, 2009, in block 170, Satoshi Nakamoto spent one output of 50 BTC and created two: 10 BTC to Hal Finney and 40 BTC of change.

One transaction in every block spends nothing. It is the [coinbase transaction](/glossary/coinbase-transaction), which pays the miner the new coins and the fees.

## The fee

Whatever the inputs hold beyond what the outputs pay is the [transaction fee](/glossary/transaction-fee), and the miner whose block includes the transaction collects it. The 2009 payment above left nothing over, so it paid no fee. Nodes refuse a transaction whose outputs add up to more than its inputs.

The fee buys space in a block, so it depends on the transaction's size and has nothing to do with the amount sent. A block has room for 4,000,000 weight units, and miners fill it with the transactions that pay the most for the room they take. The rate is quoted in satoshis per virtual byte (sat/vB), one virtual byte being four weight units. ChainQuery's [fee pressure report](https://chainquery.com/reports/fee-pressure) shows the going rates.

## From Send to confirmed

1. Your wallet picks UTXOs worth at least the amount, builds the transaction and signs each input with your private key.
2. It hands the transaction to a node. The node checks that the inputs exist and are unspent, that the signatures are valid, and that the outputs do not exceed the inputs, then passes it on to other nodes.
3. The transaction waits in each node's [mempool](/glossary/mempool) with the other unconfirmed transactions.
4. A miner includes it in a block. That is its first confirmation, and each block added afterwards is another.

The structure is atomic: a transaction either succeeds entirely or fails entirely. If even one input fails, the whole transaction is invalid.

## Questions people ask

### How long does a Bitcoin transaction take?

It reaches most nodes within about ten seconds, and then it waits for a block. Blocks arrive about every ten minutes on average, though the gap varies widely. When more transactions are waiting than a block can hold, those paying the highest fee rate go first, so a low bid can wait much longer. Six confirmations, the usual bar for large amounts, take about an hour.

### Can a Bitcoin transaction be reversed or cancelled?

Once it is confirmed, no. There is no bank or operator to reverse it, and undoing it would mean out-mining the network from that block onward. The whitepaper set this as a goal: "Transactions that are computationally impractical to reverse would protect sellers from fraud". Before it confirms, the sender can try to replace it with a conflicting transaction that pays a higher fee. Since version 28.0 (October 2024), Bitcoin Core nodes accept such a replacement by default whether or not the original was marked as replaceable.

### What is a transaction ID (txid)?

It is the transaction's fingerprint: the double SHA-256 hash of its data, written as 64 hexadecimal characters. Since SegWit the hash leaves out the signature (witness) data. Inputs use txids to say which earlier outputs they spend, and you can look one up in a block explorer or with ChainQuery's [getrawtransaction](https://chainquery.com/rpc/getrawtransaction). To see a real one, open [the 2009 payment to Hal Finney](https://mempool.space/tx/f4184fc596403b9d638783cf57adfe4c75c605f6356fbc91338530e9831e9e16).

### Why is my Bitcoin transaction still unconfirmed?

The usual reason is a fee rate below what other waiting transactions are paying, so miners keep choosing those first. Nothing is lost: the coins have not moved until a block includes the transaction. You can wait for the queue to shorten, replace the transaction with one that pays more ([replace-by-fee](/glossary/replace-fee-rbf)), or spend one of its outputs in a new transaction whose fee is high enough to pay for both (child pays for parent). By default a Bitcoin Core node drops a transaction that has waited 336 hours, which is two weeks.

### How much are Bitcoin transaction fees?

There is no fixed price. The sender sets the fee, as a rate in satoshis per virtual byte, and the rate needed for the next block depends on how many transactions are waiting. It does not depend on how much bitcoin is being sent.

To send a practice payment and watch each step, go to [How a Payment Works](/journey/how-bitcoin-works). The [UTXOs](/rabbit-hole/utxos) rabbit hole covers the coins a transaction spends, [The Mempool](/rabbit-hole/mempool) covers the wait, and section 6 of the [Mining](/rabbit-hole/mining) rabbit hole covers how miners choose what goes into a block.

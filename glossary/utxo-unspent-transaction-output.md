---
title: "UTXO (Unspent Transaction Output)"
searchTitle: "What Is a UTXO? Unspent Transaction Outputs, Defined"
searchDescription: "A UTXO is a chunk of bitcoin that a past transaction paid out and nobody has spent yet. How it differs from a balance, what the UTXO set is, and consolidation."
slug: utxo-unspent-transaction-output
draft: false
updated: "2026-12-21"
shortDefinition: "An unspent transaction output: a chunk of bitcoin that a past transaction paid out and no later one has spent. A wallet's balance is the sum of its UTXOs."
keyTakeaways:
  - "Bitcoin's ledger holds no balances, only outputs that are either spent or unspent"
  - "A UTXO is an amount plus the condition for spending it, and it is always spent whole"
  - "Each input spends exactly one UTXO; whatever is left over comes back as a new change output"
  - "Every full node keeps the whole UTXO set: about 161 million outputs on December 21, 2026"
sources:
  - { label: "UTXOs rabbit hole", url: "https://www.learnbitcoin.com/rabbit-hole/utxos" }
  - { label: "Bitcoin developer guide - Transactions: each output 'waits as an Unspent Transaction Output (UTXO) until a later input spends it'; a 10,000 satoshi balance means 10,000 satoshis waiting in one or more UTXOs; a UTXO can only be spent once, so its full value must be spent or given to a miner as a fee; provably unspendable outputs need not be stored in the UTXO database", url: "https://developer.bitcoin.org/devguide/transactions.html" }
  - { label: "Bitcoin Core source - src/primitives/transaction.h: an outpoint is 'a combination of a transaction hash and an index n into its vout'; an input contains the location of the one previous output that it claims", url: "https://github.com/bitcoin/bitcoin/blob/master/src/primitives/transaction.h" }
  - { label: "Bitcoin Core source - src/coins.h: the Coin class, 'A UTXO entry'; HaveInputs checks 'whether all prevouts of the transaction are present in the UTXO set'", url: "https://github.com/bitcoin/bitcoin/blob/master/src/coins.h" }
  - { label: "Bitcoin Core source - src/consensus/consensus.h: COINBASE_MATURITY of 100, 'Coinbase transaction outputs can only be spent after this number of new blocks (network rule)'", url: "https://github.com/bitcoin/bitcoin/blob/master/src/consensus/consensus.h" }
  - { label: "Bitcoin Core documentation - doc/files.md: the chainstate/ directory is a LevelDB database holding 'a compact representation of all currently unspent transaction outputs (UTXOs)'", url: "https://github.com/bitcoin/bitcoin/blob/master/doc/files.md" }
  - { label: "ChainQuery - gettxout help: 'Returns details about an unspent transaction output', namely its confirmations, its value, its scriptPubKey and whether it is a coinbase output", url: "https://chainquery.com/rpc/gettxout" }
  - { label: "ChainQuery - gettxoutsetinfo, 'Returns statistics about the unspent transaction output set', from the Bitcoin Core node powering ChainQuery (snapshot of December 21, 2026, 12:07 UTC, at block 981,057: 161,002,280 txouts, total_amount 20,128,076.0665337 BTC)", url: "https://chainquery.com/rpc/gettxoutsetinfo" }
  - { label: "Bitcoin Optech - Transaction size calculator: an input takes 148 bytes for P2PKH, 68 vbytes for P2WPKH and 57.5 vbytes for P2TR (the sums of the listed fields are this entry's)", url: "https://bitcoinops.org/en/tools/calc-size/" }
  - { label: "LearnBitcoin - Which Coins Does Your Wallet Spend? (rabbit hole): twenty native-segwit coins merged into one cost 1,402 sats at 1 sat/vB, against 136,000 sats in input fees to spend them at 100 sat/vB; a consolidation, many inputs and one output with no change, reads to an analyst as one owner tidying up", url: "https://www.learnbitcoin.com/rabbit-hole/coin-selection" }
  - { label: "Bitcoin Core source - src/policy/policy.cpp, GetDustThreshold: 'If you'd pay more in fees than the value of the output to spend something, then we consider it dust'", url: "https://github.com/bitcoin/bitcoin/blob/master/src/policy/policy.cpp" }
  - { label: "Satoshi Nakamoto - Bitcoin whitepaper (2008), section 9, Combining and Splitting Value: transactions contain multiple inputs and outputs, with one output returning the change; section 10, Privacy: multi-input transactions 'necessarily reveal that their inputs were owned by the same owner'", url: "https://www.learnbitcoin.com/bitcoin.pdf" }
relatedTerms:
  - absolute-fee
  - coin-age
  - coin-control
  - coinbase-transaction
  - consolidation-transaction
  - output-transaction-output
  - p2wpkh-pay-witness-public-key-hash
  - p2wsh-pay-witness-script-hash
  - p2pkh-pay-public-key-hash
  - p2pk-pay-public-key
  - transaction
  - transaction-index-txindex
  - input-transaction-input
  - change-output
  - utxo-pool
  - coin-selection
  - dust
  - double-spend
  - transaction-fee
sameAs:
  - "https://en.wikipedia.org/wiki/Unspent_transaction_output"
  - "https://www.wikidata.org/wiki/Q55636735"
  - "https://en.bitcoin.it/wiki/UTXO"
liveWidget: ~
---

A UTXO, short for unspent transaction output, is a chunk of bitcoin that an earlier transaction paid out and that nobody has spent since. Bitcoin keeps no account balances, only UTXOs, and the "balance" your wallet shows is the sum of all the UTXOs it can unlock.

## What a UTXO is made of

Every [transaction output](/glossary/output-transaction-output) has two parts: an **amount** (in satoshis) and a **locking script** that defines what's required to spend it. The most common script is "prove you have the private key for this address." More advanced scripts can require multiple signatures, a time delay, or other conditions.

An output is identified by the ID of the transaction that created it and its position in that transaction's list of outputs. Until a later transaction spends it, it is a UTXO. The Bitcoin developer guide says an output "waits as an Unspent Transaction Output (UTXO) until a later input spends it".

Ask a node about one with [`gettxout`](https://chainquery.com/rpc/gettxout) and it answers with the amount, the script, the number of confirmations, and whether the output came from a [coinbase transaction](/glossary/coinbase-transaction). That last detail matters because a miner's new coins cannot be spent until 100 more blocks have been added.

## Spent whole

UTXOs are all-or-nothing. When you spend one as a [transaction input](/glossary/input-transaction-input), the whole thing gets consumed. If you only want to send part of it, your transaction creates two outputs: one to the recipient, one back to yourself as **change**. Most wallets do this invisibly and pick a new address for the change.

Each input spends exactly one UTXO, and a transaction can have as many inputs as the payment needs. A wallet that holds coins of 30,000 and 50,000 sats and has to pay 70,000 spends both, and gets the rest back as [change](/glossary/change-output), minus the [fee](/glossary/transaction-fee). Cash works the same way. You cannot tear a banknote in two, so you hand over notes worth more than the price and take your change.

An address is no single pile of coins either: ten payments to one address make ten separate UTXOs, and each has to be spent as its own input.

## The list every node keeps

The UTXOs that exist at this moment make up the UTXO set, and every [full node](/glossary/full-node) holds a copy. Bitcoin Core stores it in a database of its own, called `chainstate`, apart from the blocks. When a transaction arrives, the node checks that every output it tries to spend is in the set. If one is missing, the transaction is refused, which is how Bitcoin stops a [double spend](/glossary/double-spend). When a block is accepted, the outputs its transactions spent leave the set and the outputs they created enter it.

Think of the blocks as the ledger's history and the UTXO set as where it stands today. Add up every amount in the set and you have all the bitcoin that can be spent. Outputs that can never be spent, such as the data notes that begin with [OP_RETURN](/glossary/opreturn), do not have to be stored there.

## Why UTXOs matter in practice

Thinking in UTXOs matters for two practical reasons:

- **Fees.** Every input you spend takes up roughly 58 to 148 vbytes (depending on script type), and bigger transactions cost more. Many small UTXOs = expensive transactions. A UTXO worth less than the fee for spending it is [dust](/glossary/dust).
- **Privacy.** When you spend two UTXOs in the same transaction, you're publicly declaring they had a common owner. The whitepaper said as much in 2008: transactions with several inputs "necessarily reveal that their inputs were owned by the same owner". Chain analysts use this to cluster addresses. [Coin control](/glossary/coin-control) (manually choosing which UTXOs to spend) and tools like [CoinJoin](/glossary/coinjoin) let you push back.

## Questions people ask

### How is a UTXO different from an account balance?

A bank account is one number that the bank raises and lowers. Bitcoin's ledger keeps no such number for anyone. It records separate outputs, each created by one transaction and later spent whole by another, and your wallet adds up the unspent ones to show you a balance. Two wallets with the same balance can be in different positions: one may hold a single UTXO and the other fifty small ones, which cost more in fees to spend.

### What is the UTXO set?

It is the complete list of outputs that have not been spent, as of the latest block. Every full node keeps it and checks each new transaction against it, so nobody can spend the same output twice. Bitcoin Core reports its size through the [`gettxoutsetinfo`](https://chainquery.com/rpc/gettxoutsetinfo) call.

### How many UTXOs are there?

On December 21, 2026, at block 981,057, the Bitcoin Core node powering ChainQuery counted 161,002,280 UTXOs, holding 20,128,076 BTC between them. The count goes up when transactions create more outputs than they spend and down when people combine small ones. The [`gettxoutsetinfo`](https://chainquery.com/rpc/gettxoutsetinfo) page on ChainQuery shows the latest snapshot.

### What is UTXO consolidation?

It is spending many small UTXOs in one transaction that pays a single output back to yourself. Later payments then need fewer inputs, so they cost less, which is why people consolidate while fee rates are low. The price is privacy, because every coin swept into the transaction is publicly linked to the others from then on. The [consolidation transaction](/glossary/consolidation-transaction) entry covers when it is worth doing.

Go deeper in the [UTXOs rabbit hole](/rabbit-hole/utxos), which covers change addresses, coin selection, dust and the privacy implications, and in [Which Coins Does Your Wallet Spend?](/rabbit-hole/coin-selection) for how a wallet picks which UTXOs to spend. See also [Transaction](/glossary/transaction) for the data structure that consumes and creates UTXOs.

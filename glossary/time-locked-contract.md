---
title: "Time-Locked Contract"
searchTitle: "Bitcoin Timelocks: What a Time-Locked Contract Is"
searchDescription: "A time-locked contract is any Bitcoin contract that uses a timelock. The four timelocks, CLTV versus CSV, and how Lightning payments rely on both."
slug: time-locked-contract
draft: false
updated: "2026-12-21"
shortDefinition: "A loose name for any Bitcoin contract that uses a timelock: a rule that keeps coins from being spent before a set block height, date or waiting period."
keyTakeaways:
  - "The phrase is informal: it is best known from the HTLC, the hashed time-locked contract, and developers say timelock"
  - "Bitcoin has four timelocks: two are fields of a transaction (lock time, sequence number) and two are script opcodes (CLTV, CSV)"
  - "Lock time and CLTV name a fixed block height or date; the sequence number and CSV count from the confirmation of the coin being spent"
  - "On Lightning, a payment's expiry is an absolute block height (CLTV); the wait after closing a channel alone is relative (CSV)"
  - "A timelock in a coin's script cannot be lifted early; the coin moves sooner only if the script has another branch"
sources:
  - { label: "Bitcoin Optech - Timelocks topic: 'encumbrances that prevent a transaction or the spend of an output from being confirmed prior to a maturity time or block height'; BIP 65 for absolute timelocks in scripts, BIP 68 and BIP 112 for relative ones", url: "https://bitcoinops.org/en/topics/timelocks/" }
  - { label: "Bitcoin Wiki - Timelock: 'a type of smart contract primitive that restricts the spending of some bitcoins until a specified future time or block height'; the four primitives; the warning against far-future locks", url: "https://en.bitcoin.it/wiki/Timelock" }
  - { label: "BIP 65 - OP_CHECKLOCKTIMEVERIFY, by Peter Todd: nLockTime 'can't prove that it is impossible to spend a transaction output until some time in the future'; the opcode compares its argument against the spending transaction's nLockTime; the escrow example with a lawyer's key that works after three months", url: "https://github.com/bitcoin/bips/blob/master/bip-0065.mediawiki" }
  - { label: "BIP 68 - Relative lock-time using consensus-enforced sequence numbers: an input can 'remain invalid for a defined period of time after confirmation of its corresponding outpoint'; units of blocks or 512 seconds; 16 bits, which allow for a year", url: "https://github.com/bitcoin/bips/blob/master/bip-0068.mediawiki" }
  - { label: "BIP 112 - CHECKSEQUENCEVERIFY, by BtcDrak, Mark Friedenbach and Eric Lombrozo: script paths restricted 'based on the age of the output being spent'; 'Contracts With Expiration Deadlines', with an escrow that times out 30 days after being funded", url: "https://github.com/bitcoin/bips/blob/master/bip-0112.mediawiki" }
  - { label: "BIP 113 - Median time-past as endpoint for lock-time calculations: lock times are compared against the median of the past 11 blocks' timestamps, so miners cannot gain by lying about the time of their block", url: "https://github.com/bitcoin/bips/blob/master/bip-0113.mediawiki" }
  - { label: "BIP 199 - Hashed Time-Locked Contract transactions: a script that lets one party spend by disclosing the preimage of a hash and the other 'after a timeout is reached'; the timeout opcode is either OP_CHECKSEQUENCEVERIFY or OP_CHECKLOCKTIMEVERIFY", url: "https://github.com/bitcoin/bips/blob/master/bip-0199.mediawiki" }
  - { label: "BOLT 3 - Bitcoin Transaction and Script Formats: the received HTLC output's timeout branch, '<cltv_expiry> OP_CHECKLOCKTIMEVERIFY'; the HTLC-timeout transaction's locktime is cltv_expiry; outputs that return funds to the commitment's owner are delayed by to_self_delay with OP_CHECKSEQUENCEVERIFY 'to allow an opportunity for penalty transactions'", url: "https://github.com/lightning/bolts/blob/master/03-transactions.md" }
  - { label: "BOLT 2 - Peer Protocol for Channel Management: cltv_expiry must be below 500000000 because 'the protocol only supports an expiry in blocks'; to_self_delay is the number of blocks a node's own outputs are delayed, 'using OP_CHECKSEQUENCEVERIFY delays'", url: "https://github.com/lightning/bolts/blob/master/02-peer-protocol.md" }
  - { label: "Bitcoin Core source - src/script/script.h: LOCKTIME_THRESHOLD of 500,000,000, 'below this value it is interpreted as block number, otherwise as UNIX timestamp'", url: "https://github.com/bitcoin/bitcoin/blob/master/src/script/script.h" }
  - { label: "Bitcoin Core source - src/kernel/chainparams.cpp: on mainnet BIP65Height is 388381 and CSVHeight is 419328", url: "https://github.com/bitcoin/bitcoin/blob/master/src/kernel/chainparams.cpp" }
  - { label: "mempool.space API - Bitcoin block 388,381: timestamp 1450113884 (December 14, 2015, UTC)", url: "https://mempool.space/api/block/000000000000000004c2b624ed5d7756c508d90fd0da2c7c679febfa6c4735f0" }
  - { label: "mempool.space API - Bitcoin block 419,328: timestamp 1467674161 (July 4, 2016, UTC)", url: "https://mempool.space/api/block/000000000000000004a1b34462cb8aeebd5799177f7a29cf28f2d1961716b5b5" }
  - { label: "BIP 46 - Address Scheme for Timelocked Fidelity Bonds: bonds 'are created by locking up bitcoins using the OP_CHECKLOCKTIMEVERIFY opcode'", url: "https://github.com/bitcoin/bips/blob/master/bip-0046.mediawiki" }
  - { label: "LearnBitcoin - Multisig and Inheritance (rabbit hole): a timelock as 'a rule, enforced by the network, that lets a second key spend only after the coins have sat unmoved for a set time'", url: "https://www.learnbitcoin.com/rabbit-hole/multisig-and-inheritance" }
  - { label: "LearnBitcoin - Lightning Routing (rabbit hole): a payment that cannot complete before its timeout fails and the sender's funds are returned", url: "https://www.learnbitcoin.com/rabbit-hole/lightning-routing" }
relatedTerms:
  - absolute-locktime
  - bip-65-opchecklocktimeverify
  - bip-68-relative-locktime
  - bip-113
  - checklocktimeverify-cltv
  - checksequenceverify-csv
  - locktime
  - mtp-median-time-past
  - nlocktime
  - nsequence
  - htlc-hashed-time-locked-contract
  - penalty-transaction
  - atomic-swap
  - bitcoin-vault
  - fidelity-bond
  - escrow
liveWidget: ~
---

A time-locked contract is any arrangement in Bitcoin whose outcome depends on time: coins that cannot be spent before a set block height or date, or until a waiting period has run out. The rule that enforces the wait is called a timelock, and every node checks it. The phrase itself is a loose one: it mostly turns up inside a longer name, the [Hashed Time-Locked Contract](/glossary/htlc-hashed-time-locked-contract) (HTLC) behind Lightning payments, and the word developers use for the general idea is timelock.

## The four timelocks

Bitcoin Optech defines timelocks as "encumbrances that prevent a transaction or the spend of an output from being confirmed prior to a maturity time or block height." Bitcoin has four.

| Timelock | Where it sits | What it measures |
|---|---|---|
| Lock time (`nLockTime`) | A field of every transaction | A fixed block height or date |
| [CLTV](/glossary/checklocktimeverify-cltv) (`OP_CHECKLOCKTIMEVERIFY`, BIP 65) | The coin's script | A fixed block height or date |
| Sequence number (`nSequence`, BIP 68) | A field of each input | Time since the coin being spent was confirmed |
| [CSV](/glossary/checksequenceverify-csv) (`OP_CHECKSEQUENCEVERIFY`, BIP 112) | The coin's script | Time since the coin being spent was confirmed |

A lock time below 500,000,000 is read as a block height and anything from there up as a Unix timestamp. Relative locks count blocks or units of 512 seconds, up to about a year. Locks given as a time are measured against the median timestamp of the last 11 blocks, so a miner cannot open one early by misdating a block. Nodes have enforced CLTV since block 388,381 (December 14, 2015) and the two relative locks since block 419,328 (July 4, 2016).

## Field or script

A lock in a transaction's own field holds back that one transaction. The coin can still be spent sooner by a different transaction, if the people who hold its keys sign one. BIP 65 names the gap: the field "can't prove that it is impossible to spend a transaction output until some time in the future".

The two opcodes close it. They put the rule in the coin's script, so every transaction that tries to spend the coin has to satisfy it. CLTV does this by checking the spending transaction's lock time, and CSV by checking the input's sequence number.

## How Lightning uses both

A Lightning payment in flight is an HTLC, and its deadline is absolute. The specification calls it `cltv_expiry` and says the protocol "only supports an expiry in blocks". Depending on whose copy of the channel's transaction reaches the chain, the deadline is checked in the script, by `<cltv_expiry> OP_CHECKLOCKTIMEVERIFY`, or by the lock time of a separate HTLC-timeout transaction. Both name the same block height. If the payment secret has not been shown by then, the money can go back to the side that offered it.

The second lock is relative. When a node closes a channel by itself, the outputs that pay that node are delayed by `to_self_delay` blocks, enforced with `OP_CHECKSEQUENCEVERIFY`. BOLT 3 gives the reason: "To allow an opportunity for penalty transactions, in case of a revoked commitment transaction". A node that publishes an old, cancelled balance leaves its partner that many blocks to take the funds with a [penalty transaction](/glossary/penalty-transaction).

## Other contracts built on timelocks

- **Escrow with a timeout.** BIP 112 lists its examples under "Contracts With Expiration Deadlines", starting with an escrow that "times out automatically 30 days after being funded".
- **Swaps.** An [atomic swap](/glossary/atomic-swap) uses an HTLC on the chain, with a refund "after a timeout is reached".
- **Inheritance.** Some wallets let a second key spend only after the coins have sat unmoved for a set time.
- **Vaults.** A [vault](/glossary/bitcoin-vault) makes a withdrawal wait out a delay during which its owner can cancel it.
- **Fidelity bonds.** A [fidelity bond](/glossary/fidelity-bond) is coins locked to a date with CLTV to make an identity costly to fake.

## What to watch out for

The Bitcoin Wiki advises against locking coins far into the future, "because it takes on risk of the bitcoin network changing", and notes that coins have occasionally been locked up for a long time by accident.

## Questions people ask

### What is a time-locked contract?

It is any Bitcoin contract with a timelock in it: a rule that keeps some way of spending the coins closed until a block height, a date or a waiting period has been reached. The best-known example is the HTLC used by Lightning. On its own the phrase is informal, and timelock is the usual word.

### What is the difference between CLTV and CSV?

CLTV sets an absolute deadline, a block height or date fixed when the script is written. CSV sets a relative one, a number of blocks or a span of time counted from the confirmation of the coin being spent. CLTV suits "not before this date", and CSV suits "not until 30 days after this coin is confirmed".

### How do timelocks protect a Lightning payment?

Every payment in flight carries an expiry height. If the receiver has not revealed the payment secret by that block, the side that offered the money can take it back. A second, relative lock makes a node that closes a channel by itself wait for its own funds, which gives its partner time to punish an attempt to publish an old balance.

### Can a timelock be undone?

A timelock written into a coin's script cannot be lifted or shortened by anyone. The coin can move earlier only if the script offers another branch, such as all parties signing together. A lock that sits only in a signed transaction's lock time field is different, because the key holders can sign a replacement transaction.

The [Lightning Routing](/rabbit-hole/lightning-routing) rabbit hole shows payment timeouts at work, and [Multisig and Inheritance](/rabbit-hole/multisig-and-inheritance) shows a timelock used as a backstop for a family's coins.

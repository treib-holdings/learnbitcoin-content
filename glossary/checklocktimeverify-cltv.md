---
title: "CheckLockTimeVerify (CLTV)"
searchTitle: "CheckLockTimeVerify (CLTV): How a Bitcoin Timelock Works"
searchDescription: "CLTV is the Bitcoin opcode that keeps a coin unspendable until a set block height or date. How it works, and how it differs from nLockTime and CSV."
slug: checklocktimeverify-cltv
linkText:
  - "CheckLockTimeVerify (CLTV)"
  - "BIP 65 (OP_CHECKLOCKTIMEVERIFY)"
  - "BIP 65"
  - "BIP-65"
draft: false
updated: "2026-12-21"
shortDefinition: "A Bitcoin Script instruction (OP_CHECKLOCKTIMEVERIFY) that keeps a coin from being spent until a chosen block height or date has been reached."
keyTakeaways:
  - "Written into a coin's locking script, so it binds every transaction that tries to spend the coin"
  - "It checks the spending transaction's lock time (nLockTime), a field that nodes already enforce"
  - "The deadline is absolute, a block height or a date; CSV is the opcode that counts from a coin's confirmation"
  - "Added by BIP 65 as a soft fork and enforced since block 388,381, on December 14, 2015"
  - "Lightning uses it for the timeout on a payment in flight (an HTLC)"
sources:
  - { label: "BIP 65 - OP_CHECKLOCKTIMEVERIFY, by Peter Todd (assigned October 1, 2014): a new opcode 'that allows a transaction output to be made unspendable until some point in the future'; it redefines the existing NOP2 opcode; the five conditions under which the script fails; why nLockTime alone cannot prove a coin is unspendable until a date; the escrow, two-factor wallet, payment channel and freezing-funds examples; deployment by version 4 blocks, 750 and 950 out of 1,000", url: "https://github.com/bitcoin/bips/blob/master/bip-0065.mediawiki" }
  - { label: "Bitcoin Core source - src/script/interpreter.cpp: the OP_CHECKLOCKTIMEVERIFY case and CheckLockTime, which fails the script unless the script's number and the transaction's nLockTime are of the same kind, the number is not greater than nLockTime, and the input's sequence number is not final", url: "https://github.com/bitcoin/bitcoin/blob/master/src/script/interpreter.cpp" }
  - { label: "Bitcoin Core source - src/script/script.h: OP_CHECKLOCKTIMEVERIFY is 0xb1, with OP_NOP2 kept as a second name for it; LOCKTIME_THRESHOLD of 500,000,000, 'below this value it is interpreted as block number, otherwise as UNIX timestamp'", url: "https://github.com/bitcoin/bitcoin/blob/master/src/script/script.h" }
  - { label: "Bitcoin Core source - src/primitives/transaction.h: SEQUENCE_FINAL (0xffffffff), which set on every input 'disables nLockTime' and on any one input fails OP_CHECKLOCKTIMEVERIFY for it; the transaction format, with a single nLockTime", url: "https://github.com/bitcoin/bitcoin/blob/master/src/primitives/transaction.h" }
  - { label: "Bitcoin Core source - src/kernel/chainparams.cpp: on mainnet BIP65Height is 388381 and CSVHeight is 419328", url: "https://github.com/bitcoin/bitcoin/blob/master/src/kernel/chainparams.cpp" }
  - { label: "mempool.space API - Bitcoin block 388,381: timestamp 1450113884 (17:24:44 UTC on December 14, 2015), version 4", url: "https://mempool.space/api/block/000000000000000004c2b624ed5d7756c508d90fd0da2c7c679febfa6c4735f0" }
  - { label: "mempool.space API - Bitcoin block 419,328: timestamp 1467674161 (23:16:01 UTC on July 4, 2016)", url: "https://mempool.space/api/block/000000000000000004a1b34462cb8aeebd5799177f7a29cf28f2d1961716b5b5" }
  - { label: "Bitcoin Core 0.11.2 release notes - 'BIP65 soft fork to enforce OP_CHECKLOCKTIMEVERIFY opcode': the release redefines OP_NOP2 as OP_CHECKLOCKTIMEVERIFY and produces version 4 blocks by default", url: "https://bitcoincore.org/en/releases/0.11.2/" }
  - { label: "BIP 113 - Median time-past as endpoint for lock-time calculations, by Thomas Kerin and Mark Friedenbach: lock times are compared against the median of the past 11 blocks' timestamps, so time-based locks 'take approximately an hour longer to confirm'", url: "https://github.com/bitcoin/bips/blob/master/bip-0113.mediawiki" }
  - { label: "BIP 112 - CHECKSEQUENCEVERIFY, by BtcDrak, Mark Friedenbach and Eric Lombrozo: an opcode that restricts a script path 'based on the age of the output being spent', made by redefining NOP3; the example of an escrow that times out 30 days after being funded", url: "https://github.com/bitcoin/bips/blob/master/bip-0112.mediawiki" }
  - { label: "BIP 68 - Relative lock-time using consensus-enforced sequence numbers: an input can 'remain invalid for a defined period of time after confirmation of its corresponding outpoint'", url: "https://github.com/bitcoin/bips/blob/master/bip-0068.mediawiki" }
  - { label: "BOLT 3 - Bitcoin Transaction and Script Formats: the received HTLC output's timeout branch, '<cltv_expiry> OP_CHECKLOCKTIMEVERIFY'; the to_local output 'must be timelocked using OP_CHECKSEQUENCEVERIFY'", url: "https://github.com/lightning/bolts/blob/master/03-transactions.md" }
  - { label: "LearnBitcoin - Lightning Routing (rabbit hole): a payment that cannot complete before its timeout fails and the sender's funds are returned", url: "https://www.learnbitcoin.com/rabbit-hole/lightning-routing" }
relatedTerms:
  - absolute-locktime
  - bip-68-relative-locktime
  - bip-113
  - bip-119-ctv
  - bitcoin-script
  - checksequenceverify-csv
  - checktemplateverify-ctv
  - covenants
  - locktime
  - nsequence
  - time-locked-contract
  - htlc-hashed-time-locked-contract
  - script
  - op-code-operation-code
  - soft-fork
  - mtp-median-time-past
sameAs:
  - "https://github.com/bitcoin/bips/blob/master/bip-0065.mediawiki"
  - "https://en.bitcoin.it/wiki/BIP_0065"
liveWidget: ~
---

CheckLockTimeVerify (CLTV) is an instruction in Bitcoin's scripting language that keeps a coin from being spent until a chosen block height or date has been reached. Its full name is `OP_CHECKLOCKTIMEVERIFY`. The wait is written into the coin's own locking script and every node enforces it, so holding the right key is not enough to spend early.

## How it works

Every Bitcoin transaction carries a lock time field, called `nLockTime` in the code. BIP 65 says the field "prevents the transaction from being mined until either a certain block height, or block time, has been reached." A value below 500,000,000 is read as a block height, and anything from there up as a Unix timestamp.

CLTV lets a coin's [script](/glossary/script) lean on that field. BIP 65's script for freezing funds is the ordinary pay-to-key-hash script with a time and two opcodes in front:

`<expiry time> OP_CHECKLOCKTIMEVERIFY OP_DROP OP_DUP OP_HASH160 <key hash> OP_EQUALVERIFY OP_CHECKSIG`

When someone tries to spend the coin, CLTV compares the number in the script with the lock time of the spending transaction. The script fails if its number is greater than that lock time. It also fails if one of the two is a block height and the other a timestamp, or if the input's sequence number is at its maximum, 0xffffffff, because a transaction whose inputs are all set that way ignores its lock time. Otherwise the script carries on, with the number still on the stack for `OP_DROP` to remove.

So the only transaction that can spend the coin is one that cannot itself be mined before the deadline.

## Why the lock time field was not enough

Before CLTV, a timed refund was a transaction signed in advance with a future lock time. That shows the coin can be spent after the date, but it does not stop anyone who can sign for the coin from spending it sooner with a different transaction. BIP 65 names the gap: the field "can't prove that it is impossible to spend a transaction output until some time in the future". CLTV moves the rule out of one transaction and into the coin.

## How it was added

Peter Todd wrote the proposal, BIP 65. CLTV took over the number of NOP2, an existing opcode that did nothing. A script that passes the new check also passes on older software, which still reads the byte as "do nothing", so the change could be made as a [soft fork](/glossary/soft-fork). Bitcoin Core enforces it from block 388,381, which was mined on December 14, 2015.

## What it is used for

- **Refunds.** Money held jointly with a service can carry a branch that returns it to its owner after a date. In BIP 65's example the user "is always able to spend their funds without the co-operation of the service by waiting for the expiry time".
- **Escrow with a backstop.** Two partners hold funds that need both signatures. BIP 65 adds a lawyer whose key works together with one partner's, but only after three months.
- **Freezing your own coins.** With the script above, "nobody will be able to spend the encumbered output until the provided expiry time".
- **Lightning.** In the Lightning specification, the script that holds a payment in flight has a timeout branch built on `<cltv_expiry> OP_CHECKLOCKTIMEVERIFY`. The [HTLC](/glossary/htlc-hashed-time-locked-contract) entry explains that contract.

## What to watch out for

CLTV sets a fixed point in time and cannot express a delay. A rule such as "30 days after this coin is confirmed" needs the other timelock opcode, [CheckSequenceVerify](/glossary/checksequenceverify-csv). Lightning uses that one for the wait on a node's own money after it closes a channel alone.

Heights and dates do not mix. A script that names a block height needs a transaction whose lock time is also a height, and a transaction has only one lock time. A coin locked to a height and a coin locked to a date therefore cannot be spent in the same transaction.

A lock set as a date opens a little late. Since BIP 113, nodes measure lock times against the median timestamp of the past 11 blocks, and that BIP says such transactions "take approximately an hour longer to confirm".

The lock has no override. If the number in a plain freeze script is wrong, nobody can move the coin before then, its owner included.

## Questions people ask

### What is CheckLockTimeVerify?

It is a Bitcoin Script opcode, written `OP_CHECKLOCKTIMEVERIFY` or CLTV, that makes a coin unspendable until a chosen block height or time. BIP 65 defined it, and nodes have enforced it since December 2015.

### What is a timelock in Bitcoin?

A timelock is a rule that stops bitcoin from being spent before a certain moment. Bitcoin has four. A transaction's lock time field and CLTV name a block height or a date. An input's sequence number and CheckSequenceVerify count from the moment the coin being spent was confirmed. The [time-locked contract](/glossary/time-locked-contract) entry sets them side by side.

### What is the difference between CLTV and nLockTime?

`nLockTime` is a field in a transaction and holds back that one transaction. A different transaction can still spend the same coin sooner. CLTV sits in the coin's script, so it applies to every transaction that tries to spend the coin. It passes only when the spending transaction's own lock time is at least the number in the script.

### What is the difference between CLTV and CSV?

CLTV sets an absolute deadline, a block height or a date fixed when the script is written. CheckSequenceVerify (CSV), from BIP 112, restricts a spend "based on the age of the output being spent", for example 30 days after the coin was confirmed. CSV took the next spare opcode, NOP3, and has been enforced since block 419,328, mined on July 4, 2016.

The [Lightning Routing](/rabbit-hole/lightning-routing) rabbit hole shows what happens when a payment runs into its timeout.

---
title: "Locktime"
slug: locktime
linkText:
  - "Locktime"
  - "nLocktime"
draft: false
updated: "2026-12-22"
shortDefinition: "A field in every Bitcoin transaction, written nLockTime in the code, that keeps the transaction out of blocks until a set block height or time has passed."
keyTakeaways:
  - "A number below 500,000,000 is read as a block height; a larger one as a Unix time"
  - "Zero means no lock, and the field is ignored when every input carries the highest sequence number"
  - "CLTV builds on it: the opcode makes a coin's script demand a lock time from the transaction that spends it"
sources:
  - { label: "Bitcoin Core 32.2 source - src/consensus/tx_verify.cpp, IsFinalTx: a transaction is final if nLockTime is 0, or is less than the block height or block time it is checked against; it is still final if all inputs' nSequence is SEQUENCE_FINAL (0xffffffff), 'in which case nLockTime is ignored'", url: "https://github.com/bitcoin/bitcoin/blob/v32.2/src/consensus/tx_verify.cpp" }
  - { label: "Bitcoin Core 32.2 source - src/script/script.h: 'Threshold for nLockTime: below this value it is interpreted as block number, otherwise as UNIX timestamp'; LOCKTIME_THRESHOLD is 500,000,000", url: "https://github.com/bitcoin/bitcoin/blob/v32.2/src/script/script.h" }
  - { label: "BIP 113 - Median time-past as endpoint for lock-time calculations: for lock-time checks the median of the last 11 blocks is used instead of the block's own timestamp", url: "https://github.com/bitcoin/bips/blob/master/bip-0113.mediawiki" }
  - { label: "Bitcoin Core 32.2 source - src/wallet/spend.cpp, 'Discourage fee sniping': the wallet sets nLockTime so that 'only the next block can include the transaction'", url: "https://github.com/bitcoin/bitcoin/blob/v32.2/src/wallet/spend.cpp" }
  - { label: "BIP 65 - OP_CHECKLOCKTIMEVERIFY, by Peter Todd: the opcode 'allows a transaction output to be made unspendable until some point in the future' by comparing a value in the script with the spending transaction's nLockTime", url: "https://github.com/bitcoin/bips/blob/master/bip-0065.mediawiki" }
  - { label: "Lightning specification - BOLT 3, HTLC-timeout and HTLC-success transactions: the lock time is 0 for HTLC-success and cltv_expiry for HTLC-timeout", url: "https://github.com/lightning/bolts/blob/master/03-transactions.md" }
relatedTerms:
  - absolute-locktime
  - bip-68-relative-locktime
  - bip-113
  - checklocktimeverify-cltv
  - checksequenceverify-csv
  - mtp-median-time-past
  - nsequence
  - payment-channel
  - time-locked-contract
  - transaction
liveWidget: ~
---

Locktime is a field in every Bitcoin [transaction](/glossary/transaction) that says when the transaction may first be included in a block. In Bitcoin's code and in the BIPs it is written `nLockTime`, and the two names mean the same thing. A block that includes a transaction before its lock has passed is invalid.

How the number is read:

- **0** means no lock. This is the ordinary case.
- **Below 500,000,000** it is a block height. The transaction can go into any block higher than that number.
- **500,000,000 or more** it is a time, in seconds since January 1, 1970 (Unix time). The transaction can go into a block once the clock Bitcoin uses for this purpose has passed it. That clock is the median of the previous 11 blocks' timestamps, not the time on the wall.

There is one exception. The field is ignored if every input of the transaction carries the highest possible sequence number (`0xffffffff`) in its [nSequence](/glossary/nsequence) field. Giving any input a lower number switches the lock on.

Where it is used:

- **In wallets, against fee sniping.** Bitcoin Core's wallet sets the lock time of each new transaction so that "only the next block can include the transaction". That removes part of a miner's reason to re-mine a recent block for its fees, an attack called [fee sniping](/glossary/fee-sniping).
- **In timed contracts.** [CHECKLOCKTIMEVERIFY](/glossary/checklocktimeverify-cltv) builds on the field. The opcode makes a coin's script demand that the transaction spending it carry a lock time at least as late as a set value, which is what keeps a coin locked until a date.
- **In Lightning.** The transaction that takes back an expired payment in a channel, called the HTLC-timeout transaction, carries the payment's expiry as its lock time.

Locktime is absolute: it names a block height or a moment. Waiting a set number of blocks after a coin confirms is a relative lock, which uses the [nSequence](/glossary/nsequence) field and [CSV](/glossary/checksequenceverify-csv). [Absolute Locktime](/glossary/absolute-locktime) sets the two side by side.

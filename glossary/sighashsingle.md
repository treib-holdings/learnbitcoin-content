---
title: "SIGHASH_SINGLE"
searchTitle: "SIGHASH_SINGLE: What It Signs and the SIGHASH_SINGLE Bug"
searchDescription: "SIGHASH_SINGLE signs a Bitcoin transaction's inputs and just one output. What it covers, what it is for, how rare it is, and the bug that signs the number 1."
slug: sighashsingle
draft: false
updated: "2026-12-21"
shortDefinition: "A signature type that covers a transaction's inputs and only one output, the one in the same position as the input being signed."
keyTakeaways:
  - "Signs every input and one output: the output at the same position as the signing input"
  - "Alone it still names every coin the transaction spends; leaving the inputs open as well takes SIGHASH_ANYONECANPAY"
  - "Used mostly in that combination, as in the HTLC transactions of Lightning's anchor channels"
  - "The bug: with no output in the matching position, the original signing code signs the number 1, and that signature can be reused against other coins of the same key"
  - "SegWit ties such a signature to one coin and Taproot rejects it; the original behaviour still applies to older kinds of coins"
sources:
  - { label: "Bitcoin Core source - src/script/interpreter.h, 'Signature hash types/flags': SIGHASH_ALL = 1, SIGHASH_NONE = 2, SIGHASH_SINGLE = 3, SIGHASH_ANYONECANPAY = 0x80", url: "https://github.com/bitcoin/bitcoin/blob/master/src/script/interpreter.h" }
  - { label: "Bitcoin Core source - src/script/interpreter.cpp, SignatureHash and CTransactionSignatureSerializer: for signatures outside SegWit version 0, 'Check for invalid use of SIGHASH_SINGLE', 'nOut out of range', return uint256::ONE; outputs at other positions are blanked ('Do not lock-in the txout payee at other indices as txin') and other inputs' sequence numbers are zeroed ('let the others update at will')", url: "https://github.com/bitcoin/bitcoin/blob/master/src/script/interpreter.cpp" }
  - { label: "Bitcoin Wiki - Contract (pages written by Mike Hearn), SIGHASH flags: with SIGHASH_SINGLE the inputs are signed but the sequence numbers are blanked, and the only output signed is the one at the same position as the input; 'I agree, as long as my output is what I want; I don't care about the others'", url: "https://en.bitcoin.it/wiki/Contract" }
  - { label: "BIP 143 - Transaction Signature Verification for Version 0 Witness Program, by Johnson Lau and Pieter Wuille (status Deployed): all sighash types commit to the amount being spent; for SINGLE with no output at the input's index, hashOutputs is zero, where the original algorithm used 0x0000......0001; hashSequence is zero when SINGLE is set", url: "https://github.com/bitcoin/bips/blob/master/bip-0143.mediawiki" }
  - { label: "BIP 341 - Taproot: SegWit version 1 spending rules, by Pieter Wuille, Jonas Nick and Anthony Towns (status Deployed): using SIGHASH_SINGLE without a corresponding output causes validation failure; the message commits to every input's nSequence and amount when SIGHASH_SINGLE is set without ANYONECANPAY", url: "https://github.com/bitcoin/bips/blob/master/bip-0341.mediawiki" }
  - { label: "Matt Corallo - bitcoin-development, Warning to rawtx creators: bug in SIGHASH_SINGLE (August 20, 2012): when the input's index is at or past the number of outputs, bitcoind 'signs the constant 1'; any future outputs to that public key could be stolen by anyone; the conclusion was to fix the raw transaction interface 'instead of creating a hardfork-risk or further complicating transaction verification'", url: "https://www.learnbitcoin.com/archive/t/2012/warning-to-rawtx-creators-bug-in-sighash-single#m-32b81b61" }
  - { label: "Peter Todd - bitcoin-development, The difficulty of writing consensus critical code: the SIGHASH_SINGLE bug (November 6, 2014): SignatureHash() returns 1 and the CHECKSIG code does not check for that condition; he found the bug independently after Matt Corallo; implementations that treated the case as an error would reject such blocks and be forked off the network", url: "https://www.learnbitcoin.com/archive/t/2014/the-difficulty-of-writing-consensus-critical-code-the-sighash-single-bug#m-74a17829" }
  - { label: "Johnson Lau - bitcoin-dev, Disallow insecure use of SIGHASH_SINGLE (May 31, 2018): such a signature 'commits to no output while users might think it commits to one'; in non-segwit scripts any UTXO of the same key could be stolen; 'It's restricted to only one UTXO in segwit, but it's still like a SIGHASH_NONE'; a pull request, number 13360, to make such signatures non-standard as a first step", url: "https://www.learnbitcoin.com/archive/t/2018/disallow-insecure-use-of-sighash-single#m-05d6da1f" }
  - { label: "Bitcoin Core pull request 13360 - [Policy] Reject SIGHASH_SINGLE with output out of bound, by Johnson Lau (opened May 31, 2018; closed August 13, 2020, not merged): it would have made SIGHASH_SINGLE without a matching output non-standard, as the first step toward a soft fork", url: "https://github.com/bitcoin/bitcoin/pull/13360" }
  - { label: "BOLT 5 - Recommendations for On-chain Transaction Handling, Generation of HTLC Transactions: with option_anchors, SIGHASH_SINGLE|SIGHASH_ANYONECANPAY must be used on the HTLC signatures received from the channel partner, 'as this allows HTLC transactions to be combined with other transactions'; the transactions have a zero fee and must be combined with other inputs", url: "https://github.com/lightning/bolts/blob/master/05-onchain.md" }
  - { label: "BOLT 3 - Bitcoin Transaction and Script Formats, HTLC-Timeout and HTLC-Success Transactions: one input and one output each; SIGHASH_SINGLE|SIGHASH_ANYONECANPAY is used when option_anchors applies to the commitment transaction", url: "https://github.com/lightning/bolts/blob/master/03-transactions.md" }
  - { label: "mainnet.observer - SigHash SINGLE chart: 'The SigHash SINGLE (0x03) signs all inputs but only exactly one output'; signatures with the SINGLE sighash per day", url: "https://mainnet.observer/charts/bitcoin-script-sighash-single/" }
  - { label: "mainnet.observer - SigHash SINGLE, daily data read December 21, 2026 (2025 total 1,100)", url: "https://mainnet.observer/csv/sigs_sighash_single_sum.csv" }
  - { label: "mainnet.observer - SigHash SINGLE | ACP, daily data read December 21, 2026 (2025 total 248,701)", url: "https://mainnet.observer/csv/sigs_sighash_single_acp_sum.csv" }
  - { label: "mainnet.observer - SigHash ALL, daily data read December 21, 2026 (2025 total 308,169,772; with the five other types, 310,498,544 signatures)", url: "https://mainnet.observer/csv/sigs_sighash_all_sum.csv" }
  - { label: "mainnet-observer source (0xB10C) - backend/src/stats.rs: the sighash counters are raised for ECDSA signatures only, by the last byte 0x01, 0x02, 0x03, 0x81, 0x82 or 0x83", url: "https://github.com/0xB10C/mainnet-observer/blob/master/backend/src/stats.rs" }
relatedTerms:
  - bitcoin-script
  - ecdsa-elliptic-curve-digital-signature-algorithm
  - sighash
  - sighashanyonecanpay
  - transaction
  - input-transaction-input
  - output-transaction-output
  - htlc-hashed-time-locked-contract
  - lightning-anchor-commitment
  - bip-143
  - bip-341
  - segwit-segregated-witness-bip-141
  - taproot
liveWidget: ~
---

`SIGHASH_SINGLE` is a way of signing a Bitcoin transaction in which the signature covers the transaction's inputs but only one of its outputs: the output in the same position as the input being signed. The other outputs are left out of the signature, so they can be changed or added without breaking it. It is rarely used, and it is best known for an old bug in which a signature with no matching output ends up signing the number 1 instead of the transaction.

## What it signs

Every signature in a transaction comes with a [sighash](/glossary/sighash) type that says which parts of the transaction it commits to. The usual type, `SIGHASH_ALL`, covers every input and every output. `SIGHASH_SINGLE`, value 3 in Bitcoin Core's source, changes the output side:

- **Outputs:** one, the output whose position matches the signing input's. An input in second place signs the second output.
- **Inputs:** all of them. The signature still names every coin the transaction spends.

The Bitcoin Wiki's page on contracts sums up what the signer is saying: "I agree, as long as my output is what I want; I don't care about the others."

The fine print differs between signature formats. The original one leaves the other inputs' sequence numbers unsigned, SegWit's (BIP 143) also signs the amount of the coin being spent, and Taproot's (BIP 341) signs every input's amount and sequence number.

Leaving the inputs open takes a second flag. Combined with [SIGHASH_ANYONECANPAY](/glossary/sighashanyonecanpay), the signature covers one input and one output and nothing else in either list.

## What it is used for

Mostly that combination, going by the 2025 count below. A signature over one input and its matching output is a self-contained pair that other inputs and outputs can be placed around.

Lightning is the everyday example. In channels with [anchor outputs](/glossary/lightning-anchor-commitment), each [HTLC](/glossary/htlc-hashed-time-locked-contract) transaction is signed in advance by the channel partner with `SIGHASH_SINGLE|SIGHASH_ANYONECANPAY` and carries no fee. BOLT 5 gives the reason for the type: it "allows HTLC transactions to be combined with other transactions". Whoever broadcasts one adds an input to pay the fee.

Used alone, the type leaves everything beyond the one signed output unprotected by that signature.

## The SIGHASH_SINGLE bug

A transaction can have more inputs than outputs, so a third input may have no third output to sign.

Bitcoin's original signing code treated that case as an error and returned the number 1 where the hash of the transaction should have been. The code that checks signatures never tested for the error. Matt Corallo warned developers on August 20, 2012 that in this situation the software "doesn't sign anything useful, it signs the constant 1."

A signature over the number 1 is tied to no transaction, so anyone who has seen it can use it again against other coins locked to the same key. In Corallo's words, "any future outputs to the public key which created the signature would be immediately steal-able by anyone."

The behaviour could not simply be deleted, because every node has to agree on which transactions are valid. Peter Todd, who found the bug independently after Corallo, wrote in 2014 that software which treated the case as an error would reject blocks that everyone else accepted, and be "forked off the network." The conclusion Corallo reported in 2012 was to have the raw-transaction interface refuse to make such transactions and to leave the validation rule alone, since changing it risked splitting the network.

Later signature formats dealt with it for new kinds of coins:

- **SegWit (BIP 143)** hashes the usual fields with zeros where the missing output would go. The signature is tied to one coin again, although it still covers no output. Johnson Lau, co-author of BIP 143, wrote in 2018: "It's restricted to only one UTXO in segwit, but it's still like a SIGHASH_NONE."
- **Taproot (BIP 341)** makes such a signature invalid. Its list of things that fail validation includes `SIGHASH_SINGLE` used without a "corresponding output".

For coins in the original formats the behaviour remains. The line that returns 1 is still in Bitcoin Core, under the comment "Check for invalid use of SIGHASH_SINGLE". A pull request Lau opened in 2018 to make such signatures non-standard, as a first step toward removing them, was closed in 2020 without being merged.

## Questions people ask

### What does SIGHASH_SINGLE sign?

It signs all of the transaction's inputs and one output, the one in the same position as the input being signed. The other outputs are not covered and can be changed.

### What is the SIGHASH_SINGLE bug?

If an input signed with SIGHASH_SINGLE has no output in the matching position, Bitcoin's original signature code signs the number 1 instead of the transaction. Such a signature can be reused to take other coins locked to the same key. SegWit limits it to one coin and Taproot rejects it, but the original behaviour still applies to older kinds of coins.

### What is SIGHASH_SINGLE used for?

In 2025 it was nearly always paired with SIGHASH_ANYONECANPAY, to sign one input and one output that others can build a transaction around. Lightning's anchor channels sign HTLC transactions this way so that a fee can be added when they are broadcast.

### How common is SIGHASH_SINGLE?

Rare. [mainnet.observer](https://mainnet.observer/charts/bitcoin-script-sighash-single/) counts how many ECDSA signatures in each day's blocks carry each sighash type (Taproot's Schnorr signatures are not in the count). By its figures for 2025, 1,100 signatures used SIGHASH_SINGLE alone and 248,701 used it with SIGHASH_ANYONECANPAY, out of roughly 310 million.

The [SIGHASH](/glossary/sighash) entry sets the types side by side, and the [UTXOs](/rabbit-hole/utxos) rabbit hole explains the inputs and outputs they choose between.

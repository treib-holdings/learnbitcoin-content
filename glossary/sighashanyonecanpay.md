---
title: "SIGHASH_ANYONECANPAY"
searchTitle: "SIGHASH_ANYONECANPAY: What It Signs and What It Is For"
searchDescription: "SIGHASH_ANYONECANPAY makes a Bitcoin signature cover only its own input, so others can add theirs. The three combinations, the real uses, and the risks."
slug: sighashanyonecanpay
draft: false
updated: "2026-12-21"
shortDefinition: "A signature flag that makes a Bitcoin signature cover only its own input, so other people can add inputs to the transaction without breaking it."
keyTakeaways:
  - "A normal signature (SIGHASH_ALL) covers every input and every output; this flag narrows the input side to the signer's own coin"
  - "It is a modifier (0x80) combined with ALL, NONE or SINGLE, and those decide what is signed on the output side"
  - "ALL with ANYONECANPAY fixes every output; NONE with ANYONECANPAY fixes none and lets whoever holds the signature send the coin anywhere"
  - "Lightning's anchor channels sign HTLC transactions with SINGLE and ANYONECANPAY so that the fee can be added when they are broadcast"
  - "Rare: under 1 percent of the ECDSA signatures that mainnet.observer counted in 2025"
sources:
  - { label: "Bitcoin Core source - src/script/interpreter.h, 'Signature hash types/flags': SIGHASH_ALL = 1, SIGHASH_NONE = 2, SIGHASH_SINGLE = 3, SIGHASH_ANYONECANPAY = 0x80, with SIGHASH_OUTPUT_MASK = 3 and SIGHASH_INPUT_MASK = 0x80", url: "https://github.com/bitcoin/bitcoin/blob/master/src/script/interpreter.h" }
  - { label: "Bitcoin Core source - src/script/interpreter.cpp, CTransactionSignatureSerializer and SignatureHash: 'In case of SIGHASH_ANYONECANPAY, only the input being signed is serialized', and the count of inputs written into the signed data is then 1", url: "https://github.com/bitcoin/bitcoin/blob/master/src/script/interpreter.cpp" }
  - { label: "Bitcoin Wiki - Contract (pages written by Mike Hearn), SIGHASH flags and Example 3, Assurance contracts: the flags have two parts, a mode and the ANYONECANPAY modifier; 'When set, only that input is signed and the other inputs can be anything'; pledges signed with SIGHASH_ALL | SIGHASH_ANYONECANPAY, each with the output set to the full target, are merged once enough have been collected", url: "https://en.bitcoin.it/wiki/Contract" }
  - { label: "BIP 143 - Transaction Signature Verification for Version 0 Witness Program, by Johnson Lau and Pieter Wuille (status Deployed): with ANYONECANPAY set, hashPrevouts and hashSequence are zero; all sighash types commit to the amount being spent by the signed input; SINGLE with ANYONECANPAY does not commit to the input index", url: "https://github.com/bitcoin/bips/blob/master/bip-0143.mediawiki" }
  - { label: "BIP 341 - Taproot: SegWit version 1 spending rules, by Pieter Wuille, Jonas Nick and Anthony Towns (status Deployed): the valid hash_type values are 0x00, 0x01, 0x02, 0x03, 0x81, 0x82 and 0x83; with ANYONECANPAY the message holds this input's outpoint, amount, scriptPubKey and nSequence in place of the hashes over all inputs", url: "https://github.com/bitcoin/bips/blob/master/bip-0341.mediawiki" }
  - { label: "BOLT 5 - Recommendations for On-chain Transaction Handling, Generation of HTLC Transactions: with option_anchors, SIGHASH_SINGLE|SIGHASH_ANYONECANPAY must be used on the HTLC signatures received from the channel partner, the transactions 'have a zero fee and MUST be combined with other inputs to arrive at a reasonable fee', and the local signature must use SIGHASH_ALL, 'otherwise anyone can attach additional inputs and outputs to the tx'", url: "https://github.com/lightning/bolts/blob/master/05-onchain.md" }
  - { label: "BOLT 3 - Bitcoin Transaction and Script Formats, HTLC-Timeout and HTLC-Success Transactions: one input and one output each; SIGHASH_SINGLE|SIGHASH_ANYONECANPAY is used when option_anchors applies to the commitment transaction", url: "https://github.com/lightning/bolts/blob/master/03-transactions.md" }
  - { label: "BOLT 2 - Peer Protocol for Channel Management, commitment_signed: the message carries one htlc_signature for every HTLC transaction", url: "https://github.com/lightning/bolts/blob/master/02-peer-protocol.md" }
  - { label: "BIP 174 - Partially Signed Bitcoin Transaction Format, by Ava Chow (status Deployed), Data Signers Check For: if a sighash type is provided the signer must check that it is acceptable and fail if it is not; if none is provided the signer should sign using SIGHASH_ALL", url: "https://github.com/bitcoin/bips/blob/master/bip-0174.mediawiki" }
  - { label: "BIP 118 - SIGHASH_ANYPREVOUT for Taproot Scripts, by Christian Decker and Anthony Towns (status Draft, read December 21, 2026): SIGHASH_ALL and SIGHASH_ANYONECANPAY signatures prevent replay by committing to one or more inputs; an ANYPREVOUT digest is calculated as if ANYONECANPAY was set, except that the outpoint is not included", url: "https://github.com/bitcoin/bips/blob/master/bip-0118.mediawiki" }
  - { label: "mainnet.observer - SigHash ALL | ACP, signatures with the ALL | ANYONECANPAY sighash per day, daily data read December 21, 2026 (2025 total 2,043,377)", url: "https://mainnet.observer/csv/sigs_sighash_all_acp_sum.csv" }
  - { label: "mainnet.observer - SigHash SINGLE | ACP, daily data read December 21, 2026 (2025 total 248,701)", url: "https://mainnet.observer/csv/sigs_sighash_single_acp_sum.csv" }
  - { label: "mainnet.observer - SigHash NONE | ACP, daily data read December 21, 2026 (2025 total 35,120)", url: "https://mainnet.observer/csv/sigs_sighash_none_acp_sum.csv" }
  - { label: "mainnet.observer - SigHash ALL, daily data read December 21, 2026 (2025 total 308,169,772; with the five other types, 310,498,544 signatures)", url: "https://mainnet.observer/csv/sigs_sighash_all_sum.csv" }
  - { label: "mainnet-observer source (0xB10C) - backend/src/stats.rs: the sighash counters are raised for ECDSA signatures only, by the last byte 0x01, 0x02, 0x03, 0x81, 0x82 or 0x83", url: "https://github.com/0xB10C/mainnet-observer/blob/master/backend/src/stats.rs" }
relatedTerms:
  - bitcoin-script
  - ecdsa-elliptic-curve-digital-signature-algorithm
  - sighash
  - sighashsingle
  - transaction
  - input-transaction-input
  - output-transaction-output
  - htlc-hashed-time-locked-contract
  - lightning-anchor-commitment
  - fee-bumping
  - anyprevout
  - psbt
  - bip-143
  - bip-341
liveWidget: ~
---

`SIGHASH_ANYONECANPAY` is a flag on a Bitcoin signature that limits the signature to one input, the one it sits in. An ordinary signature covers every input of a transaction, so nobody can add a coin to it or take one out afterwards. With this flag the signer approves spending their own coin and leaves the rest of the input list open, so other people can add inputs of their own without breaking the signature.

## How it fits with the other sighash types

Every signature in a transaction comes with a [sighash](/glossary/sighash) type, a one-byte code that says which parts of the transaction the signature commits to. Bitcoin Core's source lists the values: `SIGHASH_ALL` is 1, `SIGHASH_NONE` is 2, `SIGHASH_SINGLE` is 3 and `SIGHASH_ANYONECANPAY` is 0x80.

The first three choose which outputs are signed. `SIGHASH_ANYONECANPAY` is a separate setting about the inputs, and it is combined with one of the three. The Bitcoin Wiki's page on contracts, written by Mike Hearn, calls it a modifier: "When set, only that input is signed and the other inputs can be anything."

That gives three combinations:

- **ALL with ANYONECANPAY** (byte 0x81) signs this input and every output. Others may add inputs, but nobody can change where the money goes.
- **NONE with ANYONECANPAY** (0x82) signs this input and no output at all.
- **SINGLE with ANYONECANPAY** (0x83) signs this input and the one output in the same position. Other inputs and outputs can be added around the pair.

Each signature has its own type, so one transaction can mix them.

## What it is used for

**Crowdfunding.** The textbook case is the assurance contract on the Bitcoin Wiki, where a project is paid only if enough people pledge. Each backer signs a transaction that spends some of their coins to the project's address with `SIGHASH_ALL | SIGHASH_ANYONECANPAY`, and sets the output to the full target amount. A pledge cannot be mined alone, because it pays out more than it puts in. Once the pledges add up to the target they are merged into one valid transaction.

**Fees on Lightning.** Lightning channel partners sign certain transactions for each other in advance, before anyone knows what fee they will need. In channels with [anchor outputs](/glossary/lightning-anchor-commitment) (`option_anchors` in the specification), the partner's signature on each [HTLC](/glossary/htlc-hashed-time-locked-contract) transaction is made with `SIGHASH_SINGLE|SIGHASH_ANYONECANPAY`, and the transaction's one input and one output have the same value. BOLT 5 spells out the result: "they have a zero fee and MUST be combined with other inputs to arrive at a reasonable fee." Whoever broadcasts the transaction adds a coin of their own to pay the going rate.

## Is it safe?

ALL with ANYONECANPAY is the cautious one. The outputs are fixed, so the signer's coin can only go where the signer agreed, and all that stays open is who else pays in.

NONE with ANYONECANPAY signs one coin and nothing about where it goes. If the coin needs no other signature, whoever holds that one can build a transaction that sends the coin anywhere, to themselves included.

SINGLE with ANYONECANPAY protects one output and leaves the rest open. That is why BOLT 5 has the channel's own side sign the same HTLC transaction with `SIGHASH_ALL`: "otherwise anyone can attach additional inputs and outputs to the tx."

None of the three lets a signature be reused on a different coin, because the coin being spent is part of what is signed (the old SIGHASH_SINGLE bug aside). A proposed type that would drop even that, [SIGHASH_ANYPREVOUT](/glossary/anyprevout), is a draft (BIP 118) and not part of Bitcoin.

Ordinary payments use none of this. BIP 174, the [PSBT](/glossary/psbt) standard, tells a signer that is asked for a particular sighash type to check that it is acceptable and to refuse if it is not.

## How often it appears

Rarely. [mainnet.observer](https://mainnet.observer/charts/bitcoin-script-sighash-anyonecanpay-all/) counts how many ECDSA signatures in each day's blocks carry each sighash type (Taproot's Schnorr signatures are not in the count). In 2025, about 2.3 million signatures out of roughly 310 million carried the flag, which is under 1 percent, and about 2 million of those were ALL with ANYONECANPAY.

## Questions people ask

### What does SIGHASH_ANYONECANPAY do?

It makes a signature cover only the input it belongs to, instead of every input in the transaction. Other inputs can then be added or changed without invalidating that signature.

### How is ANYONECANPAY combined with ALL, NONE and SINGLE?

It is one bit, 0x80, added to one of the three, which gives the bytes 0x81, 0x82 and 0x83. The signature then covers its own input and, in that order, every output, no output, or the one output in the same position.

### What is SIGHASH_ANYONECANPAY used for?

Transactions that several people fund without all signing the same thing. The textbook case is a crowdfunding pledge that becomes spendable only when enough other pledges join it. On Lightning, HTLC transactions in anchor channels are signed this way so that a fee can be attached when they are broadcast.

### Is it safe to sign with SIGHASH_ANYONECANPAY?

With ALL, the outputs are fixed and the only open question is who else pays in. With NONE, the signature lets whoever holds it decide where the coin goes. With SINGLE, only one output is protected. A request to sign with any of them deserves a second look.

The sibling flag and its bug are covered under [SIGHASH_SINGLE](/glossary/sighashsingle), and the [UTXOs](/rabbit-hole/utxos) rabbit hole explains the inputs and outputs these flags choose between.

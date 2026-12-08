---
title: "One-Time Signature (Lamport, Winternitz)"
slug: one-time-signature
linkText:
  - "one-time signature"
  - "one-time signatures"
  - "Lamport signature"
  - "Lamport signatures"
  - "Winternitz signature"
  - "Winternitz signatures"
  - "WOTS"
draft: false
published: "2026-12-08"
shortDefinition: "A signature built from hashes that is safe to use once per key and no more. Lamport's 1979 scheme signs by revealing secrets; Winternitz's shrinks it by hashing in chains. One-time signatures are the building blocks of every hash-based signature scheme, SHRINCS included."
keyTakeaways:
  - "Signing reveals part of the private key, so each key pair can sign exactly one message. Sign two and a forger can combine what you revealed"
  - "Lamport's version (1979) signs each bit by revealing a secret or keeping it. Simple, and large"
  - "Winternitz's version, described in Ralph Merkle's 1979 paper, hashes each secret in a chain so one value can sign several bits. It cut the size by a factor of about 4 to 8"
  - "A Merkle tree turns many one-time keys into one reusable public key. That is how XMSS, SLH-DSA and SHRINCS are built"
  - "Bitcoin has no one-time signature opcode. The published experiments in Bitcoin Script either need OP_CAT or lean on quirks of ECDSA"
sources:
  - { label: "Leslie Lamport - Constructing Digital Signatures from a One Way Function (SRI International, report CSL-98, October 18, 1979; on Microsoft Research's site): the signer publishes the one-way-function values of 40 keys and signs one document by revealing 20 of them", url: "https://www.microsoft.com/en-us/research/publication/constructing-digital-signatures-one-way-function/" }
  - { label: "Ralph Merkle - A Certified Digital Signature (written in 1979; the author's own copy, PDF): the Lamport-Diffie one time signature; Robert Winternitz's improvement, which 'trades time for space' and cuts the size by a factor of about 4 to 8; why a checksum is needed; tree signatures", url: "https://www.ralphmerkle.com/papers/Certified1979.pdf" }
  - { label: "RFC 8391 - XMSS: eXtended Merkle Signature Scheme (May 2018): WOTS+, the Winternitz one-time signature used in XMSS, and its chaining function", url: "https://www.rfc-editor.org/rfc/rfc8391" }
  - { label: "NIST SP 800-208 - Recommendation for Stateful Hash-Based Signature Schemes (October 2020), section 1.2: two signatures from the same one-time key make forgery feasible", url: "https://csrc.nist.gov/pubs/sp/800/208/final" }
  - { label: "SHRINCS draft BIP (text as of December 8, 2026): WOTS+C in the stateful path and WOTS-TW in the stateless one", url: "https://github.com/SHRINCS/shrincs-bip/blob/main/SHRINCS.md" }
  - { label: "conduition - OP_CAT Enables Winternitz Signatures (bitcoin-dev list, June 8, 2025): a Winternitz signature checked in Bitcoin Script with OP_CAT, using SHA256 hash chains of length 16; Jeremy Rubin's earlier Lamport version", url: "https://www.learnbitcoin.com/archive/t/2025/op-cat-enables-winternitz-signatures#m-390cc887" }
  - { label: "Ethan Heilman - Signing a Bitcoin Transaction with Lamport Signatures (no changes needed) (bitcoin-dev list, April 29, 2024): a scheme for today's Bitcoin, offered as preliminary work and not for real funds", url: "https://www.learnbitcoin.com/archive/t/2024/signing-a-bitcoin-transaction-with-lamport-signatures-no-changes-needed#m-945222b2" }
relatedTerms:
  - hash-based-signature
  - shrincs
  - stateful-and-stateless-signatures
  - slh-dsa-sphincs-plus
  - hash
  - merkle-tree-merkle-root
  - nonce-reuse
  - post-quantum-bitcoin
  - script
liveWidget: ~
---

A one-time signature is a digital signature made from a [hash function](/glossary/hash) alone, with one catch: each key can sign exactly one message. It is the oldest kind of [hash-based signature](/glossary/hash-based-signature) and the part all the others are built from.

**The simplest version.** The idea dates from the 1970s and rests on one observation. If you publish the hash of a secret, you are the only person who can later produce the secret. Ralph Merkle's 1979 paper, which calls the scheme the Lamport-Diffie one time signature and cites Diffie and Hellman's 1976 paper for it, builds on exactly that: whoever computed the hash is the only one who knows what went into it.

So to sign a single bit, a yes or a no:

1. Pick a secret number and publish its hash. That hash is your public key.
2. To say yes, reveal the secret. To say no, keep it.

Anyone can hash what you revealed and check it against the public key. To sign a longer message, use many secrets.

On its own that has a flaw, which Merkle's paper spells out: whoever receives the signature can drop a secret and claim a yes was a no. The fix is to make every valid signature reveal the same number of secrets, so that none can be dropped. One way signs each bit together with its opposite. Leslie Lamport's report of October 1979 does it by publishing the hashes of 40 secrets and signing a document with exactly 20 of them, the 20 the document picks out.

**Why only once.** Signing gives away part of the private key. After one signature that does no harm, because the revealed secrets fit only that message. Sign a second message with the same key and more secrets are out, and a forger can mix the two sets to sign something you never saw. NIST's guidance says that with two signatures from one key "it would become computationally feasible for that attacker to forge signatures on arbitrary messages".

**Winternitz's trick.** Lamport's scheme is big: one secret per bit, more or less. Merkle's paper credits Robert Winternitz, of Stanford's mathematics department, with a way to shrink it. Do not hash the secret once. Hash it many times in a row, say 16, and publish the end of the chain. One chain can then sign a number from 0 to 15, four bits in place of one: to sign the number 9, reveal the value nine steps along. Anyone can hash it the remaining seven times and arrive at the public key.

There is a hole, which the paper points out. Anyone who sees the value at step nine can hash it once more and claim you signed 10. The fix is a checksum signed alongside the message, arranged so that raising any digit forces another digit down, which a forger cannot do. Merkle's summary of the bargain: "Winternitz's method trades time for space". Signatures get several times smaller and take more hashing to make and check.

The Winternitz schemes in use today, WOTS+ and its relatives, are refinements of that design.

**From one signature to many.** A key that signs once is not much use on its own. The answer, also Merkle's, is a tree: make thousands of one-time keys, hash them together in pairs up to a single root, and publish the root. Each signature then carries one one-time signature plus the short path from its leaf to the root. See [Merkle tree](/glossary/merkle-tree-merkle-root). Keeping track of which leaves are used is the "state" in [stateful and stateless signatures](/glossary/stateful-and-stateless-signatures).

**In Bitcoin.**

- **Inside the proposals.** [SHRINCS](/glossary/shrincs), the hash-based scheme drafted for Bitcoin, is built largely from Winternitz signatures: one variant in its compact path and another, alongside other hash-based parts, in its fallback path.
- **In Script today.** Bitcoin has no opcode that checks a one-time signature. Researchers have shown they can be checked with Script if the disabled opcode OP_CAT were restored: a Winternitz version posted in June 2025 used hash chains of length 16. A 2024 post described a Lamport-style scheme that should need no changes at all, by leaning on quirks of today's signatures. Its author had not tested it, called it "very preliminary work" and warned against using it for anything but a bounty.
- **Why they are not simply used as they are.** A bitcoin address is often paid more than once and sometimes spent from more than once. A bare one-time key would make every such reuse dangerous. That is why the proposals wrap them in trees.

A similar danger exists in today's signatures, where signing twice with the same random number gives away the key. See [nonce reuse](/glossary/nonce-reuse).

**Read it:** [Merkle's paper](https://www.ralphmerkle.com/papers/Certified1979.pdf) explains the Lamport and Winternitz schemes with worked examples, and [Lamport's report](https://www.microsoft.com/en-us/research/publication/constructing-digital-signatures-one-way-function/) is eight pages.

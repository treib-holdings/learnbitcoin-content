---
title: "Quorum Signatures"
searchTitle: "What Is a Threshold Signature? FROST vs Multisig and MuSig2"
searchDescription: "A threshold signature lets any t of n key holders sign as one. How FROST works, how it differs from multisig and MuSig2, and what the setup costs."
slug: quorum-signatures
draft: false
updated: "2026-12-21"
shortDefinition: "This glossary's label for threshold signatures: any set number of a group's members, such as 2 of 3, jointly produce one ordinary signature."
keyTakeaways:
  - "\"Quorum signatures\" is this glossary's label; the usual name is threshold signatures"
  - "Any t of the n members who hold a share of the key can sign together, and the result is one signature under one public key"
  - "Script multisig shows several keys and signatures on the blockchain; a threshold signature shows one of each"
  - "MuSig2 needs every member to sign (n-of-n); FROST is the scheme for t-of-n"
  - "The price is a setup before any coins can be received, two rounds of messages per signature, and one-time secrets that must never be reused"
sources:
  - { label: "BIP-445 (Draft as of October 2026) - FROST Signing Protocol for BIP340 Signatures", url: "https://github.com/siv2r/bip-frost-signing" }
  - { label: "BIP 445 - FROST Signing Protocol for BIP340 Signatures, by Sivaram Dhakshinamoorthy (the copy in the BIPs repository; its header reads 'Status: Draft'): any t participants can produce a Schnorr signature 'indistinguishable from a signature produced by a single signer'; unforgeable as long as fewer than t are compromised; RFC 9591's signatures 'are incompatible with BIP340 Schnorr signatures'; key generation is out of scope, left to a trusted dealer or a protocol such as ChillDKG; reusing a secret one-time number 'can enable secret-share recovery'", url: "https://github.com/bitcoin/bips/blob/master/bip-0445.md" }
  - { label: "RFC 9591 - The Flexible Round-Optimized Schnorr Threshold (FROST) Protocol for Two-Round Schnorr Signatures (IRTF, June 2024): the signing key is Shamir secret-shared among the participants; commitments in the first round, signature shares in the second, aggregated by a Coordinator that 'is not trusted with any private information'; Appendix C, key generation by a trusted dealer", url: "https://www.rfc-editor.org/rfc/rfc9591.txt" }
  - { label: "Chelsea Komlo and Ian Goldberg - FROST: Flexible Round-Optimized Schnorr Threshold Signatures (Cryptology ePrint Archive, paper 2020/852, received July 12, 2020; published at Selected Areas in Cryptography 2020): threshold signatures 'require cooperation among a threshold number of signers each holding a share of a common private key'", url: "https://eprint.iacr.org/2020/852" }
  - { label: "Bitcoin Optech - Threshold signature (topic page): verified 'using only a single public key and a single signature'; script multisig requires providing k signatures and n public keys on the chain; smaller transactions and lower fees; 'nobody can tell which of the parties signed'; signer privacy is a problem for schemes that want third-party auditability of which parties signed; a table comparing scripted multisig, scriptless multisignatures and threshold signatures", url: "https://bitcoinops.org/en/topics/threshold-signature/" }
  - { label: "BIP 327 - MuSig2 for BIP340-compatible Multi-Signatures, by Jonas Nick, Tim Ruffing and Elliott Jin: signing requires interaction between all signers; 'MuSig2 is a n-of-n multi-signature scheme and not a t-of-n threshold-signature scheme'", url: "https://github.com/bitcoin/bips/blob/master/bip-0327.mediawiki" }
  - { label: "BIP 340 - Schnorr Signatures for secp256k1, section Multisignatures and Threshold Signatures: k-of-n threshold signatures 'ensure that any subset of size k of the set of n signers can sign but no subset of size less than k can produce a valid Schnorr signature'; FROST is named among the schemes", url: "https://github.com/bitcoin/bips/blob/master/bip-0340.mediawiki" }
  - { label: "BIP 342 - Validation of Taproot Scripts, rationale for OP_CHECKSIGADD: multisig policies can also be realized with threshold signatures, with outputs and inputs indistinguishable from single-key payments, 'but at the cost of needing an interactive protocol (and associated backup procedures) before determining the address to send to'", url: "https://github.com/bitcoin/bips/blob/master/bip-0342.mediawiki" }
  - { label: "ChillDKG: Distributed Key Generation for FROST - draft BIP by Tim Ruffing, Jonas Nick and others (discussion opened on the bitcoin-dev list on July 8, 2024): a trusted dealer 'constitutes a single point of failure: a compromised dealer can forge signatures arbitrarily'; a distributed key generation session by all participants avoids the need for a dealer", url: "https://github.com/BlockstreamResearch/bip-frost-dkg" }
  - { label: "LearnBitcoin - How Taproot Actually Works (rabbit hole): the verification equation is linear, so several signers can add up their partial signatures to get one signature; reusing a nonce leaks the private key; block 709,632 arrived on November 14, 2021 and the Taproot rules were live", url: "https://www.learnbitcoin.com/rabbit-hole/how-taproot-works" }
relatedTerms:
  - hdm-multi-signature-hd-wallet
  - hierarchical-multisig
  - interactive-multi-sig
  - m-n
  - mono-signature
  - musig
  - musig2
  - partial-signature
  - psbt
  - multisig
  - key-aggregation
  - key-generation-ceremony
  - key-split
  - shamir-secret-sharing
  - schnorr-signature
  - signature-aggregation
  - taproot
  - nonce-reuse
liveWidget: ~
---

"Quorum signatures" is this glossary's label for what cryptographers and Bitcoin developers call threshold signatures. A group holds one signing key in pieces, and any set number of its members, such as 2 of 3, can sign together. The result is a single ordinary signature under a single public key, so on the blockchain the payment looks as if one person signed it. The threshold scheme being specified for Bitcoin is called FROST.

## How a threshold signature works

A setup leaves the group with one shared public key and each member with a secret share of the matching private key, split by [Shamir's secret sharing](/glossary/shamir-secret-sharing). Either a trusted dealer creates the key and hands out the shares, or the members run a distributed key generation (DKG) protocol among themselves, which needs no dealer.

Signing with FROST takes two rounds of messages. First, each signer picks fresh one-time secret numbers and sends out public commitments to them. Then each signer uses its own share to compute a [partial signature](/glossary/partial-signature), and a coordinator adds these into the final signature. The coordinator holds no secret. By RFC 9591 it "is not trusted with any private information".

The key shares are never brought together. With a split seed backup, by contrast, the pieces have to be reunited on one device, which holds the whole secret while it signs.

## Threshold signatures, multisig and MuSig2

| | Script [multisig](/glossary/multisig) | [MuSig2](/glossary/musig2) | Threshold signature |
|---|---|---|---|
| Who must sign | Any t of n | All n | Any t of n |
| Public keys on the blockchain | n | 1 | 1 |
| Signatures on the blockchain | t | 1 | 1 |

Ordinary multisig is written in Bitcoin's script language, so a 2-of-3 spend shows three public keys and two signatures. A threshold signature needs one of each, however many people are involved. So does MuSig2, which requires every member to sign.

## What it buys

- **Lower fees.** One key and one signature take less block space than several.
- **Privacy.** Optech notes that "nobody can tell which of the parties signed (or even that multiple parties needed to sign in the first place)".
- **Room for loss and theft.** Any t members can still sign after other shares are lost, and a thief has to compromise t of them to forge a signature.

## What to watch out for

- **The setup.** BIP 342 gives the price as "needing an interactive protocol (and associated backup procedures) before determining the address to send to". No receiving address exists until that is done. A dealer who creates the key is a single point of failure. The ChillDKG proposal warns that "a compromised dealer can forge signatures arbitrarily".
- **One-time secrets.** The secret numbers from the first round must be random and never used twice. BIP 445 warns that reusing one "can enable secret-share recovery", the same failure as [nonce reuse](/glossary/nonce-reuse) in ordinary signatures.
- **No record of who signed.** A group that needs an audit trail has to keep one by other means.

## FROST and where it stands

The active protocol in Bitcoin land is FROST (Flexible Round-Optimized Schnorr Threshold), with serious implementation work in 2024-2026. Chelsea Komlo and Ian Goldberg published it in 2020, and the Internet Research Task Force issued a specification, RFC 9591, in June 2024.

Bitcoin cannot use the RFC as written. BIP 445 explains that its signatures "are incompatible with BIP340 Schnorr signatures", the format Taproot uses. BIP 445 is the version for Bitcoin. It covers signing only and leaves key generation to a trusted dealer or a separate protocol such as ChillDKG.

Federations and institutional custody are the natural users of threshold Schnorr, though as of October 2026 FROST's Bitcoin spec, BIP 445, is still a draft.

## Questions people ask

### What is a threshold signature?

It is a signature made jointly by a minimum number of a group's members, written t-of-n, as in 2-of-3. Each member holds a share of one private key. Any t of them can produce a signature that checks against the group's single public key, and no smaller group can.

### What is the difference between a threshold signature and multisig?

Multisig is enforced by the coin's script, and spending shows every public key and each signature used. A threshold signature shares one key among the group, so spending shows one key and one signature. Multisig cosigners can sign in their own time, while threshold signers have to run a live protocol together.

### What is the difference between MuSig2 and FROST?

Both give a group one Schnorr signature. BIP 327 states that MuSig2 "is a n-of-n multi-signature scheme and not a t-of-n threshold-signature scheme", so every member must take part in every signature. FROST is t-of-n, and any t members are enough.

### Is FROST part of Bitcoin?

FROST needs no change to Bitcoin's rules, because nodes only ever see an ordinary [Schnorr signature](/glossary/schnorr-signature), the kind Taproot outputs have accepted since November 2021. What is unfinished is the standard that lets different wallets run it together. As of October 2026 FROST's Bitcoin spec, BIP 445, is still a draft.

[How Taproot Actually Works](/rabbit-hole/how-taproot-works) shows why Schnorr signatures from several signers can be summed into one, and [Multisig and Inheritance](/rabbit-hole/multisig-and-inheritance) follows an ordinary two-of-three multisig wallet.

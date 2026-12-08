---
title: "Hash-Based Signature"
slug: hash-based-signature
linkText:
  - "hash-based signature"
  - "hash-based signatures"
  - "hash-based signature scheme"
draft: false
published: "2026-12-08"
shortDefinition: "A digital signature built from nothing but a hash function. If the hash holds, the signature holds, and that includes against a quantum computer. The price is size: hundreds to thousands of bytes where a Schnorr signature takes 64."
keyTakeaways:
  - "Built only from a hash function such as SHA256, which Bitcoin already relies on for mining, addresses and the chain itself"
  - "Shor's algorithm, the quantum attack on Bitcoin's elliptic-curve signatures, does not apply to hash functions"
  - "The classic method is from 1979: Leslie Lamport showed how to sign one document with a one way function. Ralph Merkle's trees let one public key stand for many such one-time keys"
  - "The trade is size. NIST's standardized scheme, SLH-DSA, makes signatures of 7,856 bytes at its smallest setting; a Schnorr signature is 64 bytes"
  - "Much of Bitcoin's post-quantum work has focused on this family. SHRINCS is the draft built for Bitcoin"
sources:
  - { label: "Leslie Lamport - Constructing Digital Signatures from a One Way Function (SRI International, Computer Science Laboratory, report CSL-98, October 18, 1979; on Microsoft Research's site): the method, in which the signer publishes the one-way-function values of 40 keys and signs one document by revealing 20 of them", url: "https://www.microsoft.com/en-us/research/publication/constructing-digital-signatures-one-way-function/" }
  - { label: "RFC 8554 - Leighton-Micali Hash-Based Signatures (April 2019): the work of Lamport, Diffie, Winternitz and Merkle; hash-based signatures 'would still be secure even if it proves feasible for an attacker to build a quantum computer'", url: "https://www.rfc-editor.org/rfc/rfc8554" }
  - { label: "RFC 8391 - XMSS: eXtended Merkle Signature Scheme (May 2018): a tree scheme built on the Winternitz one-time signature", url: "https://www.rfc-editor.org/rfc/rfc8391" }
  - { label: "NIST FIPS 205 - Stateless Hash-Based Digital Signature Standard (August 13, 2024): SLH-DSA, based on SPHINCS+", url: "https://csrc.nist.gov/pubs/fips/205/final" }
  - { label: "NIST SP 800-208 - Recommendation for Stateful Hash-Based Signature Schemes (October 2020): LMS and XMSS, and why no one-time key may sign twice", url: "https://csrc.nist.gov/pubs/sp/800/208/final" }
  - { label: "Mikhail Kudinov and Jonas Nick - Hash-Based Signatures for Bitcoin's Post-Quantum Future (bitcoin-dev list, December 8, 2025): why the family suits Bitcoin, the size problem, and what it cannot do (public child key derivation, efficient multi-signatures)", url: "https://www.learnbitcoin.com/archive/t/2025/hash-based-signatures-for-bitcoin-s-post-quantum-future#m-80315918" }
  - { label: "SHRINCS draft BIP (text as of December 8, 2026), Motivation: other post-quantum families 'additionally require separate hardness assumptions, such as the hardness of lattice problems'; 7,856 bytes for SLH-DSA-SHA2-128s", url: "https://github.com/SHRINCS/shrincs-bip/blob/main/SHRINCS.md" }
  - { label: "Bitcoin Optech Newsletter #412 (July 3, 2026): the question of why Bitcoin post-quantum work has focused on hash-based signatures, and the answer given: weaker security assumptions, implementation simplicity, fast verification, and suitability as a long-term fallback", url: "https://bitcoinops.org/en/newsletters/2026/07/03/" }
  - { label: "Design for a Bitcoin cryptography upgrade (Delving Bitcoin, December 7, 2026), replies 18 and 38, read December 8: the question whether resting signatures on SHA256 too is wise, and the answer that Bitcoin's history already depends on it", url: "https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338" }
relatedTerms:
  - shrincs
  - stateful-and-stateless-signatures
  - slh-dsa-sphincs-plus
  - hash
  - merkle-tree-merkle-root
  - post-quantum-bitcoin
  - shors-algorithm
  - grovers-algorithm
  - ml-dsa-dilithium
  - hybrid-signature
sameAs:
  - "https://en.wikipedia.org/wiki/Hash-based_cryptography"
liveWidget: ~
---

A hash-based signature is a digital signature made from a [hash function](/glossary/hash) and nothing else. There is no elliptic curve in it and no other hard math problem. If the hash function is sound, the signature is.

**Why Bitcoin cares.** Bitcoin's signatures today, [ECDSA](/glossary/ecdsa-elliptic-curve-digital-signature-algorithm) and [Schnorr](/glossary/schnorr-signature), rest on an [elliptic curve](/glossary/elliptic-curve). [Shor's algorithm](/glossary/shors-algorithm) would let a large enough quantum computer work a private key out of a public one. It does nothing of the kind to a hash function. The published specification of one hash-based scheme says such signatures "would still be secure even if it proves feasible for an attacker to build a quantum computer". The quantum attack that does touch hashes, [Grover's algorithm](/glossary/grovers-algorithm), weakens them without breaking them, and designers size the hashes with that in mind.

And Bitcoin already trusts SHA256: for mining, for addresses, and for the [Merkle trees](/glossary/merkle-tree-merkle-root) that tie every transaction into its block. A signature that rests on the same function adds no new kind of assumption. The other post-quantum families do: lattice schemes such as [ML-DSA](/glossary/ml-dsa-dilithium) depend on a further math problem as well. For coins that may sit untouched for decades, that caution is the selling point.

**How it works, in one picture.** In October 1979 Leslie Lamport, then at SRI International, wrote up a way to sign a document using only a one way function. Pick 40 secret numbers. Publish the hash of each: that list is your public key. To sign, let the document's own hash pick out 20 of the 40, and reveal those 20 secrets. Anyone can hash them and check them against your list. Nobody else could have produced them, because nobody can run a hash backward.

The catch is that each key signs once. Sign a second document with the same key and you reveal more of the secrets, and a forger can start mixing and matching. So these are called one-time signatures. Two later ideas made them practical:

- **Winternitz signatures** shrink the one-time signature by hashing each secret many times over in a chain.
- **Merkle trees** let one short public key stand for thousands of one-time keys: the public key is the root of a tree with a one-time key at each leaf, and a signature shows the path from its leaf to the root.

Everything since is a way of arranging those parts.

**The family.**

- **XMSS and LMS** are trees of one-time keys. The signer must keep count of which leaves are used, which makes them [stateful](/glossary/stateful-and-stateless-signatures).
- **SPHINCS+**, standardized by NIST in 2024 as [SLH-DSA](/glossary/slh-dsa-sphincs-plus), needs no count. It pays for that in size.
- **[SHRINCS](/glossary/shrincs)** is a draft designed for Bitcoin that combines the two.

**The catch.**

- **Size.** The smallest standard SLH-DSA signature is 7,856 bytes. A Schnorr signature is 64. Block space is scarce, so bigger signatures mean fewer payments per block and higher fees for each.
- **What they cannot do.** Kudinov and Nick's 2025 report found that the watch-only trick wallets use today, deriving fresh public keys from an [xpub](/glossary/xpub-extended-public-key) without the private keys, "does not seem to be efficiently achievable" with hash-based schemes. Nor did they find a good way to combine several signers into one signature, as [MuSig2](/glossary/musig2) does.
- **One basket.** In the discussion of the December 2026 design, one reply asked whether it is wise to rest signatures on SHA256 too, so that one break would take both the chain and the keys. Another answered that Bitcoin's whole recorded history already hangs on SHA256, so a break there would be fatal either way.

**Read it:** [Lamport's 1979 report](https://www.microsoft.com/en-us/research/publication/constructing-digital-signatures-one-way-function/) is eight pages and needs little math. For Bitcoin, start with [Kudinov and Nick's post](/archive/t/2025/hash-based-signatures-for-bitcoin-s-post-quantum-future#m-80315918) to the bitcoin-dev list.

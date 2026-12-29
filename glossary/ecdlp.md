---
title: "ECDLP (Elliptic Curve Discrete Logarithm Problem)"
slug: ecdlp
linkText:
  - "ECDLP"
  - "elliptic curve discrete logarithm problem"
  - "discrete logarithm problem"
  - "discrete log problem"
draft: false
published: "2026-12-08"
updated: "2026-12-29"
shortDefinition: "The math problem every bitcoin key rests on: given a public key, find the private key that made it. Going forward takes a moment; going backward has no published method that is practical on ordinary computers at the key sizes in use. Shor's algorithm would solve it on a large enough quantum computer."
keyTakeaways:
  - "A private key is a number. The public key is a fixed point on the curve multiplied by that number. The ECDLP is working the number back out"
  - "The best published attack on ordinary computers takes on the order of 2^128 steps for a 256-bit curve such as Bitcoin's secp256k1"
  - "ECDSA and Schnorr signatures, and the way wallets derive addresses, all assume the problem is hard"
  - "It can fail in two ways: a quantum computer running Shor's algorithm, or new mathematics that needs no quantum computer. No break of either kind has been published"
  - "A larger curve raises the cost of the known attacks. It does not change the kind of problem, so it would not stop Shor's algorithm"
sources:
  - { label: "Certicom Research - SEC 1: Elliptic Curve Cryptography, version 2.0 (May 21, 2009), Appendix B.1: the problem stated; 'No general subexponential algorithms are known for the ECDLP'; the Pollard rho method and its cost", url: "https://www.secg.org/sec1-v2.pdf" }
  - { label: "Akshima, Renas Bacho, Yu-Hsuan Huang, Eike Kiltz and four co-authors - A Subexponential Time Algorithm for Elliptic Curve Discrete Logarithm (IACR ePrint 2026/3187, a preprint received December 3, 2026 and approved for the archive December 9; abstract read December 29, 2026): a classical algorithm for elliptic curves over prime fields that beats Pollard's rho asymptotically; it finds relations 'using OpenAI's contraction algorithm'; 'Our estimated crossover with Pollard's rho lies far beyond the group sizes of deployed curves such as NIST P-256, NIST P-521, and Ed25519'", url: "https://eprint.iacr.org/2026/3187" }
  - { label: "Certicom Research - SEC 2: Recommended Elliptic Curve Domain Parameters, version 2.0 (January 27, 2010): the parameters of secp256k1, a Koblitz curve", url: "https://www.secg.org/sec2-v2.pdf" }
  - { label: "BIP 340 - Schnorr Signatures for secp256k1: security 'assuming the hardness of the elliptic curve discrete logarithm problem (ECDLP)'; a target security level of 128 bits", url: "https://github.com/bitcoin/bips/blob/master/bip-0340.mediawiki" }
  - { label: "conduition - Tripwire BIP draft (bitcoin-dev list, December 5, 2026): 'ECDLP Tripwire', a trigger that fires on proof that the problem has been solved for secp256k1", url: "https://www.learnbitcoin.com/archive/t/2026/tripwire-bip-draft#m-e6b3a6be" }
  - { label: "Antoine Poinsot, for ten contributors - Design for a Bitcoin cryptography upgrade (Delving Bitcoin, December 7, 2026): confidence in secp256k1's ECDLP 'seems to be eroding today'", url: "https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338" }
  - { label: "Dallaire-Demers, Doyle and Foo - Brace for impact: ECDLP challenges for quantum cryptanalysis (arXiv, August 19, 2025): a graded ladder of challenges on Bitcoin's curve equation, from 6 bits up to 256", url: "https://arxiv.org/abs/2508.14011" }
  - { label: "Murch, for nine developers - Joint statement on post-quantum signature prioritization (bitcoin-dev list, December 3, 2026): 'not aware of any concrete attacks'", url: "https://www.learnbitcoin.com/archive/t/2026/joint-statement-on-post-quantum-signature-prioritization#m-343216a0" }
relatedTerms:
  - elliptic-curve
  - private-key
  - public-key
  - ecdsa-elliptic-curve-digital-signature-algorithm
  - schnorr-signature
  - shors-algorithm
  - q-day
  - tripwire
  - new-directions-in-cryptography
  - crqc-cryptographically-relevant-quantum-computer
  - public-key-exposure
liveWidget: ~
---

The elliptic curve discrete logarithm problem, ECDLP for short, is the puzzle that keeps a bitcoin private key private. Every signature scheme Bitcoin has used so far depends on nobody being able to solve it.

**The problem in one paragraph.** A [private key](/glossary/private-key) is a very large number. The [public key](/glossary/public-key) is what you get when you take a fixed starting point on Bitcoin's [elliptic curve](/glossary/elliptic-curve) and "multiply" it by that number, using the curve's own rule for combining points. Multiplying is quick. The ECDLP is the reverse: you are handed the starting point and the result, and asked for the number. Nobody has published a practical way to do it for a curve of Bitcoin's size.

**Where the name comes from.** A logarithm answers the question "what power was used?" The first public-key systems of the 1970s used that question in ordinary clock arithmetic: raising a number to a power is easy, finding the power from the result is not. See [New Directions in Cryptography](/glossary/new-directions-in-cryptography). Elliptic curves ask the same kind of question with points on a curve in place of numbers, which gives the same protection with much smaller keys.

**How hard it is.** SEC 1, the standard for this kind of cryptography, said in 2009: "No general subexponential algorithms are known for the ECDLP." The best general method it lists, Pollard's rho, takes a number of steps close to the square root of the size of the group. For Bitcoin's curve, secp256k1, that is on the order of 2^128 steps, the "128 bits" of security the Schnorr signature specification aims for. The [Key Space rabbit hole](/rabbit-hole/key-space) shows what a number that size means in practice.

The 2009 sentence may no longer hold. A preprint by eight researchers, received by the IACR's archive of papers on December 3, 2026, and approved there on December 9, claims a subexponential method for ordinary computers: one whose cost, as curves get larger, grows more slowly than that of Pollard's rho, and more slowly than any fixed root of the number of possible keys (the cost of Pollard's rho grows as the square root). One of its steps uses an algorithm that the paper credits to OpenAI. By the authors' own estimate, the size at which their method would overtake Pollard's rho "lies far beyond the group sizes of deployed curves such as NIST P-256, NIST P-521, and Ed25519". The summary does not name Bitcoin's curve, secp256k1, but the method is stated for curves of its type, and P-256 is the same size. The archive's page did not say that the paper had been peer reviewed when this entry was updated, on December 29, 2026, and this paragraph rests on its summary alone.

**What rests on it.**

- **Signatures.** Both [ECDSA](/glossary/ecdsa-elliptic-curve-digital-signature-algorithm) and [Schnorr](/glossary/schnorr-signature). The Schnorr specification states its security "assuming the hardness of the elliptic curve discrete logarithm problem (ECDLP)".
- **Wallet structure.** Deriving a chain of public keys from one master public key, and combining several signers' keys into one, both use the same arithmetic.
- **Not everything.** Mining and the hashes that make up addresses and blocks do not depend on it.

**Two ways it could fall.**

- **A quantum computer.** [Shor's algorithm](/glossary/shors-algorithm) solves the problem efficiently, on a machine nobody has yet demonstrated. A bigger curve is not seen as a defense against it. As one reply to the December 2026 design put it, if quantum computers are the worry, a 521-bit curve "might be broken only a little while after secp256k1". See [Q-Day](/glossary/q-day).
- **Better mathematics.** Nothing guarantees that Pollard's rho is the best possible attack on ordinary computers. The December 2026 paper described above claims a method that beats it, though by its authors' estimate only on curves far larger than those in use. An improvement would not need to be total to matter: an attack that cut 2^128 steps down far enough would put real keys in reach. A larger curve adds margin against attacks whose cost still grows with the size of the curve, which is one reason proposals name bigger curves. It is not a guarantee: the authors of the December 2026 design write that their larger curve too "may be subject to CRQCs or breakthroughs in classical cryptanalysis".

**December 2026.** That month Bitcoin developers began treating the second possibility as one to plan for. The design that ten Bitcoin contributors posted on December 7 opens by saying that confidence in secp256k1's ECDLP "seems to be eroding today", and proposes a 521-bit curve for its elliptic-curve option. The nine developers who announced the work four days earlier wrote that they were "not aware of any concrete attacks" but felt "the time to act is now". No break has been published, and this entry does not guess at what is known in private.

**How anyone would know.** Only if someone chose to show it. A thief has no reason to. A break could be shown without explanation, by spending coins that nobody holds the key to. That is the idea behind the [Tripwire](/glossary/tripwire): the draft is titled "ECDLP Tripwire", and it would fire when someone spends from an address whose key was made so that no private key for it is known. Researchers have also published a ladder of smaller practice problems on Bitcoin's curve equation, from 6 bits up to the full 256, so that progress can be measured in public.

**What a holder can do.** The problem is all that protects a key an attacker can see. A coin at a hashed address that has never been spent from shows a hash, not a key. Taproot addresses and the earliest pay-to-public-key coins show the key from the start. See [public key exposure](/glossary/public-key-exposure).

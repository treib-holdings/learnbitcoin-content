---
title: "Shor's Algorithm"
slug: shors-algorithm
linkText:
  - "Shor's algorithm"
  - "Shor's"
draft: false
published: "2026-06-01"
updated: "2026-12-31"
shortDefinition: "The quantum algorithm that breaks elliptic-curve cryptography - and therefore Bitcoin's ECDSA and Schnorr signatures - given a sufficiently large quantum computer."
keyTakeaways:
  - "Breaks elliptic-curve cryptography (and RSA) given enough error-corrected qubits"
  - "The specific reason Bitcoin's ECDSA and Schnorr signatures must be replaced before CRQCs arrive"
  - "The algorithm works in principle; no machine able to run it at cryptographic scale has been demonstrated"
  - "In 2026 new circuits cut both the gate count and the qubit count of the elliptic-curve attack by a factor of two to three against a 2023 estimate"
sources:
  - { label: "SEC 1 v2.0 - Pollard's rho needs about sqrt(pi n/4) steps, the best known non-quantum attack on elliptic-curve keys (Appendix B.1)", url: "https://www.secg.org/sec1-v2.pdf" }
  - { label: "Craig Gidney - Why haven't quantum computers factored 21 yet? (August 30, 2025): 15 was factored in 2001; the claimed factorings of larger numbers skip the multiplications that make it factoring", url: "https://algassert.com/post/2500" }
  - { label: "Babbush and co-authors - Securing Elliptic Curve Cryptocurrencies against Quantum Vulnerabilities: Resource Estimates and Mitigations (arXiv, March 30, 2026): Shor's algorithm on a 256-bit curve with fewer than 1,200 logical qubits and 90 million Toffoli gates, or fewer than 1,450 and 70 million", url: "https://arxiv.org/abs/2603.28846" }
  - { label: "Andre Schrottenloher - Optimized Point Addition Circuits for Elliptic Curve Discrete Logarithms (arXiv, June 1, 2026): the March result as a reduction by a factor of 2 to 3 in gate count and qubit count over the previous work, and published circuits of similar cost for secp256k1", url: "https://arxiv.org/abs/2606.02235" }
  - { label: "NSA - NSA Advises Immediate Transition to Post-Quantum Cryptography to Protect National Security Systems (press release, December 2, 2026): 'recent discoveries that impact the security of some cryptographic systems currently in use'", url: "https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/" }
  - { label: "NSA - Immediate Actions to Push Toward Post-Quantum (cybersecurity advisory PP-26-4956, December 2026, version 1.0; PDF, seven pages): the inventory step lists algorithms 'not approved in CNSA 2.0 or CNSA 1.0'; the document describes no attack", url: "https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF" }
  - { label: "ODNI, ONCD, NSA, CISA and NIST - USG Follow-Up Joint Statement on Post-Quantum Cryptography (December 30, 2026): the algorithms to move first 'in light of recent advancements by frontier SI labs', to be treated with 'an increased sense of urgency and prioritization'; among them 'Prime Field Elliptic Curves other than P-384 or P-521 (such as EC DH P-256, EC DSA P-256, or Ed25519)'; three other families 'the most vulnerable'; elliptic curve cryptography 'should be quickly transitioned'; names neither secp256k1 nor Bitcoin; describes no attack", url: "https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/" }
  - { label: "Antoine Poinsot, for ten contributors - Design for a Bitcoin cryptography upgrade (Delving Bitcoin, December 7, 2026): a design that also aims to cover 'a scenario where secp256k1 security is weakened through classical cryptanalysis'", url: "https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338" }
relatedTerms:
  - post-quantum-bitcoin
  - grovers-algorithm
  - crqc-cryptographically-relevant-quantum-computer
  - ecdsa-elliptic-curve-digital-signature-algorithm
  - schnorr-signature
  - elliptic-curve
  - bip-361
  - p2pk-pay-public-key
  - public-key
  - q-day
  - public-key-exposure
liveWidget: ~
---

Shor's algorithm, published by Peter Shor in 1994, is the reason "post-quantum Bitcoin" is a topic at all. It's the quantum algorithm that makes a large-enough quantum computer an existential threat to most public-key cryptography in use today - including Bitcoin's. It efficiently solves two problems classical computers can't: integer factorization (breaks RSA) and the discrete logarithm problem (breaks elliptic-curve cryptography, including [ECDSA](/glossary/ecdsa-elliptic-curve-digital-signature-algorithm) and [Schnorr](/glossary/schnorr-signature)).

## What it does

Bitcoin's signature schemes rely on the assumption that, given a [public key](/glossary/public-key) on the [secp256k1 curve](/glossary/elliptic-curve), deriving the corresponding private key is computationally infeasible. Classically, the best known attack takes time exponential in the key size - roughly 2^128 operations for a 256-bit curve. Practically infinite.

Shor's reduces this to polynomial time. On a quantum computer with enough stable, error-corrected qubits, deriving a secp256k1 private key from its public key becomes tractable. Without such a machine, even an imaginary fleet of 10 billion ordinary computers, each doing a trillion steps per second, would need about a billion years to recover a single key (see the [Key Space rabbit hole](/rabbit-hole/key-space)).

That is the published state of the art for ordinary computers. In December 2026 the NSA said that AI companies (its term is "Frontier SI companies") had disclosed "recent discoveries that impact the security of some cryptographic systems currently in use", without saying which. Its advisory lists algorithms outside its own approved lists and describes no attack. On December 7 Bitcoin developers posted a design meant to cover, among other things, "a scenario where secp256k1 security is weakened through classical cryptanalysis". On December 30 five US agencies [named](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/) the algorithms to move first in light of the AI companies' discoveries, and asked that the move be treated "with an increased sense of urgency". Among them are prime-field elliptic curves other than P-384 or P-521, a description that covers Bitcoin's curve. The statement names neither that curve nor Bitcoin, calls three other families of cryptography "the most vulnerable", says elliptic curve cryptography "should be quickly transitioned", and describes no attack. Nothing published changes the figure above. See [Q-Day](/glossary/q-day) for what is and is not known.

The mathematical core is finding the period of a function defined modulo a hard number. Classical computers struggle with this; quantum computers exploit superposition and the quantum Fourier transform to find the period efficiently. Both integer factorization and discrete log reduce to period-finding. Both fall to Shor's.

## Why it's the specific threat to Bitcoin

Two pieces of Bitcoin's cryptography are directly vulnerable:

- **ECDSA** (transaction signatures since 2009): private key derivable via Shor's from any exposed pubkey.
- **Schnorr signatures** (used since [Taproot](/glossary/taproot), [BIP-340](https://github.com/bitcoin/bips/blob/master/bip-0340.mediawiki)): same underlying elliptic-curve assumption, same vulnerability.

Address types that expose the pubkey on-chain - [P2PK](/glossary/p2pk-pay-public-key), reused P2PKH/P2WPKH, all P2TR (Taproot) outputs - sit in the attack surface today. Anyone running a node can see the pubkey. As far as anything published shows, only the absence of a sufficiently large quantum computer protects those coins.

What Shor's does *not* threaten directly: Bitcoin's hash function ([SHA-256](/glossary/hash)) and the [proof-of-work](/glossary/proof-work-pow) mechanism. Those face [Grover's algorithm](/glossary/grovers-algorithm) - a much weaker quantum threat.

## What scale is needed

Running Shor's against a 256-bit elliptic curve requires more than a thousand error-corrected (logical) qubits, sustained quantum coherence across tens of millions of gate operations, and gate fidelity high enough that error-correction overhead doesn't blow up. See [CRQC](/glossary/crqc-cryptographically-relevant-quantum-computer) for the specific thresholds and the current gap between today's hardware and that bar.

The short version: the estimates of what is needed fell sharply in 2026, and no machine that could run the attack has been demonstrated.

## Current state

Shor's algorithm was run on a quantum computer to factor the number 15 in 2001. Reports of larger numbers, 21 among them, lean on shortcuts that amount to knowing the answer in advance. Craig Gidney, a researcher in the field, wrote in August 2025 that "quantum computers haven't yet factored the number 21". No public demonstration has come close to factoring or solving discrete log at cryptographically-relevant key sizes.

The race runs on two fronts. One is the hardware: building a machine that can run the algorithm at scale is the open problem. The other is the circuit, the exact recipe of steps the machine would run. A paper of March 2026 cut both the gate count and the qubit count of the elliptic-curve version by a factor of two to three against a 2023 estimate, and circuits of similar cost were published independently that June. Every [CRQC](/glossary/crqc-cryptographically-relevant-quantum-computer) timeline estimate rests on both.

See the [Quantum and Bitcoin rabbit hole](/rabbit-hole/quantum-and-bitcoin) for what Shor's actually threatens on Bitcoin - the exposed-pubkey supply, measured.

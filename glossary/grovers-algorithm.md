---
title: "Grover's Algorithm"
slug: grovers-algorithm
linkText:
  - "Grover's algorithm"
  - "Grover's"
draft: false
published: "2026-06-01"
updated: "2026-12-08"
shortDefinition: "The quantum algorithm that halves SHA-256's effective security - weakened, not broken - preserving Bitcoin's proof-of-work and hashed addresses at reduced margin."
keyTakeaways:
  - "Quadratic speedup on unstructured search - meaningful but not catastrophic"
  - "Halves SHA-256's effective security from 256-bit to 128-bit (still very strong)"
  - "Bitcoin's existential quantum threat is Shor's on signatures, not Grover's on hashes"
sources:
  - { label: "Grover (1996) - a fast quantum mechanical algorithm for database search", url: "https://arxiv.org/abs/quant-ph/9605043" }
  - { label: "BIP 141 - P2WPKH uses a 20-byte (160-bit) key hash, and 2^80 work is not infeasible anymore", url: "https://github.com/bitcoin/bips/blob/master/bip-0141.mediawiki" }
  - { label: "NIST Post-Quantum Cryptography Call for Proposals (2016) - Grover needs long serial runs (section 4.A.5)", url: "https://csrc.nist.gov/CSRC/media/Projects/Post-Quantum-Cryptography/documents/call-for-proposals-final-dec-2016.pdf" }
  - { label: "Aggarwal et al. (2017) - Quantum attacks on Bitcoin, and how to protect against them", url: "https://arxiv.org/abs/1710.10377" }
  - { label: "SHRINCS draft BIP (text as of December 8, 2026): 16-byte hash outputs, targeting '128 bits of classical and 64 bits of quantum security'", url: "https://github.com/SHRINCS/shrincs-bip/blob/main/SHRINCS.md" }
  - { label: "Mikhail Kudinov and Jonas Nick - Hash-Based Signatures for Bitcoin's Post-Quantum Future (bitcoin-dev list, December 8, 2025): quantum attacks need about 2^78 Toffoli depth in practice, not just 2^64 operations, with limited benefit from parallel machines", url: "https://www.learnbitcoin.com/archive/t/2025/hash-based-signatures-for-bitcoin-s-post-quantum-future#m-80315918" }
relatedTerms:
  - post-quantum-bitcoin
  - shors-algorithm
  - crqc-cryptographically-relevant-quantum-computer
  - hash
  - proof-work-pow
  - p2pkh-pay-public-key-hash
  - p2wpkh-pay-witness-public-key-hash
  - difficulty
  - hash-based-signature
  - shrincs
liveWidget: ~
---

Grover's algorithm, published by Lov Grover in 1996, provides quadratic speedup on unstructured search problems. Applied to Bitcoin, it weakens [SHA-256](/glossary/hash) and mildly speeds up mining, but doesn't break either. It's the lesser of Bitcoin's two quantum-threat exposures - and the one that doesn't cause existential risk.

## What it does

Classical search through an unstructured space of N possibilities takes O(N) time on average. Grover's reduces this to O(sqrt(N)) on a quantum computer.

For Bitcoin:

- Brute-forcing a 256-bit hash classically takes ~2^256 operations. Practically impossible.
- Under Grover's, the same task takes ~2^128 operations. Still very large - beyond practical attack range.

Effective security halves in the exponent: 256-bit becomes 128-bit. This is a haircut, not a guillotine. 128-bit symmetric security is the standard floor for cryptographic systems and remains well outside practical attack range.

## Why this isn't existential

Bitcoin's two main uses of SHA-256:

- **[Proof-of-work mining](/glossary/proof-work-pow).** Miners search for nonces that hash below a target. Grover's gives a sqrt(N) speedup, meaning quantum miners could find blocks faster than classical ones by a factor that depends on the difficulty.
- **Address derivation** (with RIPEMD-160). [P2PKH](/glossary/p2pkh-pay-public-key-hash) and [P2WPKH](/glossary/p2wpkh-pay-witness-public-key-hash) addresses are 160-bit hashes of the public key. Finding a public key that matches one would take about 2^80 Grover steps, versus about 2^160 classically. Those steps cannot simply be shared out across many machines the way mining hashes are. NIST notes that Grover's algorithm "requires a long-running serial computation, which is difficult to implement in practice," and that running many smaller copies in parallel "makes the quantum speedup less dramatic."

Crucially, Grover's doesn't break the 21M supply cap, doesn't enable double-spends, doesn't break proof-of-work as a consensus mechanism. Mining economics shift if quantum hardware ever becomes competitive, but the system continues to function.

## Effect on mining

Aggarwal et al. (2017) analyzed quantum speedup on Bitcoin mining and concluded that proof-of-work is *"relatively resistant to substantial speedup by quantum computers in the next 10 years,"* a forecast that covers roughly 2017 to 2027. The reasons:

- Grover's speedup is square-root, not exponential. Quantum miners gain a meaningful but not dominating advantage.
- Mining is iterative and bandwidth-limited. Quantum hardware optimized for Grover's wouldn't run at the clock speeds modern ASICs achieve.
- Hardware specialization is a moving target. Classical ASIC progress and quantum-hardware development both matter.

Likely long-term outcome: if quantum mining becomes practical, [difficulty](/glossary/difficulty) adjusts upward to compensate. The system reaches a new equilibrium without breaking.

## Effect on addresses

For Bitcoin's hashed address types, Grover's effectively halves the security parameter against preimage attacks:

- P2PKH / P2WPKH: ~160-bit hash output (after RIPEMD-160). Grover's reduces effective preimage security to ~80 bits, a far thinner margin than the 160 bits it has against ordinary computers. BIP 141 calls 2^80 classical work "not infeasible anymore" for collision attacks, but Grover's steps have to run largely in sequence, as noted above, and no quantum hardware that exists as of October 2026 comes anywhere near running 2^80 of them.
- The realistic attack scenario assumes [Shor's](/glossary/shors-algorithm) is already available against exposed pubkeys; Grover's would be the secondary tool for hashed-address attacks, not the primary threat.

Grover's is the quantum threat that lets Bitcoin keep its hash function. Shor's is the one that forces the signature rewrite.

## Why it matters for the replacement

The signatures proposed to replace Bitcoin's are mostly [hash-based signatures](/glossary/hash-based-signature), built from a hash function and nothing else. Shor's has no purchase on them, so Grover's is the quantum attack their designers size them against. [SHRINCS](/glossary/shrincs), the scheme drafted for Bitcoin, uses 128-bit hash outputs and states its target as "128 bits of classical and 64 bits of quantum security": the Grover haircut, written into the specification. Two of its authors argued in 2025 that a real quantum attack would cost well above that bare figure, and that it gains little from running on many machines at once.

See the [Quantum and Bitcoin rabbit hole](/rabbit-hole/quantum-and-bitcoin) for why the signature is the weak link, not the hash.

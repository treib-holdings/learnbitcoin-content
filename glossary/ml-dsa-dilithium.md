---
title: "ML-DSA / Dilithium (FIPS 204)"
slug: ml-dsa-dilithium
linkText:
  - "ML-DSA"
  - "Dilithium"
  - "FIPS 204"
draft: false
published: "2026-06-01"
updated: "2026-12-08"
shortDefinition: "The NIST-standardized lattice-based post-quantum signature scheme, one of the options discussed for Bitcoin's post-quantum migration."
keyTakeaways:
  - "NIST-standardized lattice-based PQ signature scheme (FIPS 204, August 2024)"
  - "Signatures are ~50x larger than current Bitcoin signatures (~3KB vs 64 bytes)"
  - "Discussed for Bitcoin's PQ migration, though Bitcoin's post-quantum work has mostly focused on hash-based schemes"
sources:
  - { label: "NIST FIPS 204 - Module-Lattice-Based Digital Signature Standard (August 2024)", url: "https://csrc.nist.gov/pubs/fips/204/final" }
  - { label: "Bitcoin Optech Newsletter #412 - why Bitcoin post-quantum work has focused on hash-based signatures (July 3, 2026)", url: "https://bitcoinops.org/en/newsletters/2026/07/03/" }
  - { label: "Bitcoin Optech Newsletter #421 - SHRINCS draft BIP, a semi-stateful hash-based signature scheme (September 4, 2026)", url: "https://bitcoinops.org/en/newsletters/2026/09/04/" }
  - { label: "Trail of Bits - Answering your questions about Anthropic's lattice cryptography results, by Keegan Ryan (December 1, 2026): the results 'do not break lattice-based cryptography'; 'no practical attack exists'; no immediate action recommended; and its remark that the 'key strengths should be reassessed in light of the new results'", url: "https://blog.trailofbits.com/2026/12/01/answering-your-questions-about-anthropics-lattice-cryptography-results/" }
  - { label: "Antoine Poinsot, for ten contributors - Design for a Bitcoin cryptography upgrade (Delving Bitcoin, December 7, 2026), 'Why not ML-DSA or other standardized post-quantum cryptography?'", url: "https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338" }
relatedTerms:
  - post-quantum-bitcoin
  - bip-361
  - slh-dsa-sphincs-plus
  - shors-algorithm
  - ecdsa-elliptic-curve-digital-signature-algorithm
  - schnorr-signature
  - public-key
  - elliptic-curve
  - hash-based-signature
  - shrincs
  - hybrid-signature
liveWidget: ~
---

ML-DSA - the Module-Lattice-Based Digital Signature Algorithm - is the post-quantum signature standard NIST finalized as [FIPS 204](https://csrc.nist.gov/pubs/fips/204/final) in August 2024. It's based on CRYSTALS-Dilithium, the lattice-cryptography scheme that won NIST's post-quantum signature competition. In Bitcoin's migration discussions, ML-DSA is a frequently cited candidate to replace [ECDSA](/glossary/ecdsa-elliptic-curve-digital-signature-algorithm) and [Schnorr](/glossary/schnorr-signature), though the design Bitcoin developers posted in December 2026 leaves it out for now.

## What it is

ML-DSA is a digital signature scheme whose security depends on the hardness of lattice problems - specifically, the Module Learning With Errors (MLWE) and Module Short Integer Solution (MSIS) problems. These problems are believed to be hard even for quantum computers; [Shor's algorithm](/glossary/shors-algorithm) doesn't apply to lattice problems the way it applies to elliptic-curve discrete logs.

The scheme produces signatures using polynomial arithmetic over module lattices. Three parameter sets are standardized:

- **ML-DSA-44**: ~128-bit security, ~2,420-byte signatures
- **ML-DSA-65**: ~192-bit security, ~3,309-byte signatures
- **ML-DSA-87**: ~256-bit security, ~4,627-byte signatures

[Public keys](/glossary/public-key) range from ~1,300 to ~2,600 bytes depending on parameter set.

## Lattice-based assumption

The security assumption behind ML-DSA is different in kind from ECDSA's. ECDSA assumes the discrete logarithm problem is hard; that assumption fails on a [CRQC](/glossary/crqc-cryptographically-relevant-quantum-computer). Lattice problems - finding short vectors in high-dimensional lattices, or solving systems of noisy linear equations - are not known to be efficiently solvable by any quantum algorithm.

This isn't a guarantee. Lattice cryptography is younger than RSA and ECDSA; the cryptographic community has less collective experience with attacks against it. Future breakthroughs (quantum or classical) could weaken specific schemes. NIST's standardization reflects current consensus that lattice problems offer the best balance of security and practicality for post-quantum signatures - not that they're proven unbreakable.

**New research, late 2026.** That caution was tested at the end of November 2026, when the AI company Anthropic posted research describing quantum algorithms that, it says, solve more efficiently the kind of structured lattice problem ML-DSA rests on. Trail of Bits, a security firm that reviewed it, wrote on December 1 that the results "do not break lattice-based cryptography". They are asymptotic: they bite only at sizes far beyond the ones the standard uses, and "no practical attack exists". Asked whether the work breaks the standards, the firm's answer was "Not yet": cryptographers, it wrote, worry that the standardized algorithms "could be affected if the attack is improved". It recommended no immediate action for anyone deploying ML-DSA, and added that the standards' "key strengths should be reassessed in light of the new results".

## Trade-offs

Compared to Bitcoin's current schemes:

- ECDSA signature (DER-encoded on-chain): ~71-72 bytes
- Schnorr signature ([BIP-340](https://github.com/bitcoin/bips/blob/master/bip-0340.mediawiki)): exactly 64 bytes
- ML-DSA-65 signature (mid-range parameter set): ~3,309 bytes

That's a ~50x increase in signature size. The downstream effects:

- Transaction size grows substantially; fees grow proportionally
- Block weight budget is consumed faster
- Pruning storage requirements increase
- UTXO set size and validation cost rise

These aren't dealbreakers, but they're the reason Bitcoin's PQ migration isn't a simple drop-in. Block-space economics will need to absorb the larger signatures, which is part of why [BIP-361's](/glossary/bip-361) two-phase migration spans five years.

## Position in the Bitcoin migration discussion

BIP-361 - the active draft proposal for Bitcoin's post-quantum migration - is signature-scheme-agnostic. It leaves the choice of algorithm to a separate signature BIP. ML-DSA comes up in that discussion because:

- It's NIST-standardized (FIPS 204)
- Its signatures are much smaller than SLH-DSA's ([SLH-DSA / SPHINCS+](/glossary/slh-dsa-sphincs-plus) is much larger; Falcon is smaller but more implementation-fragile)
- Verification is fast enough for full-node validation at Bitcoin's scale
- It's already being deployed in non-Bitcoin contexts (TLS, code signing)

Even so, Bitcoin's post-quantum work has mostly focused on hash-based signatures, whose security rests only on the hash function holding and which are simpler to implement. The SHRINCS draft BIP, posted in 2026, is a hash-based scheme built partly from SLH-DSA's algorithms that gets signatures down to 548 bytes by keeping a little state in the wallet. Lattice schemes like ML-DSA remain part of the discussion, and Bitcoin's choice will weigh signature size against how well tested the underlying math is.

The design that ten Bitcoin contributors posted on December 7, 2026 weighed exactly that and left ML-DSA out. Its reason: "The recent breakthrough in lattice-based cryptography, and other non-hash-based post-quantum cryptographic systems' relative youth, drives some concern that particular parameters we pick today might not be considered secure in the future." The authors add that it "will likely make sense to add other post-quantum cryptographic systems to Bitcoin in the future". Their choice for now is [SHRINCS](/glossary/shrincs).

See the [Quantum and Bitcoin rabbit hole](/rabbit-hole/quantum-and-bitcoin) for the block-space cost of the candidate schemes and how the choice gets made.

Spec: [FIPS 204](https://csrc.nist.gov/pubs/fips/204/final) (NIST CSRC).

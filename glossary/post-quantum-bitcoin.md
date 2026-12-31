---
title: "Post-Quantum Bitcoin"
slug: post-quantum-bitcoin
linkText:
  - "post-quantum Bitcoin"
  - "post-quantum migration"
  - "post-quantum"
draft: false
published: "2026-06-01"
updated: "2026-12-31"
shortDefinition: "The set of protocol changes Bitcoin needs to stay secure against a sufficiently powerful quantum computer - concentrated in the signature schemes, not the hash function."
keyTakeaways:
  - "Bitcoin's quantum exposure is in the signatures (ECDSA, Schnorr), not the hash function (SHA-256)"
  - "Over 34% of all BTC sits at addresses with revealed public keys - quantum-spendable once a CRQC arrives"
  - "NIST has standardized two post-quantum signature schemes (ML-DSA, SLH-DSA). Bitcoin has committed to none"
  - "In December 2026 nine developers made post-quantum signatures their top priority, and a design followed built on SHRINCS, a hash-based scheme drafted for Bitcoin. It is a design, not a decision, and other plans have been posted since"
sources:
  - { label: "BIP-361 - Post Quantum Migration and Legacy Signature Sunset, draft assigned 2026-02-11: as of March 1, 2026, over 34% of all bitcoin have revealed a public key on-chain; Phase A at 160,000 blocks (about 3 years) after activation and Phase B 2 years after that; requires a TBD Post Quantum Signature BIP; the rescue example is a BIP-32 hardened-derivation proof, and no rescue protocol is currently believed possible for P2PK", url: "https://github.com/bitcoin/bips/blob/master/bip-0361.mediawiki" }
  - { label: "NIST - NIST Releases First 3 Finalized Post-Quantum Encryption Standards (August 13, 2024): FIPS 204 (ML-DSA, from CRYSTALS-Dilithium) and FIPS 205 (SLH-DSA, from SPHINCS+) are the two signature standards; a draft FIPS 206 built around FALCON, to be called FN-DSA, was still to come", url: "https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards" }
  - { label: "NIST CSRC - Post-Quantum Cryptography project page (updated August 5, 2026): the Falcon digital signature algorithm was selected for ongoing standardization and that process is underway", url: "https://csrc.nist.gov/projects/post-quantum-cryptography" }
  - { label: "Aggarwal, Brennen, Lee, Santha, Tomamichel - Quantum attacks on Bitcoin, and how to protect against them (arXiv, October 28, 2017): proof-of-work is relatively resistant to quantum speedup; the elliptic curve signature scheme could be completely broken as early as 2027 by the most optimistic estimates", url: "https://arxiv.org/abs/1710.10377" }
  - { label: "NIST IR 8105 - Report on Post-Quantum Cryptography (April 2016): Grover's algorithm gives a quadratic speed-up on unstructured search, so symmetric ciphers and hash functions need larger sizes rather than replacement", url: "https://nvlpubs.nist.gov/nistpubs/ir/2016/NIST.IR.8105.pdf" }
  - { label: "Global Risk Institute - Quantum Threat Timeline Report 2024, executive summary (December 2024): experts gave likelihood ranges for a CRQC over 5 to 30 years; about 34% within a decade on an optimistic reading and about 19% on a pessimistic one", url: "https://globalriskinstitute.org/mp-files/quantum-threat-timeline-report-2024-executive-summary.pdf" }
  - { label: "Murch, for nine developers - Joint statement on post-quantum signature prioritization (bitcoin-dev list, December 3, 2026): post-quantum signatures as their top priority; proposals to be drafted by the end of January 2027; 'not aware of any concrete attacks'", url: "https://www.learnbitcoin.com/archive/t/2026/joint-statement-on-post-quantum-signature-prioritization#m-343216a0" }
  - { label: "Antoine Poinsot, for ten contributors - Design for a Bitcoin cryptography upgrade (Delving Bitcoin, December 7, 2026; first post edited 03:38 UTC on December 9, 2026, and replies 3 and 65): an output type like P2MR with SHRINCS as a cornerstone, a P-521 option, hybrids (since the edit, also with secp256k1) and a Tripwire; no stance on freezing or burning vulnerable coins", url: "https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338" }
  - { label: "bitcoin/bips pull request 2407 - BIP 363: SHRINCS (opened December 10, 2026; read December 15, when it was still open): the comment 'Assigned 363' of December 15, 2026", url: "https://github.com/bitcoin/bips/pull/2407" }
  - { label: "James O'Beirne - Hashcover: safeguard ECC break with mimimal change (Delving Bitcoin, December 11, 2026; the post lists four other people to contact): called in the post a subset of the December 7 design; P2MR and SHRINCS signature checking, with today's signatures kept; no larger curve and no Tripwire", url: "https://delvingbitcoin.org/t/hashcover-safeguard-ecc-break-with-mimimal-change/3559" }
  - { label: "Maxim Orlovsky - Golditree: A modular, non-coercive soft-fork proposal for hardening Bitcoin cryptography (6 Draft BIPs + BIP-54) (bitcoin-dev list, December 14, 2026): six draft BIPs; a different output type, P2ST; a 448-bit curve; today's signatures kept; no post-quantum signature in the first step, hash-based signatures in a second about six months later; no tripwire", url: "https://www.learnbitcoin.com/archive/t/2026/golditree-a-modular-non-coercive-soft-fork-proposal-for-hardening-bitcoin#m-8e398306" }
  - { label: "Office of the National Cyber Director, NSA and CISA - Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities (December 2, 2026)", url: "https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662453/joint-statement-from-oncd-nsa-and-cisa-on-recent-advances-in-cryptographic-and/" }
  - { label: "NSA - Immediate Actions to Push Toward Post-Quantum (cybersecurity advisory PP-26-4956, December 2026, version 1.0; PDF, seven pages): the inventory step lists algorithms 'not approved in CNSA 2.0 or CNSA 1.0'; the document describes no attack", url: "https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF" }
  - { label: "NSA - NSA Advises Immediate Transition to Post-Quantum Cryptography to Protect National Security Systems (press release, December 2, 2026)", url: "https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/" }
  - { label: "Craig Gidney - The French have the Quantum Circuits (June 1, 2026): a quantum computer able to break today's cryptography 'within years' is possible (over 10 percent) but not likely (not over 50 percent)", url: "https://algassert.com/post/2602" }
  - { label: "Pieter Wuille, for the group behind the December 7 design - Waystone: Bitcoin cryptography upgrade proposal (Delving Bitcoin, December 17, 2026; first post edited 23:56 UTC that day, read December 18, 2026): the December 7 design revised: Tripwire dropped, a SHRINCS backup branch no longer required, P-521, SHRINCS or a hybrid with secp256k1 optional, no standalone secp256k1; ease of adopting P-521 put first at the expense of complicating a later migration to stronger cryptography", url: "https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789" }
  - { label: "James O'Beirne - Hashstone: Hashcover + P-521 (Delving Bitcoin, December 19, 2026; first post edited 20:16 UTC that day, read December 21, 2026): Hashcover with P-521 added: P2MR, SHRINCS signature checking and Schnorr signatures on secp521r1; a secp256k1 key by itself allowed in the new output type, which the post names as a difference from Waystone", url: "https://delvingbitcoin.org/t/hashstone-hashcover-p-521/3835" }
  - { label: "Matt Corallo, for Waystone's authors - Waystone Updates (Delving Bitcoin, December 30, 2026; read December 31, 2026): 'We are adding the option to use standalone secp256k1 in Waystone'; a consensus change needs broad agreement; the stronger schemes strongly recommended in every leaf; three draft BIPs published", url: "https://delvingbitcoin.org/t/waystone-updates/4108" }
  - { label: "Murch and six co-authors - BIP draft: Waystone (pull request 2 in the BitcoinWaystone/bips repository, December 30, 2026; read December 31, 2026 at commit e656aab): a P2MR output with witness version 2; 'Replaces: 360'; a leaf on standalone secp256k1 beside a stronger fallback leaf 'possible, but not recommended'", url: "https://github.com/BitcoinWaystone/bips/pull/2" }
  - { label: "shafemtol - Stonehedge: secp256k1 on Waystone with spend-time-optional Tripwire (Delving Bitcoin, December 20, 2026; first post edited 23:07 UTC that day, read December 21, 2026): a secp256k1 key type for Waystone under a tripwire that a hidden inner key can override; called by its author a quick draft", url: "https://delvingbitcoin.org/t/stonehedge-secp256k1-on-waystone-with-spend-time-optional-tripwire/3838" }
  - { label: "Brandon Black, with Eric Voskuil and James O'Beirne - Hashstone - SHRINCS + P521 signatures in P2MR and P2TR (bitcoin-dev list, December 23, 2026): P2MR, SHRINCS, Schnorr signatures on secp521r1 and a new tapscript leaf version usable in P2TR and P2MR; links to draft BIPs and to a reference implementation; the status of each part", url: "https://www.learnbitcoin.com/archive/t/2026/hashstone-shrincs-p521-signatures-in-p2mr-and-p2tr#m-99b4c82d" }
relatedTerms:
  - shors-algorithm
  - grovers-algorithm
  - crqc-cryptographically-relevant-quantum-computer
  - q-day
  - public-key-exposure
  - bip-360
  - bip-361
  - shrincs
  - hash-based-signature
  - hybrid-signature
  - tripwire
  - ml-dsa-dilithium
  - slh-dsa-sphincs-plus
  - ecdsa-elliptic-curve-digital-signature-algorithm
  - schnorr-signature
  - elliptic-curve
  - hash
  - p2pk-pay-public-key
  - address-reuse
liveWidget: ~
---

Bitcoin's cryptography wasn't designed with quantum computers in mind. Post-Quantum Bitcoin is the umbrella term for the protocol changes that need to happen before they arrive - specifically, swapping the signature schemes ([ECDSA](/glossary/ecdsa-elliptic-curve-digital-signature-algorithm) and [Schnorr](/glossary/schnorr-signature)) for ones that don't melt under [Shor's algorithm](/glossary/shors-algorithm).

The threat is specific, the math is published, the migration is in active draft. None of it is consensus yet.

## What's at risk

Bitcoin's signature schemes - ECDSA and Schnorr, both on the [secp256k1 elliptic curve](/glossary/elliptic-curve) - depend on the assumption that the discrete logarithm problem is computationally hard. A sufficiently large quantum computer running Shor's algorithm breaks that assumption directly: given the [public key](/glossary/public-key), the algorithm derives the private key in polynomial time.

This is the existential exposure. Any UTXO whose public key has been revealed on-chain is theoretically spendable by anyone with such a machine.

## What isn't

Bitcoin's hash function - [SHA-256](/glossary/hash) - is weakened but not broken by [Grover's algorithm](/glossary/grovers-algorithm), which provides quadratic speedup on unstructured search. Effective security drops from 256 bits to roughly 128. That's still very strong - 128-bit security is the standard floor for symmetric cryptography elsewhere.

Functionally:

- **Proof-of-work survives.** Quantum miners would gain a square-root speedup, not a dominating advantage.
- **Hashed address types ([P2PKH](/glossary/p2pkh-pay-public-key-hash), [P2WPKH](/glossary/p2wpkh-pay-witness-public-key-hash)) survive** while their pubkeys remain unrevealed.
- **The 21M supply cap isn't threatened.** Quantum enables theft of exposed coins, not minting of new ones.

## The exposure today

[BIP-361](/glossary/bip-361) puts **over 34% of all bitcoin**, as of March 2026, at addresses with revealed public keys. The exposure breaks down into three buckets:

- **[P2PK outputs](/glossary/p2pk-pay-public-key)** - early Bitcoin (mostly 2009-2010 mining rewards, including most of Satoshi's stash). Pubkey is on-chain at output creation.
- **Reused P2PKH / P2WPKH addresses** - once spent, the pubkey is permanently revealed. Coins remaining at or returning to that address are exposed. See [address reuse](/glossary/address-reuse) for why this happens.
- **P2TR ([Taproot](/glossary/taproot)) outputs** - the address *is* the tweaked pubkey in bech32m. No hash layer in front. Exposed at creation, before any spend.

Never-spent P2PKH and P2WPKH addresses are quantum-safe today. The pubkey is hashed; only the spending transaction reveals it.

## The migration in flight

NIST finalized two post-quantum signature standards in August 2024 - [FIPS 204](https://csrc.nist.gov/pubs/fips/204/final) ([ML-DSA](/glossary/ml-dsa-dilithium), based on Dilithium) and [FIPS 205](https://csrc.nist.gov/pubs/fips/205/final) ([SLH-DSA](/glossary/slh-dsa-sphincs-plus), based on SPHINCS+). A third (Falcon, to become FN-DSA) is still in standardization.

For Bitcoin specifically, the migration framework is [BIP-361](/glossary/bip-361) - a draft proposal that sunsets ECDSA and Schnorr spends over five years via a two-phase soft fork. The PQ signature scheme itself is deferred to a separate "TBD Post Quantum Signature BIP". The nearest thing is the [SHRINCS](/glossary/shrincs) draft of August 2026, which was given the number BIP-363 on December 15, 2026. A number is not approval, and it is still a draft.

One consequence worth naming: under BIP-361's Phase B, coins at legacy outputs can only move through a rescue protocol, and the BIP's example is a [BIP-32](/glossary/bip-32) hardened-derivation proof that a quantum attacker holding only the public key cannot produce. [Satoshi's](/glossary/satoshi-nakamoto) P2PK outputs predate BIP-32 (2012), and the BIP says no rescue protocol is currently believed possible for P2PK at all, pointing to a separate "Hourglass" proposal for those coins instead. Under BIP-361 alone, they are permanently locked. Whether that's a feature or a bug is the most charged part of the debate.

## Where it stands (December 2026)

On December 3, 2026, nine Bitcoin developers announced on the bitcoin-dev list that "the availability of post-quantum signatures in Bitcoin" was now their top priority. They said they intend to draft proposals by the end of January 2027: a signature scheme, its integration into Bitcoin Script, and at least one new output type. They cited recent events, among them discoveries the US government had referred to the day before, and wrote that they were "not aware of any concrete attacks".

Four days later a design followed on Delving Bitcoin, posted by Antoine Poinsot for ten contributors. In outline:

- **A new output type** shaped like [BIP-360's](/glossary/bip-360) P2MR: the address commits to a tree of scripts and shows no public key.
- **[SHRINCS](/glossary/shrincs) as its cornerstone.** A [hash-based signature](/glossary/hash-based-signature) drafted for Bitcoin, not one of NIST's two as standardized.
- **An elliptic-curve option on a larger curve**, P-521, and a [hybrid](/glossary/hybrid-signature) that requires both kinds of signature. The post gives "immediate concerns about the security of 256-bit elliptic curves" as the reason for the larger curve. It names no attack.
- **A [Tripwire](/glossary/tripwire)** that would switch the elliptic-curve option off if that curve is ever shown broken. Its authors describe it as a way to set expectations, not as a security mechanism, and Pieter Wuille, one of them, wrote that it "isn't expected to trigger".
- **Nothing on today's curve alone.** As first posted, the design left out secp256k1, the curve Bitcoin uses now. A little over a day later its authors edited it to add options the post calls hybrids, in which a secp256k1 signature goes alongside the P-521 one. Antoine Poinsot called the earlier lack of them "an oversight". A spend signed with secp256k1 and nothing else is still not offered.

It is a design, and it is still moving: the first day of replies argued over much of it, and its authors edited it a little over a day after posting it. Nothing has been activated or scheduled. The new output type would be opt-in. What should happen to coins that never move, which is BIP-361's subject, is a separate question, and the design says its authors take no position on it.

Other plans have been posted since. On December 11 James O'Beirne posted Hashcover on Delving Bitcoin, in a post that lists four other people to contact about it. The post calls Hashcover a subset of that design: P2MR and a way to check SHRINCS signatures, without the larger curve and without the Tripwire. Unlike that design, it would keep today's signatures usable in the new output type, with a SHRINCS signature as something an owner can add. On December 14 Maxim Orlovsky posted [Golditree](/archive/t/2026/golditree-a-modular-non-coercive-soft-fork-proposal-for-hardening-bitcoin#m-8e398306) to the bitcoin-dev list: a different output type and a 448-bit curve in place of P-521, with today's signatures kept and no tripwire. Its first step has no post-quantum signature. Hash-based signatures are left for a second step about six months later, on its stated assumption that a quantum computer able to break today's signatures is not near.

On December 17 the group behind the December 7 design revised it and named it Waystone. The Tripwire in the outline above is gone, and so is the requirement that every wallet keep a SHRINCS path as a backup, though an owner may still add one. What remains is a P2MR output in which each key is on P-521, or is a SHRINCS key, or is a hybrid of the two, and any of these may have a secp256k1 key added. A key on secp256k1 by itself was still not accepted, which was the point the replies argued over most. The post says the revision puts ease of adopting the larger curve first, at the cost of complicating a possible later move to still stronger cryptography, and that very recent developments which cast doubt on smaller curves justify the choice.

Two days later the Hashcover plan changed as well. With P-521 added it took the name Hashstone, and the two plans came to share an output type, a larger curve and a hash-based signature. They parted mainly on one rule. Hashstone would accept a secp256k1 key by itself, on the argument that an owner who keeps that key unrevealed can go on paying cheaply and still fall back on a stronger branch if the curve weakens. Its opponents answer that public keys are shared too widely in practice for that protection to hold. On December 20 a third variation, Stonehedge, proposed allowing such a key behind a [tripwire](/glossary/tripwire) that its owner could override.

On December 22 Hashstone's authors posted draft BIPs, and the next day Brandon Black, with Eric Voskuil and James O'Beirne, [posted the plan to the bitcoin-dev list](/archive/t/2026/hashstone-shrincs-p521-signatures-in-p2mr-and-p2tr#m-99b4c82d) with code for three implementations of Bitcoin. In the drafts one signature check tells a secp256k1 key, a SHRINCS key and a P-521 key apart by its length, and the new script rules would be usable in Taproot outputs as well as in P2MR. The rule that divided the two plans was argued over through the week, and neither side gave way. Two ways out were proposed in the threads: activate both as two kinds of output, or activate Waystone first and consider a standalone secp256k1 key later, to which Hashstone's supporters answered that later is not a promise anyone can rely on. Designs for a tripwire that owners opt into were posted separately as well. None of these plans, Waystone included, has been adopted, and they are not the only ones on the table. Our [reader's guide](/archive/guides/post-quantum) follows the argument thread by thread.

On December 30 Waystone's authors [gave way on that rule](https://delvingbitcoin.org/t/waystone-updates/4108). Their post says a consensus change needs broad agreement, and that an output type in which every leaf must use stronger cryptography would not have it. A secp256k1 key by itself is now allowed in Waystone. The authors still "strongly" recommend the stronger schemes in every spending path: the post cites rising uncertainty about secp256k1 and recent claims of a breakthrough against elliptic curves, which it calls plausible but too recent to be certain. It says the known methods have no practical effect on the curve today, but that attacks improve and nobody should bet against their becoming practical. The same day they published three draft BIPs, a month ahead of the date the nine developers had given: [Waystone](https://github.com/BitcoinWaystone/bips/pull/2), the output type; Wayscript, its script rules; and Schnorr signatures for secp521r1, another name for P-521. Most of the first replies welcomed the change. On the bitcoin-dev list one developer was "mildly disappointed", writing that secp256k1 should not be deployed again in answer to doubts about it, but did not press the point. The same developer, a co-author of an earlier draft called CHECKSIGMUX, objected more strongly that Wayscript, which credits that draft, reworks its ideas when the two groups could have worked together. Now that Waystone allows a secp256k1 key by itself, that rule no longer divides the two plans, but they still differ. Hashstone's script rules would also work in Taproot outputs, Waystone's only in the new output type, and Hashstone's drafts tell kinds of key apart by length, Waystone's by a first byte. Neither plan has been adopted: these are drafts for review.

## The timeline

Estimates for when a [cryptographically-relevant quantum computer (CRQC)](/glossary/crqc-cryptographically-relevant-quantum-computer) arrives range from "as early as 2027" (Aggarwal et al., 2017) to multiple decades out. BIP-361's authors cite academic roadmaps pointing at 2027-2030. The Global Risk Institute's 2024 expert survey spreads the odds across a 5-to-30-year window, with roughly a one-in-five to one-in-three chance inside ten years.

The discipline is to plan for the optimistic case. In 2026 that case got harder to dismiss: the estimated size of the machine fell from millions of physical qubits to tens or hundreds of thousands (see [CRQC](/glossary/crqc-cryptographically-relevant-quantum-computer)), and one of the researchers behind the new estimates rated such a machine "within years" as not likely, meaning under a 50 percent chance, but possible, meaning over 10 percent. On December 2, 2026 the NSA told the operators of US national security systems to "immediately accelerate" their own move to post-quantum cryptography, citing discoveries disclosed by AI companies, which it did not describe, alongside the quantum threat. Three US agencies said the same day that those advances "do not present an immediate and widespread threat". The NSA's advisory tells operators what to look for by its own approved-algorithm lists and describes no attack; [Q-Day](/glossary/q-day) has the detail. The trend line is toward eventual capability - when, not whether. The five-year migration window in BIP-361 isn't paranoia; it's roughly the time it actually takes to coordinate wallets, exchanges, and custodians on a new signature scheme.

Go deeper in the [Quantum and Bitcoin rabbit hole](/rabbit-hole/quantum-and-bitcoin) - the full exposure measurement, what is and is not at risk, the honest timeline, and what to actually do today.

Spec: [BIP-361](https://github.com/bitcoin/bips/blob/master/bip-0361.mediawiki). NIST landing: [Post-Quantum Cryptography Project](https://csrc.nist.gov/projects/post-quantum-cryptography).

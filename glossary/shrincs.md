---
title: "SHRINCS"
slug: shrincs
linkText:
  - "SHRINCS"
  - "BIP 363"
  - "BIP-363"
draft: false
published: "2026-12-08"
updated: "2026-12-18"
shortDefinition: "A post-quantum signature scheme designed for Bitcoin and built only from SHA256. A wallet that keeps careful count of its signatures makes them as small as 548 bytes; after a restore from a seed backup it falls back to signatures of 5,777 bytes. A draft, not yet part of Bitcoin."
keyTakeaways:
  - "A hash-based signature scheme: its security rests only on the SHA256 hash function, which Bitcoin already depends on"
  - "Two signers in one key. A stateful part makes small signatures (548 to 4,615 bytes) while the wallet keeps count; a stateless part (5,777 bytes) needs no count and works after a restore from a seed backup"
  - "The public key is 48 bytes. Today's Schnorr signature is 64 bytes, and NIST's standardized hash-based scheme, SLH-DSA, makes signatures of 7,856 bytes at its smallest setting"
  - "Described by Jonas Nick on Delving Bitcoin on December 11, 2025; written up as a draft BIP and posted to the bitcoin-dev list on August 26, 2026. It was given a number, BIP-363, on December 15, 2026. A number is not approval"
  - "On December 7, 2026 a group of ten contributors proposed it as a cornerstone of a new output type. Nothing has been activated, and it cannot be used on Bitcoin today"
sources:
  - { label: "SHRINCS: A Compact Hash-Based Signature Scheme, BIP-363, a draft by conduition, Ethan Heilman, Mikhail Kudinov, Oleksandr Kurbatov, Jonas Nick and remix7531 (version 0.2.0, the text as of December 15, 2026): the name, Shrunken SPHINCS; the two components; the 48-byte public key; signature sizes of 548 to 4,615 bytes (stateful) and 5,777 bytes (stateless); 7,856 bytes for SLH-DSA-SHA2-128s; that it relies solely on its hash function; that a key pair in Bitcoin is typically used only a few times; that an implementation must refuse stateful signing when its counter is lost or uncertain", url: "https://github.com/SHRINCS/shrincs-bip/blob/main/SHRINCS.md" }
  - { label: "bitcoin/bips pull request 2407 - BIP 363: SHRINCS (opened December 10, 2026; read December 15, when it was still open): the comment 'Assigned 363' of December 15, 2026", url: "https://github.com/bitcoin/bips/pull/2407" }
  - { label: "SHRINCS/shrincs-bip pull request 167 - Change FXMSS leaf index to a 32-bit integer (merged December 15, 2026): the largest stateful signature goes from 4,619 bytes to 4,615", url: "https://github.com/SHRINCS/shrincs-bip/pull/167" }
  - { label: "BIP-3 - Updated BIP Process: BIP Editors assign the numbers, and 'number assignment facilitates the distributed discussion of ideas'", url: "https://github.com/bitcoin/bips/blob/master/bip-0003.md" }
  - { label: "Jonas Nick - SHRINCS: 324-byte stateful post-quantum signatures with static backups (Delving Bitcoin, December 11, 2025): the first full description, a combination of a stateless scheme and a stateful tree of one-time signatures that can be backed up with a static seed", url: "https://delvingbitcoin.org/t/shrincs-324-byte-stateful-post-quantum-signatures-with-static-backups/2158" }
  - { label: "Mikhail Kudinov and Jonas Nick - Hash-based Signature Schemes for Bitcoin (IACR Cryptology ePrint Archive, Paper 2025/2203, December 2025): the report whose appendix covers SHRINCS briefly", url: "https://eprint.iacr.org/2025/2203" }
  - { label: "conduition - SHRINCS: an efficient hash-based signature scheme for Bitcoin (first draft) (bitcoin-dev list, August 26, 2026): the draft BIP announced on behalf of the SHRINCS Working Group, with the warning 'Do NOT use in production'", url: "https://www.learnbitcoin.com/archive/t/2026/shrincs-an-efficient-hash-based-signature-scheme-for-bitcoin-first-draft#m-36494bd1" }
  - { label: "conduition - Re: A look at SHRINCS (bitcoin-dev list, June 9, 2026): the version published then was not the one that would be proposed for Bitcoin", url: "https://www.learnbitcoin.com/archive/t/2026/a-look-at-shrincs#m-93849b88" }
  - { label: "Jonas Nick - SHRIMPS: 2.5 KB post-quantum signatures across multiple stateful devices (Delving Bitcoin, March 27, 2026): a companion scheme in which backup devices loaded from the same seed make signatures of about 2,564 bytes", url: "https://delvingbitcoin.org/t/shrimps-2-5-kb-post-quantum-signatures-across-multiple-stateful-devices/2355" }
  - { label: "Antoine Poinsot, for ten contributors - Design for a Bitcoin cryptography upgrade (Delving Bitcoin, December 7, 2026; first post edited 03:38 UTC on December 9, 2026), and the replies read on December 8 and 9: SHRINCS 'as a cornerstone' and 'a permanent foundation for Bitcoin's signature security'; the question about how much independent cryptanalysis SHRINCS has seen (reply 16); Antoine Poinsot on SHRINCS as 'the long-term secure backup option' (reply 65)", url: "https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338" }
  - { label: "Pieter Wuille, for the group behind the December 7 design - Waystone: Bitcoin cryptography upgrade proposal (Delving Bitcoin, December 17, 2026; first post edited 23:56 UTC that day, read December 18, 2026): SHRINCS, as BIP-363, one of the key types, alone or in a hybrid, with the same sizes; backup SHRINCS branches no longer required", url: "https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789" }
relatedTerms:
  - hash-based-signature
  - stateful-and-stateless-signatures
  - slh-dsa-sphincs-plus
  - hybrid-signature
  - tripwire
  - bip-360
  - post-quantum-bitcoin
  - q-day
  - schnorr-signature
liveWidget: ~
---

SHRINCS is a signature scheme built for the day Bitcoin needs signatures that a quantum computer cannot forge. The name is short for "Shrunken SPHINCS": it is a slimmed-down relative of SPHINCS+, the hash-based scheme NIST standardized in 2024 as [SLH-DSA](/glossary/slh-dsa-sphincs-plus). It is still a draft. Nothing in Bitcoin uses it yet.

**Why it exists.** Every bitcoin signature today, [ECDSA](/glossary/ecdsa-elliptic-curve-digital-signature-algorithm) or [Schnorr](/glossary/schnorr-signature), rests on elliptic-curve math that a large enough quantum computer could break with [Shor's algorithm](/glossary/shors-algorithm). SHRINCS rests on something else. In the words of its draft, it "relies solely on the security of its underlying hash function", and that function is SHA256, which Bitcoin already depends on. That is what makes it a [hash-based signature](/glossary/hash-based-signature). The trouble with hash-based signatures has always been their size: the smallest standard SLH-DSA signature is 7,856 bytes, more than a hundred times a 64-byte Schnorr signature. SHRINCS is an attempt to shrink that without adding any new kind of math.

**How it works.** A SHRINCS key is two signers under one 48-byte public key, and a signature from either one is accepted.

- **The stateful part** is a tree of one-time keys. Each signature uses up the next unused one, so the wallet has to remember how many it has used. In return the signatures are small: 548 bytes at the smallest and up to 4,615, depending on the shape of tree the signer chooses and how much of it has been used. The draft builds on the fact that "a key pair in Bitcoin is typically used only a few times".
- **The stateless part** is SLH-DSA with a setting of its own, good for about a trillion signatures per key. It needs no count, and its signatures are 5,777 bytes.

The point of having both is the seed backup. Restore a wallet from its seed and it gets its keys back, but not the count of which one-time keys it already used. Reusing one can let anyone who sees both signatures forge new ones. So a restored wallet uses only the stateless part. The draft makes that a rule: if the count is "lost, corrupted, or otherwise uncertain, an implementation MUST refuse stateful signing." The [stateful and stateless signatures](/glossary/stateful-and-stateless-signatures) entry explains the trade.

**Where it came from.** Jonas Nick described SHRINCS on Delving Bitcoin on December 11, 2025. A report by Mikhail Kudinov and Jonas Nick from the same month, "Hash-based Signature Schemes for Bitcoin", covers it briefly in an appendix. A working group wrote it up as a draft BIP, which conduition posted to the bitcoin-dev list on August 26, 2026. The draft now names six authors: conduition, Ethan Heilman, Mikhail Kudinov, Oleksandr Kurbatov, Jonas Nick and remix7531. In March 2026 Jonas Nick added a companion scheme, SHRIMPS, in which several devices loaded from the same seed can each make signatures of about 2,564 bytes instead of falling back to the large ones.

**Where it stands.** On December 7, 2026, Antoine Poinsot posted on Delving Bitcoin a design written with nine other contributors for a new output type built like [P2MR](/glossary/bip-360), "with SHRINCS as a cornerstone". The post says it is intended as "a permanent foundation for Bitcoin's signature security", next to an elliptic-curve option and a [hybrid](/glossary/hybrid-signature) of the two. A little over a day later the authors edited the design to add hybrids that also carry secp256k1, the curve Bitcoin uses now. Announcing the edit, Poinsot wrote that SHRINCS is intended to be "the long-term secure backup option, but impractical for usage at scale due to size and lack of BIP32 xpubs or other features". (An [xpub](/glossary/xpub-extended-public-key) is what lets a wallet make fresh addresses without its private keys.) The group says it means to write BIP drafts with code. On December 17 it revised the design and named it Waystone. SHRINCS, under its number BIP 363, is still the only post-quantum signature in it, alone or in a hybrid, but a SHRINCS path is no longer something every wallet must include: that requirement went out with the [Tripwire](/glossary/tripwire).

The SHRINCS draft itself was submitted to the repository where Bitcoin's proposals are kept on December 10, 2026, and on December 15 it was given a number: BIP-363. A number is not approval. It is given so that people can discuss a proposal by name, and this one is still marked as a draft. As of December 15 it had not yet been added to the repository.

Using SHRINCS on Bitcoin would take a soft fork, and none has been proposed in final form, let alone activated.

**The fine print.**

- **The sizes changed between versions.** The December 2025 post is titled "324-byte stateful post-quantum signatures". The draft BIP of August 2026 gives 548 bytes at the smallest. In June 2026 conduition wrote on the list that the version published then was not the one that would be proposed. On December 15, 2026 the largest signature from the stateful part went from 4,619 bytes to 4,615. Any figure for SHRINCS needs its version and date.
- **It is new.** The announcement of August 2026 said "Do NOT use in production". The current text links a work-in-progress security proof. Among the replies to the December 7 design, one asked how much independent cryptanalysis SHRINCS has seen: it is built from well-studied parts, the reply said, but there is "some novelty in how they fit together".
- **It is not a standard.** Its stateless part runs NIST's SLH-DSA algorithms, but with a setting NIST did not standardize.
- **Nothing to do yet.** No wallet can lock coins to a SHRINCS key on Bitcoin today. Where your coins stand in the meantime is in [public key exposure](/glossary/public-key-exposure).

**Read it:** [the draft BIP](https://github.com/SHRINCS/shrincs-bip/blob/main/SHRINCS.md) (its Motivation and Overview sections are readable without the math), and [the first full description](https://delvingbitcoin.org/t/shrincs-324-byte-stateful-post-quantum-signatures-with-static-backups/2158) on Delving Bitcoin.

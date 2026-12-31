---
title: "Hybrid Signature"
slug: hybrid-signature
linkText:
  - "hybrid signature"
  - "hybrid signatures"
  - "hybrid signature scheme"
draft: false
published: "2026-12-08"
updated: "2026-12-31"
shortDefinition: "Two signatures of different kinds on one spend, both required: usually a classical one and a post-quantum one. The coins stay safe as long as either kind holds. A hedge for a time when the old math may be in doubt and the new code is unproven."
keyTakeaways:
  - "Both signatures must be valid, so a forger has to break both schemes. It is two locks on one door"
  - "It hedges two ways: against the elliptic curve failing, and against a flaw in a new post-quantum scheme or the wallet code that runs it"
  - "It is not the same as a backup path. An address that accepts either signature is only as strong as the weaker one until that one is switched off"
  - "The cost is size, since every spend carries both signatures, and more to build and check"
  - "The December 2026 design offers a hybrid of SHRINCS and a P-521 elliptic-curve signature as an option. A little over a day after it was posted its authors added hybrids that also carry secp256k1, the curve Bitcoin uses now. A path on secp256k1 alone was left out until December 30, 2026, when the authors added it as an option they advise against"
sources:
  - { label: "SHRINCS draft BIP (text as of December 8, 2026), section 'Why not a hybrid scheme?': the definition ('remains unforgeable as long as either component remains unforgeable'), the simplest construction (pair the keys, concatenate the signatures, accept only if both verify), and dedicated combiners such as Bird-of-Prey-2", url: "https://github.com/SHRINCS/shrincs-bip/blob/main/SHRINCS.md" }
  - { label: "Olaoluwa Osuntokun - Keeping the Hybrid Dream Alive w/ a Bigger Curve for Bitcoin (bitcoin-dev list, December 6, 2026): 'secure if the classical assumptions hold OR the post-quantum assumptions hold'; why a hybrid needs a classical half that is still trusted", url: "https://www.learnbitcoin.com/archive/t/2026/keeping-the-hybrid-dream-alive-w-a-bigger-curve-for-bitcoin#m-4c4f9f50" }
  - { label: "Antoine Poinsot, for ten contributors - Design for a Bitcoin cryptography upgrade (Delving Bitcoin, December 7, 2026; first post edited 03:38 UTC on December 9, 2026, under its own note '2026-12-08: add a hybrid secp256k1 option to both leaf versions'), and the replies read on December 8 and 9: the hybrids in each leaf version; 'Why add a hybrid option to the SHRINCS leaf?'; replies 6, 12, 30 and 31 on pairing SHRINCS with secp256k1; reply 65, Antoine Poinsot on the edit; reply 77 on what is still not possible", url: "https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338" }
  - { label: "Bitcoin Optech Newsletter #412 (July 3, 2026): concatenating two signatures is unforgeable if at least one scheme remains secure; whether tighter unified hybrids are worth their complexity", url: "https://bitcoinops.org/en/newsletters/2026/07/03/" }
  - { label: "Pieter Wuille, for the group behind the December 7 design - Waystone: Bitcoin cryptography upgrade proposal (Delving Bitcoin, December 17, 2026; first post edited 23:56 UTC that day, read December 18, 2026): the supported key types: P-521, SHRINCS, a hybrid in which the SHRINCS signature also covers the P-521 one, and each of the three with secp256k1 added; 'Why have explicit hybridized key types?'", url: "https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789" }
  - { label: "Matt Corallo, for Waystone's authors - Waystone Updates (Delving Bitcoin, December 30, 2026; read December 31, 2026): 'We are adding the option to use standalone secp256k1 in Waystone'; a consensus change needs broad agreement; the stronger schemes strongly recommended in every leaf; three draft BIPs published", url: "https://delvingbitcoin.org/t/waystone-updates/4108" }
relatedTerms:
  - shrincs
  - hash-based-signature
  - tripwire
  - stateful-and-stateless-signatures
  - schnorr-signature
  - elliptic-curve
  - multisig
  - bip-360
  - post-quantum-bitcoin
  - q-day
liveWidget: ~
---

A hybrid signature is two signatures on the same spend, made with two different kinds of cryptography, and both have to check out. In the Bitcoin proposals it usually means a classical signature on an [elliptic curve](/glossary/elliptic-curve) together with a post-quantum one. (The December 2026 design, below, also uses the word for three signatures together, and for two signatures on two different elliptic curves.) The SHRINCS draft gives the definition: a hybrid "remains unforgeable as long as either component remains unforgeable".

**Why bother with two.** Each half covers the other's weak spot.

- The elliptic-curve half is old, small and battle-tested, but a large enough quantum computer would break it. See [Q-Day](/glossary/q-day).
- The post-quantum half is built to survive that, but it is new. New schemes get less scrutiny than old ones, and new wallet code has new bugs.

Require both, and a thief has to beat both. Olaoluwa Osuntokun, arguing on the bitcoin-dev list in December 2026 that Bitcoin should deploy only hybrids, put it this way: the scheme is "secure if the classical assumptions hold OR the post-quantum assumptions hold".

**Two locks, not two doors.** This is the part that is easy to get wrong. Many post-quantum designs for Bitcoin give an address two ways to be spent: an elliptic-curve signature or a post-quantum one. That is two doors. A thief needs only the weaker door, so the address is exactly as strong as its weakest way in, until that way is switched off (see [Tripwire](/glossary/tripwire)).

A hybrid is two locks on one door. Nothing opens without both keys. It is the same idea as a 2-of-2 [multisig](/glossary/multisig), with two kinds of math in place of two people.

**How it is built.** The plain way is to put both public keys in the script and both signatures in the spend, and accept only if both verify. Cleverer constructions exist that fuse the two more tightly and save a few bytes. The SHRINCS draft looked at one, Bird-of-Prey-2, and judged the gain not worth the complexity for Bitcoin.

**The cost.**

- **Size.** Every spend carries both signatures. Next to a post-quantum signature of hundreds or thousands of bytes, an elliptic-curve signature adds little.
- **It only helps while both halves mean something.** If the classical half is already broken, it adds nothing. Osuntokun's post makes that point, and argues from it for a larger curve as the classical half.
- **More to build.** Two schemes to implement, test and keep working in every wallet.

**In the December 2026 design.** The design that Antoine Poinsot posted for ten contributors on December 7, 2026 had, as first posted, one hybrid. Its post-quantum branch could be signed with SHRINCS alone, or with a hybrid of SHRINCS and P-521. [SHRINCS](/glossary/shrincs) is the post-quantum half; P-521 is an elliptic curve with keys about twice as long as those of the curve Bitcoin uses now. The reason given is not doubt about the math: the authors say they are "very confident in the security assumptions underlying SHRINCS", and that "wallet implementation problems are a concern".

Several replies on the first day asked for something the design left out: a hybrid of SHRINCS with secp256k1, the curve Bitcoin already uses and its software already knows. One reply summed up the three as hedges against different things: "SHRINCS against quantum computers, secp256k1 against bugs in new code and anything specific to a new curve, and P-521 against a classical weakening of 256-bit curves". Matt Corallo, a signer of the December 3 statement, replied that the design's objection was to a secp256k1 path on its own, and that it "says nothing, of course, on the possibility of a SHRINCS+secp256k1 hybrid leaf type".

**The edit.** A little over a day after the design was posted, its authors changed it, under a note that reads "2026-12-08: add a hybrid secp256k1 option to both leaf versions". Poinsot wrote that the lack of such hybrids "was poorly motivated and an oversight", and gave the reason for adding them: "An option that doesn't exclusively consist of cryptography novel to Bitcoin is appealing". The design now reads:

- **Post-quantum leaves** are signed with "either SHRINCS, a hybrid SHRINCS+P-521, or a hybrid SHRINCS+P-521+secp256k1".
- **Elliptic-curve leaves** are signed with "P-521 or P-521+secp256k1".

The post calls the new options hybrids, "additive with today's time-tested secp256k1", and does not spell out how they are checked. By the definition above, every signature in one would have to be valid. The P-521+secp256k1 option pairs two elliptic curves and has no post-quantum half. In the design that job stays with SHRINCS.

Two things did not change. There is still no path on secp256k1 alone, and the post's section "Why no secp256k1?" stands as it was written. And secp256k1 comes only together with P-521, so the pairing those first replies asked for, SHRINCS with secp256k1 and nothing else, is still not offered. A reply some hours after the edit said so: adding SHRINCS "on top of secp256k1 alone, which several people asked for, still isn't possible". Poinsot had given the authors' view when he announced the edit: pairing secp256k1 with P-521 in the elliptic-curve leaf is, he wrote, "a far more practical way to continue using secp256k1 than only in combination with SHRINCS". That was where it stood on December 9.

**The revision.** On December 17 the group revised the design and named it Waystone. The two kinds of leaf became one, in which each key is marked with its kind. The kinds are P-521 alone, SHRINCS alone, and a hybrid of the two, and each of the three can have a secp256k1 key and signature added. So the pairing asked for on the first day, SHRINCS with secp256k1 and nothing else, is now offered. A spend on secp256k1 alone was still not offered. In the hybrid of SHRINCS and P-521, the post says, the SHRINCS signature also covers the P-521 one, so that nobody else can alter the pair as long as SHRINCS signatures cannot be altered. It gives two reasons for building the combinations in, where a script could assemble them from separate keys: a built-in hybrid avoids that problem of altered signatures if the weaker kind is ever broken, and software written for today's scripts needs fewer changes. On December 30 the authors [added](https://delvingbitcoin.org/t/waystone-updates/4108) a spend on secp256k1 alone, as an option they advise against.

**One caution about the larger-curve thread.** Osuntokun's post starts from a rumor, which the post itself calls "speculation". Nobody in the thread confirms it, and this entry does not rely on it. The case for hybrids does not depend on it either.

**Nothing to do yet.** None of this is in Bitcoin. No wallet can make a hybrid signature for real coins today.

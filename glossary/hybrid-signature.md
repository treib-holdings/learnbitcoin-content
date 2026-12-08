---
title: "Hybrid Signature"
slug: hybrid-signature
linkText:
  - "hybrid signature"
  - "hybrid signatures"
  - "hybrid signature scheme"
draft: false
published: "2026-12-08"
shortDefinition: "Two signatures of different kinds on one spend, both required: a classical one and a post-quantum one. The coins stay safe as long as either kind holds. A hedge for a time when the old math may be in doubt and the new code is unproven."
keyTakeaways:
  - "Both signatures must be valid, so a forger has to break both schemes. It is two locks on one door"
  - "It hedges two ways: against the elliptic curve failing, and against a flaw in a new post-quantum scheme or the wallet code that runs it"
  - "It is not the same as a backup path. An address that accepts either signature is only as strong as the weaker one until that one is switched off"
  - "The cost is size, since every spend carries both signatures, and more to build and check"
  - "The December 2026 design offers a hybrid of SHRINCS and a P-521 elliptic-curve signature as an option. Which curve belongs in it was being argued the next day"
sources:
  - { label: "SHRINCS draft BIP (text as of December 8, 2026), section 'Why not a hybrid scheme?': the definition ('remains unforgeable as long as either component remains unforgeable'), the simplest construction (pair the keys, concatenate the signatures, accept only if both verify), and dedicated combiners such as Bird-of-Prey-2", url: "https://github.com/SHRINCS/shrincs-bip/blob/main/SHRINCS.md" }
  - { label: "Olaoluwa Osuntokun - Keeping the Hybrid Dream Alive w/ a Bigger Curve for Bitcoin (bitcoin-dev list, December 6, 2026): 'secure if the classical assumptions hold OR the post-quantum assumptions hold'; why a hybrid needs a classical half that is still trusted", url: "https://www.learnbitcoin.com/archive/t/2026/keeping-the-hybrid-dream-alive-w-a-bigger-curve-for-bitcoin#m-4c4f9f50" }
  - { label: "Antoine Poinsot, for ten contributors - Design for a Bitcoin cryptography upgrade (Delving Bitcoin, December 7, 2026), and the replies read on December 8: a hybrid SHRINCS+P-521 option; 'Why add a hybrid option to the SHRINCS leaf?'; replies 6, 12, 30 and 31 on pairing SHRINCS with secp256k1", url: "https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338" }
  - { label: "Bitcoin Optech Newsletter #412 (July 3, 2026): concatenating two signatures is unforgeable if at least one scheme remains secure; whether tighter unified hybrids are worth their complexity", url: "https://bitcoinops.org/en/newsletters/2026/07/03/" }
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

A hybrid signature is two signatures on the same spend, made with two different kinds of cryptography, and both have to check out. In the Bitcoin proposals it means a classical signature on an [elliptic curve](/glossary/elliptic-curve) together with a post-quantum one. The SHRINCS draft gives the definition: a hybrid "remains unforgeable as long as either component remains unforgeable".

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

**In the December 2026 design.** The design that Antoine Poinsot posted for ten contributors on December 7, 2026 has a branch whose signatures are "either SHRINCS, or a hybrid SHRINCS+P-521". [SHRINCS](/glossary/shrincs) is the post-quantum half; P-521 is an elliptic curve with keys about twice as long as those of the curve Bitcoin uses now. The reason given is not doubt about the math: the authors say they are "very confident in the security assumptions underlying SHRINCS", and that "wallet implementation problems are a concern".

Several replies on the first day asked for something the design leaves out: a hybrid of SHRINCS with secp256k1, the curve Bitcoin already uses and its software already knows. One reply summed up the three as hedges against different things: "SHRINCS against quantum computers, secp256k1 against bugs in new code and anything specific to a new curve, and P-521 against a classical weakening of 256-bit curves". Matt Corallo, a signer of the December 3 statement, replied that the design's objection was to a secp256k1 path on its own, and that it "says nothing, of course, on the possibility of a SHRINCS+secp256k1 hybrid leaf type". That was where it stood on December 8.

**One caution about the larger-curve thread.** Osuntokun's post starts from a rumor, which the post itself calls "speculation". Nobody in the thread confirms it, and this entry does not rely on it. The case for hybrids does not depend on it either.

**Nothing to do yet.** None of this is in Bitcoin. No wallet can make a hybrid signature for real coins today.

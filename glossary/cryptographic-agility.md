---
title: "Cryptographic Agility"
slug: cryptographic-agility
linkText:
  - "cryptographic agility"
  - "crypto-agility"
  - "crypto agility"
  - "algorithm agility"
draft: false
published: "2026-12-08"
updated: "2026-12-18"
shortDefinition: "The ability of a system to replace one cryptographic algorithm with another without being rebuilt. In Bitcoin the idea is argued both ways: coins should be able to move to stronger signatures, yet a currency in which everyone picks their own cryptography is only as trusted as its weakest popular choice."
keyTakeaways:
  - "The principle, from internet engineering: assume every algorithm will become obsolete some day, and build in a way to move off it"
  - "Bitcoin already has the plumbing: new address versions and new script versions can introduce new signature checks by soft fork"
  - "The case for: a holder should be able to lock coins so that they survive a break of one algorithm, quantum or not, without waiting for an emergency"
  - "The case against treating it as a cure: your coins lose value if other people's coins are stolen, so what matters is what the whole network trusts, not what you chose"
  - "The December 7, 2026 design took a narrow line: one hash-based scheme, one larger curve (today's curve allowed only alongside it), and an expectation that the elliptic-curve option could be switched off later. Its revision of December 17, Waystone, dropped that expectation"
sources:
  - { label: "RFC 7696 - Guidelines for Cryptographic Algorithm Agility and Selecting Mandatory-to-Implement Algorithms (IETF Best Current Practice 201, November 2015): designers 'need to assume' that any algorithm will eventually become obsolete; protocols need ways to migrate", url: "https://www.rfc-editor.org/rfc/rfc7696" }
  - { label: "Ethan Heilman - Algorithm Agility for Bitcoin to maintain security in the face of quantum and classic breaks in the signature algorithms (bitcoin-dev list, February 9, 2026): two signature algorithms in separate script leaves, so that a break of one leaves the other; the coffee-can test; concern about a break that needs no quantum computer", url: "https://www.learnbitcoin.com/archive/t/2026/algorithm-agility-for-bitcoin-to-maintain-security-in-the-face-of-quantum-and#m-4511969b" }
  - { label: "Pieter Wuille - The limitations of cryptographic agility in Bitcoin (bitcoin-dev list, February 13, 2026): fungibility ties every holder to what others trust; Bitcoin 'essentially requires users to share trust assumptions in the cryptography'; adding a scheme at scale changes the assumption to both schemes being secure", url: "https://www.learnbitcoin.com/archive/t/2026/the-limitations-of-cryptographic-agility-in-bitcoin#m-c034bd66" }
  - { label: "NSA - NSA Advises Immediate Transition to Post-Quantum Cryptography to Protect National Security Systems (press release, December 2, 2026): 'Ensure systems support cryptographic agility'", url: "https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/" }
  - { label: "Antoine Poinsot, for ten contributors - Design for a Bitcoin cryptography upgrade (Delving Bitcoin, December 7, 2026; first post edited 03:38 UTC on December 9, 2026), and reply 45, read December 8: 'we cannot assume in today's climate that it will be the last one'; why a third curve was left out; the reply arguing for letting each holder choose", url: "https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338" }
  - { label: "Pieter Wuille, for the group behind the December 7 design - Waystone: Bitcoin cryptography upgrade proposal (Delving Bitcoin, December 17, 2026; first post edited 23:56 UTC that day, read December 18, 2026): the Tripwire and expected disabling removed; ease of adopting P-521 prioritized at the expense of complicating a later migration to stronger cryptography; an opt-in tripwire left for a separate proposal; 'one step' that is 'likely not the last'", url: "https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789" }
relatedTerms:
  - post-quantum-bitcoin
  - hybrid-signature
  - tripwire
  - shrincs
  - bip-360
  - bip-361
  - soft-fork
  - op-success
  - fungibility
  - q-day
liveWidget: ~
---

Cryptographic agility is the ability to swap out a cryptographic algorithm without rebuilding the system around it. The phrase comes from internet engineering, and in 2026 it became one of the fault lines in the debate over Bitcoin's signatures.

**The principle.** The internet's standards body wrote it down in 2015: "Protocol designers need to assume that advances in computing power or advances in cryptoanalytic techniques will eventually make any algorithm obsolete." A protocol therefore needs a way to move from one algorithm to another over time. Web encryption works this way: a browser and a server agree on an algorithm each time they connect, and old ones are retired.

**What Bitcoin already has.** Bitcoin cannot negotiate anything, because a coin's lock is written into the chain when the coin is created. What it has is room to add. New address versions and new script versions were left open on purpose, and a [soft fork](/glossary/soft-fork) can use them to introduce a new kind of signature check alongside the old. That is how Schnorr signatures arrived with Taproot. See [OP_SUCCESS](/glossary/op-success) for one of those openings.

Adding is the easy half. Bitcoin has never removed an algorithm, and coins locked the old way stay locked the old way until their owners move them.

**The case for.** In February 2026 Ethan Heilman proposed on the bitcoin-dev list that Bitcoin add a very conservative post-quantum signature to sit next to today's, expensive to use and meant for emergencies. A coin could then be locked with two algorithms in separate branches of its script. If one were broken, the owner would spend through the other, and the broken one's key would never have been shown.

The test Heilman set: "Someone should be able to bury an HD Seed in a coffee can and then dig it up in 75 years and spend those coins." The post was explicit that the danger was not only quantum. It named "classical breaks that do not require a quantum computer" as well.

**The limits.** Four days later Pieter Wuille opened a separate thread, "The limitations of cryptographic agility in Bitcoin", calling it "more a philosophical consideration" than a case for or against any proposal. The argument is about money, not math. Coins are interchangeable, so the value of yours depends on everyone else's being safe. If millions of coins sit behind an algorithm people fear is breakable, every coin may suffer, however carefully yours is locked. In Wuille's words, "despite being a currency for enemies, Bitcoin essentially requires users to share trust assumptions in the cryptography".

Two things follow in that argument.

- **Adding an option is not neutral.** Once a new scheme is widely used, the network no longer depends only on the old one being secure. It depends on both.
- **Removal is the hard part.** The only way to stop depending on a weakened algorithm is for nearly all coins to leave it, or for it to be switched off. The first is unlikely. The second takes coins from those who never moved, which is the dispute at the center of [BIP-361](/glossary/bip-361).

**How December 2026 answered it.** The NSA's advice to operators of government systems that month includes the line "Ensure systems support cryptographic agility". The design Bitcoin developers posted on December 7 was agile in a narrow, deliberate way.

- It offered a small menu: one hash-based scheme, [SHRINCS](/glossary/shrincs), one larger elliptic curve, P-521, and a [hybrid](/glossary/hybrid-signature) of the two. An edit a little over a day later lengthened the menu a little, with options the post calls hybrids: a signature on secp256k1, the curve Bitcoin uses now, alongside the P-521 one. A second larger curve, P-384, was left out because, its authors wrote, the benefit did not justify "the added complexity".
- It planned for removal from the start. The elliptic-curve branch came with a [Tripwire](/glossary/tripwire) and the stated expectation that it may be disabled.
- It did not claim to be final: "This is a migration attempt to new cryptography, but we cannot assume in today's climate that it will be the last one".

Not everyone in the thread wanted the menu kept small. One reply argued for giving holders several primitives and letting "them each choose their own threat model-based security configuration". That is the agility argument in its pure form, and Wuille's February post is the reply to it.

**The revision gave one part up.** On December 17 the group revised the design, as Waystone, and dropped the second point above: the Tripwire is gone, and with it the stated expectation that the larger curve may be disabled. The post names the trade. It puts ease of adopting the larger curve first, at the cost of complicating a possible later move to still stronger cryptography, which, the post says, very recent developments that cast doubt on smaller curves justify. It leaves a tripwire that owners opt into for a separate proposal. The menu is one item longer, with SHRINCS and secp256k1 now allowed as a pair. It is still short, though one reply called six combinations a lot. And the post still describes the change as one step that is likely not the last.

**In short.** Being able to change algorithms is necessary. It does not settle which algorithms a shared currency should trust, or what to do about coins that never change.

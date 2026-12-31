---
title: "Tripwire"
slug: tripwire
linkText:
  - "Tripwire"
draft: false
published: "2026-12-08"
updated: "2026-12-31"
shortDefinition: "A proposed consensus rule that switches off a kind of signature the moment someone proves it is broken. The proof is a spend from an address whose private key nobody has, which can only be done by breaking the math. A draft idea, not part of Bitcoin."
keyTakeaways:
  - "A one-way trigger: once tripped, the elliptic-curve spending paths it covers stop working from the next block, for everyone"
  - "The trigger is a spend from an address locked to a NUMS point, a key with no known private key. Making that spend proves the curve's math no longer holds"
  - "Named in Pieter Wuille's message to the bitcoin-dev list on June 25, 2026, which credits the idea to Tadge Dryja; conduition posted a draft BIP on December 5, 2026"
  - "Its designers say it is not expected to fire and is not a security feature. Its job is to make everyone using a new output type keep a post-quantum backup ready"
  - "It is disputed. Critics say it hands whoever can break the curve, or a future majority, a switch over other people's spending paths"
  - "The group that put a tripwire in its December 7, 2026 design took it out on December 17, in the revision it calls Waystone, and left an opt-in version for a separate proposal. Several opt-in designs were posted within a week; as of December 27 none had been taken into a plan"
sources:
  - { label: "Pieter Wuille - Giving teeth to expected EC disabling: P2XX(-T)(-ML) (bitcoin-dev list, June 25, 2026): the tripwire defined, credited to Tadge Dryja; a NUMS point spend disables elliptic-curve paths in the new output type as of the next block; an upper bound, not a replacement for a later soft fork; why disabling is then not confiscatory; how it differs from a canary; 'isn't actually expected to ever trigger'", url: "https://www.learnbitcoin.com/archive/t/2026/giving-teeth-to-expected-ec-disabling-p2xx-t-ml#m-50f4581e" }
  - { label: "conduition - Tripwire BIP draft (bitcoin-dev list, December 5, 2026): 'ECDLP Tripwire: Trigger for cryptanalytic breakthroughs'; a one-way trigger with two activation conditions, BIP-9 signaling with a 20-year timeout and a spend from the Tripwire Address; the address, a Taproot output keyed to BIP-341's NUMS point; new rules begin after the activation block; why a weaker-curve canary is rejected", url: "https://www.learnbitcoin.com/archive/t/2026/tripwire-bip-draft#m-e6b3a6be" }
  - { label: "Antoine Poinsot, for ten contributors - Design for a Bitcoin cryptography upgrade (Delving Bitcoin, December 7, 2026; first post edited 03:38 UTC on December 9, 2026), and the replies read on December 8 and 9: a Tripwire to disable the elliptic-curve leaf version; 'It is not a security mechanism'; replies 3 (Pieter Wuille), 9, 36, 37 and 80", url: "https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338" }
  - { label: "James O'Beirne - Hashcover: safeguard ECC break with mimimal change (Delving Bitcoin, December 11, 2026; the post lists four other people to contact): called in the post a subset of the December 7 design; P2MR and SHRINCS signature checking, with today's signatures kept; no larger curve and no Tripwire", url: "https://delvingbitcoin.org/t/hashcover-safeguard-ecc-break-with-mimimal-change/3559" }
  - { label: "Brandon Black - Hashcover and beyond: a three-tier path with SHRINCS, bigger curves, and tripwires (Delving Bitcoin, December 11, 2026): three separate soft forks, Hashcover first; tripwires as an optional third step, applying only to keys an owner has placed under them", url: "https://delvingbitcoin.org/t/hashcover-and-beyond-a-three-tier-path-with-shrincs-bigger-curves-and-tripwires/3567" }
  - { label: "Maxim Orlovsky - Golditree: A modular, non-coercive soft-fork proposal for hardening Bitcoin cryptography (6 Draft BIPs + BIP-54) (bitcoin-dev list, December 14, 2026): six draft BIPs; a different output type, P2ST; a 448-bit curve; today's signatures kept; no post-quantum signature in the first step, hash-based signatures in a second about six months later; no tripwire", url: "https://www.learnbitcoin.com/archive/t/2026/golditree-a-modular-non-coercive-soft-fork-proposal-for-hardening-bitcoin#m-8e398306" }
  - { label: "BIP-341 - Taproot: the NUMS point, whose X coordinate is the SHA256 hash of the base point's encoding", url: "https://github.com/bitcoin/bips/blob/master/bip-0341.mediawiki" }
  - { label: "BIP-9 - Version bits with timeout and delay: the miner-signaling method the draft reuses", url: "https://github.com/bitcoin/bips/blob/master/bip-0009.mediawiki" }
  - { label: "Pieter Wuille, for the group behind the December 7 design - Waystone: Bitcoin cryptography upgrade proposal (Delving Bitcoin, December 17, 2026; first post edited 23:56 UTC that day, read December 18, 2026): the Tripwire and the expectation of disabling removed after push-back; a SHRINCS backup branch no longer required; an opt-in tripwire left for a separate proposal or a later change", url: "https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789" }
  - { label: "shafemtol - Stonehedge: secp256k1 on Waystone with spend-time-optional Tripwire (Delving Bitcoin, December 20, 2026; first post edited 23:07 UTC that day, read December 21, 2026): a secp256k1 key type for Waystone; a trigger that invalidates ordinary signatures by such keys from the next block; a hidden inner key whose reveal stays valid after the trigger; called by its author a quick draft; replies 9 to 15", url: "https://delvingbitcoin.org/t/stonehedge-secp256k1-on-waystone-with-spend-time-optional-tripwire/3838" }
  - { label: "Miguel Medeiros - Freestone: opt-in Tripwire per leaf on top of Hashstone? (Delving Bitcoin, December 22, 2026; read December 27, 2026): a mark that opts a secp256k1 or P-521 leaf in to a tripwire for its curve; called by its author a rough sketch; what fires the trigger left open; replies 2 and 3 on coins frozen when every leaf is marked and no SHRINCS leaf is kept", url: "https://delvingbitcoin.org/t/freestone-opt-in-tripwire-per-leaf-on-top-of-hashstone/3953" }
  - { label: "Jeremy Rubin - Implementing Opt-In Tripwire via UTXO Existence (OP_UTXOEXISTS / Canary Outpoints) (Delving Bitcoin, December 23, 2026; read December 27, 2026): a spending path that works only while a named canary output, locked to a NUMS point, is unspent; the post's own list of difficulties; reply 2 (Anthony Towns: the earlier SCRAM design, and canaries as a preventative measure only)", url: "https://delvingbitcoin.org/t/implementing-opt-in-tripwire-via-utxo-existence-op-utxoexists-canary-outpoints/3995" }
relatedTerms:
  - nums-point
  - shrincs
  - hybrid-signature
  - bip-360
  - bip-361
  - q-day
  - soft-fork
  - bip-9-versionbits
  - coin-freeze
  - elliptic-curve
  - post-quantum-bitcoin
liveWidget: ~
---

A tripwire, in the Bitcoin proposals of 2026, is a rule that would switch off a kind of signature the moment somebody proves that kind of signature is broken. It is an idea in drafts. Nothing in Bitcoin works this way today.

**The problem it answers.** Proposals for a post-quantum Bitcoin offer a new kind of address that can be spent two ways: with a familiar [elliptic-curve](/glossary/elliptic-curve) signature, which is small and cheap, or with a much larger post-quantum signature kept as a backup. The plan is that if the curve is ever broken, a later [soft fork](/glossary/soft-fork) turns the elliptic-curve way off and everyone uses the backup.

But a plan is not a rule. Nobody can promise what a future Bitcoin community will agree to, or how fast. And if some users never set up the backup, turning the curve off would lock them out of their coins, which is an argument for never turning it off.

**The mechanism.** Pick a public key for which nobody has the private key. Bitcoin already has such a thing, a [NUMS point](/glossary/nums-point): a point on the curve made from a hash, so that no one could have chosen it with a private key in hand. Write into the consensus rules that if a signature for that key ever appears on the chain, the elliptic-curve spending paths in the new address type are disabled from the next block.

Under ordinary conditions that signature cannot exist. The only way to make it is to break the curve (or the hash function the point was made with). Pieter Wuille, who set the idea out on the bitcoin-dev list on June 25, 2026, and credited it to Tadge Dryja, called such a signature "an unequivocal proof that the secp256k1 ECDLP assumption no longer holds". Anyone who can break the curve can trip the wire, and needs nobody's permission.

**What it is for.** The same message says the tripwire "isn't actually expected to ever trigger". The expectation is still that people would agree to disable the curve in time. The tripwire sets a latest possible moment, and it changes how people behave before then. Because the switch could be thrown at any time, everyone using the new address type has to keep the backup path working. And because everyone was told so from the start, switching the curve off later takes nothing from anyone who followed the rules. In the message's words, it "cannot be considered confiscatory".

**It is not a canary.** A different idea, the canary, watches for a proven break of a weaker, smaller curve as an early warning. A Tripwire Spend gives no warning: it can only happen as proof that the real curve is broken. The December 2026 draft considers the canary design as a trigger and says: "We reject this approach."

**The draft.** On December 5, 2026, conduition posted a draft BIP, "ECDLP Tripwire: Trigger for cryptanalytic breakthroughs". It defines only the trigger; what happens afterward is left to other proposals that depend on it. It can go off in two ways:

- **A Tripwire Spend.** Any valid spend from the Tripwire Address, a [Taproot](/glossary/taproot) address whose key is the NUMS point given in BIP-341.
- **Miner signaling.** The [BIP-9](/glossary/bip-9-versionbits) method, with a timeout 20 years out, so that miners can trip it deliberately if a break is seen coming.

It is one-way. Once tripped it stays tripped.

**In the December 2026 design.** The design that Antoine Poinsot posted for ten contributors on December 7 included a tripwire for its elliptic-curve branch, which uses a larger curve, P-521. Wallets would have had to include a [SHRINCS](/glossary/shrincs) path so that coins stay spendable if it trips. The post is frank about its purpose: "It is not a security mechanism as it can only be triggered by a benign ECDLP breaker." A thief who could break the curve would take coins and stay quiet. Only someone who wanted the network to know would trip it.

**The objections.** The replies were not all friendly.

- One reply said it "gives a well-resourced attacker (or a future soft-fork coalition) the ability to permanently disable spending paths" that might still suit smaller holders, leaving them with the larger, costlier signatures for good.
- Another called it "overcooked" for the purpose.
- A third could accept a tripwire that users opt into, and called a mandatory one "a deal-breaker".

A little over a day after the design was posted, its authors edited it to add options that pair P-521 with secp256k1, the curve Bitcoin uses now (see [hybrid signature](/glossary/hybrid-signature)). The edit changed nothing in what the post says about the tripwire. The elliptic-curve leaves it would switch off then included that pairing. The objections went on: a reply after the edit called the tripwire "a non-starter by design".

**In the plans that followed.** Three of the plans posted in the week after the December 7 design handle the tripwire in other ways. Hashcover, posted on Delving Bitcoin on December 11, leaves it out: the post calls it complex and, in its authors' view, close to the argument over freezing coins. The same day Brandon Black, one of the people named on the Hashcover post, set out a longer path as three separate changes: Hashcover first, and, as an optional later step, tripwires that would switch off only the keys an owner had chosen to place under them. [Golditree](/archive/t/2026/golditree-a-modular-non-coercive-soft-fork-proposal-for-hardening-bitcoin#m-8e398306), posted to the bitcoin-dev list on December 14, has no tripwire. Our [reader's guide](/archive/guides/post-quantum) follows these plans as they change.

**Dropped from the design.** On December 17 the group revised its design, named it Waystone, and took the tripwire out, along with the stated expectation that the larger curve could be switched off if it came under threat. The post, by Pieter Wuille, says the group met a lot of push-back on this part, and that a change of this kind needs agreement and adoption to get anywhere. With the tripwire went the rule that wallets must include a SHRINCS path; an owner may still add one. The post names the cost and its reason: the revision makes the larger curve easier to adopt and could make a later move to still stronger cryptography harder, which, it says, very recent developments that cast doubt on smaller curves justify. It leaves the idea open. A tripwire that owners opt into could be proposed by itself, or added by a later change.

**Proposed again, with an override.** On December 20 a forum member posted Stonehedge, a variation on Waystone that would bring a tripwire back in a narrower form. It adds what Waystone left out until December 30, a secp256k1 key usable by itself in the new output type, and puts only that kind of key under a tripwire. Anyone able to prove a break of the curve could trip it, and from the next block ordinary signatures by such keys would be invalid. An owner could prepare by building the key around a hidden second key: a spend that reveals the hidden key would still be valid after the trigger. The aim is to stop a thief who knows only the public key without locking out the owner. The post calls itself a quick draft. Among the replies, Hunter Beast, an author of [BIP-360](/glossary/bip-360), objected that a warning of this kind belongs in wallet software and not in consensus, though Hunter Beast would accept a voluntary tripwire under a separate output version. Replies in the Waystone thread have also asked for an opt-in tripwire as part of the same change. Pieter Wuille, who had written that one could come in a later change, prefers a separate kind of leaf for it to a flag on each key.

**Opt-in versions, posted on their own.** Within a week of Waystone, designs for a tripwire that owners choose were posted to Delving Bitcoin as proposals of their own. Freestone, of December 22, would let a wallet mark a secp256k1 or P-521 leaf when it creates an output; if the trigger for that curve fired, only marked leaves would stop working. Its post calls it a rough sketch and leaves open what would fire the trigger. A reply pointed out that an owner who marked every leaf and kept no SHRINCS leaf would have the coins frozen if the triggers fired. On December 23 Jeremy Rubin described a way to build the trigger from an ordinary coin: someone locks a reward to a key that nobody holds, and a leaf carries the condition that it works only while that coin is unspent. The post calls the coin a canary, in a different sense from the weaker-curve canary above: in its basic form the coin is locked on the curve it guards, so taking it proves what a Tripwire Spend would. Rubin also allows for earlier warnings, such as a coin on a weaker curve or one held by a party the owner trusts. Both posts raise the objection made to every tripwire, that a thief has no reason to set it off, and Anthony Towns replied that canaries of this kind seem suited to prevention only. As of December 27 neither Waystone nor Hashstone had taken one in.

Whether coins in today's old address types should ever be frozen is argued separately. See [BIP-361](/glossary/bip-361). The December design says it takes no position on that.

**Read it:** [Pieter Wuille's message](/archive/t/2026/giving-teeth-to-expected-ec-disabling-p2xx-t-ml#m-50f4581e) of June 25, 2026, and [the draft BIP](/archive/t/2026/tripwire-bip-draft#m-e6b3a6be).

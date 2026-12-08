---
title: "Commit-Reveal Rescue"
slug: commit-reveal-rescue
linkText:
  - "commit-reveal rescue"
  - "commit/reveal rescue"
draft: false
published: "2026-12-08"
shortDefinition: "A proposed way to move bitcoin safely if signatures can ever be forged: publish a fingerprint of the spend, wait until it is buried in the chain, then reveal the spend. It works only where the owner still holds a secret an attacker lacks, such as a key hidden behind a hash. Not part of Bitcoin."
keyTakeaways:
  - "Two steps in place of one: commit to a spend with a hash, then reveal it later. The blockchain's ordering does the work a signature no longer can"
  - "The simplest versions need no new signature scheme, which is why the idea keeps being proposed as a fallback if a break arrives before Bitcoin is ready"
  - "It only helps coins with something still hidden, most simply a public key or script that has never appeared on the chain. The earliest coins, paid straight to a public key, have nothing hidden at all"
  - "The idea runs from a 2014 paper, Fawkescoin, through a 2018 proposal by Tim Ruffing to soft-fork designs by Tadge Dryja (2025) and conduition (2026)"
  - "It would have to be added by a soft fork, safest before any break, and no version has been adopted"
sources:
  - { label: "Joseph Bonneau and Andrew Miller - Fawkescoin: A cryptocurrency without public-key cryptography (2014; PDF): a currency that replaces signatures with hash-based Guy Fawkes signatures", url: "http://www.jbonneau.com/doc/BM14-SPW-fawkescoin.pdf" }
  - { label: "Tim Ruffing - Re: Transition to post-quantum (bitcoin-dev list, February 15, 2018): a commit step and a decommit step for hashed addresses; the first commitment in the chain wins; 'Commitments never expire'; the flooding problem; the likeness to Adam Back's committed transactions of 2013; a recovery rule could be deployed even after a break, 'not optimal but possible'", url: "https://www.learnbitcoin.com/archive/t/2018/transition-to-post-quantum#m-f1a5e528" }
  - { label: "Tadge Dryja - Post-Quantum commit / reveal Fawkescoin variant as a soft fork (bitcoin-dev list, May 28, 2025): why a scheme that works after a quantum computer arrives is useful; it only works for hashed keys unknown to the network; a simple scheme, its attack, and a 100-block delay as a mitigation; 'Reorgs can steal coins'", url: "https://www.learnbitcoin.com/archive/t/2025/post-quantum-commit-reveal-fawkescoin-variant-as-a-soft-fork#m-9e1572d7" }
  - { label: "conduition - DropKick: a minimal commit/reveal PQ rescue protocol (bitcoin-dev list, August 20, 2026): the blockchain 'as a trustless timestamping service'; a rescue for coins not moved by Q-Day, provided it is deployed before; any secret the owner holds and an attacker lacks; no rescue for P2PK; the miner-censorship trade-off", url: "https://www.learnbitcoin.com/archive/t/2026/dropkick-a-minimal-commit-reveal-pq-rescue-protocol#m-c7d20050" }
  - { label: "BIP 361 - Post Quantum Migration and Legacy Signature Sunset (draft): after its Phase B, old coins move only through a quantum-safe rescue protocol; commit/reveal protocols compared with proof-based ones", url: "https://github.com/bitcoin/bips/blob/master/bip-0361.mediawiki" }
relatedTerms:
  - q-day
  - bip-361
  - public-key-exposure
  - address-reuse
  - post-quantum-bitcoin
  - hash
  - soft-fork
  - opreturn
  - zero-knowledge-proof
  - tripwire
liveWidget: ~
---

A commit-reveal rescue is a way to spend a coin in two steps so that the spend stays safe even if signatures can be forged. It is one of the main ideas for what happens to bitcoin that has not moved to new addresses by [Q-Day](/glossary/q-day). Nothing like it is in Bitcoin today.

**The problem.** Spending a coin today means showing its [public key](/glossary/public-key) and a signature. If an attacker can work the private key out of the public key, the moment you broadcast a payment you have handed over what the attacker needs to replace it with a payment to themselves. A signature no longer proves who the owner is.

**The idea.** Use the one thing an attacker cannot fake: the order in which things were written into the blockchain.

1. **Commit.** Publish a [hash](/glossary/hash) of your spend, or of the secret that unlocks your coin. The hash gives nothing away.
2. **Wait** until that commitment is buried under enough blocks.
3. **Reveal** the spend. Nodes check that it matches a commitment already in the chain, and that the commitment is old enough.

An attacker who only learns your key when you reveal it is too late. They cannot produce a commitment older than yours. In the words of one 2026 design, the scheme uses the blockchain "as a trustless timestamping service".

**Why it keeps coming back.** In its simplest form it needs no new kind of signature. Tadge Dryja put the case on the bitcoin-dev list in May 2025: "With commit / reveal schemes Bitcoin can keep working after a QC shows up, even if we haven't defined a PQ signature scheme and everyone's still got P2WPKH outputs." It is a fallback for a break that arrives early, and a way out for people who never migrated. Later designs differ on this point: DropKick has the owner name a post-quantum key to send the coins to, so it assumes such keys exist.

**Where it came from.**

- **2014.** Joseph Bonneau and Andrew Miller described Fawkescoin, "a simple cryptocurrency using no public-key cryptography", in which every payment is a commitment followed by a reveal.
- **2018.** Tim Ruffing set out a version for Bitcoin's existing hashed addresses on the bitcoin-dev list: a commit step, a decommit step, and the rule that the first valid commitment in the chain wins. The message notes its likeness to an idea Adam Back had posted in 2013 for another purpose.
- **2025.** Dryja reworked it as a soft fork and walked through the ways simple versions fail.
- **2026.** conduition's DropKick packaged it as a rescue for those who do nothing before Q-Day, with the condition that the rule itself is deployed in time.

**How the simple version breaks.** Dryja's post starts with the naive design, a spend whose transaction ID must appear in an earlier [OP_RETURN](/glossary/opreturn), and shows the hole in it. When you reveal, the attacker sees your key, makes a commitment of their own for a transaction paying themselves, and tries to get both confirmed before yours. A forced wait helps: with a 100-block minimum, the attacker has to keep your transaction out of the chain for 100 blocks. Tying each commitment to one coin and counting only the first sounds like the fix, but the post shows that it would let anyone freeze a coin by committing garbage. The design it arrives at has the commitment also prove knowledge of the still-hidden public key, so that nodes can later tell real commitments from fake ones and honor the first real one.

**The limits.**

- **Something must still be hidden.** In Dryja's words that scheme "only works for keys that are pubkey hashes (or script hashes) with pubkeys that are unknown to the network". A coin at a hashed address that has never been spent from qualifies. Reused addresses and Taproot key spends do not. DropKick widens the net to any secret the owner holds and an attacker lacks, such as the seed a wallet's keys were derived from. Nothing reaches the earliest pay-to-public-key coins, where no such secret is known. See [public key exposure](/glossary/public-key-exposure).
- **It is slow and takes more space.** Every spend takes two entries in the chain, with a wait between them.
- **Commitments are cheap to fake.** Ruffing's 2018 message names the main problem: anyone can flood the chain with commitments that will never be revealed.
- **Timing.** The rule needs a [soft fork](/glossary/soft-fork). conduition's design has to be in force before Q-Day. Ruffing held in 2018 that a recovery rule could still be added after a break: "not optimal but possible".
- **The chain itself can be turned against it.** Dryja lists the first problem plainly: "Reorgs can steal coins." An attacker who can rewrite the chain back past your commitment can get theirs in first. DropKick trades away some safety of its own, accepting that miners could censor a reveal to gain a chance at the coins.

**Where it sits in the debate.** [BIP-361](/glossary/bip-361) would, after a deadline, let old coins move only through a "quantum-safe rescue protocol". Commit-reveal is one candidate for hashed coins. Proving knowledge of a wallet's seed with a [zero-knowledge proof](/glossary/zero-knowledge-proof) is another. The BIP itself compares them: commit/reveal protocols can likely scale "even more efficiently", it says, "at the expense of a more challenging multi-step security model". Neither helps the earliest pay-to-public-key coins, which have nothing hidden: no hash and no seed.

**Same words, different things.** Inscriptions use a "commit" and a "reveal" transaction to put data on the chain, and multi-signature protocols have signers commit to values before revealing them. Neither has anything to do with this.

**Read it:** [Tadge Dryja's post](/archive/t/2025/post-quantum-commit-reveal-fawkescoin-variant-as-a-soft-fork#m-9e1572d7) is the clearest walk through the design and its traps.

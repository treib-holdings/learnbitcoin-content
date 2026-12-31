---
title: "Q-Day"
slug: q-day
linkText:
  - "Q-Day"
draft: false
published: "2026-12-08"
updated: "2026-12-31"
shortDefinition: "Shorthand for the day a quantum computer can work a private key out of a public key fast enough to steal coins. Nobody knows the date, and it may not be a single day: the first such machine could be slow, and its owner might not announce it."
keyTakeaways:
  - "Q-Day is the day a cryptographically relevant quantum computer exists and can be used. It is a threshold, not a date on a calendar"
  - "On that day, coins whose public key is already visible could be taken. Coins behind a hash, at an address never spent from, hold until they are spent"
  - "It may pass unnoticed. BIP 361 warns that an attacker could take coins slowly and say nothing, so that Q-Day 'may be only known much later'"
  - "It is about quantum computers. A break of the same math by ordinary computers would hurt in the same places but is a different event"
  - "Estimates of when run from a few years to no time soon. Bitcoin's developers are preparing without agreeing on a date"
sources:
  - { label: "BIP 361 - Post Quantum Migration and Legacy Signature Sunset (draft, assigned February 11, 2026): 'Q-Day may be only known much later'; over 34% of all bitcoin had revealed a public key on-chain as of March 1, 2026; road-maps that estimate a cryptographically relevant quantum computer as early as 2027-2030", url: "https://github.com/bitcoin/bips/blob/master/bip-0361.mediawiki" }
  - { label: "BIP 360 - Pay-to-Merkle-Root (draft): long exposure attacks, on keys left visible on the chain, 'are likely to be the earliest quantum attacks made possible on Bitcoin'; short exposure attacks, on keys visible only while a payment waits to confirm", url: "https://github.com/bitcoin/bips/blob/master/bip-0360.mediawiki" }
  - { label: "Tanuj Khattar, Adam Zalcman, Martin Ekera, Ryan Babbush and Craig Gidney - Quantum attacks on elliptic curve cryptography within the block times of most cryptocurrencies (arXiv 2612.13694, December 8, 2026; four authors at Google Quantum AI, Martin Ekera at KTH and the Swedish NCSA): a fleet of machines working in parallel cuts the time to find a key, once it is seen, to about 21 seconds on fast hardware; slower kinds of machine, taken as 100 times slower, would succeed against Bitcoin with probability exceeding 3 percent", url: "https://arxiv.org/abs/2612.13694" }
  - { label: "Pieter Wuille - Giving teeth to expected EC disabling: P2XX(-T)(-ML) (bitcoin-dev list, June 25, 2026): the word as developers use it, 'when Q-day is too close'", url: "https://www.learnbitcoin.com/archive/t/2026/giving-teeth-to-expected-ec-disabling-p2xx-t-ml#m-50f4581e" }
  - { label: "Murch, for nine developers - Joint statement on post-quantum signature prioritization (bitcoin-dev list, December 3, 2026): post-quantum signatures as their top priority; 'not aware of any concrete attacks'", url: "https://www.learnbitcoin.com/archive/t/2026/joint-statement-on-post-quantum-signature-prioritization#m-343216a0" }
  - { label: "Antoine Poinsot, for ten contributors - Design for a Bitcoin cryptography upgrade (Delving Bitcoin, December 7, 2026), and the replies read on December 8: it says it addresses a 'claimed cryptanalysis breakthrough', and aims to cover 'a scenario where secp256k1 security is weakened through classical cryptanalysis'; reply 40 on not having seen the details", url: "https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338" }
  - { label: "NSA - NSA Advises Immediate Transition to Post-Quantum Cryptography to Protect National Security Systems (press release, December 2, 2026): 'recent discoveries that impact the security of some cryptographic systems currently in use'", url: "https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/" }
  - { label: "Office of the National Cyber Director, NSA and CISA - Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities (December 2, 2026): recent advances 'do not present an immediate and widespread threat to that cryptography'", url: "https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662453/joint-statement-from-oncd-nsa-and-cisa-on-recent-advances-in-cryptographic-and/" }
  - { label: "NSA - Immediate Actions to Push Toward Post-Quantum (cybersecurity advisory PP-26-4956, December 2026, version 1.0; PDF, seven pages): the inventory step lists algorithms 'not approved in CNSA 2.0 or CNSA 1.0'; the document describes no attack", url: "https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF" }
  - { label: "ODNI, ONCD, NSA, CISA and NIST - USG Follow-Up Joint Statement on Post-Quantum Cryptography (December 30, 2026): the algorithms to move first 'in light of recent advancements by frontier SI labs', to be treated with 'an increased sense of urgency and prioritization'; among them 'Prime Field Elliptic Curves other than P-384 or P-521 (such as EC DH P-256, EC DSA P-256, or Ed25519)'; three other families 'the most vulnerable'; elliptic curve cryptography 'should be quickly transitioned'; names neither secp256k1 nor Bitcoin; describes no attack", url: "https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/" }
  - { label: "NIST - Accelerating Cryptographic Algorithm Transition Timelines (December 30, 2026): elliptic curves smaller than 384 bits deprecated now and disallowed after December 31, 2027, 'except for verifying signatures and recomputing keys for information that is already protected'; P-384 and larger curves deprecated after December 31, 2028", url: "https://csrc.nist.gov/News/2026/accelerating-cryptographic-algorithm-transition" }
  - { label: "Tao Effect - Re: Tripwire BIP draft (bitcoin-dev list, December 5, 2026): the skeptical view, 'There is no urgency'", url: "https://www.learnbitcoin.com/archive/t/2026/tripwire-bip-draft#m-cbe870d5" }
relatedTerms:
  - crqc-cryptographically-relevant-quantum-computer
  - public-key-exposure
  - shors-algorithm
  - post-quantum-bitcoin
  - bip-361
  - bip-360
  - address-reuse
  - tripwire
  - shrincs
  - hybrid-signature
liveWidget: ~
---

Q-Day is shorthand for the day a quantum computer becomes able to break the public-key cryptography in everyday use, Bitcoin's included. On that day, somebody with such a machine could take a bitcoin public key and work out the private key behind it.

The machine has a name of its own, a cryptographically relevant quantum computer, or [CRQC](/glossary/crqc-cryptographically-relevant-quantum-computer). Q-Day is the day one exists and can be used. Bitcoin's draft proposals use the word as a marker: before Q-Day, after Q-Day.

**What would happen to bitcoin.** The attack is [Shor's algorithm](/glossary/shors-algorithm), and it needs a public key to start from. So the question for any coin is whether its public key can be seen.

- **Keys already visible.** Early coins paid straight to a public key, [Taproot](/glossary/taproot) addresses, and any address that has been spent from and still holds coins. These could be attacked at leisure. BIP 361 counted over 34 percent of all bitcoin in this state as of March 1, 2026. See [public key exposure](/glossary/public-key-exposure).
- **Keys behind a hash.** An address that has never been spent from shows only a hash of its key, and Shor's algorithm cannot start from a hash. These coins hold until the owner spends, which reveals the key for the minutes the payment waits to confirm.
- **Mining and the chain itself** rest on hash functions, which a quantum computer weakens without breaking. See [Grover's algorithm](/glossary/grovers-algorithm).

**Why "day" is the wrong word.** The name suggests a morning when everything changes. Two things make that unlikely.

First, the earliest machines would be slow. BIP 360 expects attacks on keys that have sat in the open for years to come first, since the attacker has "ample time", and attacks fast enough to catch a key during the minutes of a payment to come later. The two may not arrive together. A paper posted on December 8, 2026 argues the gap could be narrower than that: by its estimate a fleet of machines working together could run the fast attack, and even slow machines would have some chance at it. No such fleet has been built. See [public key exposure](/glossary/public-key-exposure).

Second, nobody has to announce it. Whoever gets there first may prefer to stay quiet. BIP 361 warns of an attacker who drains coins slowly so as not to alert anyone: "Q-Day may be only known much later".

**When.** Nobody knows. BIP 361 cites road-maps that put a CRQC "as early as 2027-2030". One poster on the developers' list sees no reason for haste and says so bluntly: "There is no urgency." The hardware milestones that would settle it are in the [CRQC](/glossary/crqc-cryptographically-relevant-quantum-computer) entry. Neither camp can prove a date, and changing Bitcoin's signatures would take years in any case.

**Not every break is Q-Day.** The word is about quantum computers. The same elliptic-curve math could in principle be weakened another way, by better mathematics run on ordinary computers. That would not be Q-Day, though a coin with a visible key would be exposed in much the same way.

The distinction mattered in December 2026. On December 2 the NSA [told the operators of US national security systems](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) to "immediately accelerate the transition to post-quantum cryptography", saying that AI companies (its term is "Frontier SI companies") had disclosed "recent discoveries that impact the security of some cryptographic systems currently in use". It called this a threat "alongside the existing concerns about quantum computing". Three US agencies said the same day that those advances "do not present an immediate and widespread threat to that cryptography". Neither statement said which systems were meant.

The NSA's [advisory](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF) of the same week is a checklist for those operators. Its first step is to find algorithms "not approved in CNSA 2.0 or CNSA 1.0", the agency's own approved lists, and its examples include "elliptic curves other than P-384 or P-521". Bitcoin's curve, secp256k1, falls under that description, as does every curve that was never on those lists. The advisory gives no reason beyond the lists and describes no attack.

On December 3, 2026, nine Bitcoin developers made post-quantum signatures their top priority, citing recent events and adding that they were "not aware of any concrete attacks". A design posted on December 7 says it addresses a "claimed cryptanalysis breakthrough" and aims to cover "a scenario where secp256k1 security is weakened through classical cryptanalysis". People discussing it the next day said they had not seen the details of the claim. This entry makes no guess about it.

On December 30 five US agencies, NIST among them, [followed up](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/) with guidance for the private sector. They said the US government had determined that mathematical discoveries by US AI labs had revealed findings that "pose a risk to some traditional public key cryptography". They said their assessment had not changed, but that the move to post-quantum cryptography should be treated "with an increased sense of urgency and prioritization". They then listed what to move first in light of those findings. The list includes "Prime Field Elliptic Curves other than P-384 or P-521", with P-256 and Ed25519 as its examples. Bitcoin's curve is of that kind. The statement names neither that curve nor Bitcoin, does not say what the findings are, and describes no attack. It calls three other families of cryptography "the most vulnerable", to be dealt with immediately, and says elliptic curve cryptography "should be quickly transitioned".

NIST [said the same day](https://csrc.nist.gov/News/2026/accelerating-cryptographic-algorithm-transition) that progress toward a quantum computer and the labs' advances had made the move more urgent. Its schedule for the algorithms it approves now marks elliptic curves smaller than 384 bits as deprecated, meaning it recommends moving off them now, and as disallowed after December 31, 2027, except for checking signatures and recomputing keys for information already protected. P-384 and larger curves, P-521 among them, are to be deprecated after December 31, 2028, along with RSA, as open to attack by a quantum computer, and NIST plans to disallow all such algorithms, in general, after December 31, 2032. NIST's item does not mention Bitcoin.

**What a holder can do today.** Nothing in Bitcoin has changed, and no new address type exists yet. The one habit that already matters is not reusing addresses, because the first spend from an address shows its key to the world. See [address reuse](/glossary/address-reuse). The proposals being drafted, among them [SHRINCS](/glossary/shrincs), [hybrid signatures](/glossary/hybrid-signature) and a [Tripwire](/glossary/tripwire), are about what comes after.

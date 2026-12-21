---
title: "Fidelity Bond"
searchTitle: "Fidelity Bond in Bitcoin: How JoinMarket Bonds Work"
searchDescription: "In Bitcoin, a fidelity bond is coins locked up or destroyed to make an identity costly to fake. How JoinMarket's bonds work and how their value is set."
slug: fidelity-bond
draft: false
updated: "2026-12-21"
shortDefinition: "Bitcoin deliberately locked up or destroyed, in a way anyone can check, to make an online identity costly to fake. JoinMarket makers use time-locked bonds."
keyTakeaways:
  - "A provable sacrifice of bitcoin value that makes a pseudonymous identity expensive to create"
  - "JoinMarket makers lock coins until a set month with OP_CHECKLOCKTIMEVERIFY, and takers pick makers with more valuable bonds more often"
  - "Nothing is paid to anyone: the owner gives up the use of the coins and can spend them again after the date"
  - "The scoring formula makes one large bond worth more than the same coins split across many bots"
  - "This is the Bitcoin meaning of the term, not the insurance policy of the same name"
sources:
  - { label: "JoinMarket documentation - docs/fidelity-bonds.md: 'a mechanism where bitcoin value is deliberately sacrificed to make a cryptographic identity expensive to obtain'; time-locked addresses made with OP_CHECKLOCKTIMEVERIFY; makers without bonds still chosen 12.5 percent of the time by default; the value formula, the 1.3 exponent and the 1.5 percent interest rate; the privacy warning; no bonds by burning coins", url: "https://github.com/JoinMarket-Org/joinmarket-clientserver/blob/master/docs/fidelity-bonds.md" }
  - { label: "Chris Belcher - Design for improving JoinMarket's resistance to sybil attacks using fidelity bonds (July 13, 2019): 'sybil attacks are solved by making them expensive'; bonds by burning coins or by time-locking them; how a full node checks a bond; credits Peter Todd with the idea", url: "https://gist.github.com/chris-belcher/18ea0e6acdb885a2bfbdee43dcd6b5af" }
  - { label: "BIP 46 - Address Scheme for Timelocked Fidelity Bonds, by Chris Belcher and Thebora Kompanioni (assigned April 1, 2022). Header read December 21, 2026: 'Status: Draft'. The witness script, the lock dates from January 2020 to December 2099 at the start of each month, and how a bond is proven to a third party", url: "https://github.com/bitcoin/bips/blob/master/bip-0046.mediawiki" }
  - { label: "JoinMarket 0.9.0 release notes - 'the fidelity bond release': many maker bots run by one person could unmix a taker's coinjoins; takers now choose makers at random with a higher probability for more valuable bonds; the project's estimate of about 50,000 bitcoins locked for 6 months to attack with a 95 percent success rate", url: "https://github.com/JoinMarket-Org/joinmarket-clientserver/blob/master/docs/release-notes/release-notes-0.9.0.md" }
  - { label: "JoinMarket - release v0.9.0, 'Fidelity bonds' (published July 31, 2021)", url: "https://github.com/JoinMarket-Org/joinmarket-clientserver/releases/tag/v0.9.0" }
  - { label: "Peter Todd - Purchasing fidelity bonds by provably throwing away bitcoins (Bitcointalk, January 5, 2013): proving that bitcoins were given up as miners' fees, to assign a known value to an identity; on January 6: 'I should call it purchasing a fidelity bond'", url: "https://bitcointalk.org/index.php?topic=134827.0" }
  - { label: "BIP 65 - OP_CHECKLOCKTIMEVERIFY, by Peter Todd: an opcode 'that allows a transaction output to be made unspendable until some point in the future'", url: "https://github.com/bitcoin/bips/blob/master/bip-0065.mediawiki" }
  - { label: "US Code of Federal Regulations, 12 CFR part 713 - Fidelity Bond and Insurance Coverage for Federally Insured Credit Unions (2025 edition): the insurance meaning, bond coverage that must 'cover fraud and dishonesty by all employees, directors, officers'", url: "https://www.govinfo.gov/content/pkg/CFR-2025-title12-vol7/xml/CFR-2025-title12-vol7-part713.xml" }
  - { label: "LearnBitcoin - Privacy on Bitcoin: What Works and What Doesn't (rabbit hole): JoinMarket has no coordinator, and its own maintainers archived the reference codebase in April 2026", url: "https://www.learnbitcoin.com/rabbit-hole/bitcoin-privacy" }
relatedTerms:
  - counterparty-risk
  - escrow
  - joinmarket
  - coinjoin
  - anti-sybil-mechanism
  - checklocktimeverify-cltv
  - time-locked-contract
  - burn-address
  - proof-work-pow
liveWidget: ~
---

In Bitcoin, a fidelity bond is bitcoin that someone deliberately gives up, or gives up the use of for a set time, in a way anyone can check, so that an online identity which costs nothing to create becomes expensive to fake. Bonds are in use in [JoinMarket](/glossary/joinmarket), where the bots that offer coins for [CoinJoins](/glossary/coinjoin) lock bitcoin away for months or years to show they are not one attacker posing as many. In insurance, a fidelity bond is a policy that covers an employer against fraud and dishonesty by its own staff; this entry is about the Bitcoin meaning.

## The problem it solves

A [Sybil attack](/glossary/anti-sybil-mechanism) is one party pretending to be many. In JoinMarket, a taker pays several makers to join a CoinJoin. If every maker in a round is secretly the same person, that person knows which coins are the taker's, and the mix hides nothing from them. The release notes that introduced bonds say this had been possible "from the very beginning of JoinMarket" and was "relatively cheap to do".

Chris Belcher's design document of July 13, 2019 gives the general answer: "sybil attacks are solved by making them expensive", in the way that mining "requires a provable sacrifice of electricity". A fidelity bond is a sacrifice of the same kind, paid in bitcoin.

## How a JoinMarket bond works

1. **Lock.** A maker sends coins to an address whose script holds a date. BIP 46 gives the script as `<timelock> OP_CHECKLOCKTIMEVERIFY OP_DROP <derived_key> OP_CHECKSIG`. Until that date nobody can spend the coins, their owner included ([CLTV](/glossary/checklocktimeverify-cltv) explains the opcode). The date is always the first second of a month, anywhere from January 2020 to December 2099.
2. **Prove.** The maker's bot announces the bond along with its offers. BIP 46 lists the proof: the coin's location on the chain, the script, and a signature made with the key in that script. Anyone running a full node can check that the coin exists.
3. **Choose.** A taker's software still picks makers at random, but "with a higher probability of choosing makers who have advertised more valuable fidelity bonds". By default about one pick in eight ignores bonds, so makers without one are still chosen.

Bonds arrived in JoinMarket 0.9.0, published on July 31, 2021, which its notes call "the fidelity bond release". BIP 46, by Chris Belcher and Thebora Kompanioni, describes the address scheme and says it documents "something which already exists, warts and all". Its header reads "Status: Draft".

## What a bond costs, and what it is worth

Nothing is paid to anyone. JoinMarket's documentation says: "The valuable thing being sacrificed is the time-value-of-money". What is given up is the freedom to spend or sell the coins in the meantime, which is why the same document says a long-term holder can buy a bond "essentially for free".

The software gives every bond a score. More coins and a longer lock both raise it, and the result is then raised to a power above 1, which is 1.3 by default. In the documentation's example a sacrifice of 5 BTC scores about 8.1 and one of 6 BTC about 10.3. The stated purpose is "to create an incentive for makers to lump all their coins into just one bot rather than spreading it over many bots", since many bots are what a Sybil attacker needs.

The 0.9.0 release notes give the project's own estimate of an attack: "around 50000 bitcoins for 6 months" locked up for a 95 percent chance of success.

## Where the idea came from

Peter Todd started a Bitcointalk thread on January 5, 2013 on proving that bitcoins had been thrown away, so that an identity could be given a known cost. The name came a day later in the same thread: "I shouldn't call it a reputation, I should call it purchasing a fidelity bond." Belcher's design credits Todd with the idea and describes a second kind, the time-locked bond, in which "the valuable thing being sacrificed is time rather than money".

## What to watch out for

- **The lock has no override.** Coins sent to a bond address stay put until the date passes. The documentation suggests a short lock for a first bond.
- **A bond is public.** The transaction that creates it "will be published to the entire world", so the coins should not be traceable to their owner beforehand.
- **The original software is archived.** JoinMarket's reference implementation, whose documentation is quoted here, was archived by its own maintainers in April 2026. The JoinMarket entry has the current state.

## Questions people ask

### What is a fidelity bond in Bitcoin?

It is bitcoin deliberately sacrificed, by locking it up for a time or by destroying it, to make a pseudonymous identity costly to obtain. The sacrifice is public and anyone can verify it.

### Why lock up bitcoin to prove you are not a Sybil?

Because a new pseudonym costs nothing and locking up coins costs something. Someone who wants to pose as ten makers needs ten bonds, and the scoring formula makes ten small bonds worth less than one large one. An honest maker needs only one.

### How is a bond's value worked out?

JoinMarket's formula multiplies the coins locked by a factor that grows with the length of the lock (it assumes interest of 1.5 percent a year by default) and raises the result to the power 1.3. A bond counts from the moment its transaction confirms, and after the lock expires its value declines.

### Do you get the coins back?

Yes, with a time-locked bond. The coins stay under their owner's key the whole time. They cannot be spent until the date in the script, and after it the owner can spend them again. A bond made by destroying coins would be permanent, and JoinMarket does not accept those.

[Privacy on Bitcoin](/rabbit-hole/bitcoin-privacy) covers CoinJoin, JoinMarket and what happened to the coordinators in 2024.

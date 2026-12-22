---
title: "Oracle-based Betting"
searchTitle: "Discreet Log Contracts (DLCs): What the Oracle Does"
searchDescription: "A discreet log contract pays out bitcoin according to an event an oracle signs. How a DLC is built, what the oracle can and cannot do, and where DLCs stand."
slug: oracle-based-betting
draft: false
updated: "2026-12-21"
shortDefinition: "This glossary's label for a discreet log contract (DLC): two parties lock bitcoin, and an oracle's signature on an event's outcome decides how it is paid out."
keyTakeaways:
  - "\"Oracle-based betting\" is this glossary's label; the usual name is discreet log contract, or DLC, from a 2017 paper by Thaddeus Dryja"
  - "Two parties lock bitcoin in a shared output and sign, in advance, one payout transaction for each outcome"
  - "The oracle announces a key before the event and publishes one signature after it; it need not know the contract exists"
  - "The oracle never holds the bitcoin, but the parties have to trust it to sign the true outcome"
  - "The specification is still marked a work in progress, and use on Bitcoin has stayed small"
sources:
  - { label: "Thaddeus Dryja (MIT Digital Currency Initiative) - Discreet Log Contracts, the original paper: three parties, Alice, Bob and the oracle Olivia, who 'does not need to be aware of Alice and Bob'; the worked example is a currency contract on the Japanese yen, opened on Wednesday and closed on Friday; the protocol covers 'most cases where payouts between parties depend on a publicly known number in the future'; an oracle that reports two different prices reveals its private key; a refund transaction and multiple oracles", url: "https://adiabat.github.io/dlc.pdf" }
  - { label: "GitHub - commit history of dlc.pdf on the paper's site (adiabat.github.io): the first entry, 'add dlc pdf revision 1', is dated June 2, 2017", url: "https://github.com/adiabat/adiabat.github.io/commits/master/dlc.pdf" }
  - { label: "Discreet Log Contract Interoperability Specification - Introduction: the oracle advertises a public value before the event and releases a signed message over the outcome afterwards; its signatures 'can be used without an explicit request from the contract participants'; the parties 'do not need to trust each other'; no protection 'against a party colluding with an oracle'; glossary of adaptor signature, contract execution transaction (CET), funding transaction and refund transaction", url: "https://github.com/discreetlogcontracts/dlcspecs/blob/master/Introduction.md" }
  - { label: "Discreet Log Contract Interoperability Specification - Oracle specifications: an oracle event names the time of the signature and describes the event; outcomes are either enumerated (the example is tomorrow's weather: sunny, cloudy, rainy) or numbers signed digit by digit (the example is the BTC/USD rate, six digits), which reduces the number of CETs required", url: "https://github.com/discreetlogcontracts/dlcspecs/blob/master/Oracle.md" }
  - { label: "Discreet Log Contract Interoperability Specification - Transactions: the funding output is a P2WSH 2-of-2 multisig, with keys ordered so that DLCs 'share the same fingerprint as lightning channels'; 'There will be one CET for every possible outcome'; the refund transaction", url: "https://github.com/discreetlogcontracts/dlcspecs/blob/master/Transactions.md" }
  - { label: "Discreet Log Contract Interoperability Specification - README (read December 21, 2026): 'The specifications are currently a work-in-progress and currently being drafted'; future work lists Taproot DLCs and the construction and negotiation of DLCs in Lightning; the implementations it lists include rust-dlc", url: "https://github.com/discreetlogcontracts/dlcspecs/blob/master/README.md" }
  - { label: "GitHub - commit history of the DLC specification's master branch (read December 21, 2026): the most recent commit is dated February 13, 2023", url: "https://github.com/discreetlogcontracts/dlcspecs/commits/master" }
  - { label: "rust-dlc - README of the Rust library for discreet log contracts (read December 21, 2026): 'it has not been thoroughly tested in production yet. We thus recommend avoiding using it on main-net at the moment'; 'not yet fully compliant' with the specification", url: "https://github.com/p2pderivatives/rust-dlc/blob/master/README.md" }
  - { label: "Bitcoin Optech - Discreet Log Contracts (DLCs) topic page: the oracle 'doesn't need to know the terms of the contract (or even that a contract was made)'; the original construction was specific to Schnorr signatures and a later version uses signature adaptors compatible with ECDSA; the name is a play on the discrete log problem and on the contracts being more discreet", url: "https://bitcoinops.org/en/topics/discreet-log-contracts/" }
  - { label: "Bitcoin Optech Newsletter #81 (January 22, 2020) - links to a work-in-progress protocol specification for discreet log contracts", url: "https://bitcoinops.org/en/newsletters/2020/01/22/" }
  - { label: "Bitcoin Optech Newsletter #129, 2020 Year-in-Review (December 23, 2020): by the end of the year there were 'four compatible implementations of DLCs' and 'several users reporting that they'd used DLCs in transactions on mainnet'", url: "https://bitcoinops.org/en/newsletters/2020/12/23/" }
  - { label: "Bitcoin Optech Newsletter #348 (April 4, 2025) - in a discussion of proposed soft forks, a link to a post by Jonas Nick that said 'DLCs have not achieved meaningful adoption on Bitcoin, and their limited use doesn't appear to stem from performance limitations'", url: "https://bitcoinops.org/en/newsletters/2025/04/04/" }
relatedTerms:
  - counterparty-risk
  - security
  - adaptor-signature
  - scriptless-scripts
  - schnorr-signature
  - multisig
  - futures
  - locktime
  - lightning-network
  - ecdlp
  - taproot
liveWidget: ~
---

"Oracle-based betting" is this glossary's label for what developers call a discreet log contract, or DLC. Two parties lock bitcoin in a shared output and agree in advance how it will be divided for each possible outcome of a future event. An outside party, the oracle, then signs the outcome, and that one signature decides which division is paid. The oracle never holds the bitcoin and need not know the contract exists.

## Where the idea comes from

Thaddeus Dryja of the MIT Digital Currency Initiative described the design in a paper first posted in June 2017. Its worked example is a currency contract, what a trader would call a [futures](/glossary/futures) contract. On a Wednesday, Alice and Bob agree how their funds will be split according to what the Japanese yen is worth at Friday's market close, and an oracle the paper calls Olivia reports that price. Dryja wrote that the protocol covers "most cases where payouts between parties depend on a publicly known number in the future."

The name is a pun. The contract relies on the discrete logarithm problem, and it is discreet: by the paper's account, someone reading the blockchain cannot tell that a contract is there.

## How a contract is built

The steps below follow the interoperability specification, a shared effort that Bitcoin Optech first reported in January 2020.

1. **The oracle announces.** Ahead of the event it publishes its public key, a one-time value for that event, and what it will sign and when.
2. **The parties fund the contract.** Each pays into one output that can only be spent with both of their signatures.
3. **They sign every payout in advance.** For each outcome they prepare a contract execution transaction, or CET, that splits the output the agreed way. Each CET carries an [adaptor signature](/glossary/adaptor-signature): a signature left incomplete, which only the oracle's signature for that outcome can finish.
4. **The oracle signs.** After the event it publishes one signature over the outcome.
5. **One payout becomes valid.** That signature completes the CET for the outcome that happened, and either party can broadcast it without the other's help.

The parties also sign a refund transaction, time-locked until some time after the event, that returns each side's deposit if the oracle never signs.

The specification's own examples of events are tomorrow's weather, signed as one of sunny, cloudy or rainy, and the dollar price of bitcoin, signed one digit at a time so that fewer CETs are needed.

Dryja's paper built the payouts from Schnorr signatures. The specification's adaptor signatures work with ECDSA, Bitcoin's older signature scheme.

## What the oracle can and cannot do

The oracle takes no part in the contract. Its signatures, the specification notes, "can be used without an explicit request from the contract participants", and the funding output is locked to the two parties' keys alone.

The oracle can report a false outcome, and a false signature pays the wrong side. Dryja's answer is that the lie would be public: "all users of the system will be able to identify the error and stop using the oracle." The design adds one hard limit. An oracle that signs two different outcomes for the same event reveals its private key.

The specification states one gap plainly: "The current version of the specification does not offer protection against a party colluding with an oracle." An oracle that goes silent is what the refund transaction is for, and a contract can be built to depend on more than one oracle.

A DLC takes away the need to trust the other party. Trust in the oracle's report remains, which is still a kind of [counterparty risk](/glossary/counterparty-risk).

## What it looks like on the chain

The specification's funding output is an ordinary two-of-two multisig, with its keys ordered the same way as in a Lightning channel so that DLCs "share the same fingerprint as lightning channels". A version built on [Taproot](/glossary/taproot) is on the specification's list of future work.

## Where it stands

Bitcoin Optech's review of 2020 counted four compatible implementations by the end of that year, with "several users reporting that they'd used DLCs in transactions on mainnet". Use has not grown wide since. In April 2025 Optech relayed Jonas Nick's judgment that "DLCs have not achieved meaningful adoption on Bitcoin".

The projects' own repositories, read on December 21, 2026, describe unfinished work. The specification's front page says it is "currently a work-in-progress", and its main branch was last changed in February 2023. The Rust library rust-dlc, one of the implementations the specification names, warns that it "has not been thoroughly tested in production yet" and recommends against using it on mainnet for now.

## Questions people ask

### What is a discreet log contract (DLC)?

It is a contract between two parties, carried out by Bitcoin transactions they sign in advance. They lock bitcoin together, and an oracle's signature on the outcome of an event decides how it is paid out.

### What does the oracle do in a DLC?

Before the event it announces a public key and a one-time value. After the event it publishes a single signature on the outcome, which makes one of the pre-signed payout transactions valid. It holds no key to the locked bitcoin, but a false report would pay the wrong party.

### What happens if the oracle never publishes a result?

The parties fall back on the refund transaction they signed at the start. It becomes valid some time after the event was due and returns each side's deposit.

### Are DLCs used on Bitcoin today?

Users reported DLC transactions on mainnet in 2020. Use has stayed limited, and the specification is still marked a work in progress.

[Adaptor signature](/glossary/adaptor-signature) and [scriptless scripts](/glossary/scriptless-scripts) cover the cryptography, and [How Taproot Actually Works](/rabbit-hole/how-taproot-works) explains the Schnorr signatures the original design used.

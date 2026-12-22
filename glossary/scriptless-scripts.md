---
title: "Scriptless Scripts"
searchTitle: "What Are Scriptless Scripts? Contracts Inside Signatures"
searchDescription: "Scriptless scripts enforce a Bitcoin contract through signatures instead of Script. Who invented them, how they differ from Script, and what they are used for."
slug: scriptless-scripts
draft: false
updated: "2026-12-21"
shortDefinition: "A way to build Bitcoin contracts out of signatures alone. The conditions stay off the chain, and the spend looks like an ordinary payment."
keyTakeaways:
  - "Named and presented by Andrew Poelstra in 2017"
  - "The contract is enforced by who is able to produce a valid signature, with no conditions written in Bitcoin Script"
  - "On the chain there are only public keys and signatures, as in an ordinary payment"
  - "Built from multisignatures and adaptor signatures, which work most simply with Schnorr signatures (BIP 340)"
  - "Limits: the parties have to cooperate to sign, and a deadline still needs a timelock"
sources:
  - { label: "Andrew Poelstra - Scriptless Scripts, slides dated March 4, 2017 (MIT Bitcoin Expo): 'magicking digital signatures so that they can only be created by faithful execution of a smart contract'; Mimblewimble is 'a blockchain design that supports only scriptless scripts'", url: "https://download.wpsoftware.net/bitcoin/wizardry/mw-slides/2017-03-mit-bitcoin-expo/slides.pdf" }
  - { label: "Andrew Poelstra - Scriptless Scripts, slides dated May 10, 2017: why use them (scripts must be downloaded, parsed and validated by all full nodes and are visible forever; with scriptless scripts the only visible things are public keys and signatures); Schnorr signatures are linear and ECDSA signatures are not; 'Schnorr multi-Signatures are Scriptless Scripts'; adaptor signatures; zero-knowledge contingent payments; open problems, 'Locktimes and other extrospection' among them", url: "https://download.wpsoftware.net/bitcoin/wizardry/mw-slides/2017-05-milan-meetup/slides.pdf" }
  - { label: "Andrew Poelstra - Lightning in Scriptless Scripts (Mimblewimble mailing list, March 20, 2017): a 'pre-signature' that can be turned into a signature with the help of a preimage, the construction later called an adaptor signature", url: "https://lists.launchpad.net/mimblewimble/msg00086.html" }
  - { label: "BlockstreamResearch - scriptless-scripts repository, README: 'an approach to designing cryptographic protocol on top of Bitcoin which avoids execution of explicit smart contracts'; adaptor signatures and multisignatures are 'the original building blocks of scriptless scripts'; a warning that the schemes are ad-hoc constructions with no formal security model or security proof unless specified otherwise", url: "https://github.com/BlockstreamResearch/scriptless-scripts/blob/master/README.md" }
  - { label: "BlockstreamResearch - scriptless-scripts repository, Multi-Hop Locks from Scriptless Scripts: point time locked contracts (PTLCs) for Lightning, smaller transactions that look like regular ones, and payment decorrelation", url: "https://github.com/BlockstreamResearch/scriptless-scripts/blob/master/md/multi-hop-locks.md" }
  - { label: "BIP 340 - Schnorr Signatures for secp256k1 (Pieter Wuille, Jonas Nick, Tim Ruffing; status Deployed), Motivation and Applications: linearity; n-of-n multisignatures that 'from a verifier's perspective, are no different from ordinary signatures'; adaptor signatures and 'the efficiency and privacy benefits of encoding script semantics into constant-sized signatures'; transactions that look ordinary 'except perhaps for the inclusion of locktime refund logic'", url: "https://github.com/bitcoin/bips/blob/master/bip-0340.mediawiki" }
  - { label: "BIP 327 - MuSig2 for BIP340-compatible Multi-Signatures (Jonas Nick, Tim Ruffing, Elliott Jin): several signers create one aggregate public key and one ordinary Schnorr signature; signing requires interaction between all signers", url: "https://github.com/bitcoin/bips/blob/master/bip-0327.mediawiki" }
  - { label: "Lloyd Fournier - One-Time Verifiably Encrypted Signatures A.K.A. Adaptor Signatures (October 2019), introduction: achieving smart contract logic without script 'has been termed scriptless scripts within the Bitcoin research community'; the contract 'becomes a kind of multi-party computation that outputs transaction signatures according to the desired contract logic'", url: "https://github.com/LLFourn/one-time-VES/blob/master/main.pdf" }
  - { label: "Bitcoin Optech - Adaptor signatures topic page (also covering signature adaptors and scriptless scripts): hashlocks take about 67 bytes and reveal the link between payments; a signature made with an adaptor looks like any other signature", url: "https://bitcoinops.org/en/topics/adaptor-signatures/" }
  - { label: "Bitcoin Optech - Point Time Locked Contracts (PTLCs) topic page: conditional payments that can replace HTLCs, locked to a public key and unlocked by a signature from a satisfied signature adaptor", url: "https://bitcoinops.org/en/topics/ptlc/" }
  - { label: "Bitcoin Optech - Discreet Log Contracts (DLCs) topic page: parties exchange money depending on the outcome of an event as determined by an oracle, who need not know the contract exists; a later version uses signature adaptors", url: "https://bitcoinops.org/en/topics/discreet-log-contracts/" }
  - { label: "Bitcoin Optech Newsletter #146 (April 28, 2021) - signature adaptors 'were originally described for Bitcoin by Andrew Poelstra'; Lloyd Fournier's ECDSA construction uses OP_CHECKMULTISIG, is 'not quite as scriptless', and is what various DLC projects have been using", url: "https://bitcoinops.org/en/newsletters/2021/04/28/" }
  - { label: "LearnBitcoin - How Taproot Actually Works (rabbit hole): Schnorr signatures, linearity and MuSig2; Taproot's rules went live at block 709,632 on November 14, 2021", url: "https://www.learnbitcoin.com/rabbit-hole/how-taproot-works" }
relatedTerms:
  - bitcoin-script
  - checktemplateverify-ctv
  - covenants
  - op-code-operation-code
  - script
  - adaptor-signature
  - schnorr-signature
  - bip-340
  - musig2
  - key-aggregation
  - taproot
  - atomic-swap
  - htlc-hashed-time-locked-contract
  - payment-point
  - oracle-based-betting
  - zkcp-zero-knowledge-contingent-payment
liveWidget: ~
---

Scriptless scripts are a way of building Bitcoin contracts in which the conditions are enforced by digital signatures instead of being written out in [Bitcoin Script](/glossary/bitcoin-script). The people in the contract arrange their signing so that a valid signature can only be produced if the deal is carried out. What reaches the blockchain is a public key and a signature, which look like those of any ordinary payment.

The name and the approach come from Andrew Poelstra, who presented them in 2017. His slides define the term as "magicking digital signatures so that they can only be created by faithful execution of a smart contract."

## How they differ from Bitcoin Script

Normally a Bitcoin contract is a script. A multisig wallet or a Lightning payment writes its conditions into the transaction (these keys, this secret, this deadline), and every node runs them. Poelstra's slides list what that costs: scripts "must be downloaded, parsed, validated by all full nodes on the network", they cannot be compressed, and "The details of the script are visible forever, compromising privacy and fungibility."

A scriptless script moves the logic off the chain. The parties run a protocol among themselves, and what comes out is a signature. In the words of a 2019 paper by Lloyd Fournier, the contract "becomes a kind of multi-party computation that outputs transaction signatures according to the desired contract logic." Nodes check one signature and never learn that a contract was involved.

## The building blocks

The scriptless-scripts repository that Blockstream Research keeps on GitHub names two "original building blocks".

**Multisignatures.** With [Schnorr signatures](/glossary/schnorr-signature), several people can combine their keys into one key and jointly produce one signature for it. "All of us must agree" is about the simplest contract there is, and it leaves no trace: BIP 340 says such multisignatures, "from a verifier's perspective, are no different from ordinary signatures". [MuSig2](/glossary/musig2), specified in BIP 327, is a standard protocol for making them.

**Adaptor signatures.** An [adaptor signature](/glossary/adaptor-signature) is an incomplete signature tied to a secret: finishing it reveals the secret, and knowing the secret finishes it. That lets one payment depend on another, the job a hash and its secret do in an [HTLC](/glossary/htlc-hashed-time-locked-contract). Its own entry explains the mechanics.

Both rest on one property of Schnorr signatures, linearity: keys can be added together, partial signatures can be added together, and the sums still verify. ECDSA, the signature scheme Bitcoin began with, has "the same basic shape" in Poelstra's description but is not linear. Bitcoin gained Schnorr signatures when [Taproot](/glossary/taproot) went live on November 14, 2021.

## What they are used for

The plainest case is a shared wallet. A MuSig2 wallet spends with a single signature made by all its signers together, and nothing on the chain shows how many of them there were.

The other uses are built on adaptor signatures and are walked through in that entry: [atomic swaps](/glossary/atomic-swap) that leave no shared hash on the two chains, the point time-locked contracts proposed for Lightning (see [payment point](/glossary/payment-point)), and discreet log contracts, which settle a bet by what an oracle signs.

Poelstra's slides add one more, the [zero-knowledge contingent payment](/glossary/zkcp-zero-knowledge-contingent-payment): "a single digital signature which cannot be created without the signer solving some arbitrary (but predetermined) problem for you."

## What to watch out for

Poelstra's slides call scriptless scripts "Limited in power, but not nearly as much as you might expect". A signature alone cannot enforce a deadline, and his 2017 list of open problems includes "Locktimes and other extrospection". A contract that needs a refund after a timeout still keeps a timelock in script. BIP 340 says the transactions look ordinary "except perhaps for the inclusion of locktime refund logic."

They also need cooperation. Under MuSig2, signing "requires interaction between all signers involved in key aggregation", so every signer has to take part.

Not all of the protocols have been formally analyzed. The repository opens with a warning that, unless it says otherwise, its schemes "are ad-hoc constructions and have no formal security model or security proof."

## Questions people ask

### What are scriptless scripts?

They are Bitcoin contracts enforced by the way signatures are made, with no conditions written in Script. The parties cooperate so that a valid signature can exist only if the contract is carried out. Everyone else sees an ordinary-looking signature.

### Who invented scriptless scripts?

Andrew Poelstra. His slides titled "Scriptless Scripts" are dated March 4, 2017, and on March 20, 2017 he posted "Lightning in Scriptless Scripts", describing the construction now called an adaptor signature. The post went to the mailing list of Mimblewimble, which his slides describe as "a blockchain design that supports only scriptless scripts".

### How do scriptless scripts differ from Bitcoin Script?

A script states its conditions in the transaction, where every node runs them and anyone can read them. A scriptless script keeps the conditions among the parties and puts only a signature on the chain. BIP 340 credits that with "efficiency and privacy benefits". The price is that it can express less, and anything that depends on time still needs Script.

### What are scriptless scripts used for?

The uses include shared wallets that look like single-signer wallets, atomic swaps, the point time-locked contracts proposed for Lightning, and discreet log contracts. They need no new opcode, only the Schnorr signatures Bitcoin has had since Taproot.

[How Taproot Actually Works](/rabbit-hole/how-taproot-works) explains the Schnorr signatures and key aggregation underneath all of this.

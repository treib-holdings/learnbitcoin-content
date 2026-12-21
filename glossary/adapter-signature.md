---
title: "Adapter Signature"
searchTitle: "Adapter (Adaptor) Signatures: How They Work in Bitcoin"
searchDescription: "An adapter signature, usually spelled adaptor signature, is an incomplete signature that gives up a secret when completed. How it works and what it is used for."
slug: adapter-signature
draft: false
updated: "2026-12-21"
shortDefinition: "An incomplete signature locked to a secret. The secret completes it, and the completed signature reveals the secret. Usually spelled adaptor signature."
keyTakeaways:
  - "Usually spelled adaptor signature; also called a signature adaptor or a pre-signature"
  - "The receiver can check, without knowing the secret, that the secret would turn it into a valid signature"
  - "Once the completed signature is public, whoever holds the adaptor can work out the secret by subtraction"
  - "Does the job of a hash lock with nothing extra on the chain and nothing linking the payments"
  - "Used in atomic swaps, point time-locked contracts (PTLCs) and discreet log contracts (DLCs)"
sources:
  - { label: "Andrew Poelstra - Lightning in Scriptless Scripts (Mimblewimble mailing list, March 20, 2017): a signature which reveals a preimage, and a 'pre-signature' which can be turned into a signature with the help of the preimage", url: "https://lists.launchpad.net/mimblewimble/msg00086.html" }
  - { label: "Andrew Poelstra - Scriptless Scripts, slides dated May 10, 2017, section Adaptor Signatures: a second keypair (t, T) with T treated as the hash of t; anyone holding the adaptor signature can compute a valid signature from t or the reverse, and can verify it is an adaptor signature for T", url: "https://download.wpsoftware.net/bitcoin/wizardry/mw-slides/2017-05-milan-meetup/slides.pdf" }
  - { label: "BlockstreamResearch - scriptless-scripts repository, Adaptor Signatures and Atomic Swaps from Scriptless Scripts: a Schnorr signature is a pair (s, R); given a signature and an adaptor signature the secret is their difference; the six steps of an atomic swap", url: "https://github.com/BlockstreamResearch/scriptless-scripts/blob/master/md/atomic-swap.md" }
  - { label: "BlockstreamResearch - scriptless-scripts repository, Multi-Hop Locks from Scriptless Scripts: point time locked contracts (PTLCs); nodes cannot determine, absent timing and amount analysis, whether they are forwarding the same payment", url: "https://github.com/BlockstreamResearch/scriptless-scripts/blob/master/md/multi-hop-locks.md" }
  - { label: "BIP 340 - Schnorr Signatures for secp256k1, Applications, Adaptor Signatures: made by offsetting the public nonce R with a known point T but not the signature's s value; 'learning t is equivalent to learning a correct signature'; the secret values may be reblinded between hops", url: "https://github.com/bitcoin/bips/blob/master/bip-0340.mediawiki" }
  - { label: "Bitcoin Optech - Adaptor signatures topic page (also called signature adaptors): hashlocks take about 67 bytes and reveal the link between payments; adaptors never need to be published onchain; they usually cannot secure a contract by themselves and are combined with multiparty signatures and a timelocked refund", url: "https://bitcoinops.org/en/topics/adaptor-signatures/" }
  - { label: "Bitcoin Optech Newsletter #162 (August 18, 2021) - Preparing for taproot #9: signature adaptors: anyone can verify that the adaptor would give a valid signature if the hidden scalar were added back, 'even without knowing what that hidden number is'", url: "https://bitcoinops.org/en/newsletters/2021/08/18/" }
  - { label: "Bitcoin Optech - Point Time Locked Contracts (PTLCs) topic page: point locks are locked to a public key and unlocked by a signature from a satisfied signature adaptor; each point lock can use different keys, so nothing correlates the payments", url: "https://bitcoinops.org/en/topics/ptlc/" }
  - { label: "Bitcoin Optech - Discreet Log Contracts (DLCs) topic page: the oracle 'doesn't need to know the terms of the contract (or even that a contract was made)'; a later version of DLCs uses signature adaptors compatible with ECDSA", url: "https://bitcoinops.org/en/topics/discreet-log-contracts/" }
  - { label: "Discreet Log Contract Interoperability Specification - Introduction, glossary: an adaptor signature is an encryption of a signature on a contract execution transaction, made with an oracle's signature point; once the oracle releases its signature the adaptor signature can be decrypted", url: "https://github.com/discreetlogcontracts/dlcspecs/blob/master/Introduction.md" }
  - { label: "Bitcoin Optech Newsletter #348 (April 4, 2025) - in a discussion of proposed soft forks, a link to a post by Jonas Nick that said 'DLCs have not achieved meaningful adoption on Bitcoin, and their limited use doesn't appear to stem from performance limitations'", url: "https://bitcoinops.org/en/newsletters/2025/04/04/" }
  - { label: "Lloyd Fournier - One-Time Verifiably Encrypted Signatures A.K.A. Adaptor Signatures (October 2019): the first formal analysis of the adaptor signature as a primitive of its own; the decryption key can be recovered from the ciphertext and the decrypted signature", url: "https://github.com/LLFourn/one-time-VES/blob/master/main.pdf" }
  - { label: "Bitcoin Optech Newsletter #146 (April 28, 2021) - support for ECDSA signature adaptors added to libsecp256k1-zkp: Fournier's construction uses OP_CHECKMULTISIG, is 'not quite as scriptless', and is what various DLC projects have been using", url: "https://bitcoinops.org/en/newsletters/2021/04/28/" }
  - { label: "BlockstreamResearch - secp256k1-zkp, include/secp256k1_ecdsa_adaptor.h: single signer ECDSA adaptor signatures following Fournier's paper, with the warning that they 'may result in a complete loss of security when they are composed with other schemes'", url: "https://github.com/BlockstreamResearch/secp256k1-zkp/blob/master/include/secp256k1_ecdsa_adaptor.h" }
relatedTerms:
  - bitcoin-script
  - ecdsa-elliptic-curve-digital-signature-algorithm
  - scriptless-scripts
  - schnorr-signature
  - signature-aggregation
  - signature-clipping
  - atomic-swap
  - htlc-hashed-time-locked-contract
  - payment-point
  - oracle-based-betting
  - partial-signature
  - musig2
  - bip-340
  - taproot
liveWidget: ~
---

An adapter signature, more often spelled adaptor signature, is an incomplete digital signature locked to a secret number. Anyone who learns the secret can complete the signature, and anyone who sees the completed signature can work out the secret. That two-way link lets one Bitcoin payment depend on another without any condition being written on the blockchain.

## The names

"Adaptor signature" is the spelling in Andrew Poelstra's 2017 slides, in BIP 340 and in the scriptless-scripts repository on GitHub. Poelstra's first write-up, a mailing-list post of March 20, 2017, called it a "pre-signature". A 2019 paper by Lloyd Fournier gave it a formal name, the one-time verifiably encrypted signature: a signature encrypted with a key that can be recovered once the signature has been decrypted and used.

## How it works

A [Schnorr signature](/glossary/schnorr-signature) is a pair of values, a point R and a number s. To make an adaptor, the signer picks a secret number t and computes its public counterpart T, the way a [public key](/glossary/public-key) is computed from a [private key](/glossary/private-key). T is public and acts as the lock, and t is what opens it.

The signer then signs in a way that commits to T but leaves t out of s. The result fails normal verification. But using T alone, the receiver can confirm that adding t would make it valid. Bitcoin Optech's explainer says this works "even without knowing what that hidden number is."

From there the arithmetic runs in both directions:

- Whoever knows t can complete the signature.
- Whoever holds the adaptor and sees the completed signature can subtract one from the other and get t.

BIP 340 puts it in one line: "learning t is equivalent to learning a correct signature."

The adaptor itself is never published. Only the completed signature reaches the chain, and to anyone without the adaptor it "looks like any other digital signature", in Optech's words.

## What it replaces

Bitcoin contracts usually tie payments together with a hash lock: each payment commits to the same hash, and publishing the matching secret unlocks them all. An [HTLC](/glossary/htlc-hashed-time-locked-contract) works this way. By Optech's figures a common hash lock takes about 67 bytes of block space, and because every payment in the set shows the same hash, an observer can link them. An adaptor gives the same both-or-neither guarantee with nothing added to the transaction and nothing shared between the payments.

## What it is used for

**Atomic swaps.** Alice and Bob each put coins into an output that needs both of their signatures, one on each chain. Alice picks t and gives Bob adaptors for her part of both spends, locked to the same T. Bob then signs his part of the transaction that pays Alice. When Alice completes it and takes her coins, her signature becomes public, Bob extracts t from it, and t completes the signature that pays him. The result is an [atomic swap](/glossary/atomic-swap) in which the two chains show no common value.

**Point time-locked contracts (PTLCs).** These are a proposed replacement for the HTLCs in Lightning payments. The lock is a public key (a point on the curve) instead of a hash, and it is opened by a signature completed from an adaptor. Each hop of a payment can get a different point, so the lock no longer tells two nodes that they handled the same payment. See [payment point](/glossary/payment-point).

**Discreet log contracts (DLCs).** Two people bet on an event whose outcome an oracle will sign. For each possible outcome they prepare a payout transaction whose adaptor signature is locked to the signature the oracle would publish for that outcome. When the oracle signs the real result, its signature is the secret that completes the matching payout. The oracle does not need to know the contract exists. See [oracle-based betting](/glossary/oracle-based-betting). Use has stayed small: in April 2025 Bitcoin Optech relayed Jonas Nick's judgment that "DLCs have not achieved meaningful adoption on Bitcoin".

## What to watch out for

An adaptor does not secure a deal by itself. Optech notes that adaptors "usually can't secure a contract entirely by themselves": the coins first have to sit in an output that both parties must sign for, and a timelocked refund may be needed in case one of them refuses to sign.

The technique is simplest with Schnorr signatures. A version for ECDSA, Bitcoin's older signature scheme, follows Fournier's paper and was added to the libsecp256k1-zkp library in 2021; Optech reported then that various DLC projects had been using it. It relies on an ordinary multisig script, which Optech calls "not quite as scriptless", and the library's own header warns of a leak that "may result in a complete loss of security when they are composed with other schemes."

## Where it stands

Discreet log contract projects have used adaptor signatures since at least 2021, in the ECDSA form described above. On Lightning, PTLCs are still a proposal: Bitcoin Optech describes them as conditional payments that "can replace the use of HTLCs" in payment channels.

## Questions people ask

### What is an adapter signature?

It is a signature with one piece held back, a secret number. With the secret, the signature can be finished. Once the finished signature is public, the secret can be worked out from it. The usual spelling is "adaptor signature".

### How does an adapter signature work?

The signer commits to the public form of a secret and leaves the secret itself out of the signature. The receiver can verify that the secret would complete it. Completing and publishing the signature then gives the secret to whoever holds the adaptor, by subtraction.

### What are adapter signatures used for?

They link payments so that both happen or neither does. The main uses are atomic swaps between chains, the point time-locked contracts proposed for Lightning, and discreet log contracts settled by an oracle's signature.

Adaptor signatures are one of the two original building blocks of [scriptless scripts](/glossary/scriptless-scripts). [How Taproot Actually Works](/rabbit-hole/how-taproot-works) covers the Schnorr signatures they rest on.

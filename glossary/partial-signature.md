---
title: "Partial Signature"
searchTitle: "Partial Signature: What It Means in a PSBT and in MuSig2"
searchDescription: "A partial signature is one signer's part of a Bitcoin transaction that needs more. In a PSBT it is a full signature; in MuSig2 it is a share. Both explained."
slug: partial-signature
draft: false
updated: "2026-12-21"
shortDefinition: "One signer's contribution to a transaction that needs more. In a PSBT it is a full signature from one key; in MuSig2 it is a share that is not valid alone."
keyTakeaways:
  - "The term has two meanings, and they are easy to mix up"
  - "In a PSBT (BIP 174) it is a complete ECDSA signature from one key, kept in the Partial Signature field until the transaction is finalized"
  - "In MuSig2 (BIP 327) it is one signer's 32-byte share of a single Schnorr signature, and BIP 327 says such shares are not signatures"
  - "A 2-of-3 multisig spend needs two PSBT partial signatures; a MuSig2 spend needs a share from every signer"
  - "Running MuSig2's signing step twice with the same one-time secret can give away the private key"
sources:
  - { label: "BIP 174 - Partially Signed Bitcoin Transaction Format, by Ava Chow (status Deployed): the Partial Signature field, PSBT_IN_PARTIAL_SIG = 0x02, keyed by public key, holding 'The signature as would be pushed to the stack from a scriptSig or witness', which should be a valid ECDSA signature; any signature a Signer creates must be added as a Partial Signature; the Combiner and Input Finalizer roles", url: "https://github.com/bitcoin/bips/blob/master/bip-0174.mediawiki" }
  - { label: "Bitcoin Core documentation - PSBT Howto for Bitcoin Core (doc/psbt.md): Signers 'produce a partial signature for the inputs for which they have relevant key(s)'; a Finalizer converts the partial signatures into a final scriptSig or scriptWitness; finalizepsbt 'finalizes any partial signatures'", url: "https://github.com/bitcoin/bitcoin/blob/master/doc/psbt.md" }
  - { label: "ChainQuery - Bitcoin Core RPC decodepsbt: the result lists partial_signatures for each input, 'The public key and signature that corresponds to it', and musig2_partial_sigs separately", url: "https://chainquery.com/rpc/decodepsbt" }
  - { label: "BIP 371 - Taproot Fields for PSBT, by Ava Chow (status Deployed): PSBT_IN_TAP_KEY_SIG and PSBT_IN_TAP_SCRIPT_SIG hold the 64 or 65 byte Schnorr signatures of Taproot spends", url: "https://github.com/bitcoin/bips/blob/master/bip-0371.mediawiki" }
  - { label: "BIP 327 - MuSig2 for BIP340-compatible Multi-Signatures, by Jonas Nick, Tim Ruffing and Elliott Jin (status Deployed): signers create one aggregate public key and one ordinary Schnorr signature; two rounds; every signer computes a partial signature and PartialSigAgg gives the final signature; 'partial signatures are not signatures'; a partial signature can be forged; Sign must not be run twice with the same secnonce", url: "https://github.com/bitcoin/bips/blob/master/bip-0327.mediawiki" }
  - { label: "BIP 340 - Schnorr Signatures for secp256k1, by Pieter Wuille, Jonas Nick and Tim Ruffing (status Deployed): 64-byte signatures; linearity; 'partial signature, as individual signers' contributions to a multisignature are called'; adaptor signatures", url: "https://github.com/bitcoin/bips/blob/master/bip-0340.mediawiki" }
  - { label: "BIP 373 - MuSig2 PSBT Fields, by Ava Chow: PSBT_IN_MUSIG2_PARTIAL_SIG = 0x1c holds a 32 byte partial signature; once all signers have provided one, PartialSigAgg produces a BIP 340 signature that is placed in a Taproot signature field", url: "https://github.com/bitcoin/bips/blob/master/bip-0373.mediawiki" }
  - { label: "RFC 9591 - The Flexible Round-Optimized Schnorr Threshold (FROST) Protocol for Two-Round Schnorr Signatures (IRTF, June 2024): a threshold number of participants each produce a signature share, and a Coordinator aggregates the shares into the final signature", url: "https://www.rfc-editor.org/rfc/rfc9591.txt" }
  - { label: "LearnBitcoin - Multisig and Inheritance (rabbit hole): a two-of-three wallet, with the payment passed from one device to another as a PSBT until it has two signatures", url: "https://www.learnbitcoin.com/rabbit-hole/multisig-and-inheritance" }
  - { label: "LearnBitcoin - How Taproot Actually Works (rabbit hole), Linearity: several signers can 'add up their partial signatures to get one signature that is valid for the sum of their keys'", url: "https://www.learnbitcoin.com/rabbit-hole/how-taproot-works" }
relatedTerms:
  - psbt
  - hierarchical-multisig
  - m-n
  - musig
  - musig2
  - quorum-signatures
  - multisig
  - schnorr-signature
  - signature-aggregation
  - key-aggregation
  - interactive-multi-sig
  - adapter-signature
  - scriptless-scripts
  - nonce-reuse
  - taproot
liveWidget: ~
---

A partial signature is one signer's contribution to a Bitcoin transaction that is not yet fully signed. The term has two meanings, and they are easy to mix up. In a [PSBT](/glossary/psbt), the file format that wallets use to pass a transaction between signers, it is a complete and valid signature from one key, called partial because the transaction is not yet fully signed. In [MuSig2](/glossary/musig2), where several people jointly produce a single signature, it is one signer's share of that signature, and a share alone is not a signature.

## In a PSBT

BIP 174, the PSBT standard, defines a field called Partial Signature (`PSBT_IN_PARTIAL_SIG`). Each one is filed under the public key it belongs to. Its value is, in the standard's words, "The signature as would be pushed to the stack from a scriptSig or witness", meaning the finished signature as it will appear in the transaction.

Every signature a signer makes goes into this field: BIP 174 says it "must be added as a 'Partial Signature' key-value pair" for the input it relates to. Even when a transaction needs only one signature, that signature starts out there.

With [multisig](/glossary/multisig) the name fits better. In a 2-of-3 wallet the first cosigner adds one partial signature and the transaction is still one short. The second cosigner adds another, on the same file or on a copy of it. BIP 174 describes a Combiner that merges copies signed separately, and a Finalizer that checks whether an input has enough to pass validation and then puts the signatures in their final place in the transaction.

In Bitcoin Core, [`decodepsbt`](https://chainquery.com/rpc/decodepsbt) shows them under `partial_signatures`, and [`finalizepsbt`](https://chainquery.com/rpc/finalizepsbt), in the documentation's words, "finalizes any partial signatures".

The field holds ECDSA signatures. The Schnorr signatures of [Taproot](/glossary/taproot) spends have fields of their own, defined in BIP 371.

## In MuSig2

MuSig2 (BIP 327) lets a group of signers act as one. Their public keys are combined into a single aggregate key, and a spend carries one ordinary [Schnorr signature](/glossary/schnorr-signature) that they produced together. BIP 340, the Schnorr standard, supplies the vocabulary: "individual signers' contributions to a multisignature" are called partial signatures.

Signing takes two rounds. In the first, each signer creates a one-time secret number and sends the others its public counterpart. In the second, each signer computes a partial signature from their private key, their one-time secret and the details of the signing session. The partial signatures are then added up to give the final signature.

A MuSig2 partial signature is a single 32-byte number, and it never appears on the blockchain. BIP 327 is blunt about its standing: "partial signatures are not signatures." One can even be forged for a key whose secret the forger does not hold, and the protocol's check on them exists only to identify a signer who sends a bad one and makes the session fail.

A PSBT can carry these too, in a separate field (`PSBT_IN_MUSIG2_PARTIAL_SIG`, from BIP 373). Once every signer's share is present, the shares are aggregated into the Schnorr signature that goes into the transaction.

FROST, a related scheme in which a set number of signers out of a larger group is enough, follows the same pattern, and its specification (RFC 9591) calls the pieces signature shares.

## The two side by side

| | In a PSBT (BIP 174) | In MuSig2 (BIP 327) |
|---|---|---|
| What it is | A complete ECDSA signature from one key | One signer's 32-byte share of a Schnorr signature |
| Valid alone | Yes, for its own key | No |
| How many are needed | As many as the script requires, such as 2 of 3 | One from every signer |

## What to watch out for

A PSBT partial signature is a real signature, and it approves one exact transaction. Whoever holds the file can complete it once the remaining signatures are added, without asking the first signer again. The time to check the destinations, the amounts and the fee is before signing.

In MuSig2 the danger is the one-time secret. BIP 327 warns that the signing step must never be run twice with the same one, or "it is possible to extract the secret signing key from the two partial signatures". It is the same failure as [nonce reuse](/glossary/nonce-reuse) in ordinary signatures.

An [adaptor signature](/glossary/adapter-signature) is a third kind of unfinished signature: what it lacks is a secret number.

## Questions people ask

### What is a partial signature?

It is one signer's contribution to a transaction that needs more before it is valid. In a PSBT that means a full signature from one of the required keys. In MuSig2 it means a share of a single joint signature.

### What is a partial signature in a PSBT?

It is the field where a signer stores a signature: a complete ECDSA signature, filed under the public key that made it. A 2-of-3 multisig spend collects two of them, and a finalizer then moves them into the transaction itself.

### What is a partial signature in MuSig2?

It is one signer's 32-byte share of a Schnorr signature that the whole group produces together. BIP 327 states that these shares are not signatures. Only their sum, made once every signer has contributed, verifies against the group's key.

### Can a partial signature spend coins by itself?

Only when nothing else is needed. In a PSBT for a one-key wallet, the single partial signature is all the transaction requires. In a 2-of-3 multisig, one spends nothing until a second is added. A MuSig2 partial signature can never spend alone, because every signer's share is required.

[Multisig and Inheritance](/rabbit-hole/multisig-and-inheritance) follows a two-of-three wallet through signing with PSBTs, and [How Taproot Actually Works](/rabbit-hole/how-taproot-works) explains why Schnorr signatures can be added together.

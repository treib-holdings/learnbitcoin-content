---
title: "ANYPREVOUT"
slug: anyprevout
draft: false
updated: "2026-12-22"
shortDefinition: "A proposed signature mode (BIP 118) that leaves out which coin is being spent, so one signature can apply to more than one earlier output. Eltoo channels need it."
keyTakeaways:
  - "New SIGHASH type that loosens input binding"
  - "Key for advanced Layer-2 designs (e.g., Eltoo)"
  - "A draft since 2017 and not activated (December 22, 2026)"
sources:
  - { label: "BIP 118 - SIGHASH_ANYPREVOUT for Taproot Scripts, by Christian Decker and Anthony Towns (Status: Draft; assigned February 28, 2017; read December 22, 2026): 'a new type of public key for tapscript' whose signatures need 'not commit to the exact UTXO being spent'; with ANYPREVOUT the outpoint is left out of the digest, with ANYPREVOUTANYSCRIPT the amount, scriptPubKey and tapleaf hash too; such keys must only be reused 'when signature replay cannot cause loss of funds'; the flag was renamed from NOINPUT", url: "https://github.com/bitcoin/bips/blob/master/bip-0118.mediawiki" }
  - { label: "Bitcoin Optech - SIGHASH_ANYPREVOUT (topic page): 'an updated version of SIGHASH_NOINPUT'; 'A noinput-style sighash is necessary for the proposed eltoo layer for LN'; its list of mentions includes proposals for payment pools, more efficient DLCs, improving LN scalability, and a request to activate it instead of or before CTV", url: "https://bitcoinops.org/en/topics/sighash_anyprevout/" }
relatedTerms:
  - eltoo
  - payment-channel
  - sighash
  - sighashanyonecanpay
  - sighashsingle
liveWidget: ~
---

**ANYPREVOUT** (specifically `SIGHASH_ANYPREVOUT` and its variant `SIGHASH_ANYPREVOUTANYSCRIPT`) is a proposed [Bitcoin Script](/glossary/bitcoin-script) signature-hashing mode that would let a signature leave out which coin it spends, so that one signed transaction could be applied to any of several earlier outputs. Specified in [BIP-118](https://github.com/bitcoin/bips/blob/master/bip-0118.mediawiki), it's the key cryptographic primitive needed for [Eltoo](/glossary/eltoo)-style channels and various advanced protocols.

The technical change in plain terms:

- **Today**, when you sign a Bitcoin transaction, the signature commits to the exact output being spent, named by a transaction ID and an output number. The signature is good for that coin and no other.
- **With ANYPREVOUT**, the signature leaves that identifier out. It still covers the amount and the locking script, so it fits any coin with the same script and the same value. The `ANYPREVOUTANYSCRIPT` variant leaves those out as well, and fits any coin whose script uses the same key.

It would work only inside Taproot scripts, and only for a new kind of public key that BIP 118 defines, so a coin has to opt in when it is created. Coins that do not use such a key are not affected.

What this enables:

- **[Eltoo channels](/glossary/eltoo).** The proposed simpler alternative to current Lightning channel design. Each new channel state is signed so that it can spend any earlier state, replacing the punishment-based mechanism with a simpler "newer states override older states" model. Bitcoin Optech calls a sighash of this kind "necessary" for Eltoo.
- **Other shared-coin protocols.** Optech's record of the proposal includes designs that use it for payment pools, for more efficient discreet log contracts and for scaling Lightning.

The risk follows from the design. A signature that fits more than one coin can be replayed. BIP 118 warns that an ANYPREVOUT signature can be used again on a different coin with the same script and value, and says the special keys must only be reused "when signature replay cannot cause loss of funds" or when such a loss is acceptable.

ANYPREVOUT is an old proposal. BIP 118 was assigned its number in February 2017, under the earlier name SIGHASH_NOINPUT, and its status is still Draft. It has not been activated. Like other proposed [soft forks](/glossary/soft-fork), it would need broad agreement first, and it is discussed in roughly the same activation conversations as [BIP-119 (CTV)](/glossary/bip-119-ctv) and other covenant-adjacent proposals, with similar arguments for and against expanding Bitcoin's scripting flexibility.

See [Eltoo](/glossary/eltoo) for the flagship use case and [Covenants](/glossary/covenants) for the broader expansion debate.

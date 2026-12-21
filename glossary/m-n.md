---
title: "M-of-n"
searchTitle: "What Does 2-of-3 Mean? M-of-N Multisig and Its Limits"
searchDescription: "M-of-N means any M of N keys can sign a Bitcoin payment, as in 2-of-3 multisig. What the two numbers trade off, and the most keys each script type allows."
slug: m-n
draft: false
updated: "2026-12-21"
shortDefinition: "Shorthand for a multisig rule: N keys exist and any M of them must sign to spend. A 2-of-3 wallet has three keys, and any two can spend."
keyTakeaways:
  - "M is the number of signatures a payment needs, and N is the number of keys the wallet was built from"
  - "A thief needs M keys, and the owner can lose N minus M of them and still spend"
  - "The most keys allowed depends on the script type: 3 for bare multisig that nodes relay, 15 in P2SH, 20 in P2WSH"
  - "Taproot scripts count signatures with OP_CHECKSIGADD, and Bitcoin Core's descriptor for them accepts up to 999 keys"
  - "Restoring an M-of-N wallet takes every key holder's public key as well as M of the seeds"
sources:
  - { label: "BIP-11 - M-of-N Standard Transactions, by Gavin Andresen (assigned October 18, 2011): proposes the script 'm {pubkey}...{pubkey} n OP_CHECKMULTISIG' as a standard transaction type, 'But only for n less than or equal to 3'; its two examples are a 2-of-2 wallet with a wallet protection service and a 2-of-3 escrow among buyer, seller and a trusted dispute agent", url: "https://github.com/bitcoin/bips/blob/master/bip-0011.mediawiki" }
  - { label: "Bitcoin Core - BIPs implemented (doc/bips.md): multisig outputs standard since v0.6.0", url: "https://github.com/bitcoin/bitcoin/blob/v31.1/doc/bips.md" }
  - { label: "Bitcoin 0.6.0 release notes (March 30, 2012): multisignature transactions become standard", url: "https://bitcoin.org/en/release/v0.6.0" }
  - { label: "BIP-383 - Multisig Output Script Descriptors (key limits: 3 bare, 15 in P2SH, 20 otherwise): multi(k,KEY_1,...,KEY_n) keeps the keys in the order given and sortedmulti() sorts them; k is the threshold; inside sh() the script is pushed as a single element and must not exceed the 520 byte limit, which allows at most 15 compressed public keys or 7 uncompressed ones", url: "https://github.com/bitcoin/bips/blob/master/bip-0383.mediawiki" }
  - { label: "BIP-141 - Segregated Witness: P2WSH bypasses the 520-byte push limit (10,000-byte script max)", url: "https://github.com/bitcoin/bips/blob/master/bip-0141.mediawiki" }
  - { label: "BIP-387 - Tapscript Multisig Output Script Descriptors (multi_a, up to 999 keys)", url: "https://github.com/bitcoin/bips/blob/master/bip-0387.mediawiki" }
  - { label: "BIP-445 (Draft as of October 2026) - FROST Signing Protocol for BIP340 Signatures (t-of-n; MuSig2 for n-of-n)", url: "https://github.com/siv2r/bip-frost-signing" }
  - { label: "Nick, Poelstra, Sanders - Liquid: A Bitcoin Sidechain (Blockstream whitepaper, 2020), 11-of-15 watchman multisig; watchmen sign the Bitcoin transactions that process peg-outs", url: "https://blockstream.com/assets/downloads/pdf/liquid-whitepaper.pdf" }
  - { label: "Blockstream Help - What is a Liquid Network functionary? (15 functionaries; each functionary is run by a single federation member)", url: "https://help.blockstream.com/liquid-network/faqs/what-is-a-liquid-network-functionary" }
  - { label: "Blockstream Help - How does the Liquid Federation's multisig work? (11-of-15 multisig for peg-ins and peg-outs; each of the 15 functionaries holds one key in its HSM)", url: "https://help.blockstream.com/liquid-network/faqs/how-does-the-liquid-federations-multisig-work" }
  - { label: "Liquid Federation - Q1 2026 quarterly update: 87 federation members (May 1, 2026)", url: "https://blog.liquid.net/liquid-federation-quarterly-update-q1-2026/" }
  - { label: "BIP-16 - Pay to Script Hash, by Gavin Andresen (assigned January 3, 2012): the output holds a 20-byte hash of the script, and the script itself is supplied, serialized, by whoever spends the coins", url: "https://github.com/bitcoin/bips/blob/master/bip-0016.mediawiki" }
  - { label: "BIP-342 - Validation of Taproot Scripts: 'The inefficient OP_CHECKMULTISIG and OP_CHECKMULTISIGVERIFY opcodes are disabled'; OP_CHECKSIGADD is added to allow the same multisignature policies; a k-of-n rule is written as one key check after another with the count compared to the threshold; the limit of 1000 elements on the stack remains and also applies to the initial stack", url: "https://github.com/bitcoin/bips/blob/master/bip-0342.mediawiki" }
  - { label: "BIP-67 - Deterministic Pay-to-script-hash multi-signature addresses through public key sorting (assigned February 8, 2015): the redeem script does not require a particular ordering of public keys, so one set of keys has many possible scripts, each with its own address; sorting the keys gives every compliant wallet the same address", url: "https://github.com/bitcoin/bips/blob/master/bip-0067.mediawiki" }
  - { label: "BIP-327 - MuSig2 for BIP340-compatible Multi-Signatures: 'MuSig2 is a n-of-n multi-signature scheme and not a t-of-n threshold-signature scheme'; its Taproot outputs are indistinguishable to a blockchain observer from regular, single-signer ones", url: "https://github.com/bitcoin/bips/blob/master/bip-0327.mediawiki" }
  - { label: "BIP-87 - Hierarchy for Deterministic Multisig Wallets: multisignature wallets 'need more information to backup and restore (such as all cosigner public keys)'", url: "https://github.com/bitcoin/bips/blob/master/bip-0087.mediawiki" }
  - { label: "Bitcoin Core source - src/policy/policy.cpp, IsStandard and IsStandardTx: 'Support up to x-of-3 multisig txns as standard'; the biggest standard input involving only keys is a 15-of-15 P2SH multisig with compressed keys, a (15*(33+1))+3=513 byte redeemScript; a 20-of-20 CHECKMULTISIG scriptPubKey 'is not considered standard'", url: "https://github.com/bitcoin/bitcoin/blob/master/src/policy/policy.cpp" }
  - { label: "Bitcoin Core source - src/script/script.h: MAX_SCRIPT_ELEMENT_SIZE is 520 bytes; MAX_PUBKEYS_PER_MULTISIG is 20; MAX_PUBKEYS_PER_MULTI_A is 999, 'due to the stack limit in BIP342'; MAX_SCRIPT_SIZE is 10,000 bytes", url: "https://github.com/bitcoin/bitcoin/blob/master/src/script/script.h" }
  - { label: "LearnBitcoin - Multisig and Inheritance (rabbit hole): two of three survives a lost key and a stolen key, on the condition that the wallet's set-up record was kept; the guides that sell nothing suggest a single well-kept key unless the amount is large", url: "https://www.learnbitcoin.com/rabbit-hole/multisig-and-inheritance" }
relatedTerms:
  - psbt
  - bitcoin-vault
  - fidelity-bond
  - green-address
  - hdm-multi-signature-hd-wallet
  - hierarchical-multisig
  - interactive-multi-sig
  - musig
  - musig2
  - quorum-signatures
  - multisig
  - k-k-multisig
  - p2sh
  - p2wsh-pay-witness-script-hash
  - op-checksigadd
  - output-descriptor
liveWidget: ~
---

M-of-N is shorthand for a [multisig](/glossary/multisig) rule: N keys exist, and any M of them must sign before the coins can move. A 2-of-3 wallet has three keys, and any two can spend. The notation goes back to BIP 11, the 2011 proposal that made these payments a standard transaction type. It is titled "M-of-N Standard Transactions", and version 0.6.0 of the Bitcoin software (now Bitcoin Core) put it into effect in March 2012.

## Reading the two numbers

M is the threshold, the number of signatures a payment needs. N is the number of keys the wallet was built from. The gap between them is the number of keys that can be lost while the wallet still works: one in a 2-of-3, two in a 3-of-5, none in a 2-of-2.

BIP 11's example of a 2-of-3 was an escrow: buyer and seller sign together when the sale goes well, and a dispute agent sides with one of them when it does not. When M equals N every key is needed, which is [K-of-K multisig](/glossary/k-k-multisig).

Federations use larger numbers. Blockstream's 2020 paper on the [Liquid](/glossary/liquid-network) sidechain says the bitcoin backing Liquid is locked in an 11-of-15 multisig. Its 15 keys are held by 15 functionaries. Each functionary is run by one member of the Liquid Federation, which had 87 members as of May 2026.

## The largest multisig Bitcoin allows

It depends on where the script sits.

| Where the script sits | Most keys | What sets the limit |
|---|---|---|
| Bare multisig, written in the output itself | 3 | Relay policy |
| [P2SH](/glossary/p2sh) | 15 | The 520-byte cap on one piece of script data |
| [P2WSH](/glossary/p2wsh-pay-witness-script-hash) | 20 | `OP_CHECKMULTISIG` itself |
| Taproot script path | 999 in Bitcoin Core's descriptor | The 1,000-item stack |

**Bare multisig.** BIP 11 proposed the script as standard "only for n less than or equal to 3", and Bitcoin Core's relay code still carries the comment "Support up to x-of-3 multisig txns as standard". This is a rule about what nodes pass along. The opcode accepts up to 20 keys, and the same code says of a 20-of-20 bare script only that it "is not considered standard".

**P2SH.** The output holds a hash of the script, and the spender supplies the script as a single piece of data, which may not exceed 520 bytes. A compressed public key takes 34 bytes of script, so 15 keys make a 513-byte script and a sixteenth does not fit. With the older uncompressed keys the ceiling is 7.

**P2WSH.** BIP 141 moved the script into the witness, where it may run to 10,000 bytes, "as the 520-byte push limit is bypassed". That leaves the opcode's own cap of 20 keys.

**Taproot.** BIP 342 disabled `OP_CHECKMULTISIG` inside Taproot scripts and added [`OP_CHECKSIGADD`](/glossary/op-checksigadd), which checks one signature at a time and keeps a count to compare with M. Bitcoin Core's `multi_a` descriptor accepts up to 999 keys, a ceiling its source puts down to the stack limit in BIP 342. Taproot key-path spends can make the M-of-N structure invisible on-chain entirely. [MuSig2](/glossary/musig2) does this when all N cosigners sign. FROST does it for any M of N; its Bitcoin spec is still a draft BIP as of October 2026.

## Key order and the set-up record

The order of the keys is part of the script, so the same three keys in a different order give a different address. BIP 67 set a convention: sort the public keys first. In an [output descriptor](/glossary/output-descriptor), `multi(k,KEY_1,...,KEY_n)` keeps the keys as written and `sortedmulti` sorts them. Its `k` is this entry's M.

The descriptor matters for backups too. BIP 87 notes that multisig wallets "need more information to backup and restore (such as all cosigner public keys)". M seeds alone cannot rebuild the wallet.

## Choosing M and N

No pair of numbers is best, and this site recommends none. Each choice trades one risk for another.

- **A higher M** means a thief must get more keys. It also means more keys for every payment, and fewer that can be lost.
- **A higher N at the same M** adds spare keys, and each spare is one more thing to keep out of the wrong hands.
- **M equal to N** leaves no spare. One lost key locks the coins.
- **M of 1** lets any single key spend, which covers a lost key and does nothing against a stolen one.

## Questions people ask

### What does 2-of-3 multisig mean?

Three keys were used to build the wallet, and any two of them can sign a payment. One key can be lost without locking the coins, and one stolen key is not enough to spend them.

### What is the largest multisig Bitcoin allows?

It depends on the script type. Nodes relay bare multisig with at most 3 keys, P2SH fits 15 compressed keys under its 520-byte limit, and P2WSH allows the 20 that `OP_CHECKMULTISIG` accepts. Taproot scripts use `OP_CHECKSIGADD`, and Bitcoin Core's descriptor for them takes up to 999 keys.

### Is 2-of-3 safer than a single key?

It removes the single point of failure: a thief with one key cannot spend, and one lost key does not lock the coins. It also adds work: there are three keys to protect, and a restore needs every holder's public key, so the wallet's set-up record has to be kept with the seeds. The guides that sell nothing, collected in this site's multisig rabbit hole, suggest one well-kept key unless the amount is large.

### Which M and N should I choose?

That depends on who will hold the keys and which failure worries you more. Raising M makes theft harder and every payment slower to sign. Widening the gap between M and N forgives more lost keys and puts more keys out in the world.

[Multisig and Inheritance](/rabbit-hole/multisig-and-inheritance) walks through a 2-of-3 wallet, from setting it up to what must be backed up.

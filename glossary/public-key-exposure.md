---
title: "Public Key Exposure"
slug: public-key-exposure
draft: false
published: "2026-10-12"
updated: "2026-12-31"
shortDefinition: "The state of a coin whose public key is out in the open, on the chain or in someone else's hands, so that anyone with a way to break the key, such as a future quantum computer, could spend it. Exposed is not the same as stolen. Some script types show the key from creation; hashed types show it on their first spend, which is why address reuse is the main way modern coins end up exposed."
keyTakeaways:
  - "Two classes: always-exposed (P2PK, bare multisig, Taproot) show the key from creation; reuse-exposed (P2PKH, P2SH, P2WPKH, P2WSH) hide it behind a hash until the first spend, after which every later deposit to that address sits behind a public key"
  - "BIP-360 splits the threat into long exposure attacks on keys left public for years and short exposure attacks on keys in the mempool for minutes; wallet hygiene prevents the first class and cannot prevent the second"
  - "ChainQuery's count at block 978,978 (snapshot 2026-12-06): about 35.7 percent of supply exposed, 7,185,508 BTC, of which 5,281,344 BTC is reuse-exposed, about one coin in four; the largest bucket is P2WPKH at 2,148,011 BTC. Two weeks later, at block 980,886 (snapshot 2026-12-20), the total was 5,623,418 BTC, about 27.9 percent of supply, and a week after that, at block 981,799 (snapshot 2026-12-27), 5,453,376 BTC, about 27.1 percent"
sources:
  - { label: "BIP-360 - Pay-to-Merkle-Root (P2MR): long exposure and short exposure attacks", url: "https://github.com/bitcoin/bips/blob/master/bip-0360.mediawiki" }
  - { label: "BIP-141 - Segregated Witness (P2WPKH and P2SH-P2WPKH: the key is in the witness)", url: "https://github.com/bitcoin/bips/blob/master/bip-0141.mediawiki" }
  - { label: "BIP-341 - Taproot (the witness program is the tweaked public key)", url: "https://github.com/bitcoin/bips/blob/master/bip-0341.mediawiki" }
  - { label: "ChainQuery - Quantum exposure report (figures from the snapshots of 2026-12-06, block 978,978, 2026-12-20, block 980,886, and 2026-12-27, block 981,799)", url: "https://chainquery.com/reports/quantum-exposure" }
  - { label: "Project Eleven - Bitcoin Risq List", url: "https://bitcoin-risq-list.projecteleven.com/" }
  - { label: "Glassnode Research - Measuring Bitcoin's Quantum-Exposed Supply (May 20, 2026)", url: "https://research.glassnode.com/measuring-bitcoins-quantum-exposed-supply/" }
  - { label: "NSA - NSA Advises Immediate Transition to Post-Quantum Cryptography to Protect National Security Systems (press release, December 2, 2026): 'recent discoveries that impact the security of some cryptographic systems currently in use'", url: "https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/" }
  - { label: "NSA - Immediate Actions to Push Toward Post-Quantum (cybersecurity advisory PP-26-4956, December 2026, version 1.0; PDF, seven pages): the inventory step lists algorithms 'not approved in CNSA 2.0 or CNSA 1.0'; the document describes no attack", url: "https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF" }
  - { label: "ODNI, ONCD, NSA, CISA and NIST - USG Follow-Up Joint Statement on Post-Quantum Cryptography (December 30, 2026): the algorithms to move first 'in light of recent advancements by frontier SI labs', to be treated with 'an increased sense of urgency and prioritization'; among them 'Prime Field Elliptic Curves other than P-384 or P-521 (such as EC DH P-256, EC DSA P-256, or Ed25519)'; three other families 'the most vulnerable'; elliptic curve cryptography 'should be quickly transitioned'; names neither secp256k1 nor Bitcoin; describes no attack", url: "https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/" }
  - { label: "Tanuj Khattar, Adam Zalcman, Martin Ekera, Ryan Babbush and Craig Gidney - Quantum attacks on elliptic curve cryptography within the block times of most cryptocurrencies (arXiv 2612.13694, December 8, 2026; four authors at Google Quantum AI, Martin Ekera at KTH and the Swedish NCSA): 13 quantumly networked or 37 classically networked machines cut the private-key recovery time for secp256k1 to about 21 seconds; Table 1, Bitcoin, 61.4% in prior work and 96.6% in this work, the chance of finding the key before the transaction is included, under the paper's model; of the 13-machine version, 'Quantum networking remains an unresolved technological challenge'", url: "https://arxiv.org/abs/2612.13694" }
relatedTerms:
  - address-reuse
  - post-quantum-bitcoin
  - bip-360
  - bip-361
  - p2pk-pay-public-key
  - p2pkh-pay-public-key-hash
  - p2wpkh-pay-witness-public-key-hash
  - p2sh-p2wsh-nested-segwit
  - p2wsh-pay-witness-script-hash
  - taproot
  - public-key
  - x-only-public-key
  - xpub-extended-public-key
  - nonce-reuse
  - crqc-cryptographically-relevant-quantum-computer
  - shors-algorithm
  - q-day
liveWidget: ~
---

"Exposed" means the [public key](/glossary/public-key) that controls a coin is out of your hands: on the chain, where everyone can read it, or handed to someone else, as a shared [xpub](/glossary/xpub-extended-public-key) hands over every key under it. The counts on this page cover the on-chain case only. Exposed does not mean stolen. No published method works a private key out of a public key on its own, and no cryptographically relevant quantum computer has been demonstrated. (In December 2026 the NSA said that AI companies (its term is "Frontier SI companies") had disclosed "recent discoveries that impact the security of some cryptographic systems currently in use", without saying which; its advisory lists algorithms outside its own approved lists and describes no attack. On December 30 five US agencies [named](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/) the algorithms to move first in light of the AI companies' discoveries, and asked that the move be treated "with an increased sense of urgency". Among them are prime-field elliptic curves other than P-384 or P-521, a description that covers Bitcoin's curve. The statement names neither that curve nor Bitcoin, calls three other families of cryptography "the most vulnerable", says elliptic curve cryptography "should be quickly transitioned", and describes no attack. [Q-Day](/glossary/q-day) sets out what is and is not known.) Signing bugs such as [nonce reuse](/glossary/nonce-reuse) are a different problem: they leak the key through flawed signatures, not through the public key. What matters here is whether a hash still stands in front of the key.

Two classes:

- Always-exposed, from creation: [P2PK](/glossary/p2pk-pay-public-key), where the key is in the output itself; bare multisig, where all the keys are; and [Taproot](/glossary/taproot) (bc1p), where the address is the tweaked key.
- Reuse-exposed: P2PKH (1...), P2WPKH (bc1q, 42 characters), P2SH (3...) and P2WSH (bc1q, 62 characters) put a hash of the key or script in the output. The key stays hidden until the first spend, when it appears in the scriptSig or witness. A P2SH multisig reveals its keys in the redeem script; the common nested-segwit "3..." address reveals its key in the witness, not the redeem script. The key is then on the chain forever, and every later deposit to that address sits behind it for as long as it stays unspent.

Exposure follows the key, not the address string. One private key yields a P2PKH, a P2WPKH and a nested-segwit address; reveal it through any one and all three are exposed. Switching address type is not moving to a fresh key.

[BIP-360](/glossary/bip-360) names the two cases. A long exposure attack "Attempts to derive private keys from public keys that are exposed for an extended period of time; that is, longer than the window of time that a public key is generally exposed in the mempool while waiting to be confirmed." Short exposure attacks "cannot be prevented through wallet hygiene, as revealing a public key is necessary for spending." And the line that puts the job on users: "Protection from long exposure quantum attacks does not depend on the activation of post-quantum signatures in Bitcoin, but requires that users do not expose their public keys to attackers via public key reuse or other unsafe practices."

Estimates of how long a short exposure attack would take have been falling. A paper posted on December 8, 2026 by four researchers at Google Quantum AI and Martin Ekera, of KTH in Stockholm and the Swedish NCSA, works out that a fleet of fast superconducting quantum computers, prepared in advance, could find a secp256k1 private key about 21 seconds after seeing the public key: 13 machines if they are joined by a quantum network, or 37 joined by ordinary links. By the paper's count, the single machine of earlier work, a March 2026 paper that shares four of its authors, would take close to five minutes. In the paper's model that lifts the chance of finding the key before the next Bitcoin block from about 61 percent to about 96 percent. These are estimates on paper. No machine of the kind has been demonstrated, let alone a fleet of them. Of the 13-machine version the authors write that "Quantum networking remains an unresolved technological challenge", and the 37-machine version is their way around that. They go further than BIP-360 on what it means. This, they write, "further increases the urgency of the migration to post-quantum cryptography, because Bitcoin users cannot thwart on-spend attacks by avoiding at-rest exposure of their public keys".

How much is exposed depends on the counting rule. ChainQuery's quantum-exposure report at block 978,978 (snapshot 2026-12-06) put the total at about 35.7 percent of supply, 7,185,508 BTC. Of that, 5,281,344 BTC was reuse-exposed, about one coin in four, and the largest bucket was P2WPKH at 2,148,011 BTC: segwit-era wallets, not Satoshi's. Two weeks later the count had fallen. The snapshot of December 20, 2026, at block 980,886, put the total at 5,623,418 BTC, about 27.9 percent of supply. Nearly all of the fall was in reuse-exposed coins, down to 3,759,758 BTC as coins left reused addresses, while the always-exposed kind barely moved, at 1,863,660 BTC. A week later the count was lower again: the snapshot of December 27, 2026, at block 981,799, put the total at 5,453,376 BTC, about 27.1 percent of supply, with 3,593,542 BTC reuse-exposed and 1,859,835 BTC always exposed. Project Eleven's Risq List and Glassnode count under different rules, so the three figures bracket each other rather than agree to the coin.

For coins at rest, the way out is the oldest advice in Bitcoin: use each address once, and if you already spent from a reused address, move everything there to a fresh hashed address in one transaction. It does nothing for the minutes of the spend itself, the short exposure above. The [Use It Once rabbit hole](/rabbit-hole/address-reuse) walks through why one spend exposes every later deposit. See [Address Reuse](/glossary/address-reuse), [Post-Quantum Bitcoin](/glossary/post-quantum-bitcoin) and the [Quantum and Bitcoin rabbit hole](/rabbit-hole/quantum-and-bitcoin).

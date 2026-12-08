---
title: "Stateful and Stateless Signatures"
slug: stateful-and-stateless-signatures
linkText:
  - "stateful and stateless signatures"
  - "stateful signature"
  - "stateful signatures"
  - "stateless signature"
  - "stateless signatures"
draft: false
published: "2026-12-08"
shortDefinition: "A stateful signature scheme only stays safe if the signer remembers which one-time keys it has already used; a stateless one needs no memory. Stateful hash-based signatures are several times smaller, but a wallet restored from its seed has lost the count. Bitcoin's signatures today are stateless."
keyTakeaways:
  - "Stateful: the signer keeps a counter, and no one-time key may ever sign twice. Stateless: nothing to remember between signatures"
  - "The reward for keeping state is size. In the SHRINCS draft the smallest stateful signature is 548 bytes and the stateless one is 5,777"
  - "The risk is reuse. NIST's guidance: if an attacker gets two signatures made with the same one-time key, forging becomes feasible"
  - "A seed phrase restores keys, not the count of how many were used. That is why backups are the hard part"
  - "NIST limits its approved stateful schemes to hardware modules that cannot export keys. SHRINCS answers the problem by carrying a stateless fallback in every key"
sources:
  - { label: "NIST SP 800-208 - Recommendation for Stateful Hash-Based Signature Schemes (October 2020), sections 1.1, 1.2 and 8: 'not suitable for general use'; two signatures from the same one-time key make forgery feasible; key and signature generation only in hardware cryptographic modules that do not allow keys to be exported; the counter stored before a signature leaves the module", url: "https://csrc.nist.gov/pubs/sp/800/208/final" }
  - { label: "NIST FIPS 205 - Stateless Hash-Based Digital Signature Standard (August 13, 2024): SLH-DSA, the stateless scheme", url: "https://csrc.nist.gov/pubs/fips/205/final" }
  - { label: "SHRINCS draft BIP (text as of December 8, 2026), sections 'Why statefulness?' and 'Isn't statefulness unsafe?': the smallest stateful signature is about 10.5 times smaller than a stateless one; reusing a counter value can enable forgeries; an implementation must refuse stateful signing when its counter is lost or uncertain", url: "https://github.com/SHRINCS/shrincs-bip/blob/main/SHRINCS.md" }
  - { label: "Mikhail Kudinov and Jonas Nick - Hash-Based Signatures for Bitcoin's Post-Quantum Future (bitcoin-dev list, December 8, 2025): 'Stateful schemes introduce operational complexity in key management but can offer better performance', and the question put to the list of whether to support them", url: "https://www.learnbitcoin.com/archive/t/2025/hash-based-signatures-for-bitcoin-s-post-quantum-future#m-80315918" }
  - { label: "Jonas Nick - SHRINCS: 324-byte stateful post-quantum signatures with static backups (Delving Bitcoin, December 11, 2025): 'One major problem with stateful schemes is that the state needs to be backed up and updated correctly after every signing operation'", url: "https://delvingbitcoin.org/t/shrincs-324-byte-stateful-post-quantum-signatures-with-static-backups/2158" }
  - { label: "Design for a Bitcoin cryptography upgrade (Delving Bitcoin, December 7, 2026), the post and reply 15, read December 8: wallet implementation problems as a concern, 'especially true in the case of its stateful usage'; one device per leaf as a way to keep two devices off the same one-time key", url: "https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338" }
relatedTerms:
  - shrincs
  - hash-based-signature
  - slh-dsa-sphincs-plus
  - seed-phrase
  - hardware-wallet
  - nonce-reuse
  - hybrid-signature
  - post-quantum-bitcoin
liveWidget: ~
---

Some signature schemes only work safely if the signer remembers something from one signature to the next. Those are stateful. A stateless scheme needs no memory: give it the key and the message and it signs, as many times as you like.

Bitcoin's signatures today are stateless. Your wallet does not have to remember how many payments it has signed. Among [hash-based signatures](/glossary/hash-based-signature), the kind most discussed for a post-quantum Bitcoin, the choice between the two is one of the key design decisions.

**Where the state comes from.** A hash-based signature is built from one-time keys, and each may sign exactly once. A stateful scheme hangs many one-time keys under one public key and uses them in order: first signature, key number one; second signature, key number two. The "state" is the counter that says which key is next.

**Why bother.** Size. A stateless scheme has to be safe without knowing what it signed before, and it pays for that with a much bigger signature. In the [SHRINCS](/glossary/shrincs) draft, the smallest stateful signature is 548 bytes and the stateless one is 5,777, about ten times larger. On a blockchain every byte is paid for.

**What goes wrong.** If the counter slips and a one-time key signs two different messages, the scheme breaks. NIST's guidance on stateful schemes puts it plainly: with two signatures from the same one-time key, "it would become computationally feasible for that attacker to forge signatures on arbitrary messages".

The counter can slip in ordinary ways:

- **Restoring a backup.** A [seed phrase](/glossary/seed-phrase) brings back the keys. It cannot bring back the count of how many were used after the backup was written.
- **Two devices, one seed.** Each keeps its own count and neither knows what the other has signed.
- **A crash at the wrong moment.** The signature goes out but the new count is never saved.

This is why NIST calls stateful schemes "not suitable for general use" and approves them only inside hardware modules that cannot export their keys. Its example is signing firmware updates, not everyday payments.

**How Bitcoin's drafts handle it.** SHRINCS puts both kinds under one public key. A device that can keep count reliably uses the small stateful signatures. A wallet that has been restored, or is unsure of its count, must use the stateless ones; the draft says an implementation "MUST refuse stateful signing" in that case. The coins stay spendable either way. When a wallet knows its count is gone, the cost is a bigger, more expensive signature, not a lost coin. The danger the rule guards against is a count that slips without the wallet noticing.

The design that ten contributors posted in December 2026 keeps that arrangement and says wallet implementation problems are a concern, and that this is "especially true in the case of its stateful usage". One reply suggested giving each device its own branch of the address, so that no two devices ever share a one-time key.

**In everyday terms.** If Bitcoin adopts a scheme like this, the counting would be your wallet's job, not yours. What it would change for you: a hardware wallet could make the small signatures for as long as it keeps its count, and spends made after restoring from a seed would cost more. None of this is in Bitcoin today.

A related mistake exists in today's signatures, where signing twice with the same random number gives away the private key. See [nonce reuse](/glossary/nonce-reuse).

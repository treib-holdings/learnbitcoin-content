---
title: "Constant Time"
searchTitle: "Constant Time in Cryptography: Stopping Timing Attacks"
searchDescription: "Constant-time code runs the same way whatever secret it handles, so timing it reveals nothing. Timing attacks, and what Bitcoin's signing library claims."
slug: constant-time
draft: false
updated: "2026-12-21"
shortDefinition: "Code written so that how long it runs, and which memory it touches, does not depend on the secret it handles. It is the defense against timing attacks."
keyTakeaways:
  - "How long code takes to use a secret can reveal the secret; that is a timing attack, published by Paul Kocher in 1996"
  - "Constant-time code has no branch, memory lookup or variable-speed instruction that depends on a secret"
  - "It is needed where a private key is used, as in signing; code that only handles public data can take shortcuts"
  - "Bitcoin Core has signed with libsecp256k1 since version 0.10.0 (February 2015); the library's README lists constant-time signing"
  - "It covers timing only: the power a device draws is a separate channel with separate defenses"
sources:
  - { label: "Paul C. Kocher - Timing Attacks on Implementations of Diffie-Hellman, RSA, DSS, and Other Systems (the paper): the causes of timing differences, among them 'branching and conditional statements, RAM cache hits'; an exponentiation routine that multiplies only when a key bit is 1; fixed-time code is hard to write because compiler optimizations and other factors 'can introduce unexpected timing variations'", url: "https://paulkocher.com/doc/TimingAttacks.pdf" }
  - { label: "Springer - record of Kocher's paper in Advances in Cryptology - CRYPTO '96 (CRYPTO 1996), with its abstract: 'By carefully measuring the amount of time required to perform private key operations, attackers may be able to find fixed Diffie-Hellman exponents, factor RSA keys, and break other cryptosystems'; systems at risk include cryptographic tokens and network-based cryptosystems", url: "https://link.springer.com/chapter/10.1007/3-540-68697-5_9" }
  - { label: "David Brumley and Dan Boneh - Remote Timing Attacks Are Practical (12th USENIX Security Symposium, 2003): private keys extracted from a web server on a local network; 'timing attacks against network servers are practical'", url: "https://www.usenix.org/conference/12th-usenix-security-symposium/remote-timing-attacks-are-practical" }
  - { label: "Billy Bob Brumley and Nicola Tuveri - Remote Timing Attacks are Still Practical (IACR ePrint 2011/232): timing attacks 'exploit cryptosystem or protocol implementations that do not run in constant time'; the private key of a TLS server that authenticates with ECDSA recovered from message timings and a lattice attack", url: "https://eprint.iacr.org/2011/232" }
  - { label: "Naomi Benger, Joop van de Pol, Nigel P. Smart and Yuval Yarom - 'Ooh Aah... Just a Little Bit': A small amount of side channel can go a long way (IACR ePrint 2014/161, published at CHES 2014): a cache side channel on ECDSA signing, tested on 'the curve secp256k1 used in the Bitcoin protocol'; 'with as little as 200 signatures we are able to achieve a reasonable level of success in recovering the secret key'", url: "https://eprint.iacr.org/2014/161" }
  - { label: "Almeida, Barbosa, Barthe, Dupressoir and Emmi - Verifying Constant-Time Implementations (25th USENIX Security Symposium, August 2016): the constant-time discipline requires that control-flow paths, accessed memory addresses and the inputs of variable-time instructions such as integer division do not depend on secrets; the example 'if b then x := v1 else x := v2'", url: "https://www.usenix.org/system/files/conference/usenixsecurity16/sec16_paper_almeida.pdf" }
  - { label: "Bitcoin Core 0.10.0 release notes, section Improved signing security: 'the security of signing against unusual attacks has been improved by making the signatures constant time and deterministic', by switching signing to libsecp256k1, 'optimized for the curve Bitcoin uses'; the notes cite ePrint 2014/161 (0.10.0 was released February 16, 2015, the date in the timeline of Bitcoin Core's CVE-2019-25220 advisory)", url: "https://github.com/bitcoin/bitcoin/blob/master/doc/release-notes/release-notes-0.10.0.md" }
  - { label: "bitcoin-core/secp256k1 - README: 'Constant time, constant memory access signing and public key generation'; signing is 'Intended to be completely free of timing sidechannels for secret-key operations (on reasonable hardware/toolchains)', with 'No data-dependent branches'; 'Optional runtime blinding which attempts to frustrate differential power analysis'; separate point multiplication for verification and for signing", url: "https://github.com/bitcoin-core/secp256k1/blob/master/README.md" }
  - { label: "bitcoin-core/secp256k1 - include/secp256k1.h, secp256k1_context_randomize: the code 'is written and tested to be constant-time no matter what secret values are', but 'a compiler may output code which is not', and 'the CPU may not emit the same radio frequencies or draw the same amount of power for all values'; randomizing the context blinds multiplications by a secret", url: "https://github.com/bitcoin-core/secp256k1/blob/master/include/secp256k1.h" }
  - { label: "bitcoin-core/secp256k1 - CHANGELOG.md: 0.3.1 (April 10, 2023) and 0.3.2 (May 13, 2023) each fixed a 'constant-timeness' issue that arose with a newer compiler version, the second in the ECDH module; since 0.4.0 (September 4, 2023) the library is tested with unreleased compiler snapshots", url: "https://github.com/bitcoin-core/secp256k1/blob/master/CHANGELOG.md" }
  - { label: "bitcoin-core/secp256k1 - doc/safegcd_implementation.md: 'Constant time operations are only necessary when computing modular inverses of secret data. In other cases, it slows down calculations unnecessarily'", url: "https://github.com/bitcoin-core/secp256k1/blob/master/doc/safegcd_implementation.md" }
  - { label: "Paul Kocher, Joshua Jaffe and Benjamin Jun - Differential Power Analysis (the paper): power is measured by putting a small resistor in series with the power or ground input", url: "https://paulkocher.com/doc/DifferentialPowerAnalysis.pdf" }
  - { label: "Springer - record of Differential Power Analysis in Advances in Cryptology - CRYPTO '99 (CRYPTO 1999), with its abstract: 'actual computers and microchips leak information about the operations they process'; the paper examines methods for analyzing power consumption 'to find secret keys from tamper resistant devices'", url: "https://link.springer.com/chapter/10.1007/3-540-48405-1_25" }
  - { label: "BIP 340 - Schnorr Signatures for secp256k1, Default Signing: fresh randomness at signing time; 'Using unpredictable randomness additionally increases protection against other side-channel attacks, and is recommended whenever available'", url: "https://github.com/bitcoin/bips/blob/master/bip-0340.mediawiki" }
relatedTerms:
  - ecdsa-elliptic-curve-digital-signature-algorithm
  - elliptic-curve
  - hardware-security-module-hsm
  - private-key
  - schnorr-signature
  - hardware-wallet
  - bip-340
  - bitcoin-core
liveWidget: ~
---

Constant-time code is code whose running time does not depend on the secret it is handling. Cryptographic software is written this way because a computer that takes slightly longer for some keys than for others gives the key away, bit by bit, to anyone able to measure it. In Bitcoin it matters most in signing, where the [private key](/glossary/private-key) is used.

## What a timing attack is

Paul Kocher published the attack in 1996. His paper begins: "By carefully measuring the amount of time required to perform private key operations, attackers may be able to find fixed Diffie-Hellman exponents, factor RSA keys, and break other cryptosystems." His example is a routine that does one extra multiplication for every 1 bit in the secret. Time enough runs and the bits can be worked out one after another.

Later papers measured real systems:

- In 2003 David Brumley and Dan Boneh extracted a web server's private key over a local network, showing that "timing attacks against network servers are practical".
- In 2011 Billy Bob Brumley and Nicola Tuveri recovered the [ECDSA](/glossary/ecdsa-elliptic-curve-digital-signature-algorithm) private key of a TLS server from the timing of its messages.
- In 2014 Naomi Benger and three co-authors used hits and misses in a processor's memory cache as their side channel, on "the curve secp256k1 used in the Bitcoin protocol". About 200 signatures gave them "a reasonable level of success in recovering the secret key".

The last two gathered leaks across a number of signatures and recovered the key with a further calculation, a lattice attack.

## What constant-time code looks like

A 2016 paper, "Verifying Constant-Time Implementations", describes the discipline as a set of rules. The path the program takes must not depend on a secret. The memory addresses it reads must not depend on a secret. A secret must not be fed to an instruction whose speed varies with its input, such as division.

In practice a decision on a secret value is replaced by arithmetic that does the same work either way. The paper's example turns `if b then x := v1 else x := v2` into `x := b*v1 + (1-b)*v2`.

This is hard to get right. Kocher warned in 1996 that "compiler optimizations, RAM cache hits, instruction timings, and other factors can introduce unexpected timing variations".

Only secrets need the treatment. Notes in Bitcoin Core's signing library say of one routine that constant-time operations "are only necessary" on secret data and otherwise slow things down "unnecessarily". Checking a signature involves no secret.

## Bitcoin's signing code

[Bitcoin Core](/glossary/bitcoin-core) signs with libsecp256k1, a library written for the one curve Bitcoin uses. It switched in version 0.10.0, released on February 16, 2015, and the release notes gave the reason: "the security of signing against unusual attacks has been improved by making the signatures constant time and deterministic." The notes cite the 2014 paper.

The library's feature list has "Constant time, constant memory access signing and public key generation." Its notes on signing say the code is "Intended to be completely free of timing sidechannels for secret-key operations (on reasonable hardware/toolchains)", with "No data-dependent branches".

The words in brackets matter. The library's header file says the code "is written and tested to be constant-time no matter what secret values are", and adds that "it is possible that a compiler may output code which is not". That happened twice in 2023. Versions 0.3.1 (April 10) and 0.3.2 (May 13) each fixed what the changelog calls a "constant-timeness" issue that appeared when the same source was built with a newer compiler; the second was confined to the library's optional ECDH module. Since version 0.4.0 the project tests against compiler versions that are not yet released.

That is one library's account of itself. Wallets and devices may run other code, and this entry vouches for none.

## Why a signing device needs more

Timing can be measured over a network. Other leaks need the hardware in hand. In 1999 Kocher, Joshua Jaffe and Benjamin Jun showed that the power a chip draws, measured through a small resistor in its power line, can reveal its keys.

Constant-time code does not close that channel. libsecp256k1's header says so: even then "the CPU may not emit the same radio frequencies or draw the same amount of power for all values". Its answer is a further, optional defense, mixing fresh random numbers into the calculation, which the README calls "blinding which attempts to frustrate differential power analysis". [BIP 340](/glossary/bip-340) recommends fresh randomness in each Schnorr signature for a similar reason.

## Questions people ask

### What does constant time mean in cryptography?

It means the code takes the same steps whatever the value of the secret it is working on. No branch, memory lookup or variable-speed instruction depends on the secret, so timing the code tells an observer nothing about it.

### What is a timing attack?

It is a way of recovering a secret by measuring how long a computer takes to use it. Paul Kocher published the idea in 1996. In 2003 researchers extracted a web server's private key over a local network this way.

### Is Bitcoin's signing code constant time?

Bitcoin Core's is written and tested to be. Since version 0.10.0 (February 2015) it has signed with libsecp256k1, whose README lists "Constant time, constant memory access signing and public key generation." The library adds that a compiler "may output code which is not", and it fixed two such cases in 2023. Other wallets may use other code.

### Why does constant time matter for a hardware signing device?

A [hardware wallet](/glossary/hardware-wallet) holds private keys and signs with them, so a leak in its signing code would expose what it exists to protect. A device in someone else's hands can also be measured in other ways, such as the power it draws. Constant-time code deals with timing only.

[Key Space](/rabbit-hole/key-space) explains why guessing a private key is out of reach, which leaves leaks like these among the attacks that matter.

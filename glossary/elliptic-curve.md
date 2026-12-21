---
title: "Elliptic Curve"
searchTitle: "What Is an Elliptic Curve? Bitcoin's secp256k1, Explained"
searchDescription: "An elliptic curve is the math behind Bitcoin's keys. What the curve secp256k1 is, how a private key becomes a public key on it, and what could break it."
slug: elliptic-curve
draft: false
updated: "2026-12-21"
shortDefinition: "The kind of curve Bitcoin's keys are made on. On secp256k1 a private key becomes a public key in one quick step that no published method can reverse."
keyTakeaways:
  - "Bitcoin uses one curve, secp256k1: the points that satisfy y^2 = x^3 + 7, counted in whole numbers below a 256-bit prime"
  - "A public key is the curve's base point G added to itself as many times as the private key says"
  - "Working back from a public key to its private key takes about 2^128 steps by the best general method the standard lists"
  - "ECDSA and Schnorr signatures both use this curve, so anything that breaks the curve breaks both"
sources:
  - { label: "BIP 341 - Taproot: 32-byte output key and 64-byte key-path signature", url: "https://github.com/bitcoin/bips/blob/master/bip-0341.mediawiki" }
  - { label: "SECG - SEC 2: Recommended Elliptic Curve Domain Parameters, version 2.0 (January 27, 2010): the secp256k1 parameters p, a = 0, b = 7, G and n (section 2.4.1); what each part of the name stands for; Koblitz parameters 'admit especially efficient implementation', while verifiably random ones are chosen from a seed; Table 1 rates secp256k1 at 128 bits, comparable to a 3072-bit RSA modulus", url: "https://www.secg.org/sec2-v2.pdf" }
  - { label: "SECG - SEC 1: Elliptic Curve Cryptography, version 2.0 (May 21, 2009): the rule for adding points; scalar multiplication is adding a point to itself k times, done efficiently by double-and-add; a key pair is a secret integer d in the interval [1, n - 1] and the public point Q = dG; every ECC scheme relies on the elliptic curve discrete logarithm problem, whose best general attacks are the Pollard methods (Appendix B.1)", url: "https://www.secg.org/sec1-v2.pdf" }
  - { label: "BIP 340 - Schnorr Signatures for secp256k1: the curve y^2 = x^3 + 7 over the integers modulo p; the 33-byte compressed public key and the 32-byte x-only key; reusing the curve avoids 'introducing new assumptions about the security of elliptic curves and hash functions'; a repeated nonce can leak the secret key", url: "https://github.com/bitcoin/bips/blob/master/bip-0340.mediawiki" }
  - { label: "Satoshi Nakamoto - Bitcoin v0.1.5 key.h (2009): keys are created with EC_KEY_new_by_curve_name(NID_secp256k1) and signatures made with ECDSA_sign", url: "https://github.com/bitcoin/bitcoin/blob/v0.1.5/key.h" }
  - { label: "Satoshi Nakamoto - Bitcoin whitepaper (2008), section 2: an electronic coin is 'a chain of digital signatures'; the paper names no signature scheme and no curve", url: "https://www.learnbitcoin.com/bitcoin.pdf" }
  - { label: "bitcoin-core/secp256k1 - README: a C library for digital signatures and other cryptographic primitives on the secp256k1 elliptic curve; arithmetic modulo the curve's field size, 2^256 - 0x1000003D1", url: "https://github.com/bitcoin-core/secp256k1/blob/master/README.md" }
  - { label: "Bitcoin Core 0.12.0 release notes: ECDSA signatures inside Bitcoin transactions now use validation using libsecp256k1 instead of OpenSSL", url: "https://bitcoincore.org/en/releases/0.12.0/" }
  - { label: "Roetteler, Naehrig, Svore and Lauter - Quantum resource estimates for computing elliptic curve discrete logarithms (2017): estimates for Shor's algorithm to compute discrete logarithms on elliptic curves over prime fields", url: "https://arxiv.org/abs/1706.06752" }
  - { label: "BIP 360 (Draft, Pay-to-Merkle-Root): Taproot outputs are fundamentally vulnerable to long exposure quantum attacks; funds in hashed output types become vulnerable when their script reveals a public key", url: "https://github.com/bitcoin/bips/blob/master/bip-0360.mediawiki" }
  - { label: "Key Space rabbit hole - the scale of 2^256 keys, and of the 2^128 steps the best known attack on a public key would need", url: "https://www.learnbitcoin.com/rabbit-hole/key-space" }
  - { label: "Quantum and Bitcoin rabbit hole - what a large quantum computer could break, and that no such computer has been demonstrated", url: "https://www.learnbitcoin.com/rabbit-hole/quantum-and-bitcoin" }
relatedTerms:
  - bip-66
  - ecdsa-elliptic-curve-digital-signature-algorithm
  - musig
  - musig2
  - post-quantum-bitcoin
  - schnorr-signature
  - shors-algorithm
  - signature-aggregation
  - signature-clipping
  - private-key
  - public-key
  - public-key-exposure
  - nonce-reuse
  - bip-340
  - x-only-public-key
sameAs:
  - "https://en.wikipedia.org/wiki/Elliptic-curve_cryptography"
  - "https://www.wikidata.org/wiki/Q1048911"
liveWidget: ~
---

An elliptic curve is the set of points whose coordinates satisfy an equation of the form y^2 = x^3 + ax + b. Bitcoin makes its keys on one particular curve, named **secp256k1**: a [private key](/glossary/private-key) is a number, and the matching [public key](/glossary/public-key) is a point on the curve worked out from that number. Going from private key to public key is quick, and no published method goes back the other way in any practical amount of time, so a public key can be shown to the world without giving up the power to spend.

## The curve Bitcoin uses

The equation of secp256k1 is y^2 = x^3 + 7. Its name and numbers come from SEC 2, a standard that lists recommended curves: "sec" stands for Standards for Efficient Cryptography, and the "k" marks it as one of a family called Koblitz curves.

A drawing of an elliptic curve usually shows a smooth, looping line. Bitcoin's curve has no such line. Its x and y are whole numbers from 0 to p - 1, where p is the prime 2^256 - 2^32 - 977, and the equation only has to hold after dividing both sides by p and keeping the remainder. What is left is a vast set of separate points.

Two more constants finish the definition: G, a fixed starting point that every user of the curve shares, and n, the number of points that adding G to itself can reach, which is just under 2^256.

## From private key to public key

Points on the curve can be added: a rule takes two points and gives a third, also on the curve. Adding a point to itself again and again is called multiplication. A private key is a whole number d from 1 to n - 1, and its public key is the point Q you get by adding G to itself d times, written Q = dG. Software does not make d separate additions: SEC 1, the companion standard, describes a shortcut called double-and-add.

The result is a pair of numbers, x and y. Bitcoin usually stores a public key in 33 bytes: the x value, plus one byte that says which of the two possible y values goes with it. [Taproot](/glossary/taproot) keys leave that byte out and take 32 bytes.

## Why going backward is hard

Finding d from G and Q is called the elliptic curve discrete logarithm problem, and SEC 1 says the security of every scheme built on elliptic curves relies on it. The best general attack the standard lists, Pollard's rho, needs a number of steps close to the square root of n, about 2^128 for secp256k1. SEC 2 accordingly rates the curve at 128 bits of strength and puts an RSA key of comparable strength at 3,072 bits. [Key Space](/rabbit-hole/key-space) shows how far out of reach 2^128 steps is.

## How Bitcoin uses it, and why this curve

Every Bitcoin signature is made on this curve. Satoshi's 2009 code created its keys on secp256k1 through the OpenSSL library and signed with [ECDSA](/glossary/ecdsa-elliptic-curve-digital-signature-algorithm). The whitepaper speaks only of digital signatures and names no curve.

Other elliptic curves exist, Ed25519 and NIST P-256 among them. SEC 2 itself lists a second 256-bit curve, secp256r1, whose constants were generated from a seed. Those of secp256k1 were picked for speed: SEC 2 says the parameters of a Koblitz curve "admit especially efficient implementation".

When Taproot added [Schnorr signatures](/glossary/schnorr-signature), the curve stayed. BIP 340 explains that reusing it let wallets keep their existing ways of choosing keys and avoided "introducing new assumptions about the security of elliptic curves and hash functions." Bitcoin Core now does the arithmetic with libsecp256k1, a library written for this one curve.

## What to watch out for

The curve protects a key only if the key cannot be guessed, and a key made from a phrase someone thought up (a [brain wallet](/glossary/brain-wallet)) can be. Each signature also needs a fresh secret number: a signer that repeats one can leak the private key ([nonce reuse](/glossary/nonce-reuse)).

The longer-term question is quantum computing. A large enough quantum computer running [Shor's algorithm](/glossary/shors-algorithm) could in principle work out a private key from its public key, and ECDSA and Schnorr would fall together, since they share the curve. No such computer has been demonstrated. Address types that keep the public key hashed until the coins are spent, such as [P2WPKH](/glossary/p2wpkh-pay-witness-public-key-hash), hide the key until then. Taproot addresses do not, since each one holds the tweaked public key itself, with no hash in front. See [public key exposure](/glossary/public-key-exposure) and [Post-Quantum Bitcoin](/glossary/post-quantum-bitcoin).

## Questions people ask

### Which elliptic curve does Bitcoin use?

secp256k1, defined in the SEC 2 standard. Its equation is y^2 = x^3 + 7, worked in whole numbers below the prime 2^256 - 2^32 - 977. Bitcoin's code has used it since 2009, first for ECDSA signatures and, since Taproot, for Schnorr signatures too.

### How does a private key become a public key?

The wallet takes the curve's base point G and adds it to itself as many times as the private key says. The point it lands on is the public key, and an [address](/glossary/address) is then made from that, in most cases by hashing it.

### Why does Bitcoin use secp256k1?

The whitepaper does not say; the curve simply appears in Satoshi's 2009 code. SEC 2 says curves of its family allow especially efficient implementation. BIP 340 kept it for Schnorr signatures so that existing keys kept working and no new security assumption came in.

### Can a quantum computer break Bitcoin's elliptic curve?

In principle, yes: Shor's algorithm on a large enough quantum computer could compute a private key from a public key. No such computer has been demonstrated. The [Quantum and Bitcoin](/rabbit-hole/quantum-and-bitcoin) rabbit hole covers what is exposed and how Bitcoin could upgrade.

For the scale of these numbers, read the [Key Space](/rabbit-hole/key-space) rabbit hole.

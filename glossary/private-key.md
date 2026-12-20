---
title: "Private Key"
searchTitle: "What Is a Bitcoin Private Key? The Number That Spends Coins"
searchDescription: "A Bitcoin private key is a 256-bit number that lets its holder spend coins. What it is, how wallets make and keep one, and why nobody can guess it."
slug: private-key
draft: false
updated: "2026-12-20"
shortDefinition: "A secret 256-bit number that signs Bitcoin transactions. Whoever knows it can spend the coins held at its addresses."
keyTakeaways:
  - "The core secret used to sign transactions"
  - "Losing or exposing it forfeits control of the BTC"
  - "Usually generated/managed by wallets behind the scenes"
  - "There are about 1.16 x 10^77 possible keys, so guessing one is not a real threat; weak randomness and stolen backups are"
sources:
  - { label: "Key Space rabbit hole", url: "https://www.learnbitcoin.com/rabbit-hole/key-space" }
  - { label: "Bitcoin whitepaper - 'We define an electronic coin as a chain of digital signatures.' (section 2)", url: "https://www.learnbitcoin.com/bitcoin.pdf" }
  - { label: "SEC 2 v2.0 - secp256k1 parameters (section 2.4.1): the order n of the base point, which bounds the valid private keys", url: "https://www.secg.org/sec2-v2.pdf" }
  - { label: "BIP 32 - Hierarchical Deterministic Wallets (public key from private key; the reverse is assumed to take 2^128 group operations)", url: "https://github.com/bitcoin/bips/blob/master/bip-0032.mediawiki" }
  - { label: "BIP 340 - Schnorr Signatures for secp256k1", url: "https://github.com/bitcoin/bips/blob/master/bip-0340.mediawiki" }
  - { label: "BIP 341 - Taproot: a SegWit version 1 output type with spending rules based on Taproot, Schnorr signatures and Merkle branches", url: "https://github.com/bitcoin/bips/blob/master/bip-0341.mediawiki" }
  - { label: "Bitcoin.org - Android Security Vulnerability (August 11, 2013): a flaw in Android's random number generator left Android wallets open to theft", url: "https://bitcoin.org/en/alert/2013-08-11-android" }
  - { label: "Milk Sad - Libbitcoin Explorer 3.x made keys with the weak Mersenne Twister generator (CVE-2023-39910), and funds were stolen on July 12, 2023", url: "https://milksad.info" }
  - { label: "Bitcoin Core 30.0 release notes - legacy wallets and the importprivkey and dumpprivkey RPCs removed", url: "https://bitcoincore.org/en/releases/30.0/" }
  - { label: "Quindecillions rabbit hole - the address space, and why nobody stumbles on a funded key", url: "https://www.learnbitcoin.com/rabbit-hole/quindecillions" }
relatedTerms:
  - bip-32
  - bip-39
  - brain-wallet
  - ecdsa-elliptic-curve-digital-signature-algorithm
  - elliptic-curve
  - hierarchical-deterministic-wallet
  - locked-memory
  - public-key
  - schnorr-signature
  - seed-phrase
  - wallet-import-format-wif
  - xpub-extended-public-key
sameAs:
  - "https://en.wikipedia.org/wiki/Public-key_cryptography"
  - "https://www.wikidata.org/wiki/Q201339"
  - "https://en.bitcoin.it/wiki/Private_key"
liveWidget: ~
---

A Bitcoin private key is a secret number, 256 bits long, that lets whoever holds it sign transactions spending the coins sent to its address. Your wallet keeps it and uses it; the network never sees it. There is no account behind it and nobody to reset it, so whoever knows the number can spend, and whoever has lost it cannot.

## Key, public key, address

From the private key, a wallet computes a [public key](/glossary/public-key) by multiplying a fixed starting point on the [elliptic curve](/glossary/elliptic-curve) secp256k1 by the key. The address you hand out is made from the public key. Each step is easy forward and, as far as anyone knows, impossible backward. BIP 32 states the assumption plainly: getting a private key from its public key takes about 2^128 operations, which the Key Space rabbit hole shows is far out of reach.

Because of that, you can publish an address, and the public key appears on the chain when you spend, without giving away the number that controls the coins.

## What it does

Spending a bitcoin means signing. The whitepaper puts it in one line: "We define an electronic coin as a chain of digital signatures." To spend, your wallet signs a transaction with the private key, and every node checks the signature against the public key before accepting it. Bitcoin has used [ECDSA](/glossary/ecdsa-elliptic-curve-digital-signature-algorithm) signatures from the start and added [Schnorr signatures](/glossary/schnorr-signature) (BIP 340) with Taproot. Both work with the same kind of key on the same curve.

## How many keys there are

A valid key is any whole number from 1 up to one less than the curve's order, a number published in SEC 2, the document that defines secp256k1. That gives 115,792,089,237,316,195,423,570,985,008,687,907,852,837,564,279,074,904,382,605,163,141,518,161,494,336 possible keys, about 1.16 x 10^77, a shade under 2^256. The [Key Space](/rabbit-hole/key-space) rabbit hole walks through how big that is.

Nobody has lost coins to someone guessing a key that was made at random. The losses come from elsewhere.

## How keys are lost in practice

- **Bad randomness.** A key is only as unpredictable as the generator that made it. On August 11, 2013, an alert on bitcoin.org warned that a flaw in Android's random number generator left wallets made on Android phones open to theft. Libbitcoin Explorer 3.x made keys with a weak generator, and attackers stole funds on July 12, 2023.
- **Keys from a phrase a person chose.** A [brain wallet](/glossary/brain-wallet) turns a sentence into a key, and programs guess sentences.
- **Copies in the wrong place.** A photo of a backup, a file on a synced drive, a key pasted into a website or sent to "support". Whoever can read a copy can spend the coins.
- **Leaky software.** Careful wallets keep decrypted keys in [locked memory](/glossary/locked-memory) so they are not written to swap files on disk.

## Keys in a modern wallet

Most wallets never show you a raw private key. They make all of their keys from a [seed phrase](/glossary/seed-phrase) through [BIP 32](/glossary/bip-32), so one backup of 12 or 24 words covers thousands of keys. The security is the same; the backup is easier to write down.

"Not your keys, not your coins" is the short form of all this. If an exchange holds your bitcoin, the exchange holds the keys, and its honesty and solvency are your security. [Keys: What You Actually Hold](/journey/be-your-own-bank) covers what holding your own means.

## Questions people ask

### What does a Bitcoin private key look like?

Written as hexadecimal it is 64 characters, the 32 bytes of the number. Older wallets and paper wallets usually show it in [Wallet Import Format](/glossary/wallet-import-format-wif), a shorter string with a checksum. Most people never see one, because their wallet keeps the keys and shows a seed phrase instead.

### Is a wallet key the same as a private key?

A wallet does not hold coins; the blockchain records them. What the wallet holds is private keys, usually many of them, all made from one seed. So "wallet key" in practice means the private keys inside it, or the seed phrase that makes them.

### How many possible Bitcoin private keys are there?

Just under 2^256: every number from 1 to one less than the secp256k1 curve order, about 1.16 x 10^77. Checking them one by one is out of reach for any computer, by a margin the Key Space rabbit hole spells out.

### How do I use a Bitcoin private key I found or kept?

Treat it as exposed, and move its coins to a new wallet with its own seed phrase. Wallet software can import or sweep a single key; Bitcoin Core 30.0 removed the old [importprivkey](https://chainquery.com/rpc/importprivkey) call, and its descriptor wallets take a key inside a descriptor with [importdescriptors](https://chainquery.com/rpc/importdescriptors). Never paste a private key into a website.

### Can someone work out my private key from my address?

Not with any known method on today's computers. Many address types hide even the public key until you spend, and going from public key to private key is the problem BIP 32 puts at 2^128 operations. A large quantum computer is the open long-term question, covered in [Quantum and Bitcoin](/rabbit-hole/quantum-and-bitcoin).

For why 2^256 is bigger than your intuition wants it to be, read the [Key Space](/rabbit-hole/key-space) rabbit hole, and [Quindecillions](/rabbit-hole/quindecillions) for why nobody stumbles on a key that already holds coins.

---
title: "BIP 173 (Bech32)"
searchTitle: "BIP 173: Bech32 Addresses for Native SegWit, Explained"
searchDescription: "BIP 173 defines bech32, the bc1 address format of native SegWit. What bc1 means, why the addresses are lowercase, and how bech32 differs from bech32m."
slug: bip-173-bech32
draft: false
updated: "2026-12-21"
shortDefinition: "The proposal that defined bech32, the lowercase address format starting with bc1 that native SegWit uses, with a checksum built to catch typing errors."
keyTakeaways:
  - "A bech32 address has three parts: bc for Bitcoin, the separator 1, and the data, which ends in a six-character checksum"
  - "The checksum is guaranteed to catch any mistake that touches up to 4 characters"
  - "One case only, which makes an address easier to type and read aloud and more compact in a QR code"
  - "bc1q addresses (SegWit version 0) use bech32; bc1p addresses (Taproot) use bech32m, which changes one constant in the checksum"
sources:
  - { label: "BIP-173 - Base32 address format for native v0-16 witness outputs, by Pieter Wuille and Greg Maxwell: the data part leaves out 1, b, i and o; any error affecting at most 4 characters is detected; uppercase in QR codes for the alphanumeric mode, 45% more compact than byte mode (2017)", url: "https://github.com/bitcoin/bips/blob/master/bip-0173.mediawiki" }
  - { label: "BIP-350 - Bech32m format for v1+ witness addresses: bech32 stays in use for witness version 0, bech32m for version 1 and later (2020)", url: "https://github.com/bitcoin/bips/blob/master/bip-0350.mediawiki" }
  - { label: "Bitcoin Optech - Transaction size calculator (1 input, 2 outputs: 226 vbytes for P2PKH, 140.5 for P2WPKH)", url: "https://bitcoinops.org/en/tools/calc-size/" }
  - { label: "BIP-141 - Segregated Witness: a version 0 witness program of 20 bytes is a pay-to-witness-public-key-hash (P2WPKH) program, and one of 32 bytes is a pay-to-witness-script-hash (P2WSH) program", url: "https://github.com/bitcoin/bips/blob/master/bip-0141.mediawiki" }
  - { label: "Bitcoin Core 0.16.0 release notes (February 26, 2018) - 'Full support for native segwit addresses (BIP173 / Bech32) has now been added'", url: "https://bitcoincore.org/en/releases/0.16.0/" }
  - { label: "Bitcoin Core 0.19.0.1 release notes - 'The GUI wallet now provides bech32 addresses by default'; bech32 addresses are put in QR codes in uppercase (#15371)", url: "https://bitcoincore.org/en/releases/0.19.0.1/" }
  - { label: "Bitcoin Core 0.20.0 release notes (June 3, 2020) - 'The wallet now by default uses bech32 addresses when using RPC'", url: "https://bitcoincore.org/en/releases/0.20.0/" }
  - { label: "Bitcoin Core 22.0 release notes (September 13, 2021) - addresses of witness version 1 or higher now require a Bech32m encoding instead of a Bech32 one", url: "https://bitcoincore.org/en/releases/22.0/" }
  - { label: "LearnBitcoin - How Taproot Actually Works (rabbit hole): Taproot addresses use bech32m, and the reason is a bug an outsider found two and a half years before activation", url: "https://www.learnbitcoin.com/rabbit-hole/how-taproot-works" }
relatedTerms:
  - address
  - b32-address
  - bech32m
  - bip-bitcoin-improvement-proposal
  - p2sh
  - segwit-segregated-witness-bip-141
  - native-segwit
  - p2wpkh-pay-witness-public-key-hash
  - p2wsh-pay-witness-script-hash
  - taproot
sameAs:
  - "https://github.com/bitcoin/bips/blob/master/bip-0173.mediawiki"
  - "https://en.bitcoin.it/wiki/BIP_0173"
  - "https://bitcoinops.org/en/topics/bech32/"
liveWidget: bech32Checksum
---

[BIP-173](https://github.com/bitcoin/bips/blob/master/bip-0173.mediawiki) is the 2017 proposal that defined **bech32**, the address format used for native [SegWit](/glossary/segwit-segregated-witness-bip-141) outputs. A bech32 address starts with `bc1`, uses only lowercase letters and digits, and ends in a checksum built to catch typing mistakes. Addresses that start with `bc1q` are bech32, while [Taproot](/glossary/taproot) addresses, which start with `bc1p`, use a corrected version called [bech32m](/glossary/bech32m).

## Reading a bech32 address

The BIP's own example is `bc1qw508d6qejxtdg4y5r3zarvary0c5xw7kv8f3t4`. It has three parts.

- **`bc`** is the human-readable part. It marks Bitcoin's main network, and testnet uses `tb`.
- **`1`** is the separator, a character that never appears in the data.
- **The data part** is everything after it. The first character is the witness version, where `q` stands for 0. Then comes the witness program, which in version 0 is the hash of a public key or of a script. The last six characters are the checksum and carry no information.

A version 0 address is always 42 or 62 characters long. The name comes from the authors: "Bech" contains the letters BCH, the error-detecting code the format uses, and sounds a bit like "base".

## What it fixed

Older addresses use Base58 with a checksum made from a double SHA-256 hash. BIP 173's authors, Pieter Wuille and Greg Maxwell, listed that format's limits: it needs a lot of space in QR codes, its mixed case is awkward to write down, type on a phone or read aloud, and its checksum has "no error-detection guarantees".

- **A checksum with a guarantee.** Bech32's checksum is a BCH code that detects any error affecting at most 4 characters, and has less than a 1 in a billion chance of missing a larger one.
- **One case, 32 characters.** The data part uses the digits and the lowercase letters minus `1`, `b`, `i` and `o`, a set BIP 173 chose from data on which characters people mistake for each other. Software must write addresses in lowercase and must refuse one that mixes cases.
- **QR code friendly.** Bech32 never mixes case, so a wallet can put the address in a QR code in uppercase, which lets the code use its alphanumeric mode. BIP 173 puts that mode at 45% more compact than byte mode, the one a mixed-case Base58 address needs.

Base32 does make a string about 15% longer than Base58 would, which the BIP judged not to matter when addresses are copied and pasted.

The BIP also tells wallets not to correct a mistyped address by themselves, because a wrong correction produces a valid address that is not the intended one, and coins sent to it can be lost for good. A wallet may only point to where the mistake probably is.

The lower fees that come with a `bc1q` address are a property of the native SegWit output it stands for. A payment with one input and two outputs takes 226 vbytes with legacy `1...` addresses and 140.5 with `bc1q` ones, about 38% less.

## Bech32 and bech32m

BIP 350 describes an unexpected weakness in the bech32 checksum: when the last character is a `p`, inserting or deleting any number of `q` characters just before it leaves the checksum valid. Version 0 addresses are not affected, because they are valid at only two lengths. For later versions BIP 350 defined bech32m, which replaces one constant in the checksum, 1, with `0x2bc830a3` and changes nothing else. Version 0 addresses (`bc1q`) stay on bech32, and version 1 and later (`bc1p`) use bech32m.

## Adoption

Bitcoin Core added full bech32 support in version 0.16.0 (February 2018). Its graphical wallet began giving out bech32 addresses by default in 0.19.0.1, and the wallet's RPC commands followed in 0.20.0 (June 2020). Version 22.0 (September 2021) added bech32m.

In 2026, most wallets default to bech32 or bech32m addresses for new receives. Legacy formats (`1...`, `3...`) still work but are gradually being phased out in everyday use.

## Questions people ask

### What is a bech32 address?

It is an address for a native SegWit output, written in the format BIP 173 defined. On Bitcoin's main network it starts with `bc1q`, is 42 or 62 characters long, and uses only lowercase letters and digits.

### What does bc1 mean?

`bc` marks Bitcoin's main network, and `1` separates that prefix from the data. The character after it gives the SegWit version: `q` for version 0 and `p` for version 1, which is Taproot.

### Why are bech32 addresses lowercase?

So that they are easier to write down, type and read aloud. Mixed case was one of the faults BIP 173 found in Base58 addresses. The same address in all capitals is also valid, and that is the form meant for QR codes, but a mix of the two is rejected.

### What is the difference between bech32 and bech32m?

One constant in the checksum. The alphabet and the `bc1` prefix are the same, yet no string is valid in both formats. Bech32 is for version 0 addresses (`bc1q`), and bech32m is for version 1 and later (`bc1p`).

### Can every wallet send to a bc1 address?

No. BIP 173 said that only new software would be able to use these addresses. Software that knows bech32 but not bech32m refuses a `bc1p` address, a break BIP 350 made on purpose so that old software could not send such a payment astray. If a sender's wallet refuses your address, an older type of address still works.

See [native SegWit](/glossary/native-segwit) and [P2WPKH](/glossary/p2wpkh-pay-witness-public-key-hash) for the outputs behind a `bc1q` address. [How Taproot Actually Works](/rabbit-hole/how-taproot-works) tells how the checksum flaw was found and how bech32m rolled out.

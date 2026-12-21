---
title: "Wallet Import Format (WIF)"
searchTitle: "WIF Private Key: Wallet Import Format Explained"
searchDescription: "Wallet Import Format writes one Bitcoin private key as 51 or 52 characters. What a WIF key looks like, why it starts with 5, K or L, and how to handle one."
slug: wallet-import-format-wif
draft: false
updated: "2026-12-21"
shortDefinition: "A way of writing one Bitcoin private key as 51 or 52 characters, with a checksum, so it can be moved between wallets. Whoever reads it can spend the coins."
keyTakeaways:
  - "One private key written in Base58 with a network byte in front and a four-byte checksum behind"
  - "On the main network it starts with 5 (51 characters, the older form) or with K or L (52 characters)"
  - "It is the key itself: anyone who sees the string can spend the coins, and a wallet's seed words do not back it up"
  - "Seed phrases have replaced single keys for everyday use; WIF remains for old paper wallets and for importing one key"
sources:
  - { label: "Bitcoin Core source - EncodeSecret and DecodeSecret, how a WIF string is built and read (src/key_io.cpp, v31.1)", url: "https://github.com/bitcoin/bitcoin/blob/v31.1/src/key_io.cpp" }
  - { label: "Bitcoin 0.6.0 release notes (2012) - new wallets use 33-byte compressed public keys instead of 65-byte public keys; new commands for dumping and importing private keys (dumprivkey, importprivkey)", url: "https://github.com/bitcoin/bitcoin/blob/master/doc/release-notes/release-notes-0.6.0.md" }
  - { label: "BIP 38 - Passphrase-protected private key (encrypted keys are 58 characters always starting with 6P; the prefix 5 is the one 'most commonly observed in Wallet Import Format'; the test vectors give unencrypted WIF keys, two of which are this entry's examples)", url: "https://github.com/bitcoin/bips/blob/master/bip-0038.mediawiki" }
  - { label: "Bitcoin Core - Output descriptors: WIF keys may be given in place of public keys; combo(); inside wpkh and wsh only compressed public keys are permitted (doc/descriptors.md, v31.1)", url: "https://github.com/bitcoin/bitcoin/blob/v31.1/doc/descriptors.md" }
  - { label: "Bitcoin Core 30.0 release notes - importprivkey and other legacy-wallet RPCs removed (October 10, 2025)", url: "https://bitcoincore.org/en/releases/30.0/" }
  - { label: "Bitcoin Wiki - Wallet import format: 'a way of encoding a private ECDSA key so as to make it easier to copy'; the steps from private key to WIF (a 0x80 byte in front, 0x01 at the end for a compressed public key, a four-byte double SHA-256 checksum, Base58Check)", url: "https://en.bitcoin.it/wiki/Wallet_import_format" }
  - { label: "Bitcoin Wiki - Private key: WIF keys are 51 characters starting with 5, or 52 characters starting with K or L (9 and c on testnet); error checking that hex lacks; sweeping a key against importing it", url: "https://en.bitcoin.it/wiki/Private_key" }
  - { label: "Bitcoin Wiki - List of address prefixes: version byte 128 (hex 80) gives a WIF key starting with 5, or with K or L for a compressed public key; 239 (hex EF) gives 9 or c on testnet", url: "https://en.bitcoin.it/wiki/List_of_address_prefixes" }
  - { label: "Bitcoin Core source - src/kernel/chainparams.cpp, v31.1: the Base58 prefix for a secret key is 128 on the main network and 239 on the test networks", url: "https://github.com/bitcoin/bitcoin/blob/v31.1/src/kernel/chainparams.cpp" }
  - { label: "Bitcoin Core source - src/base58.cpp, v31.1: the Base58 alphabet is all alphanumeric characters except 0, capital I, capital O and small l; Base58Check adds a 4-byte hash check to the end and recalculates it when decoding", url: "https://github.com/bitcoin/bitcoin/blob/v31.1/src/base58.cpp" }
  - { label: "Bitcoin.org - Bitcoin version 0.6.0 released (March 30, 2012)", url: "https://bitcoin.org/en/release/v0.6.0" }
  - { label: "Bitcoin Wiki - Paper wallet: the best way to redeem a private key is the sweep feature; an imported key 'is not part of the deterministic wallet'; WIF keys have a checksum but one wrong character makes the key invalid", url: "https://en.bitcoin.it/wiki/Paper_wallet" }
  - { label: "ChainQuery - importprivkey: removed in Bitcoin Core 30.0; a descriptor wallet imports the key inside a descriptor with importdescriptors", url: "https://chainquery.com/rpc/importprivkey" }
relatedTerms:
  - gui-wallet
  - hd-wallet-hierarchical-deterministic-wallet
  - hierarchical-deterministic-wallet
  - wallet
  - watch-only-wallet
  - private-key
  - public-key
  - paper-wallet
  - seed-phrase
  - output-descriptor
  - p2pkh-pay-public-key-hash
sameAs:
  - "https://en.bitcoin.it/wiki/Wallet_import_format"
liveWidget: ~
---

Wallet Import Format, or WIF, is a way of writing a single Bitcoin [private key](/glossary/private-key) as a string of 51 or 52 letters and digits, so that it can be copied from one wallet into another. The string includes a check that catches typing mistakes. It is still the key itself, so anyone who reads it can spend the coins.

## What a WIF key looks like

On Bitcoin's main network a WIF key begins with one of three characters:

- **`5`**, and is 51 characters long. This is the older form, for an uncompressed public key, and it turns up mostly on old [paper wallets](/glossary/paper-wallet).
- **`K` or `L`**, and is 52 characters long. This is the form for a compressed public key, the kind wallets make today.

Here is one of each, from the test vectors published in BIP 38:

```
5KN7MzqK5wt2TP1fQCYyHBtDrXdJuXbUzm4A9rKAteGu3Qi5CVR
L44B5gGEpqEDRS9vVPz7QT35jcBG2r3CZwSwQ4fCewXAhAhqGVpP
```

Never send bitcoin to an address made from these, or from any key you have seen published. Everyone can read them, so anyone can take whatever arrives.

On the test networks the same format begins with `9` or `c`. A 58-character string beginning with `6P` is a different thing: a key encrypted under BIP 38, which needs its passphrase before a wallet can use it.

## How the string is put together

A private key is a number 32 bytes long. To write it in WIF, wallet software does four things:

1. It puts one byte in front that names the network: 128 (hexadecimal 80) on the main network, 239 on the test networks.
2. It adds a byte with the value 1 at the end if the key goes with a compressed public key.
3. It hashes the result twice with SHA-256 and appends the first four bytes of that hash as a checksum.
4. It writes all of it in Base58, the alphabet also used for [addresses that start with 1](/glossary/p2pkh-pay-public-key-hash). Base58 leaves out the digit 0, capital I, capital O and small l, which are easy to confuse.

When a wallet reads a WIF key, it works the checksum out again. If a character was mistyped, the two will almost certainly not match, and the wallet refuses the key. A key written in plain hexadecimal has no such check.

## Why 5, K or L

The first character follows from the bytes. A key with the extra "compressed" byte is one byte longer, and in Base58 that turns a 51-character string starting with 5 into a 52-character string starting with K or L.

The extra byte exists because a [public key](/glossary/public-key) can be written in two ways, in 65 bytes or in a "compressed" 33, and an address made from one differs from an address made from the other. The marker tells the importing wallet which to look for. Bitcoin 0.6.0, released on March 30, 2012, made the shorter form the default for new wallets, and Bitcoin Core accepts only compressed keys for SegWit addresses.

## What a WIF key leaves out

WIF holds one key. There is no derivation and no tree of further keys behind it. A wallet built on a [seed phrase](/glossary/seed-phrase) makes all of its keys from one backup, and an imported WIF key stays outside that backup.

It also doesn't record which address type the key was used with. The same compressed key can control a `1...` address, a wrapped-SegWit `3...` address and a native SegWit `bc1q...` address, so you may need to tell the importing wallet which to look for.

## Where you still meet one

- **Old paper wallets.** Each stored a single WIF key. The safe way to redeem one is to sweep it: a wallet you already control sends the whole balance to one of its own addresses in a new transaction.
- **Bitcoin Core.** Version 0.6.0 added commands for exporting and importing single keys. The old [`importprivkey`](https://chainquery.com/rpc/importprivkey) command was removed in version 30.0 (October 2025), and a WIF key now goes inside an [output descriptor](/glossary/output-descriptor) such as `wpkh(<WIF>)` or `combo(<WIF>)`, which is loaded with [`importdescriptors`](https://chainquery.com/rpc/importdescriptors).

## Questions people ask

### What is WIF?

WIF stands for Wallet Import Format. It is a standard way of writing one Bitcoin private key as text, with a marker for the network and a checksum against typing mistakes. The Bitcoin Wiki calls it "a way of encoding a private ECDSA key so as to make it easier to copy".

### What does a WIF private key look like?

It is a string of 51 characters starting with 5, or of 52 characters starting with K or L, mixing digits with capital and small letters. A string of 58 characters that starts with 6P is a BIP 38 encrypted key and needs a passphrase.

### Why do some keys start with 5 and others with K or L?

A key that starts with 5 goes with an uncompressed public key, the older form. A key that starts with K or L carries one extra byte saying the public key is compressed, and that byte changes the first character and makes the string one character longer. The marker matters because the two forms of public key lead to different addresses.

### Is it safe to import a WIF key?

Only into wallet software you trust, on a device you trust, and never into a website. Whoever sees the string can spend the coins, so a key that has been printed or handled by someone else should be treated as exposed. Sweeping is the safer choice, because it moves the coins to a key that only your wallet has held. If you do import, remember that your seed words do not cover the imported key.

For what a private key is and why nobody can guess one, read the [Key Space](/rabbit-hole/key-space) rabbit hole. [Seed Backup Strategies](/rabbit-hole/seed-backup-strategies) covers the backup that replaced single keys.

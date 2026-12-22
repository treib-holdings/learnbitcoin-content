---
title: "BIP 39 (Mnemonic Seed)"
searchTitle: "BIP 39 Explained: Mnemonic Seed Words and the Word List"
searchDescription: "BIP 39 turns a wallet's secret into 12 to 24 words from a list of 2,048. How the words, the checksum and the optional passphrase work."
slug: bip-39
draft: false
updated: "2026-12-22"
shortDefinition: "The 2013 standard that writes a wallet's random seed as 12 to 24 words from a fixed list of 2,048, with a checksum and an optional passphrase."
keyTakeaways:
  - "Encodes 128-256 bits of entropy as 12-24 words from a 2048-word list"
  - "Any word in the English list is identified by its first four letters"
  - "Optional passphrase produces a different wallet from the same words"
  - "The most common seed phrase standard, though not universal: Electrum uses its own format"
sources:
  - { label: "BIP-39 - Mnemonic code for generating deterministic keys (2013)", url: "https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki" }
  - { label: "BIP-39 - Wordlists: English, Japanese, Korean, Spanish, Chinese (Simplified and Traditional), French, Italian, Czech, Portuguese", url: "https://github.com/bitcoin/bips/blob/master/bip-0039/bip-0039-wordlists.md" }
  - { label: "BIP-39 - the English word list itself: 2,048 words, one per line, in alphabetical order", url: "https://github.com/bitcoin/bips/blob/master/bip-0039/english.txt" }
  - { label: "BIP-32 - Hierarchical Deterministic Wallets: the master key is the left half of HMAC-SHA512 keyed with 'Bitcoin seed', the chain code the right half", url: "https://github.com/bitcoin/bips/blob/master/bip-0032.mediawiki" }
  - { label: "BIP-84 - Derivation scheme for P2WPKH based accounts: the path m/84'/0'/0'/0/0 for the first receiving address of the first account", url: "https://github.com/bitcoin/bips/blob/master/bip-0084.mediawiki" }
  - { label: "Electrum - Documentation, Seed phrase: Electrum does not generate BIP39 seeds", url: "https://electrum.readthedocs.io/en/latest/seedphrase.html" }
  - { label: "Bitcoin Wiki - Seed phrase: BIP39 is the most common standard used for seed phrases", url: "https://en.bitcoin.it/wiki/Seed_phrase" }
  - { label: "BIP-380 - Output Script Descriptors General Operation, Motivation: not all wallets support or use the standard derivation paths (2021)", url: "https://github.com/bitcoin/bips/blob/master/bip-0380.mediawiki" }
relatedTerms:
  - bip-32
  - bip-44
  - bip-bitcoin-improvement-proposal
  - mnemonic-entropy-bits
  - mnemonic-password
  - private-key
  - seed-phrase
  - shamir-secret-sharing
sameAs:
  - "https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki"
  - "https://en.bitcoin.it/wiki/BIP_0039"
liveWidget: bip39Words
---

BIP 39 is the Bitcoin Improvement Proposal that defines the [seed phrase](/glossary/seed-phrase) most wallets show you: 12 to 24 words from a fixed list of 2,048, and the recipe that turns those words into the seed a wallet's keys are made from. Its header lists Marek Palatinus, Pavol Rusnak, Aaron Voisine and Sean Bowe as authors, and the draft was first posted on September 10, 2013. It is the most common seed phrase standard, though not the only one: Electrum deliberately makes its own kind of seed.

## From random bits to words

The wallet starts with 128, 160, 192, 224 or 256 random bits. BIP 39 takes the SHA-256 hash of those bits and appends its first few bits as a checksum, one checksum bit for every 32 bits of entropy. The result is cut into 11-bit pieces, and each piece, a number from 0 to 2,047, picks one word from the list.

| Entropy | Checksum | Words |
|---|---|---|
| 128 bits | 4 bits | 12 |
| 160 bits | 5 bits | 15 |
| 192 bits | 6 bits | 18 |
| 224 bits | 7 bits | 21 |
| 256 bits | 8 bits | 24 |

Most wallets offer 12 or 24. Both are far beyond guessing, provided the wallet made the randomness. BIP 39 is explicit that it carries computer-generated randomness and is not for sentences a person makes up, which are [brain wallets](/glossary/brain-wallet).

## The word list

The English list has 2,048 words, from "abandon" to "zoo", and it is public: [the list on GitHub](https://github.com/bitcoin/bips/blob/master/bip-0039/english.txt). Anyone can read it. What protects a wallet is which words it drew, and in what order. [The BIP 39 word list](/bip39-word-list) on this site shows all 2,048, numbered, with a box to look a word up.

The authors set three rules for a good list. Typing the first four letters must be enough to identify a word, so a word can be written or stamped as four letters and still read back. Similar pairs such as "build" and "built" or "woman" and "women" are left out. And the list is sorted, so software can search it quickly. Words run from three letters to eight; a three-letter word such as "zoo" is simply complete.

BIP 39 publishes lists in ten languages: English, Japanese, Korean, Spanish, Chinese (Simplified), Chinese (Traditional), French, Italian, Czech and Portuguese. The BIP "strongly" discourages the non-English ones, because most wallets support only English. A phrase translated word by word into another list makes a different seed and opens a different, empty wallet.

## From words to seed

To use the phrase, software feeds the words, as text, into PBKDF2 with HMAC-SHA512 and 2,048 iterations. The salt is the word "mnemonic" followed by the optional passphrase, and the output is a 512-bit seed. That seed is the input to [BIP 32](/glossary/bip-32).

Leave the [passphrase](/glossary/mnemonic-password) empty and you get one wallet. Add one and you get a different wallet from the same words. Every passphrase gives a valid wallet, which the BIP describes as plausible deniability, and which also means a mistyped passphrase opens an empty wallet without any error.

## Limits the authors list themselves

The BIP has a section of shortcomings. The checksum is short and cannot correct anything. With 4 checksum bits, a 12-word phrase that has a wrong word still on the list passes the check about one time in 16; with 8 bits, a 24-word phrase about one time in 256. The seed depends on the word list, as above. The phrase holds no version, so it does not say which address type the wallet used; output descriptors (BIP 380) now carry that alongside the seed. The same authors proposed SLIP 39, the format behind [Shamir backups](/glossary/shamir-secret-sharing), as its intended successor.

Never type a real seed phrase into a web page, including pages that offer to convert or check a BIP 39 phrase. A real phrase belongs only in the wallet you are restoring.

## Questions people ask

### How many words are in the BIP 39 word list?

2,048 in each language, so each word stands for 11 bits. In the English list the first four letters of a word are enough to identify it. BIP 39 defines lists in ten languages, but nearly every wallet uses English.

### What is the BIP 39 passphrase?

An optional extra secret, any text you choose, that is mixed into the seed along with the words. Each passphrase opens its own wallet, so the same 12 or 24 words can guard several. Forget it and the coins behind it are gone, because the words alone open a different wallet.

### What does the BIP 39 checksum do?

It is the last few bits of the phrase, taken from a SHA-256 hash of the rest: 4 bits in a 12-word phrase, 8 in a 24-word one. A wallet uses it to reject most mistyped phrases instead of opening the wrong wallet. It cannot say which word is wrong, and a 12-word typo slips past it about one time in 16.

### What is the difference between BIP 32 and BIP 39?

BIP 39 turns random bits into words and the words into a 512-bit seed. BIP 32 takes a seed and builds the tree of keys and addresses from it. A wallet uses both, one after the other.

### How does a BIP 39 mnemonic become a private key?

The words and passphrase go through PBKDF2 to make the 512-bit seed. BIP 32 hashes that seed with HMAC-SHA512 under the key "Bitcoin seed": the left half is the master private key and the right half its chain code. A derivation path such as m/84'/0'/0'/0/0 (BIP 84) then leads to the [private key](/glossary/private-key) for the first receiving address.

For backing up the words once you have them, see the [Seed Backup Strategies](/rabbit-hole/seed-backup-strategies) rabbit hole.

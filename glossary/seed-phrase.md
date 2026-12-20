---
title: "Seed Phrase"
searchTitle: "What Is a Seed Phrase? The 12 or 24 Words Behind a Wallet"
searchDescription: "A seed phrase is 12 or 24 words that back up a whole Bitcoin wallet. How it works, why it is the one thing to protect, and how to store it."
slug: seed-phrase
draft: false
updated: "2026-12-20"
shortDefinition: "The 12 or 24 words that back up a Bitcoin wallet. Every key in the wallet is made from them, so whoever has the words can spend the coins."
keyTakeaways:
  - "Standard is BIP-39 - a 2,048-word list, 11 bits per word, with a built-in checksum"
  - "12 words = 128 bits of entropy. 24 words = 256 bits. Either is unguessable in practice, as long as the wallet picked the words"
  - "Every key and address in an HD wallet derives from this single phrase"
  - "Store offline. Verify the backup. Consider geographic redundancy"
  - "Never type a real seed phrase into a web page"
sources:
  - { label: "Seed Backup Strategies rabbit hole", url: "https://www.learnbitcoin.com/rabbit-hole/seed-backup-strategies" }
  - { label: "BIP 39 - Mnemonic code for generating deterministic keys (entropy, checksum, 2,048 PBKDF2 rounds to a 512-bit seed; not for user-created sentences)", url: "https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki" }
  - { label: "BIP 39 - the English word list (2,048 words)", url: "https://github.com/bitcoin/bips/blob/master/bip-0039/english.txt" }
  - { label: "BIP 32 - Hierarchical Deterministic Wallets (a tree of keys from one seed; 2^128 operations from a public key to its private key)", url: "https://github.com/bitcoin/bips/blob/master/bip-0032.mediawiki" }
  - { label: "BIP 380 - Output Script Descriptors: not all wallets support or use the standard derivation paths", url: "https://github.com/bitcoin/bips/blob/master/bip-0380.mediawiki" }
  - { label: "BIP 39 test vectors (Trezor python-mnemonic, vectors.json): the all-zero entropy gives 'abandon' eleven times and 'about'", url: "https://github.com/trezor/python-mnemonic/blob/master/vectors.json" }
  - { label: "Milk Sad - Libbitcoin Explorer 3.x made wallet keys with the weak Mersenne Twister generator (CVE-2023-39910), and funds were stolen on July 12, 2023", url: "https://milksad.info" }
  - { label: "Multisig and Inheritance rabbit hole - the letter of instructions, and why the seed words stay out of a will", url: "https://www.learnbitcoin.com/rabbit-hole/multisig-and-inheritance" }
relatedTerms:
  - bip-32
  - bip-39
  - bip-44
  - bip-85
  - bitcoin-inheritance-planning
  - brain-wallet
  - chaincode
  - deterministic-wallet
  - hardware-seed-vault
  - hardware-wallet
  - hd-wallet-hierarchical-deterministic-wallet
  - hierarchical-deterministic-wallet
  - inheritance-seed-backup
  - mnemonic-entropy-bits
  - mnemonic-password
  - private-key
  - seed-entropy-mixer
  - seed-tool
  - security
  - xpub-extended-public-key
sameAs:
  - "https://en.bitcoin.it/wiki/Seed_phrase"
  - "https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki"
  - "https://en.bitcoin.it/wiki/BIP_0039"
liveWidget: bip39Words
---

A seed phrase is the list of 12 or 24 ordinary words a Bitcoin wallet shows you when you set it up. Every [private key](/glossary/private-key) and every address in the wallet is made from those words, so the words are the backup: type them into a compatible wallet and the same wallet comes back. Anyone else who has them can do the same, and spend your coins.

It goes by several names. Wallets say recovery phrase, seed words or mnemonic; the standard behind it, [BIP 39](/glossary/bip-39), calls it a mnemonic sentence.

## How a seed phrase works

It starts with a random number the wallet makes: 128 bits for 12 words, 256 bits for 24. BIP 39 adds a short checksum to the end, cuts the bits into pieces of 11, and looks each piece up in a fixed list of 2,048 words (2,048 is 2^11, so every word stands for one 11-bit number). The BIP 39 entry covers the word list and the checksum in detail. All 2,048 words are on one page: [the BIP 39 word list](/bip39-word-list).

To open the wallet, software runs the words through a deliberately slow function, PBKDF2 with 2,048 rounds of HMAC-SHA512, and gets a 512-bit seed. [BIP 32](/glossary/bip-32) turns that seed into a master key and then into a tree of child keys, one for each address. Nothing in the chain is random after the first step. The same words always give the same keys, on any wallet that follows both standards.

The same keys do not always mean the same addresses on screen. Wallets choose a derivation path and an address type, and BIP 380 notes that not every wallet uses the standard paths. If a restore shows an empty wallet, the words may be fine and the path different.

## What the words cover, and what they do not

For an ordinary single-key wallet with no passphrase, the words are the whole backup. The coins were never on the phone or the hardware wallet; the blockchain records them, and the words rebuild the keys that can move them. If the device is lost, the words go into a new one.

Two things sit outside the words. An optional [passphrase](/glossary/mnemonic-password), sometimes called the 25th word, is mixed into the seed, and BIP 39 points out that every passphrase opens a valid wallet. A forgotten passphrase loses the coins as surely as lost words. A [multisig](/glossary/multisig) wallet also needs its set-up record, the list of every cosigner's public key, as well as the seeds.

The strength of 128 bits holds only when the wallet picks the words. BIP 39 says the scheme is for carrying computer-made randomness and is "not a way to process user-created sentences". A phrase a person makes up is a [brain wallet](/glossary/brain-wallet), and programs guess those. The wallet's own randomness has to be good too: Libbitcoin Explorer 3.x drew its seeds from a weak generator, and attackers who worked that out stole funds on July 12, 2023.

## Keeping it safe

- **Paper or metal, by hand.** No photo, no cloud drive, no password manager, no email to yourself.
- **Never type a real seed phrase into a web page.** That includes pages that offer to check, convert or "sync" a phrase. The only place the words go is the wallet you are restoring.
- **Test the backup while the wallet is still empty.** Then put money in.
- **More than one copy, in more than one place,** once the amount matters. A fire that takes the device and the only paper takes the coins.

## Questions people ask

### What is the difference between a seed phrase and a private key?

A private key is one secret number that can spend the coins at the addresses made from it. A seed phrase is the starting point from which a wallet makes all of its private keys, in a fixed order. You back up the phrase once instead of backing up each key.

### Can I turn a Bitcoin private key into a seed phrase?

No. BIP 39 runs in one direction only, from words to seed, and cannot express a key or seed that did not come from words. If you hold an old single key, from a paper wallet for example, the usual fix is to send its coins to a new wallet that has a seed phrase.

### What does a 12-word seed phrase look like?

Here is one: "abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon about". It is the phrase for an all-zero number in the published BIP 39 test vectors. The last word differs because it carries the four checksum bits. That phrase is printed in public files, so anything sent to its addresses can be taken by anyone.

### Is a 12-word seed phrase enough, or should I use 24?

Twelve words carry 128 bits, which matches the strength of a Bitcoin key itself: BIP 32 assumes about 2^128 operations to work a private key out from its public key. Twenty-four words carry 256 bits and add margin against attacks on the seed alone. Either is far past guessing when the wallet chose the words.

### How do I pass a seed phrase on to my family?

Your family needs to know the coins exist, where the words are kept and which wallet they go into. The site's guidance is a private letter of instructions that says where the words are, never the words themselves, and to keep the words out of a will, which the public can usually read once it is filed with a court. [Multisig and Inheritance](/rabbit-hole/multisig-and-inheritance) walks through it.

The [Seed Backup Strategies](/rabbit-hole/seed-backup-strategies) rabbit hole goes further: paper against metal, passphrases, Shamir shares, multisig, and how to test a backup without exposing the words.

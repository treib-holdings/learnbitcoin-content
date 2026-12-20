---
title: "Paper Wallet"
searchTitle: "Bitcoin Paper Wallet: How to Make One, and Why Not To"
searchDescription: "A paper wallet is one Bitcoin private key printed on paper. How they were made, why making one is not advised today, and how to sweep an old one."
slug: paper-wallet
draft: false
updated: "2026-12-20"
shortDefinition: "One Bitcoin private key and its address printed on paper, a popular way to keep coins offline from 2011 to 2016. Now obsolete: seed phrases replaced it."
keyTakeaways:
  - "One private key and one address on a printed sheet, usually made by a generator web page"
  - "The weak points: a key made on a web page, the printer, one reused address, and change that never returns to the paper"
  - "Seed phrases replaced it: 12 or 24 words the wallet generates and you write down by hand"
  - "Holding an old one? Sweep the whole balance into a seed-phrase wallet in one transaction"
sources:
  - { label: "Bitcoin Wiki - Paper wallet: an obsolete and unsafe method popular between 2011 and 2016; change addresses are not handled; sweep the entire balance into a deterministic wallet; many printers have internal storage where the paper wallet is saved; a single address promotes address reuse; an imported key is not part of the deterministic wallet; one wrong character makes the whole key invalid", url: "https://en.bitcoin.it/wiki/Paper_wallet" }
  - { label: "MyCrypto - Disclosure: key generation vulnerability found on WalletGenerator.net, served code did not match GitHub from after August 17, 2018, until May 23, 2019 (May 24, 2019): duplicate key pairs were handed out, seeded from an image sent by the server; the mouse movements asked of the visitor were never used", url: "https://blog.mycrypto.com/disclosure--key-generation-vulnerability-found-on-walletgenerator-net---potentially-malicious-/" }
  - { label: "Bitcoin Wiki - BitcoinPaperWallet: sold in April 2018, later found returning 60 pre-generated keypairs hidden in a fake unit test", url: "https://en.bitcoin.it/wiki/BitcoinPaperWallet" }
  - { label: "Satoshi Nakamoto - Bitcoin whitepaper, section 9, Combining and Splitting Value: one output for the payment and one returning the change (2008)", url: "https://www.learnbitcoin.com/bitcoin.pdf" }
  - { label: "BIP-39 - Mnemonic code for generating deterministic keys (2013)", url: "https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki" }
  - { label: "Bitcoin Core 30.0 release notes - legacy wallets can no longer be created or loaded; importprivkey and the other legacy-only RPCs removed (October 10, 2025)", url: "https://bitcoincore.org/en/releases/30.0/" }
  - { label: "BIP 38 - Passphrase-protected private key (assigned 2012): encrypted keys intended for paper wallets and physical bitcoins, 58 characters always starting with 6P; the prefix 5 is the one most commonly seen on an unencrypted key in Wallet Import Format", url: "https://github.com/bitcoin/bips/blob/master/bip-0038.mediawiki" }
  - { label: "MythicCommon on Bitcoin Talk (March 14, 2021) - the BitcoinPaperWallet.com page carried an array of 60 pre-generated address and private key pairs in a variable named sha256_test, so going offline did not help", url: "https://bitcointalk.org/index.php?topic=5322560.msg56568297#msg56568297" }
  - { label: "Bitcoin Core - Output descriptors: a WIF private key may be given inside a descriptor in place of the public key (doc/descriptors.md, v31.1)", url: "https://github.com/bitcoin/bitcoin/blob/v31.1/doc/descriptors.md" }
  - { label: "Seed Backup Strategies rabbit hole - words on paper are a valid backup for small amounts, metal for more", url: "https://www.learnbitcoin.com/rabbit-hole/seed-backup-strategies" }
relatedTerms:
  - address
  - bitcoin-inheritance-planning
  - key-rotation
  - key-split
  - key-wiping
  - mixing-service
  - private-key
  - seed-phrase
  - brain-wallet
  - wallet-import-format-wif
  - change-output
  - address-reuse
  - hardware-wallet
sameAs:
  - "https://en.bitcoin.it/wiki/Paper_wallet"
liveWidget: ~
---

A paper wallet is one Bitcoin [private key](/glossary/private-key) and its matching [address](/glossary/address) printed on a sheet of paper, often as QR codes. It was a popular way to keep bitcoin offline from about 2011 to 2016. The Bitcoin Wiki calls it "an obsolete and unsafe method of storing bitcoin", and this site does not advise making one. Its sibling from the same years, the [brain wallet](/glossary/brain-wallet), kept the key in a memorized phrase instead of on paper and fared worse.

## How paper wallets were made

Most were made by a web page. The generator created a random private key in the browser, worked out its address, and laid the two out on a design to print: the address for receiving, the key for spending. The key was printed in [Wallet Import Format](/glossary/wallet-import-format-wif), a string of letters and digits that on older paper wallets usually starts with a 5. Careful users saved the page and ran it on an [air-gapped](/glossary/air-gapped) computer.

Some added a passphrase with BIP 38, a 2012 proposal meant for paper wallets and physical coins, which encrypts the key into 58 characters that always start with "6P". Without the passphrase that string spends nothing.

People liked them because paper can't be hacked over the internet and can't run malware.

## Why this site does not advise making one

**The key comes from a web page.** You have to trust that the page's randomness is real and that nobody kept a copy. Twice that trust was misplaced. WalletGenerator.net served key-generation code that did not match its published source from August 2018 until May 2019: it asked visitors to move the mouse, ignored the movements, and seeded the keys from a file the server sent. BitcoinPaperWallet.com was found handing out pre-generated keys after a 2018 change of ownership, from a list of 60 hidden in the page's code.

**Printers keep copies.** Many printers have internal storage that saves what they print. Shared office and school printers are usually logged centrally, and a job sent over WiFi can be picked up by a listener. A seed phrase is copied down by hand and never goes near a printer.

**One address, used over and over.** A paper wallet has a single address, so every deposit lands in the same place, and anyone who learns the address can see all of them. [Use It Once](/rabbit-hole/address-reuse) explains what [address reuse](/glossary/address-reuse) gives away.

**Change that never returns to the paper.** A transaction spends a coin in full: one output pays the recipient and another returns the [change](/glossary/change-output) to the wallet that signed. People loaded a paper key into an app, spent part of the balance, and assumed the rest was still on the paper. It was at a change address inside the app, one they had never backed up.

Paper also burns, gets wet and fades, and a single wrong character makes the whole printed key invalid.

## What to use instead

Use a wallet that gives you a [seed phrase](/glossary/seed-phrase): 12 or 24 words that the wallet generates itself, and that you write down by hand and keep offline. The words back up every key the wallet makes, so it can use a new address for each payment and look after the change. For larger amounts, a [hardware wallet](/glossary/hardware-wallet) keeps the keys off your computer, and the words go on metal instead of paper.

## If you still hold an old paper wallet

An old paper wallet can still be redeemed. Don't type the key into a website. Set up a seed-phrase wallet first, back it up, then use its sweep function, which sends the paper wallet's entire balance to an address in the new wallet. Move it all in one transaction, then treat the paper as empty and never pay to that address again.

A few cautions:

- **Importing is not sweeping.** An imported key is not covered by the new wallet's seed words, so don't destroy the paper because you have written the words down.
- **A key from either generator named above**, made in those periods, should be moved at once.
- **Software keeps dropping the old format.** The Bitcoin Wiki records at least one case where a key-format change left funds stuck, and Bitcoin Core 30 (October 2025) removed the old [`importprivkey`](https://chainquery.com/rpc/importprivkey) command along with legacy wallets. In Bitcoin Core a single key now goes inside a descriptor, loaded with [`importdescriptors`](https://chainquery.com/rpc/importdescriptors).

## Questions people ask

### How do you make a Bitcoin paper wallet?

The old way was to open a generator page, let it create a key and an address, and print the result. This site doesn't advise it today. The key comes from a web page you have to trust, it passes through a printer, and it leaves you with one address and no handling of change. A wallet that writes out a seed phrase avoids all three.

### Are paper wallets safe?

Less safe than they look. The paper can't be hacked, but the key may have been exposed when it was made or printed, and spending from one is easy to get wrong. The Bitcoin Wiki calls the method obsolete and unsafe.

### How do I sweep a paper wallet?

Use the sweep function of a wallet you already control and have backed up. You scan or type the private key, and the wallet sends the whole balance to one of its own addresses. If the key starts with 6P, you will also need its BIP 38 passphrase.

### What replaced paper wallets?

Seed phrases, set out in 2013 in BIP 39. Instead of one printed key, you write down 12 or 24 words that the wallet generated, and the wallet makes all of its keys and addresses from them.

The [Seed Backup Strategies](/rabbit-hole/seed-backup-strategies) rabbit hole covers how to store those words, on paper or on metal.

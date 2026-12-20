---
title: "Self-Custody"
searchTitle: "What Is Self-Custody? Holding Your Own Bitcoin Keys"
searchDescription: "Self-custody means you hold the keys to your bitcoin, with no exchange or bank in between. What that takes, what can go wrong, and how people do it."
slug: self-custody
linkText:
  - "self-custody"
  - "self-custodial"
  - "self-custodied"
draft: false
published: "2026-06-18"
updated: "2026-12-20"
shortDefinition: "Holding the private keys to your own bitcoin, so that no exchange, bank or custodian stands between you and your coins."
keyTakeaways:
  - "In self-custody you control the private keys directly - there is no third party who can freeze, lend, or lose your coins"
  - "It removes counterparty risk but adds personal-responsibility risk: lose your keys and the coins are gone with no recourse"
  - "The backup is the heart of it: whoever holds the seed words holds the coins"
  - "Scale the setup to the stake - a hardware wallet for most holders, multisig once the amount would change your life"
sources:
  - { label: "Satoshi Nakamoto - Bitcoin whitepaper, section 2, Transactions (2008): an electronic coin is defined as a chain of digital signatures, and each owner transfers it by signing it over to the next", url: "https://www.learnbitcoin.com/bitcoin.pdf" }
  - { label: "bitcoin.org - Securing your wallet: when a third party controls your keys you rely entirely on their security and honesty, and exchanges and online wallets have been hacked, failed, or frozen access to funds; small amounts for everyday use, an offline wallet for savings; keep a backup in more than one place; forget your password and your funds are permanently lost; multi-signature protects against theft; without a plan for your family, funds can be lost forever", url: "https://bitcoin.org/en/secure-your-wallet" }
  - { label: "NPR - Mt. Gox files for bankruptcy, nearly $500M of bitcoins lost (February 28, 2014): 850,000 bitcoins missing, about 100,000 of them the exchange's own", url: "https://www.npr.org/sections/thetwo-way/2014/02/28/283863219/mtgox-files-for-bankruptcy-nearly-500m-of-bitcoins-lost" }
  - { label: "Kroll, FTX case information: FTX Trading Ltd. and 101 affiliated debtors filed for Chapter 11 on November 11 and 14, 2022", url: "https://restructuring.ra.kroll.com/FTX/" }
  - { label: "Mt. Gox Rehabilitation Trustee - notice of repayment in bitcoin and Bitcoin Cash (July 5, 2024): the first repayments went to some creditors that day, a decade after the 2014 bankruptcy, with the rest to follow", url: "https://www.mtgox.com/img/pdf/20240705_01_announcement_en.pdf" }
  - { label: "In re FTX Trading (D. Del. 22-11068), Doc 36154 - FTX Recovery Trust financial report, Q2 2026 (filed August 17, 2026): after the July 31, 2026 distribution all allowed interest-bearing claims had received, or been reserved, at least a 100 percent cumulative recovery on their dollar claims", url: "https://restructuring.ra.kroll.com/FTX/ExternalCall-DownloadPDF?id1=NDA5NDM1MQ%3D%3D&id2=0" }
  - { label: "SEC v. Bankman-Fried (S.D.N.Y. 22-cv-10501), complaint (December 13, 2022): FTX paused all customer withdrawals on November 8, 2022", url: "https://www.sec.gov/files/litigation/complaints/2022/comp-pr2022-219.pdf" }
  - { label: "US DOJ, SDNY - founder of Celsius sentenced to 12 years (May 8, 2025): Celsius halted customer withdrawals on June 12, 2022", url: "https://www.justice.gov/usao-sdny/pr/founder-celsius-sentenced-12-years-fraud-and-market-manipulation" }
relatedTerms:
  - not-your-keys-not-your-coins
  - counterparty-risk
  - seed-phrase
  - private-key
  - mt-gox
  - ftx
  - hardware-wallet
  - multisig
  - custodial-wallet
  - shamir-secret-sharing
  - bitcoin-inheritance-planning
liveWidget: ~
---

Self-custody means holding the [private keys](/glossary/private-key) to your own bitcoin, so that no exchange, custodian or bank sits between you and your coins. Bitcoin is a bearer asset: whoever controls the keys controls the money. Self-custody is taking that control yourself instead of handing it to someone else.

## What you actually hold

The Bitcoin whitepaper defines a coin as a chain of digital signatures. Each owner passes it on by signing it over to the next. Spending, in other words, is signing, and only a private key can sign. Your coins never sit inside a phone or a device; they are recorded on the blockchain, and a wallet keeps the keys that can move them.

Most wallets create those keys from a [seed phrase](/glossary/seed-phrase), usually 12 or 24 words shown once when the wallet is set up. Those words are the whole wallet. With them you can restore your coins on a new device if the old one breaks or goes missing. Anyone else who reads them can take the coins, and no one can reverse that.

A "self-custody wallet" or "non-custodial wallet" is any wallet that gives you those words or keys and keeps no copy anywhere else. If a company can move your coins without you, or hand them back after you have lost every backup, it holds the keys and you are using a [custodial wallet](/glossary/custodial-wallet).

## Why people choose it

It's the direct answer to [counterparty risk](/glossary/counterparty-risk). When you hold your own keys, there's no company that can go bankrupt out from under you, no balance that's secretly a loan, and nobody who can switch your withdrawals off.

That last risk is not hypothetical. Mt. Gox reported 850,000 bitcoins missing when it collapsed in February 2014, and its first repayments in bitcoin reached some creditors on July 5, 2024, more than ten years later. Celsius halted customer withdrawals on June 12, 2022, and FTX paused all of them on November 8, 2022. Every name in that list, from [Mt. Gox](/glossary/mt-gox) to [FTX](/glossary/ftx), was a failure of a custodian, not of Bitcoin. The coins were lost or locked because someone else was holding the keys. The custodial wallet entry goes through the full list with the court records.

## What it costs you

Self-custody isn't free, though. It moves the risk rather than removing it. If you lose your seed phrase and your device, the coins are gone for good, with none of the partial recovery a bankruptcy might eventually produce. There is no help desk. If someone tricks you into typing your words into a website or reading them out, the coins are gone too.

The main skill it takes, backing up a seed properly, is something you can learn in an afternoon. The bitcoin.org security guide gives the basics: keep copies in more than one place, so that one fire or flood cannot wipe you out, and be wary of any copy stored online, which the guide calls highly vulnerable to theft. A wallet set up with a passphrase adds a second secret, and forgetting it is as final as losing the words.

The last cost is the one people put off. Bitcoin.org warns that if nobody knows where your wallet or passwords are when you are gone, your family has no way to recover the funds. Plan for that while you can.

## Scaling the setup to the amount

The setup can grow with the stake. Small amounts for everyday spending can live in a phone wallet, much like cash in a pocket. Savings belong on keys that never touch an internet-connected computer, which for most people means a single [hardware wallet](/glossary/hardware-wallet) with a well-kept backup. That alone is a big improvement over an exchange balance. [Multisig](/glossary/multisig) is worth the effort once losing the money would seriously hurt: spending then needs, for example, two of three keys, so one stolen or lost key is not the end. For most people holding for the long term, trading counterparty risk for personal responsibility is a good deal.

## Questions people ask

### What does self custody mean?

It means you hold the private keys to your bitcoin yourself, usually as a seed phrase written on paper or metal, instead of leaving the coins on an exchange or app that holds them for you. Nobody can freeze or lend out what you hold this way. You are also the only one who can lose it.

### What is a self-custody wallet?

It's a wallet where the keys are created on your own device and only you have them, normally shown to you as a seed phrase at setup. It can be an app on your phone or computer, or a hardware wallet. If the company behind it could move your coins or restore them for you, it is custodial, whatever it is called.

### Is self-custody safer than keeping bitcoin on an exchange?

It removes the risk that the exchange fails, freezes withdrawals or is hacked, which has happened many times. It adds the risk of your own mistakes, mainly a lost or exposed seed phrase. With a backup kept in more than one safe place, this site thinks the trade is worth making for anyone holding for the long term.

### What happens to self-custodied bitcoin if I die?

Nothing, unless someone you trust knows the coins exist and can reach the backup. Without a plan the coins stay where they are, out of everyone's reach. [Multisig and Inheritance](/rabbit-hole/multisig-and-inheritance) covers how to set that up without handing anyone the keys early.

To start, [Keys: What You Actually Hold](/journey/be-your-own-bank) walks through a seed backup with practice words first, and [Seed Backup Strategies](/rabbit-hole/seed-backup-strategies) covers the options in depth. See [Mt. Gox to FTX: The Custody Graveyard](/rabbit-hole/mt-gox-ftx-graveyard) for the decade of receipts behind all of this.

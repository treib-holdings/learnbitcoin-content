---
title: "Shamir's Secret Sharing"
searchTitle: "Shamir's Secret Sharing, Explained for Bitcoin Backups"
searchDescription: "Shamir's Secret Sharing splits one secret into shares so that a chosen number of them rebuilds it. How it works and how it differs from multisig."
slug: shamir-secret-sharing
draft: false
updated: "2026-12-20"
shortDefinition: "A way to split a secret into N shares so that any M of them rebuild it and fewer reveal nothing. SLIP-39 uses it for wallet backups."
keyTakeaways:
  - "Any M of N shares rebuild the secret; fewer than M reveal nothing about it"
  - "Published by Adi Shamir in 1979; SLIP-39 applies it to wallet backups with 20- or 33-word shares"
  - "SLIP-39 replaces BIP 39 rather than wrapping it, so an existing 12- or 24-word phrase does not convert cleanly"
  - "Not multisig: one secret is split, and the shares are rebuilt into the whole secret on one device before it can sign"
sources:
  - { label: "Adi Shamir - How to Share a Secret, Communications of the ACM 22(11) (November 1979): a (k, n) threshold scheme from a random polynomial of degree k - 1; k - 1 pieces reveal no information; each piece is no larger than the secret; the eleven-scientists puzzle (462 locks, 252 keys each); a signing device that rebuilds a temporary copy of the key from three cards", url: "https://web.mit.edu/6.857/OldStuff/Fall03/ref/Shamir-HowToShareASecret.pdf" }
  - { label: "SatoshiLabs - SLIP-0039: Shamir's Secret-Sharing for Mnemonic Codes (created December 18, 2017, status Final): 1,024-word list; 20- or 33-word shares; up to 16 shares in a group; two-level groups; same first two words on every share of a set; optional passphrase; a BIP 39 phrase converts only as 59-word shares", url: "https://github.com/satoshilabs/slips/blob/master/slip-0039.md" }
  - { label: "BIP-39 - Mnemonic code for generating deterministic keys, Related Work: SLIP-0039 proposed by the BIP-39 authors as its intended successor (2013)", url: "https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki" }
  - { label: "Trezor - What is Shamir backup? (accessed 2026-12-20): Trezor is part of SatoshiLabs Group; lose shares below the threshold and the wallet cannot be recovered", url: "https://trezor.io/learn/advanced/standards-proposals/what-is-shamir-backup" }
relatedTerms:
  - bitcoin-inheritance-planning
  - key-split
  - multisig
  - seed-phrase
  - bip-39
  - bip-32
  - m-n
  - inheritance-seed-backup
liveWidget: ~
---

Shamir's Secret Sharing is a way to cut a secret, such as the seed behind a Bitcoin wallet, into pieces called shares, so that a chosen number of them can rebuild it and anything less is useless. In a 2-of-3 setup there are three shares: any two restore the secret, and one share on its own tells whoever finds it nothing. The cryptographer Adi Shamir published the method in 1979, in a two-page paper titled "How to Share a Secret".

## The idea, drawn with a line

Two points fix exactly one straight line, but through a single point you can draw as many lines as you like.

Say the secret is the number 7. Pick a random line that crosses the vertical axis at 7, for example one that climbs 3 for every step to the right. Read three points off it: at step 1 the line stands at 10, at step 2 at 13, at step 3 at 16. Those three points, (1, 10), (2, 13) and (3, 16), are the shares.

With two of them you can draw the line, follow it back to step 0 and read 7. With only (1, 10) you are stuck. A line through that point could cross the axis at 7, or at 2, or at any other number, and one point gives no reason to prefer any answer.

A higher threshold uses a curve with more bends. In Shamir's paper a threshold of k uses a polynomial of degree k - 1, so a 3-of-5 scheme needs three points to pin down its curve. The real scheme does this arithmetic modulo a prime rather than with ordinary numbers, and the paper shows that with fewer than k shares every possible secret stays exactly as likely as every other: knowing k - 1 pieces "reveals absolutely no information" about the secret.

The paper opens with a puzzle: eleven scientists want a cabinet that opens only when six or more of them are present. With physical locks the smallest answer takes 462 locks and 252 keys per scientist. With a polynomial, each carries one share.

## How SLIP-39 uses it for wallet backups

SLIP-39 is the standard for applying the scheme to a wallet backup. Its authors, including developers at SatoshiLabs, the company behind the Trezor hardware wallets, created it in December 2017. It splits a wallet's master secret, the one [BIP 32](/glossary/bip-32) builds every key from, into shares written in words from its own list of 1,024. A share is 20 words long for a 128-bit secret, or 33 words for a 256-bit one, and a group can have up to 16 shares. Every share of a set starts with the same two words, and the last three words are a checksum that catches copying mistakes.

The standard also allows two levels: in its own example, Alice can restore her wallet with her own two shares, or with three of five friends plus two of six relatives working together.

SLIP-39 is not a wrapper around [BIP 39](/glossary/bip-39). The BIP 39 document names it as the successor its own authors proposed, and the two are mostly not compatible. An existing 12- or 24-word phrase can be split only by splitting the 512-bit seed derived from it, which makes every share 59 words long, and the spec advises moving the coins to a new wallet backed up with SLIP-39 instead. Shares cannot be turned back into a BIP 39 phrase, and not every wallet reads them.

## How it differs from multisig

Both get described as "2-of-3". [Multisig](/glossary/multisig) uses several separate keys, each signing on its own, and the threshold is written into the coins' spending conditions on the blockchain.

Shamir's scheme splits one secret, and enough shares must be brought together to rebuild the whole of it on one device, which then signs like any single-key wallet. Shamir's own paper describes a check-signing device that takes three executives' cards, builds a temporary copy of the key and destroys it afterward. Whatever device does the rebuilding holds everything for that moment. That makes the scheme a good way to spread out the backup of one key and a weaker way to control spending, a trade-off covered in more depth under [Key Split](/glossary/key-split).

## What to watch out for

Losing shares is as final as losing a seed: lose two shares of a 3-of-4 set and the wallet cannot be recovered.

The threshold cuts both ways. Any group of holders that reaches it can rebuild the wallet and spend without asking you.

SLIP-39 allows an optional passphrase, and by design a wrong one still opens a valid wallet, just not the one holding your coins. If you use one, back it up as carefully as the shares.

## Questions people ask

### What is Shamir's Secret Sharing, explained simply?

It is a way to split a secret into shares so that a set number of them can rebuild it and fewer cannot. In a 3-of-5 setup, any three of the five shares restore the secret. Two shares reveal nothing, not even a partial clue.

### What is "secret splitting", and is it the same as cutting a seed phrase in half?

Secret splitting is the general name for dividing a secret among several holders, and Shamir's scheme is a way to do it with a threshold. Cutting a written seed phrase in half is something else. Losing either half loses the coins, and anyone who finds one half holds part of the real secret, which makes the rest easier to guess.

### Is a Shamir backup the same as multisig?

No. Multisig uses several independent keys that each sign, and the blockchain checks that enough did. A Shamir backup splits one secret, which is rebuilt on a single device before it signs.

[Seed Backup Strategies](/rabbit-hole/seed-backup-strategies) sets Shamir shares beside the other ways to back up a seed, with printable share cards, and [Multisig and Inheritance](/rabbit-hole/multisig-and-inheritance) covers planning for the people who would need them.

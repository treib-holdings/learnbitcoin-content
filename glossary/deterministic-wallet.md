---
title: "Deterministic Wallet"
searchTitle: "What Is an HD Wallet? Deterministic Wallets, Explained"
searchDescription: "A deterministic (HD) wallet makes every key and address from one seed. How one backup covers them all, what a derivation path is, and what to watch for."
slug: deterministic-wallet
draft: false
updated: "2026-12-21"
shortDefinition: "A wallet that makes all of its keys from one starting secret, the seed, so a single backup covers every address. Today's kind is the HD wallet of BIP 32."
keyTakeaways:
  - "Same seed in, same keys out, in the same order, on any wallet that follows the same standards"
  - "It replaced wallets of unrelated random keys, whose backups went stale as new keys were made"
  - "A hierarchical (HD) wallet arranges the keys as a tree, with branches for accounts, receiving and change"
  - "A derivation path such as m/84'/0'/0'/0/0 names one key in that tree"
  - "A restore that looks in the wrong branch, or stops at the gap limit, shows less than the wallet holds"
sources:
  - { label: "BIP 32 - Hierarchical Deterministic Wallets, by Pieter Wuille (assigned February 11, 2012): the reference client used random keys with a pool of 100 reserve keys; a single chain means sharing a wallet 'on an all-or-nothing basis'; the master key and chain code come from HMAC-SHA512 keyed with 'Bitcoin seed'; each extended key has 2^31 normal and 2^31 hardened children; child public keys can be derived without any private key; the wallet layout is 'advisory only'", url: "https://github.com/bitcoin/bips/blob/master/bip-0032.mediawiki" }
  - { label: "BIP 39 - Mnemonic code for generating deterministic keys (assigned September 10, 2013): a group of easy to remember words for the generation of deterministic wallets, converted into a binary seed for BIP 32 or similar methods", url: "https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki" }
  - { label: "BIP 44 - Multi-Account Hierarchy for Deterministic Wallets, by Marek Palatinus and Pavol Rusnak (assigned April 24, 2014): the five levels m / purpose' / coin_type' / account' / change / address_index; the apostrophe means hardened derivation; accounts keep coins from mixing; 0 for the external chain and 1 for the internal chain of change addresses; the address gap limit of 20", url: "https://github.com/bitcoin/bips/blob/master/bip-0044.mediawiki" }
  - { label: "BIP 84 - Derivation scheme for P2WPKH based accounts, by Pavol Rusnak (assigned December 28, 2017): purpose 84', with the same account structure as BIP 44; an incompatible wallet will not discover accounts at all; test vectors giving the first and second receiving addresses and the first change address for the phrase 'abandon' eleven times and 'about'", url: "https://github.com/bitcoin/bips/blob/master/bip-0084.mediawiki" }
  - { label: "Bitcoin Core 0.13.0 release notes (August 23, 2016): newly created wallets use hierarchical deterministic key generation according to BIP32, and a backup can 're-generate all possible private keys, even the ones which haven't already been generated during the time of the backup'", url: "https://bitcoincore.org/en/releases/0.13.0/" }
  - { label: "Bitcoin Core 32.1 - src/wallet/walletutil.cpp, GenerateWalletDescriptor: the legacy address type is a pkh() descriptor on path 44h, bech32 a wpkh() descriptor on 84h", url: "https://github.com/bitcoin/bitcoin/blob/v32.1/src/wallet/walletutil.cpp" }
  - { label: "Bitcoin Wiki - Deterministic wallet: early clients kept a buffer of random keys for receiving and change addresses, which invalidated backups once the keypool (typically 100 addresses) was exhausted; BIP 32 'is used by all good wallets as of 2019'", url: "https://en.bitcoin.it/wiki/Deterministic_wallet" }
  - { label: "Bitcoin Wiki - Paper wallet: a private key imported into a deterministic wallet 'is not part of the deterministic wallet', so the seed backup does not cover it", url: "https://en.bitcoin.it/wiki/Paper_wallet" }
  - { label: "Seed Backup Strategies rabbit hole - the seed phrase is the one thing to back up, and how to keep it", url: "https://www.learnbitcoin.com/rabbit-hole/seed-backup-strategies" }
relatedTerms:
  - address-derivation-path
  - bip-44
  - bip-85
  - bitcoin-inheritance-planning
  - bitcoin-vault
  - chaincode
  - coin-control
  - custodial-wallet
  - hardware-security-module-hsm
  - hardware-wallet
  - hd-wallet-hierarchical-deterministic-wallet
  - hierarchical-deterministic-wallet
  - key-generation-ceremony
  - seed-phrase
  - wallet-import-format-wif
  - xpub-extended-public-key
  - bip-32
  - bip-39
  - gap-limit
  - key-pool
  - change-output
  - private-key
liveWidget: ~
---

A deterministic wallet makes every one of its [private keys](/glossary/private-key) from a single starting secret, called a seed, by a fixed recipe. The same seed always gives the same keys in the same order, so one backup of the seed covers every address the wallet has used and every address it will make later. The kind in use today is the hierarchical deterministic wallet, or HD wallet, set out in [BIP 32](/glossary/bip-32).

## Before deterministic wallets

Bitcoin's original software made each key at random, unconnected to the last. A backup of the wallet file held only the keys that existed when the copy was made. The software softened that by keeping unused keys ready in advance. In BIP 32's words: "In order to avoid the necessity for a backup after every transaction, (by default) 100 keys are cached in a pool of reserve keys."

So a backup stayed good for the next 100 keys and then went stale. The pool was drawn on for [change](/glossary/change-output) as well as for addresses handed out, and coins sent to a key made after the last backup could not be recovered from it.

## One seed, every key

A deterministic wallet replaces the unrelated keys with one seed and a rule. Under BIP 32 the rule begins by hashing the seed into a master private key and a second 256-bit value, the [chaincode](/glossary/chaincode). From there any key can produce numbered children, a little over two billion ordinary ones and as many "hardened" ones, and each child can have children in turn.

Bitcoin Core has made its new wallets this way since version 0.13.0 (August 23, 2016), and its release notes say what changed: backups "can therefore be used to re-generate all possible private keys, even the ones which haven't already been generated during the time of the backup."

The seed usually comes from a [seed phrase](/glossary/seed-phrase) of 12 or 24 words, the part the owner writes down. [BIP 39](/glossary/bip-39) covers how the words become the seed.

## What "hierarchical" adds

The simplest deterministic wallet is a single chain of keys. BIP 32, which Pieter Wuille wrote in 2012, names the drawback: with one chain, "sharing a wallet happens on an all-or-nothing basis." Its answer is a tree of keys, so one branch can be handed over without the rest.

- **Accounts.** One seed can hold several accounts, and [BIP 44](/glossary/bip-44) says the wallet "never mixes the coins across different accounts".
- **Receiving and change.** Each account has an external chain for addresses you give out and an internal chain for change.
- **Watching without spending.** Software can derive a branch's public keys "without knowing any private key", given its [xpub](/glossary/xpub-extended-public-key). That entry covers what handing one over reveals.

## Derivation paths

A derivation path names one key in the tree by listing which child to take at each level, starting from the master key, `m`. BIP 44 fixed a layout of five levels:

```
m / purpose' / coin_type' / account' / change / address_index
```

An apostrophe marks a hardened level, one whose keys cannot be derived from an xpub. The purpose number says which kind of address the branch holds: 44' for legacy addresses, 84' for native SegWit (BIP 84). BIP 84's test vectors use a published practice phrase ("abandon" eleven times, then "about"):

| Path | Which key | Address |
|---|---|---|
| m/84'/0'/0'/0/0 | first receiving address | bc1qcr8te4kr609gcawutmrza0j4xv80jy8z306fyu |
| m/84'/0'/0'/0/1 | second receiving address | bc1qnjg0jd8228aq7egyzacy8cys3knf9xvrerkf9g |
| m/84'/0'/0'/1/0 | first change address | bc1q8c6fshw2dlwun7ekn9qwf37cu2rn755upcp6el |

Anyone can rebuild that table from the phrase, so never send anything to those addresses. [Address derivation path](/glossary/address-derivation-path) goes through each level.

## What to watch out for

Whoever has the seed can make every key. Other trouble shows up at restore time:

- **The wrong branch.** BIP 32 calls its own wallet layout "advisory only", and wallets use different paths for different address types. Restore a seed on another path and the wallet shows a zero balance, though nothing is lost.
- **The gap limit.** BIP 44 has a restoring wallet stop looking after 20 unused addresses in a row. Coins past a longer unused run stay out of sight until the [gap limit](/glossary/gap-limit) is raised.
- **Keys from outside the tree.** A private key imported from elsewhere, such as an old [paper wallet](/glossary/paper-wallet), was not made from the seed. In the Bitcoin Wiki's words it "is not part of the deterministic wallet", and the seed backup does not cover it.

## Questions people ask

### What is an HD wallet?

HD stands for hierarchical deterministic. An HD wallet makes all of its keys from one seed and arranges them as a tree, following BIP 32, so one backup of the seed restores every key and address. The Bitcoin Wiki says the standard "is used by all good wallets as of 2019".

### What does hierarchical deterministic mean?

"Deterministic" means the keys are computed from the seed by a fixed rule, so the same seed always gives the same keys. "Hierarchical" means the keys form a tree, which lets one seed hold separate accounts and separate chains for receiving and for change.

### How does one seed make many addresses?

The wallet hashes the seed into a master key, then derives child keys from it by number, level by level. Each key at the bottom gives a public key, and each public key an address. For a new address the wallet takes the next number.

### What is a derivation path?

The route from the master key to one particular key, written as the number to follow at each level, for example m/84'/0'/0'/0/0. In the standard layout the levels are purpose, coin type, account, receiving or change, and the address's index. The same seed and path always lead to the same key.

The [Seed Backup Strategies](/rabbit-hole/seed-backup-strategies) rabbit hole covers how to keep a seed, and the Journey chapter [Keys: What You Actually Hold](/journey/be-your-own-bank) starts from the beginning.

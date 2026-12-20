---
title: "Xpub (Extended Public Key)"
searchTitle: "What Is an Xpub? Extended Public Keys in Bitcoin Wallets"
searchDescription: "An xpub lets a wallet derive every receiving address without any private key. What it reveals, what it cannot do, and when sharing one is safe."
slug: xpub-extended-public-key
draft: false
updated: "2026-12-20"
shortDefinition: "One string that lets software list every address in a branch of a wallet, usually one account, and see its payments and balance, but not spend."
keyTakeaways:
  - "Enables derivation of multiple child addresses from a single root"
  - "Cannot spend: no private key can be worked out from an xpub alone"
  - "Shows every past and future address, payment and balance in its branch, so sharing one is a privacy decision"
  - "Used for watch-only wallets, accounting, and multi-sig coordination"
sources:
  - { label: "BIP-32 - Hierarchical Deterministic Wallets (what an extended public key can derive, and the warning about a leaked child key)", url: "https://github.com/bitcoin/bips/blob/master/bip-0032.mediawiki" }
  - { label: "SLIP-0132 - Registered HD version bytes for BIP-0032: xpub (P2PKH or P2SH, m/44'), ypub (P2WPKH in P2SH, m/49'), zpub (P2WPKH, m/84'), Ypub and Zpub (multisig)", url: "https://github.com/satoshilabs/slips/blob/master/slip-0132.md" }
  - { label: "BIP-84 - Derivation scheme for P2WPKH based accounts: the zpub version bytes, and the account path m/84'/0'/0'", url: "https://github.com/bitcoin/bips/blob/master/bip-0084.mediawiki" }
  - { label: "BIP-380 - Output Script Descriptors: different version bytes for extended keys are a layer violation; descriptors state the derivation path explicitly", url: "https://github.com/bitcoin/bips/blob/master/bip-0380.mediawiki" }
  - { label: "BIP-87 - Hierarchy for Deterministic Multisig Wallets (a multisig backup needs every cosigner's public key)", url: "https://github.com/bitcoin/bips/blob/master/bip-0087.mediawiki" }
  - { label: "Address Reuse rabbit hole - handing out an xpub instead of one address, and what it costs", url: "https://www.learnbitcoin.com/rabbit-hole/address-reuse" }
relatedTerms:
  - bip-32
  - bip-44
  - bip-85
  - chaincode
  - deterministic-wallet
  - hd-wallet-hierarchical-deterministic-wallet
  - hierarchical-deterministic-wallet
  - output-descriptor
  - private-key
  - public-key
  - public-key-exposure
  - seed-phrase
  - watch-only-wallet
sameAs:
  - "https://github.com/bitcoin/bips/blob/master/bip-0032.mediawiki"
  - "https://en.bitcoin.it/wiki/BIP_0032"
liveWidget: derivationPaths
---

An xpub, short for extended public key, is a string of 111 characters that starts with "xpub" and holds a [public key](/glossary/public-key) together with a [chaincode](/glossary/chaincode). With it, software can work out every address in one branch of a wallet, usually one account, and so see every payment in and out and the balance. It cannot sign anything, so it cannot spend.

## What is inside

[BIP 32](/glossary/bip-32) defines the format. An extended key is 78 bytes: four version bytes, the depth in the wallet's tree, a fingerprint of the parent key, the child's index number, the 32-byte chaincode, and the 33-byte public key. Encoded in Base58 with a checksum, that comes to exactly 111 characters. The private version starts with "xprv" and must never leave the wallet.

The chaincode is what makes it "extended". BIP 32 adds 256 extra bits to each key so that children depend on more than the key itself. With a parent public key and its chaincode, anyone can compute the parent's ordinary (non-hardened) child public keys, then their children, all the way down to addresses. Hardened children need the private key, which is why the account level of a standard wallet is hardened.

Wallets usually export the xpub of one account, such as m/84'/0'/0' for native SegWit addresses (BIP 84). Under it sit two chains: one for receiving addresses and one for change. So an account xpub covers both, which matters for what it reveals.

## What an xpub reveals

BIP 32 describes giving an auditor the account xpubs: the auditor can "see all transactions from and to the wallet, in all accounts, but not a single secret key." That is exactly what anyone else with your xpub gets. Every address the account has used, every address it will ever use, every payment, every balance.

There is no taking it back. Addresses the wallet creates next year come from the same xpub, so whoever holds a copy keeps seeing them. The only fix is to move the coins to a new account or wallet with a new xpub.

An xpub also hands over the public key behind every address under it, including addresses never used. Giving one to a server is [public key exposure](/glossary/public-key-exposure) for the whole branch.

## What it cannot do, and the one exception

On getting a private key from a public parent key, BIP 32 says: "This is not possible." An xpub on its own cannot move a single satoshi.

The exception is a leaked child key. BIP 32 warns that "knowledge of a parent extended public key plus any non-hardened private key descending from it is equivalent to knowing the parent extended private key". If your xpub is out in the world and one [private key](/glossary/private-key) from that account leaks too, every key in the account is exposed. BIP 32 draws the conclusion: "extended public keys must be treated more carefully than regular public keys."

## What it is used for

- **[Watch-only wallets](/glossary/watch-only-wallet).** A phone or computer can show your balance and make receive addresses while the keys stay on a hardware wallet.
- **Fresh addresses on a server.** BIP 32 gives the example of a web shop whose server makes a new address for each order without holding any key that can spend.
- **[Multisig](/glossary/multisig) set-up.** Each cosigner's xpub goes into the wallet's [output descriptor](/glossary/output-descriptor), the record needed to restore it.

## xpub, ypub and zpub

SLIP-132 registers other version bytes for the same kind of key. A "ypub" marks SegWit addresses wrapped in P2SH (path m/49'), a "zpub" native SegWit addresses (m/84'), and "Ypub" and "Zpub" the multisig versions. The key and chaincode inside are the same; only the first four bytes, and so the first letters, change, to tell the importing wallet which address type to make. BIP 380 calls this approach "a layer violation" and puts the address type and path in a descriptor instead, next to a plain xpub.

## Questions people ask

### What is an xpub?

An extended public key from BIP 32: a public key plus a chaincode, written as a 111-character string starting with "xpub". It lets software generate and watch all the addresses in one branch of a wallet. It contains no private key.

### What is the difference between an xpub and a zpub?

Only the version bytes at the start. Under SLIP-132, a zpub tells the importing wallet to make native SegWit (bc1q) addresses, while an xpub was registered for older address types. Converting one to the other changes the prefix, not the key.

### Is it safe to share an xpub?

An xpub cannot spend, so sharing one does not by itself put coins at risk. Your privacy is another matter: whoever has it sees every address, payment and balance in that account, now and later. Share it only with software or a service you would show your full balance to, and never alongside any private key from the same account.

### Can someone steal my bitcoin with my xpub?

Not with the xpub alone. They would also need one private key from the same account, which together with the xpub gives away all of them. Keep private keys and the seed phrase off any device or service that holds the xpub.

The [Address Reuse](/rabbit-hole/address-reuse) rabbit hole covers handing out an xpub instead of a single address, and what that costs in privacy.

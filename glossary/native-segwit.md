---
title: "Native SegWit"
searchTitle: "Native SegWit (bc1q) Addresses, Explained"
searchDescription: "Native SegWit addresses start with bc1q and take less block space to spend than older types. How they differ from wrapped SegWit and from Taproot."
slug: native-segwit
draft: false
updated: "2026-12-20"
shortDefinition: "SegWit addresses starting with bc1q (the P2WPKH and P2WSH types), used directly instead of wrapped inside P2SH. They cost less to spend than legacy or wrapped SegWit addresses."
keyTakeaways:
  - "Native SegWit addresses start with bc1q on mainnet and use the bech32 format from BIP 173"
  - "Cheaper to spend than wrapped SegWit (3...) addresses: no 23-byte wrapper in each input"
  - "Bech32's checksum is guaranteed to catch any typo affecting up to 4 characters"
  - "Bitcoin Core's default address type since version 0.20.0 (2020)"
sources:
  - { label: "BIP 141 - Segregated Witness: native vs P2SH-nested witness programs; a nested P2WPKH has a scriptPubKey 1 byte bigger and a scriptSig 23 bytes bigger; transaction weight and virtual size; P2WSH collision security", url: "https://github.com/bitcoin/bips/blob/master/bip-0141.mediawiki" }
  - { label: "BIP 173 - Bech32 address format for native witness outputs ('bc' prefix, witness version as the first data character, detection of any error affecting at most 4 characters, all-lowercase output)", url: "https://github.com/bitcoin/bips/blob/master/bip-0173.mediawiki" }
  - { label: "BIP 84 - Derivation scheme for P2WPKH based accounts (purpose 84', zpub)", url: "https://github.com/bitcoin/bips/blob/master/bip-0084.mediawiki" }
  - { label: "BIP 350 - Bech32m format for v1+ witness addresses (bech32 stays in use for version 0; the insertion weakness that led to bech32m)", url: "https://github.com/bitcoin/bips/blob/master/bip-0350.mediawiki" }
  - { label: "BIP 341 - Taproot: SegWit version 1 spending rules (a 32-byte witness program; a key-path spend carries a 64-byte signature)", url: "https://github.com/bitcoin/bips/blob/master/bip-0341.mediawiki" }
  - { label: "Bitcoin Core 0.16.0 release notes (2018) - full SegWit support in the wallet, p2sh-segwit as the default address type", url: "https://bitcoincore.org/en/releases/0.16.0/" }
  - { label: "Bitcoin Core 0.20.0 release notes (2020) - wallet uses bech32 addresses by default", url: "https://bitcoincore.org/en/releases/0.20.0/" }
  - { label: "Bitcoin Core 32.1 - src/wallet/wallet.h (DEFAULT_ADDRESS_TYPE is OutputType::BECH32)", url: "https://github.com/bitcoin/bitcoin/blob/v32.1/src/wallet/wallet.h" }
  - { label: "How Taproot Actually Works rabbit hole", url: "https://www.learnbitcoin.com/rabbit-hole/how-taproot-works" }
relatedTerms:
  - bech32m
  - bip-173-bech32
  - p2sh
  - p2sh-p2wsh-nested-segwit
  - p2wpkh-pay-witness-public-key-hash
  - p2wsh-pay-witness-script-hash
  - segwit-segregated-witness-bip-141
  - taproot
  - transaction-fee
sameAs:
  - "https://en.wikipedia.org/wiki/SegWit"
  - "https://www.wikidata.org/wiki/Q30327698"
  - "https://github.com/bitcoin/bips/blob/master/bip-0141.mediawiki"
  - "https://github.com/bitcoin/bips/blob/master/bip-0173.mediawiki"
  - "https://github.com/bitcoin/bips/blob/master/bip-0084.mediawiki"
liveWidget: ~
---

Native SegWit is the kind of Bitcoin address that starts with `bc1q`. It uses the SegWit upgrade directly, with no older address format wrapped around it, so spending from it costs less than spending from a legacy (`1...`) or wrapped SegWit (`3...`) address. Most wallets that ask "which address type?" offer it as the default.

## What "native" means

SegWit (Segregated Witness, BIP 141) moved the signatures of a transaction into a separate part called the witness. A SegWit output can be written two ways.

- **Wrapped SegWit** (P2SH-P2WPKH, [P2SH-P2WSH](/glossary/p2sh-p2wsh-nested-segwit)) hides the SegWit program inside an ordinary [P2SH](/glossary/p2sh) output, so its address starts with `3`. This was built so that wallets which had never heard of SegWit could still send to it.
- **Native SegWit** (P2WPKH, P2WSH) puts the SegWit program straight into the output. BIP 141 calls this a "native witness program". The address uses a new format, bech32, defined in BIP 173.

The two types inside native SegWit are P2WPKH, which pays to a single key (the usual wallet address), and P2WSH, which pays to a script such as a multisig. P2WSH also uses a 32-byte hash where P2SH uses 20 bytes. BIP 141's authors judged that finding two different scripts with the same 20-byte hash (about 2^80 steps of work) was within reach, which matters when a multisig script is built with other parties.

Strictly, BIP 141 calls any witness program placed directly in an output "native", so Taproot outputs (SegWit version 1, `bc1p...`) are native too. In wallet menus, though, "native SegWit" almost always means version 0: P2WPKH and P2WSH.

## Reading a bc1q address

A bech32 address has three parts. `bc` says the address is for Bitcoin's main network (`tb` is testnet). `1` is a separator. Everything after it is data, and the first data character is the SegWit version. In bech32's alphabet, `q` stands for 0 and `p` for 1, which is why version 0 addresses start `bc1q` and Taproot addresses start `bc1p`.

The format was chosen with people in mind. It uses one case only, so it is easier to read aloud and packs better into a QR code. Its checksum is built so that any mistake touching up to 4 characters is guaranteed to be caught, which old `1...` and `3...` addresses could not promise. A single-key address is 42 characters long, like BIP 173's example `bc1qw508d6qejxtdg4y5r3zarvary0c5xw7kv8f3t4`; a script address is longer, 62 characters.

Wallets that make native SegWit addresses from a seed usually follow BIP 84, which sets the derivation path `m/84'/0'/0'` and gives the account's extended public key a `zpub` prefix.

## Why it costs less

Fees are charged by virtual size, measured in vbytes. Under BIP 141 each byte outside the witness counts as one vbyte, while each witness byte counts as a quarter. Native and wrapped SegWit put the same signature in the witness, so the difference is the wrapper. For a single-key output, BIP 141 notes that the wrapped version's scriptPubKey is 1 byte bigger and its scriptSig is 23 bytes bigger. Those 23 bytes sit outside the witness, so every input spent from a `3...` address costs about 23 vbytes more than the same input from a `bc1q...` address.

## Adoption

Native SegWit was the cleaner end state of the SegWit design, but the ecosystem rolled out wrapped addresses first to ease the transition. Bitcoin Core's wallet, for example, gained full SegWit support in version 0.16.0 (2018), with wrapped addresses as the default, then switched the default to native bech32 in version 0.20.0 (2020). As of 2026, native SegWit is the default in Bitcoin Core and many other wallets, and the wrapped form is mostly legacy.

## Questions people ask

### What is native SegWit in Bitcoin?

It is the address type that starts with `bc1q`. The output uses SegWit directly instead of hiding it inside an older P2SH output, and the address is written in the bech32 format. It is cheaper to spend from than older address types and is the default in most current wallets.

### What is the difference between native SegWit and SegWit?

"SegWit" on its own often means wrapped or nested SegWit, the kind whose address starts with `3`. Both keep signatures in the witness, but the wrapped kind adds a 23-byte script to every input that spends from it, which costs about 23 vbytes each time. Native SegWit drops that wrapper. Most modern wallets can send to either.

### Native SegWit or Taproot: which should I use?

For a plain single-key wallet the fees come out about even. A Taproot output holds a 32-byte key where native SegWit holds a 20-byte hash, so the output is bigger, while spending a Taproot output needs only one 64-byte signature in the witness instead of a signature and a public key. Taproot hides complex spending conditions better, but every Taproot output puts its public key on chain from the start, and the [quantum rabbit hole](/rabbit-hole/quantum-and-bitcoin) explains why that is a reason to think twice before using it for long-term cold storage. Native SegWit is the widely supported default.

### What is a bc1q address?

It is a native SegWit address on Bitcoin's main network. `bc` marks mainnet, `1` separates the prefix from the data, and `q` means SegWit version 0. A 42-character `bc1q` address pays to one key; a 62-character one pays to a script, such as a multisig.

The [How Taproot Actually Works](/rabbit-hole/how-taproot-works) rabbit hole compares the two address types in depth, and [Bech32m](/glossary/bech32m) explains why version 1 addresses use a different checksum.

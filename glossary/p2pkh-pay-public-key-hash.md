---
title: "P2PKH (Pay to Public Key Hash)"
searchTitle: "What Is P2PKH? Bitcoin Addresses That Start With 1"
searchDescription: "P2PKH (pay to public key hash) is Bitcoin's original address type, the kind that starts with 1. How it works, what it costs, and whether it is still used."
slug: p2pkh-pay-public-key-hash
draft: false
updated: "2026-12-21"
shortDefinition: "Bitcoin's original address type, starting with 1. It locks coins to the hash of a public key. It still works, but newer types cost less to spend."
keyTakeaways:
  - "Addresses that start with 1 are P2PKH: the output holds a 20-byte hash of a public key"
  - "Spending takes the public key and a signature, and reveals the key on the chain for good"
  - "Still valid and spendable, but under 6% of new outputs in 2026"
  - "Costs more to spend than SegWit or Taproot: a native SegWit input is less than half the size"
sources:
  - { label: "Satoshi Nakamoto - Bitcoin v0.1.5 script.cpp (the first commit in the Bitcoin Core repository, August 2009): the two standard templates are 'sender provides pubkey, receiver adds signature' (P2PK) and the 'short account number' form, 'sender provides hash of pubkey, receiver provides signature and pubkey' (P2PKH)", url: "https://github.com/bitcoin/bitcoin/blob/4405b78d6059e536c36974088a8ed4d9f0f29898/script.cpp" }
  - { label: "Bitcoin Core - src/script/solver.cpp: a P2PKH script is the 25-byte pattern OP_DUP OP_HASH160 <20 bytes> OP_EQUALVERIFY OP_CHECKSIG; a P2PK script carries a 65- or 33-byte public key", url: "https://github.com/bitcoin/bitcoin/blob/master/src/script/solver.cpp" }
  - { label: "Bitcoin 0.6.0 release notes: new wallets created with this version use 33-byte 'compressed' public keys instead of 65-byte public keys, resulting in smaller transactions", url: "https://github.com/bitcoin/bitcoin/blob/master/doc/release-notes/release-notes-0.6.0.md" }
  - { label: "mainnet-observer - Output Types by Count (daily CSV read October 14, 2026): P2PKH was 0.5% of outputs created in 2009, 70% in 2010, 97.5% in 2011, 99.5% in 2014, 80% in 2017 and 5.7% in 2026", url: "https://mainnet.observer/charts/output-type-distribution-count/" }
  - { label: "BIP 141 - Segregated Witness: compared with a traditional P2PKH output, the P2WPKH equivalent occupies 3 less bytes in the scriptPubKey and moves the signature and public key from scriptSig to witness; for P2WPKH the HASH160 of the public key must match the 20-byte witness program; virtual size is transaction weight divided by 4", url: "https://github.com/bitcoin/bips/blob/master/bip-0141.mediawiki" }
  - { label: "Bitcoin Core 0.20.0 release notes (June 3, 2020): the wallet now uses bech32 addresses by default", url: "https://bitcoincore.org/en/releases/0.20.0/" }
  - { label: "BIP 360 (Draft, Pay-to-Merkle-Root): P2PKH (prefix 1, example 1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa) is not vulnerable to long-exposure quantum attacks until a spend reveals the public key; reused outputs are", url: "https://github.com/bitcoin/bips/blob/master/bip-0360.mediawiki" }
  - { label: "Bitcoin Core 32.1 - src/policy/policy.cpp, GetDustThreshold: a typical non-segwit output is 34 bytes and needs an input of at least 148 bytes to spend, so dust is under 546 satoshis at the default rate; a typical P2WPKH output is 31 bytes and needs at least 67, so 294 satoshis", url: "https://github.com/bitcoin/bitcoin/blob/v32.1/src/policy/policy.cpp" }
  - { label: "Bitcoin Core 32.1 - src/kernel/chainparams.cpp: on the main network the Base58 version byte is 0 for a public-key-hash address and 5 for a script address", url: "https://github.com/bitcoin/bitcoin/blob/v32.1/src/kernel/chainparams.cpp" }
  - { label: "Bitcoin Core 32.1 - src/base58.cpp: Base58Check adds a 4-byte hash check to the end, and each leading zero byte is written as the character 1", url: "https://github.com/bitcoin/bitcoin/blob/v32.1/src/base58.cpp" }
  - { label: "BIP 13 - Address Format for pay-to-script-hash: an address is the base58 encoding of a one-byte version, a 20-byte hash and a 4-byte checksum, built the same way as existing addresses; version byte 5 becomes the character 3", url: "https://github.com/bitcoin/bips/blob/master/bip-0013.mediawiki" }
  - { label: "BIP 173 - Base32 address format for native v0-16 witness outputs (the bech32 format of bc1 addresses), Motivation: base58 needs a lot of space in QR codes, its mixed case is inconvenient to write down or read out loud, and its double SHA256 checksum has no error-detection guarantees", url: "https://github.com/bitcoin/bips/blob/master/bip-0173.mediawiki" }
  - { label: "Bitcoin Core 32.1 - src/hash.h: CHash160, Bitcoin's 160-bit hash (SHA-256 + RIPEMD-160)", url: "https://github.com/bitcoin/bitcoin/blob/v32.1/src/hash.h" }
  - { label: "Bitcoin Core 32.1 - doc/descriptors.md: P2PKH addresses are base58, of the form 1... for mainnet; pkh(KEY) describes a P2PKH output", url: "https://github.com/bitcoin/bitcoin/blob/v32.1/doc/descriptors.md" }
  - { label: "Bitcoin Core 32.1 - src/wallet/walletutil.cpp, GenerateWalletDescriptor: the legacy address type is a pkh() descriptor on path 44h, bech32 a wpkh() descriptor on 84h", url: "https://github.com/bitcoin/bitcoin/blob/v32.1/src/wallet/walletutil.cpp" }
  - { label: "Bitcoin Core 32.1 - src/wallet/rpc/signmessage.cpp: signmessage rejects any address that is not a public-key-hash address with 'Address does not refer to key'", url: "https://github.com/bitcoin/bitcoin/blob/v32.1/src/wallet/rpc/signmessage.cpp" }
  - { label: "Use It Once rabbit hole - what a reused address gives away, with a table of which address types show the public key and when", url: "https://www.learnbitcoin.com/rabbit-hole/address-reuse" }
relatedTerms:
  - address
  - b32-address
  - p2sh
  - p2wpkh-pay-witness-public-key-hash
  - p2wsh-pay-witness-script-hash
  - p2pk-pay-public-key
  - post-quantum-bitcoin
  - utxo-unspent-transaction-output
  - native-segwit
  - address-reuse
  - public-key-exposure
  - public-key
  - address-derivation-path
sameAs:
  - "https://en.bitcoin.it/wiki/Invoice_address"
liveWidget: ~
---

P2PKH, short for Pay to Public Key Hash, is Bitcoin's original address type: the [addresses](/glossary/address) that start with `1`, such as `1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa`. A payment to one locks the coins to the hash of a [public key](/glossary/public-key), and only a signature made with the matching private key can move them. Wallets often label it "legacy": it still works, but newer address types cost less to spend from.

## How the lock works

Every bitcoin sits in an output, and each output carries a short script stating what it takes to spend it. A P2PKH script is 25 bytes long:

```
OP_DUP OP_HASH160 <20-byte hash> OP_EQUALVERIFY OP_CHECKSIG
```

The 20 bytes in the middle are a hash of the owner's public key, made with SHA-256 and then RIPEMD-160. To spend the output, the owner supplies a signature and the full public key. The script hashes that key, compares the result with the 20 bytes, and then checks the signature against the key. Satoshi's comment on it in the 2009 code reads: "sender provides hash of pubkey, receiver provides signature and pubkey". The public key is not revealed until the coins are spent.

## Why the address starts with 1

A P2PKH address is that 20-byte hash written out for people. One version byte goes in front, four checksum bytes go behind, and the result is encoded in Base58, an alphabet of digits and letters. On the main network the version byte for this address type is 0, and Base58 writes a leading zero byte as the character `1`. Script addresses ([P2SH](/glossary/p2sh)) use version byte 5 and come out starting with `3`.

BIP 173, which later defined `bc1` addresses, faults Base58 for its mix of capitals and small letters, for the room it takes in a QR code, and for a checksum with no guarantee about which errors it catches.

## Where it came from

P2PKH shipped in Bitcoin's first release alongside [P2PK](/glossary/p2pk-pay-public-key), which pays to a bare public key; Satoshi's code calls P2PKH the "short account number" form. Once coins started changing hands it took over, going from under 1% of new outputs in 2009 to 70% in 2010 and 97.5% in 2011.

A hash is 20 bytes, while the public keys of the era were 65 bytes (the 33-byte compressed form arrived with Bitcoin 0.6.0), so an address was shorter to copy and share. The hash is also a second layer of defense: if the underlying elliptic-curve cryptography were ever broken (the [post-quantum scenario](/glossary/post-quantum-bitcoin)), funds at unspent P2PKH addresses would still be protected by the hash, because public keys only get exposed when the user spends.

## What it costs today

Spending from P2PKH costs more than spending from the newer types. Bitcoin Core's policy code counts a typical P2PKH output as 34 bytes and the input that spends it as at least 148. For native SegWit ([P2WPKH](/glossary/p2wpkh-pay-witness-public-key-hash), `bc1q...`) the output is 31 bytes and the input counts as less than half the P2PKH figure. In P2PKH the signature and public key sit in the main body of the transaction at full weight; SegWit moves them to the witness, where a byte counts a quarter as much toward the fee.

The same code puts the smallest P2PKH output that nodes will relay by default at 546 satoshis, against 294 for native SegWit.

## Is it still in use?

Yes. P2PKH outputs are as valid as they were in 2009, and Bitcoin Core still makes the addresses on request: [`getnewaddress`](https://chainquery.com/rpc/getnewaddress) takes "legacy" as an address type, and its [`signmessage`](https://chainquery.com/rpc/signmessage) command signs only for this kind of address.

New use has moved on, though. Modern wallets default to [P2WPKH](/glossary/p2wpkh-pay-witness-public-key-hash) (SegWit, `bc1q...`) or [P2TR](/glossary/taproot) (Taproot, `bc1p...`) for new receives; Bitcoin Core's wallet switched its default to `bc1q` in 2020. P2PKH's share of new outputs fell from over 99% in 2014 to under 6% in 2026, so the supply is slowly migrating as old outputs get spent into newer formats.

## What to watch out for

**Reuse.** The hash covers the public key only until the first spend. After that the key is on the chain for good, and anything sent to the same address later sits behind an exposed key.

**The same hash, a different address.** P2PKH and P2WPKH both lock to the 20-byte hash of a public key, so any one key has a `1...` form and a `bc1q...` form, and coins sent to one do not appear under the other. Seed-phrase wallets keep legacy addresses on their own branch of keys (path 44', against 84' for native SegWit), so a wallet restored with the wrong address type can show an empty balance. See [address derivation path](/glossary/address-derivation-path).

## Questions people ask

### What is a P2PKH address?

An address that pays to the hash of a public key, which is what Pay to Public Key Hash means. It starts with `1` and is the oldest kind of Bitcoin address. Spending from one takes the public key and a signature.

### Which Bitcoin addresses start with 1?

P2PKH addresses, often called legacy addresses. The `1` is how Base58 writes the version byte 0 that marks this type. Addresses starting with `3` are P2SH, and those starting with `bc1` are SegWit or Taproot.

### Is P2PKH still used?

Yes, though far less than it was. Coins in P2PKH outputs remain spendable, but P2PKH made up under 6% of new outputs in 2026, down from over 99% in 2014.

### What is the difference between P2PKH and P2WPKH?

Both lock coins to the same 20-byte hash of a public key. P2PKH puts the signature and public key in the main body of the spending transaction. P2WPKH, the native SegWit version, puts them in the witness, where they count for less, and its address starts with `bc1q`. [Native SegWit](/glossary/native-segwit) has the rest.

The [Use It Once](/rabbit-hole/address-reuse) rabbit hole explains why an address of any type is best used once.

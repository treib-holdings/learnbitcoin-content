---
name: "Ava Chow"
slug: "ava-chow"
aliases: []
handles:
  - { where: "GitHub", name: "achow101", url: "https://github.com/achow101" }
  - { where: "her site", name: "achow101.com", url: "https://achow101.com/" }
match: ["Ava Chow"]
living: true
eras: ["2013-2017", "2018-today"]
roles: ["maintainer", "developer"]
summary: "Bitcoin Core maintainer who wrote the PSBT format, built descriptor wallets and retired the older wallet type, leaving a way to migrate."
ownWords:
  - { title: "Now doing Bitcoin Core gitian builds", date: "2016-01-23", where: "her site", url: "https://achow101.com/2016/01/Gitian-builder" }
  - { title: "[BIP Proposal] Partially Signed Bitcoin Transaction (PSBT) format", date: "2017-08-18", where: "bitcoin-dev mailing list", url: "https://www.learnbitcoin.com/archive/t/2017/partially-signed-bitcoin-transaction-psbt-format" }
  - { title: "What's Coming To The Bitcoin Core Wallet in 0.21", date: "2020-10-21", where: "her site", url: "https://achow101.com/2020/10/0.21-wallets" }
  - { title: "New PSBT version proposal", date: "2020-12-09", where: "bitcoin-dev mailing list", url: "https://www.learnbitcoin.com/archive/t/2020/new-psbt-version-proposal" }
  - { title: "BIP Proposals for Output Script Descriptors", date: "2021-06-29", where: "bitcoin-dev mailing list", url: "https://www.learnbitcoin.com/archive/m/1eb7b635-094c-a583-7dc0-21cea58ed1fb%40achow101.com" }
  - { title: "Adding New BIP Editors", date: "2024-02-27", where: "bitcoin-dev mailing list", url: "https://www.learnbitcoin.com/archive/t/2024/adding-new-bip-editors" }
photo: null
archive: "ava-chow"
published: "2026-12-10"
reviewedAt: "2026-11-27"
sources:
  - { label: "Ava Chow - achow101.com, home page: 'Currently I am an engineer at Blockstream', 'I primarily work on, and am a maintainer of, the Bitcoin Core', 'My focus is on wallet functionality and interoperability between different wallet software' (read November 27, 2026)", url: "https://achow101.com/" }
  - { label: "Ava Chow, achow101.com - Now doing Bitcoin Core gitian builds (January 23, 2016): 'I will be building all of the releases'; and her home page today: 'I also perform Guix builds (previously Gitian)'", url: "https://achow101.com/2016/01/Gitian-builder" }
  - { label: "Ava Chow - BIP 174, Partially Signed Bitcoin Transaction Format (she is its only author; the document entered the BIPs repository on September 18, 2017)", url: "https://github.com/bitcoin/bips/blob/master/bip-0174.mediawiki" }
  - { label: "bitcoin-core/HWI - the Hardware Wallet Interface (first commit August 11, 2017, by achow101)", url: "https://github.com/bitcoin-core/HWI" }
  - { label: "bitcoin/bitcoin pull request #10637 - Coin Selection with Murch's algorithm (merged March 14, 2018)", url: "https://github.com/bitcoin/bitcoin/pull/10637" }
  - { label: "Bitcoin Core project - Bitcoin Core 0.21.0 release notes (January 14, 2021): 'Native Descriptor Wallets using DescriptorScriptPubKeyMan (achow101)'", url: "https://bitcoincore.org/en/releases/0.21.0/" }
  - { label: "bitcoin/bitcoin pull request #23798 - contrib: add achow101 to trusted keys (merged December 20, 2021)", url: "https://github.com/bitcoin/bitcoin/pull/23798" }
  - { label: "bitcoin/bitcoin - tag v28.0, tagged by Ava Chow on October 1, 2024", url: "https://github.com/bitcoin/bitcoin/releases/tag/v28.0" }
  - { label: "bitcoin/bitcoin pull request #28710 - Remove the legacy wallet and BDB dependency (merged May 7, 2025)", url: "https://github.com/bitcoin/bitcoin/pull/28710" }
---

Ava Chow is a maintainer of Bitcoin Core whose work is mostly on its
wallet. Since 2016 she has been one of the people who build and sign the
project's releases. In 2017 she wrote the Partially Signed Bitcoin
Transaction format, BIP 174, and began HWI, a tool that lets wallet
software talk to hardware wallets; in 2018 her pull request put the coin
selection algorithm of Mark Erhardt's thesis into the wallet. The
descriptor wallets she built arrived in 2021, and in 2025 her pull request
removed the older wallet type, which can still be migrated. Since December
2021 hers has been one of the keys the project trusts to sign merges, and
in 2024 she tagged the 28.0 release. On her own site she writes that she
is an engineer at Blockstream.

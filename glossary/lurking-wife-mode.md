---
title: "Lurking Wife Mode"
slug: lurking-wife-mode
draft: false
updated: "2026-12-22"
shortDefinition: "Wasabi Wallet's original name for a setting that hides balances and amounts on screen. Bitcoin Core has a setting of the same kind, called Mask Values."
keyTakeaways:
  - "The name is Wasabi Wallet's, from version 1.1.4 in April 2019; one of its developers later called it a silly internal joke"
  - "Bitcoin Core's own setting is called Mask Values and was merged in May 2020"
  - "It guards against someone reading your screen, and nothing more"
sources:
  - { label: "Wasabi Wallet v1.1.4 release notes (April 23, 2019): 'Added Lurking Wife Mode, which masks sensitive information if someone would be looking at your wallet. You can activate it from the settings or by simply clicking on your wallet balance.'", url: "https://github.com/WalletWasabi/WalletWasabi/releases/tag/v1.1.4" }
  - { label: "WalletWasabi - pull request 2561, Renaming 'Lurking Wife' to 'Shielded Screen' (opened November 17, 2019; closed the next day without being merged)", url: "https://github.com/WalletWasabi/WalletWasabi/pull/2561" }
  - { label: "WalletWasabi - issue 4291, 'Lurking Wife Mode' could be more inclusive (September 3, 2020): a Wasabi developer replies that the name 'was born as silly internal joke' and that it will not be changed", url: "https://github.com/WalletWasabi/WalletWasabi/issues/4291" }
  - { label: "Wasabi Wallet v2.0.1.2 release notes (July 13, 2022): the list of changes includes 'Discreet Mode for wallet coins'", url: "https://github.com/WalletWasabi/WalletWasabi/releases/tag/v2.0.1.2" }
  - { label: "bitcoin/bitcoin - pull request 16432, qt: Add privacy to the Overview page, by Hennadii Stepanov, opened July 22, 2019 and merged May 29, 2020: it 'allows to hide/reveal values on the Overviewpage by checking/unchecking Menu->Settings-> Mask Values'; a commenter notes that the 'lurking wife mode' of Wasabi Wallet is 'basically the same'", url: "https://github.com/bitcoin/bitcoin/pull/16432" }
  - { label: "Bitcoin Core 0.21.0 release notes: the change list includes '#16432 Add privacy to the Overview page (hebasto)'", url: "https://github.com/bitcoin/bitcoin/blob/master/doc/release-notes/release-notes-0.21.0.md" }
relatedTerms:
  - bitcoin-core
  - wasabi-wallet
  - bitcoin-knots
  - coin-control
  - wallet
liveWidget: ~
---

"Lurking Wife Mode" is the name Wasabi Wallet gave to a setting that hides balances and amounts on screen, so that someone looking over your shoulder cannot read them. Bitcoin Core has a setting of the same kind, but it has never carried this name there: it is called Mask Values.

Where the name comes from. Wasabi Wallet added the mode in version 1.1.4, released in April 2019. The release notes say it "masks sensitive information if someone would be looking at your wallet", and that it could be switched on in the settings or by clicking the wallet balance. Not everyone liked the name. A change that would have renamed it "Shielded Screen" was proposed in November 2019 and closed without being merged. When the question came up again in September 2020, a Wasabi developer answered that the name "was born as silly internal joke" and that it would stay. Wasabi's later release notes call the feature Discreet Mode.

Bitcoin Core's version. A change by Hennadii Stepanov, opened in July 2019 and merged on May 29, 2020, added a Mask Values item to the Settings menu that hides or shows the values on the wallet's Overview page. It is listed among the changes in version 0.21.0. During its review one commenter pointed out that Wasabi's "lurking wife mode" was "basically the same" and was switched on the same way.

What a setting like this does, and what it does not:

- **It hides figures on the screen.** Nothing in the wallet changes; the amounts are simply not shown.
- **It does not stop someone who can use the computer.** Anyone with access to the machine or the wallet file can still find the balances.
- **It is no substitute for real privacy practice.** A fresh address for each payment, [coin control](/glossary/coin-control) and separate wallets for separate purposes do the real work. A masked screen is a defense against a glance.

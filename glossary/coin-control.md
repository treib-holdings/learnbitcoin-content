---
title: "Coin Control"
searchTitle: "What Is Coin Control? Choosing Which Coins to Spend"
searchDescription: "Coin control lets you pick which coins a Bitcoin payment spends. Why that matters for privacy and fees, how labels help, and what it cannot fix."
slug: coin-control
draft: false
updated: "2026-12-21"
shortDefinition: "A wallet feature that lets you choose which of your coins a payment spends, a choice the wallet otherwise makes for you. Used for privacy and to manage fees."
keyTakeaways:
  - "Lets you pick which coins (UTXOs) a payment spends; without it the wallet picks"
  - "Coins spent in one transaction are assumed to share an owner, so choosing keeps separate sources separate"
  - "Each coin spent adds to the fee: pay from one large coin when fees are high, merge small ones when fees are low"
  - "It only works if you know where each coin came from, which is what labels are for, and it cannot undo address reuse"
sources:
  - { label: "Satoshi Nakamoto - Bitcoin whitepaper, section 10, Privacy: some linking is still unavoidable with multi-input transactions, which necessarily reveal that their inputs were owned by the same owner (2008)", url: "https://www.learnbitcoin.com/bitcoin.pdf" }
  - { label: "Bitcoin Wiki - Privacy: the common-input-ownership heuristic, and coin control as a feature of some wallets that lets the user choose which coins are spent as inputs; the example of a user paid by an employer who also buys bitcoin with cash and gives to a charity", url: "https://en.bitcoin.it/wiki/Privacy" }
  - { label: "Bitcoin Optech - Output linking topic (dust attacks, and coin control as a wallet defense against spending the dust; several payments to one address are assumed to have one receiver 'even if the payments are later spent in separate transactions')", url: "https://bitcoinops.org/en/topics/output-linking/" }
  - { label: "Bitcoin Core 0.9.0 release notes - Add Coin Control Features (March 19, 2014)", url: "https://bitcoin.org/en/release/v0.9.0" }
  - { label: "Bitcoin Optech - Transaction size calculator (a P2WPKH input is 68 vbytes: 36-byte outpoint, 1-byte scriptSig length, 4-byte sequence and 27 vbytes of witness)", url: "https://bitcoinops.org/en/tools/calc-size/" }
  - { label: "Hal (Hal Finney) on Bitcoin Talk (January 16, 2011) - asked whether he still had the coin from the first transaction: 'No, it seems I spent it in November, too bad. Of course the client doesn't let us pick which coins to pay with.'", url: "https://bitcointalk.org/index.php?topic=2818.msg38753#msg38753" }
  - { label: "Bitcoin Core source - src/qt/forms/coincontroldialog.ui: the coin control window lists each coin's Amount, 'Received with label', 'Received with address', Date and Confirmations, and totals Quantity, Bytes, Amount, Fee, After Fee and Change", url: "https://github.com/bitcoin/bitcoin/blob/master/src/qt/forms/coincontroldialog.ui" }
  - { label: "Bitcoin Core source - src/qt/forms/optionsdialog.ui: the setting 'Enable coin control features', with the tooltip 'Whether to show coin control features or not.'", url: "https://github.com/bitcoin/bitcoin/blob/master/src/qt/forms/optionsdialog.ui" }
  - { label: "Bitcoin Core source - src/qt/optionsmodel.cpp: the coin control setting is false until the user changes it", url: "https://github.com/bitcoin/bitcoin/blob/master/src/qt/optionsmodel.cpp" }
  - { label: "ChainQuery - lockunspent help: 'A locked transaction output will not be chosen by automatic coin selection, when spending bitcoins'", url: "https://chainquery.com/rpc/lockunspent" }
  - { label: "ChainQuery - getnewaddress help: if a label is given, 'payments received with the address will be associated with' it", url: "https://chainquery.com/rpc/getnewaddress" }
  - { label: "BIP 329 - Wallet Labels Export Format (Craig Raw; assigned August 23, 2022; status Draft): labels 'may indicate the source of funds'; there was 'no defined standard to transfer any labels'; 'many wallets allow unspent outputs to be frozen or made unspendable within the wallet'", url: "https://github.com/bitcoin/bips/blob/master/bip-0329.mediawiki" }
  - { label: "LearnBitcoin - Which Coins Does Your Wallet Spend? (rabbit hole): the common-input assumption is 'the first rule of chain analysis'; selection knows nothing about where coins came from, so 'Labels and coin control are the only guard'", url: "https://www.learnbitcoin.com/rabbit-hole/coin-selection" }
  - { label: "LearnBitcoin - Privacy on Bitcoin (rabbit hole): label coins by where they came from, and never spend an identified exchange withdrawal in the same transaction as coins acquired privately", url: "https://www.learnbitcoin.com/rabbit-hole/bitcoin-privacy" }
relatedTerms:
  - address-clustering
  - bitcoin-days-destroyed
  - bitcoin-vault
  - clawback-mechanism
  - coin-age
  - coin-freeze
  - coin-selection
  - coinjoin
  - deterministic-wallet
  - security
  - utxo-unspent-transaction-output
  - wallet
  - address-reuse
  - chain-analysis
  - change-output
  - consolidation-transaction
  - dust
  - dust-attack
  - forced-address-reuse
liveWidget: ~
---

Coin control is a wallet feature that lets you choose which of your coins a payment spends, a choice the wallet otherwise makes for you. A Bitcoin balance is made up of separate coins, each created by an earlier transaction, and which ones are spent together affects both your privacy and the fee you pay.

## The choice your wallet usually makes

A wallet holds separate coins, called [UTXOs](/glossary/utxo-unspent-transaction-output), and builds every payment from some of them. Usually the software picks, in a step called [coin selection](/glossary/coin-selection). With coin control you pick. It is like choosing which banknotes to hand over, where normally you would take whatever is on top.

Early Bitcoin software offered no such choice. In January 2011 Hal Finney, who had received the first bitcoin payment ever sent (the subject of [The Life of a Bitcoin](/rabbit-hole/life-of-a-bitcoin)), was asked on the Bitcoin forum whether he still had the coin. "No, it seems I spent it in November, too bad," he answered. "Of course the client doesn't let us pick which coins to pay with." Bitcoin Core added "Coin Control Features" in version 0.9.0, released on March 19, 2014.

## What it looks like

A wallet with coin control shows your coins as a list. In Bitcoin Core each row gives the coin's amount, the address and label it was received with, its date and its confirmations. You tick the coins you want spent, and the window totals their amount, the size in bytes, the fee and the change before anything is sent. The feature stays hidden in Bitcoin Core until you turn on "Enable coin control features" in the settings.

Many wallets also let you lock a coin, often called freezing it, so that it is never picked automatically. In Bitcoin Core a locked output "will not be chosen by automatic coin selection", and the command is [`lockunspent`](https://chainquery.com/rpc/lockunspent).

Other wallets vary: some put coin control a click away, some hide it to keep the screen simple, and some do not offer it at all, so check before you commit to one.

## Why choose your own coins

**Privacy.** When one transaction spends several coins, anyone reading the blockchain [assumes a single owner](/glossary/address-clustering) held them all. The [whitepaper](/bitcoin.pdf) said so in 2008: transactions with several inputs "necessarily reveal that their inputs were owned by the same owner". Left to itself, a wallet may combine coins from sources you would rather keep apart, such as a withdrawal from an exchange that knows your name and coins you were paid privately. The Bitcoin Wiki's example is a person who is paid in bitcoin by an employer, also buys some with cash, and wants to give to a charity without the employer finding out. With coin control that person pays the charity only with the coins bought for cash.

**Fees.** Every coin spent adds bytes to the transaction, about 68 vbytes for a native SegWit coin, and the fee is charged by size. Paying from one large coin costs less than paying from ten small ones. It works the other way on a cheap day, when you can pick your small coins on purpose and merge them in a [consolidation transaction](/glossary/consolidation-transaction).

**Unwanted coins.** A stranger can send a tiny amount to an address you have already used, hoping your wallet will later spend it together with your other coins. Coin control lets you leave that crumb out, or lock it. The [dust attack](/glossary/dust-attack) entry has the details.

## What it cannot do

Coin control only decides which coins share a transaction. It cannot undo a link that already exists. When several payments have arrived at one address, observers assume one owner even if the coins are later spent separately. [Use It Once](/rabbit-hole/address-reuse) covers that.

It also relies on your knowing where each coin came from, which the wallet does not record unless you label it. And a mistake is permanent: once two coins are spent together, the link is on the blockchain for good.

For small everyday payments the wallet's own choice is usually fine.

## Questions people ask

### What is coin control?

It is a wallet feature that lists your coins one by one and lets you pick which of them a payment spends. Without it, the wallet picks for you. The Bitcoin Wiki describes it as "a feature of some bitcoin wallets that allow the user to choose which coins are to be spent as inputs in an outgoing transaction".

### Why would I choose which coins to spend?

For privacy and for cost. Coins spent in one transaction are assumed to have one owner, so choosing them yourself keeps coins from different sources apart. Each coin spent also adds to the fee, so choosing lets you pay from one large coin when fees are high and tidy up small ones when fees are low.

### Does coin control help privacy?

Yes, within limits. It stops your wallet from linking coins you want kept apart, and the assumption that coins spent together share an owner is the first rule of chain analysis. It does not hide the payment or its amount, and it cannot separate coins that were received at the same address.

### How do I label coins?

A label is a note your wallet keeps beside an address or a coin, such as "salary" or "exchange withdrawal". It lives in the wallet and is no part of any transaction. In Bitcoin Core you attach a label to a receiving address when you create it, and every coin paid to that address shows the label in the coin control list. Seed words restore your coins in another wallet but not your labels, so BIP 329, a draft standard, defines a file format for exporting them.

Go deeper in [Which Coins Does Your Wallet Spend?](/rabbit-hole/coin-selection) for how a wallet chooses when left alone, and in the [UTXOs](/rabbit-hole/utxos) and [Privacy on Bitcoin](/rabbit-hole/bitcoin-privacy) rabbit holes.

---
title: "GUI Wallet"
searchTitle: "What Is a GUI Wallet? Point and Click vs. Command Line"
searchDescription: "A GUI wallet is a Bitcoin wallet you work with windows, buttons and menus. How it differs from a command-line wallet, and how Bitcoin Core offers both."
slug: gui-wallet
draft: false
updated: "2026-12-21"
shortDefinition: "A Bitcoin wallet you operate through windows, buttons and menus instead of typed commands. GUI stands for graphical user interface."
keyTakeaways:
  - "GUI means graphical user interface: windows, buttons and QR codes in place of typed commands"
  - "Bitcoin Core ships both kinds: bitcoin-qt is the GUI, and bitcoind with bitcoin-cli is the command-line pair"
  - "The interface does not decide safety: who holds the keys, and where they are kept, does"
  - "Bitcoin Core's GUI has a console for typed commands, and a warning about scammers who tell people to use it"
sources:
  - { label: "Bitcoin Core README (v32.1): Bitcoin Core 'also includes a wallet and graphical user interface, which can be optionally built'; the GUI is developed in a repository of its own, bitcoin-core/gui", url: "https://github.com/bitcoin/bitcoin/blob/v32.1/README.md" }
  - { label: "Bitcoin Core documentation - doc/README.md (v32.1): run bin/bitcoin-qt (GUI) or bin/bitcoind (headless); on Windows, run bitcoin-qt.exe", url: "https://github.com/bitcoin/bitcoin/blob/v32.1/doc/README.md" }
  - { label: "Bitcoin Core documentation - doc/files.md (v32.1), the table of installed files: bitcoin-qt is the 'Bitcoin node and wallet GUI', bitcoind the 'Bitcoin node and wallet daemon', bitcoin-cli the 'Tool for making node and wallet RPC calls'", url: "https://github.com/bitcoin/bitcoin/blob/v32.1/doc/files.md" }
  - { label: "Bitcoin Core documentation - JSON-RPC Interface (v32.1): the headless daemon bitcoind has the JSON-RPC API enabled by default and the GUI bitcoin-qt has it disabled by default; in the GUI, RPC methods can be run in the Debug Console", url: "https://github.com/bitcoin/bitcoin/blob/v32.1/doc/JSON-RPC-interface.md" }
  - { label: "Bitcoin Core documentation - Managing the Wallet (v32.1): a wallet is created with the createwallet RPC or the Create wallet menu item, and backed up with the backupwallet RPC or the Backup Wallet menu item; a restored wallet can also be loaded in the GUI", url: "https://github.com/bitcoin/bitcoin/blob/v32.1/doc/managing-wallets.md" }
  - { label: "Bitcoin Core documentation - Support for signing transactions outside of Bitcoin Core (v32.1): the commands 'can also be executed using bitcoin-qt Debug Console instead of using bitcoin rpc or bitcoin-cli'", url: "https://github.com/bitcoin/bitcoin/blob/v32.1/doc/external-signer.md" }
  - { label: "Bitcoin Core documentation - Libraries (v32.1): bitcoind and bitcoin-qt are both built on the same wallet library, libbitcoin_wallet; bitcoin-qt adds the GUI library", url: "https://github.com/bitcoin/bitcoin/blob/v32.1/doc/design/libraries.md" }
  - { label: "Bitcoin Core source - src/clientversion.cpp (v32.1): the same client name is reported 'for both bitcoind and bitcoin-qt, to make it harder for attackers to target servers or GUI users specifically'", url: "https://github.com/bitcoin/bitcoin/blob/v32.1/src/clientversion.cpp" }
  - { label: "Bitcoin Core source - src/qt/bitcoingui.cpp (v32.1): the tabs Overview, Send, Receive and Transactions; Receive 'generates QR codes and bitcoin: URIs'; the Window menu lists the console", url: "https://github.com/bitcoin/bitcoin/blob/v32.1/src/qt/bitcoingui.cpp" }
  - { label: "Bitcoin Core source - src/qt/forms/optionsdialog.ui (v32.1): options to show coin control features and PSBT controls, and a setting headed 'External Signer (e.g. hardware wallet)'", url: "https://github.com/bitcoin/bitcoin/blob/v32.1/src/qt/forms/optionsdialog.ui" }
  - { label: "Bitcoin Core source - src/qt/rpcconsole.cpp (v32.1): the console's welcome message warns that 'Scammers have been active, telling users to type commands here, stealing their wallet contents'", url: "https://github.com/bitcoin/bitcoin/blob/v32.1/src/qt/rpcconsole.cpp" }
  - { label: "Satoshi Nakamoto - Bitcoin v0.1 released, Cryptography Mailing List (January 8, 2009): 'Windows only for now'; 'Run BITCOIN.EXE'; 'turn on Options->Generate Coins to run a node and generate blocks'", url: "https://www.metzdowd.com/pipermail/cryptography/2009-January/014994.html" }
  - { label: "Bitcoin version 0.5.0 release notes (November 21, 2011): 'Bitcoin-Qt version 0.5.0 is now available'; the major change is a new graphical interface that uses the Qt user interface toolkit", url: "https://bitcoin.org/en/release/v0.5.0" }
  - { label: "Bitcoin Core version 0.9.0 release notes (March 19, 2014): the RPC client was split out of bitcoind into a separate executable, bitcoin-cli", url: "https://bitcoin.org/en/release/v0.9.0" }
  - { label: "LearnBitcoin - Run Your Own Node (rabbit hole): a wallet has to ask some computer about your addresses, and unless you set it otherwise that computer belongs to someone else and learns which addresses are yours", url: "https://www.learnbitcoin.com/rabbit-hole/run-your-own-node" }
  - { label: "LearnBitcoin - Wallets: A Short, Dated List (rabbit hole): fake wallet apps exist; a 'wallet' that never offers seed words most likely means a company holds the keys", url: "https://www.learnbitcoin.com/rabbit-hole/wallets" }
relatedTerms:
  - bitcoin-client
  - bitcoin-dev-kit-bdk
  - custodial-lightning-wallet
  - custodial-wallet
  - deterministic-wallet
  - gui-miner
  - hierarchical-deterministic-wallet
  - wallet
  - wallet-import-format-wif
  - watch-only-wallet
  - bitcoin-core
  - bitcoin-core-rpc
  - coin-control
  - hardware-wallet
  - psbt
  - self-custody
liveWidget: ~
---

A GUI wallet is a Bitcoin wallet you operate through a graphical user interface: windows, buttons, menus and QR codes on a screen. The alternative is a command-line wallet, where every instruction is typed as text. The interface changes how you give the wallet its orders and nothing about what it is, which is software that keeps keys and signs transactions with them.

## What the GUI does

A [wallet](/glossary/wallet) keeps keys, hands out addresses, builds payments and signs them. A GUI puts each of those jobs on a screen. Bitcoin Core's own GUI is a fair example. Its main tabs are named Overview, Send, Receive and Transactions, and the Receive tab "generates QR codes and bitcoin: URIs" for whoever is paying you. Its options window can switch on [coin control](/glossary/coin-control) and [PSBT](/glossary/psbt) controls, and it has a setting headed "External Signer (e.g. hardware wallet)".

That setting points at a common arrangement. The GUI on the computer shows balances and prepares payments, while a [hardware wallet](/glossary/hardware-wallet) holds the keys and does the signing.

## Bitcoin Core ships both kinds

Bitcoin Core "includes a wallet and graphical user interface, which can be optionally built", in the words of its README. Three of the programs in a release matter here:

- `bitcoin-qt`, which the documentation's list of files calls the "Bitcoin node and wallet GUI".
- `bitcoind`, the "Bitcoin node and wallet daemon". It is headless, meaning it runs with no window.
- `bitcoin-cli`, the tool for sending commands to a running node and its wallet. You type a command, and it prints the answer.

The same task can go either way. "Wallets can be created with the `createwallet` RPC or with the `Create wallet` GUI menu item," the documentation says, and a backup is either the [`backupwallet`](https://chainquery.com/rpc/backupwallet) command or the Backup Wallet menu item. On the command line, making a wallet is one [`createwallet`](https://chainquery.com/rpc/createwallet) line:

```
bitcoin-cli createwallet "wallet-01"
```

Underneath, the two are built from the same code. Both use the same wallet library, and a comment in the source says Bitcoin Core reports the same name to other nodes "for both bitcoind and bitcoin-qt, to make it harder for attackers to target servers or GUI users specifically."

The GUI also contains a command line of its own. Under Window, then Console, it takes the commands that `bitcoin-cli` takes. The console opens with a warning: "Scammers have been active, telling users to type commands here, stealing their wallet contents."

## Where the GUI came from

Bitcoin's first software was a GUI program. Satoshi Nakamoto's first release, announced on January 8, 2009, was "Windows only for now". The instructions were to "Run BITCOIN.EXE", and generating coins was a menu choice, "Options->Generate Coins". Version 0.5.0, on November 21, 2011, was announced as Bitcoin-Qt, with a new interface built on the Qt toolkit, and the GUI program is still named `bitcoin-qt`. Version 0.9.0, on March 19, 2014, split the command-line client into a program of its own, `bitcoin-cli`.

## What the interface does not tell you

- **Who holds the keys.** A polished app can be a [custodial wallet](/glossary/custodial-wallet). The Wallets rabbit hole gives the sign to look for, a "wallet" that never offers you seed words: "Most likely a company holds the keys."
- **What it tells a server.** A wallet has to ask some computer which payments have reached its addresses. Unless you set it otherwise, that computer belongs to someone else, and it learns which addresses are yours.
- **Whether it is the real program.** A screen is easy to copy, and fake wallet apps exist. Get a wallet from its maker's own site and check what you downloaded.

## Questions people ask

### What is a GUI wallet?

GUI stands for graphical user interface. A GUI wallet is any Bitcoin wallet you use by clicking or tapping instead of typing commands. A wallet app on a phone is one, and so is Bitcoin Core's windowed program.

### What is the difference between a GUI wallet and a command-line wallet?

The way you give instructions. In a GUI you fill in a form and press a button. On a command line you type the command, with the address and the amount as text. Other programs can send the same commands, and none of it needs a screen. In Bitcoin Core both drive the same wallet.

### Does Bitcoin Core have a GUI?

Yes. The program is `bitcoin-qt`, and on Windows the instructions are simply to run bitcoin-qt.exe. It is a full node and a wallet in one window. `bitcoind` is the same node and wallet without the window, controlled with `bitcoin-cli`.

### Is a GUI wallet less safe than a command-line wallet?

No. Safety depends on who holds the keys, where they are kept and whether the software is genuine, and the interface settles none of those. In Bitcoin Core the GUI and the command line use the same wallet code. Typed commands carry a risk of their own: someone can talk you into typing one you do not understand, which is what the console's warning is about.

The [Wallets](/rabbit-hole/wallets) rabbit hole covers choosing a wallet and checking that it is the real one. [Run Your Own Node](/rabbit-hole/run-your-own-node) walks through Bitcoin Core's windowed program.

---
title: "Dust Attack"
searchTitle: "Dust Attack: What a Dusting Attack Is and What to Do"
searchDescription: "A dust attack sends tiny amounts of bitcoin to used addresses to link a wallet's coins. It cannot take your bitcoin. How it works and what to do with the dust."
slug: dust-attack
draft: false
updated: "2026-12-21"
shortDefinition: "Tiny payments sent to addresses already in use, in the hope that the owner later spends the crumb with other coins and links them. It cannot take your coins."
keyTakeaways:
  - "The crumb cannot take or move your coins; what is at risk is privacy"
  - "Only works against an address that has already been used, and only pays off if you spend the crumb together with your other coins"
  - "The split rule: dust on an address you already emptied, never spend it (lock it); dust on an address that still holds your coins, spend everything at that address together, in one transaction, with nothing from elsewhere"
  - "The Bitcoin Wiki's name for it is forced address reuse"
  - "Bitcoin Core's avoid_reuse wallet flag (0.19, off by default) marks coins paid to an address you already spent from, and sendtoaddress skips them; Core's other send commands and its GUI do not, so coin control and freezing still do the job by hand"
sources:
  - { label: "Bitcoin Optech - Output linking topic (address reuse and dust attacks)", url: "https://bitcoinops.org/en/topics/output-linking/" }
  - { label: "Bitcoin Wiki - Privacy: forced address reuse (sometimes incorrectly called a dust attack; the never-spend / spend-together rule)", url: "https://en.bitcoin.it/wiki/Privacy#Forced_address_reuse" }
  - { label: "Bitcoin Optech Newsletter #391 - Discussion of dust attack mitigations (February 2026)", url: "https://bitcoinops.org/en/newsletters/2026/02/06/#discussion-of-dust-attack-mitigations" }
  - { label: "Bitcoin Core PR #13756 - avoid_reuse wallet flag: a payer could otherwise begin tracking a payee's wallet by regularly peppering a known UTXO with dust outputs (merged June 2019)", url: "https://github.com/bitcoin/bitcoin/pull/13756" }
  - { label: "Bitcoin Core 0.19.0.1 release notes - the avoid_reuse wallet flag, off by default; listunspent gains a reused field (November 2019)", url: "https://bitcoincore.org/en/releases/0.19.0.1/" }
  - { label: "Bitcoin Core source at v31.1 - src/wallet/rpc/spend.cpp line 311: sendtoaddress is the one RPC that asks coin selection to skip dirty coins (confirmed on regtest, 2026-10-20)", url: "https://github.com/bitcoin/bitcoin/blob/v31.1/src/wallet/rpc/spend.cpp#L311" }
  - { label: "Bitcoin Core 0.17.0 release notes - the -avoidpartialspends flag; coins sent to an address after it was used will still be included in future coin selections (2018)", url: "https://bitcoincore.org/en/releases/0.17.0/" }
  - { label: "Bitcoin Core 0.21.0 release notes - partial spend avoidance on by default when it costs no extra fee (-maxapsfee, January 2021)", url: "https://bitcoincore.org/en/releases/0.21.0/" }
  - { label: "Bitcoin Core PR #23065 - persistent parameter for lockunspent, so a locked dust output stays locked across restarts (merged September 2021)", url: "https://github.com/bitcoin/bitcoin/pull/23065" }
  - { label: "Bitcoin Optech - Uneconomical outputs (dust) topic: dust attacks 'involve amounts just barely above the dust limit'", url: "https://bitcoinops.org/en/topics/uneconomical-outputs/" }
  - { label: "Bitcoin Core source - src/policy/policy.cpp, GetDustThreshold: the dust limit is 546 satoshis for a legacy output and 294 for a native SegWit one at the default dust relay rate", url: "https://github.com/bitcoin/bitcoin/blob/master/src/policy/policy.cpp" }
  - { label: "Satoshi Nakamoto - Bitcoin whitepaper (2008): section 2, each owner transfers a coin by digitally signing; section 10, Privacy, transactions with several inputs 'necessarily reveal that their inputs were owned by the same owner', and if the owner of a key is revealed, linking could reveal that owner's other transactions", url: "https://www.learnbitcoin.com/bitcoin.pdf" }
  - { label: "Bitcoin Core 23.0 release notes (April 25, 2022) - lockunspent takes a persistent parameter, so that outputs 'remain locked even after node restarts or crashes'", url: "https://bitcoincore.org/en/releases/23.0/" }
  - { label: "ChainQuery RPC reference - lockunspent: a locked output 'will not be chosen by automatic coin selection'; the persistent option", url: "https://chainquery.com/rpc/lockunspent" }
  - { label: "ChainQuery RPC reference - listunspent: the reused field, present when avoid_reuse is set, marks an output 'sent to an address that was previously spent from'", url: "https://chainquery.com/rpc/listunspent" }
  - { label: "Bitcoin Core - doc/external-signer.md: with a hardware wallet, Bitcoin Core 'constructs a PSBT and prompts your external signer to sign'", url: "https://github.com/bitcoin/bitcoin/blob/master/doc/external-signer.md" }
  - { label: "Matt Corallo, bitcoin-dev - PQC: What is our Goal, Even? (April 19, 2026), cited here only for the name: 'dusting attacks'. LearnBitcoin's archive", url: "https://www.learnbitcoin.com/archive/t/2026/pqc-what-is-our-goal-even-2#m-e09de5d8" }
  - { label: "LearnBitcoin - Use It Once: Why Reusing a Bitcoin Address Is Dangerous (rabbit hole), section Crumbs that follow you: forced address reuse", url: "https://www.learnbitcoin.com/rabbit-hole/address-reuse" }
  - { label: "LearnBitcoin - Privacy on Bitcoin: What Works and What Doesn't (rabbit hole): the common-input heuristic and how clusters get names", url: "https://www.learnbitcoin.com/rabbit-hole/bitcoin-privacy" }
relatedTerms:
  - address-reuse
  - avoid-reuse
  - coin-control
  - discard-threshold
  - dust
  - dust-limit
  - dust-sweeping
  - forced-address-reuse
  - transaction-fee
  - utxo-unspent-transaction-output
  - address-clustering
  - chain-analysis
  - hardware-wallet
liveWidget: ~
---

A dust attack, also called a dusting attack, is an attempt to trace a Bitcoin wallet by sending tiny amounts to addresses it has already used. The crumb cannot take or move your coins. The harm comes later, if your wallet spends the crumb in the same transaction as your other coins, because that shows anyone reading the blockchain that all of those coins have one owner.

## How the attack works

1. The attacker sends a few hundred satoshis, just above the [dust limit](/glossary/dust-limit), to many addresses that have already appeared on the blockchain.
2. Nothing happens yet. The crumb sits in each wallet like any other coin, and some owners never notice it.
3. Later a wallet builds a payment and picks up the crumb as one of its inputs. The [whitepaper](/bitcoin.pdf) said in 2008 that transactions with several inputs "necessarily reveal that their inputs were owned by the same owner", and [chain analysis](/glossary/chain-analysis) software groups those inputs into one cluster.
4. The attacker can now map more of that wallet's coins and the places it pays, and may be able to tie the cluster to a person.

## The name

The Bitcoin Wiki files the tactic under [forced address reuse](/glossary/forced-address-reuse) and says it "is sometimes incorrectly called a dust attack": the crumb is a forced payment to an address you already used, and the damage is the address reuse it coerces, not the dust itself. The popular name stuck anyway, so this entry uses both.

## It only works on a used address

The attack only works against an address that has already been used, and the payoff only comes if you spend the crumb alongside coins the address was not yet linked to. Your unused addresses cannot be targeted at all, which is one more reason to hand out a fresh one for every payment.

## What to do with a crumb

What to do depends on where the crumb landed, and the Wiki splits it in two.

- **On an address you already emptied: never spend it.** Lock it, which some wallets call freezing, and forget it; it is worth little more than the fee anyway. Bitcoin Core's [lockunspent](https://chainquery.com/rpc/lockunspent) gained a `persistent` option in PR #23065, merged 2021 and shipped in 23.0 in 2022, so the lock survives a restart.
- **On an address that still holds your coins: spend it all together.** The next time you spend from that address, spend everything on it, crumb included, in one transaction with no inputs from elsewhere. The crumb then adds no link the address did not already carry.
- **Or burn it.** If you want it gone, a crumb can be spent by itself, entirely to fees, so it never shares a transaction with your other coins.

Whichever you choose, don't sweep small coins you cannot explain into your main wallet.

## What wallets do about it

[Coin control](/glossary/coin-control) is the general tool. It lets you choose which coins a payment spends, so the crumb can be left out, and many wallets let you lock a coin so that it is never picked automatically. Some wallets flag small payments that land on addresses you have already used.

Bitcoin Core has two settings of its own. `-avoidpartialspends` spends all the coins on one address together, the second half of the rule above, and has been on by default whenever it costs no extra fee since 0.21.0 (2021). The other came when Bitcoin Core 0.19.0.1 (2019) added the [avoid_reuse](/glossary/avoid-reuse) wallet flag. The wallet marks every address it has spent from and flags any coins paid to those addresses afterwards as dirty, and `sendtoaddress` skips them by default (Core's other send commands and its GUI do not, as a regtest run on Core 31.1 showed), because, in the words of the pull request, "a payer could otherwise begin tracking a payee's wallet by regularly peppering a known UTXO with dust outputs". It is off by default: set it when you create a wallet ([createwallet](https://chainquery.com/rpc/createwallet), `avoid_reuse`) or later with [setwalletflag](https://chainquery.com/rpc/setwalletflag), and [listunspent](https://chainquery.com/rpc/listunspent) will then mark such coins `reused`.

## Questions people ask

### Can a dust attack steal my bitcoin?

No. The crumb is an ordinary payment to one of your addresses. Receiving it gives the sender no access to your keys, and coins move only when their owner signs with those keys. What it can cost you is privacy, and only if the crumb is later spent together with your other coins.

### What should I do if I receive dust?

Do not spend it along with your other coins. If the address it landed on is empty, lock the crumb and leave it there. If the address still holds coins, spend everything at that address in one transaction, with nothing from any other address.

### How do I tell dust from a real payment?

You cannot see a sender's intent. The signs are a very small amount, a few hundred satoshis, that you were not expecting, on an address that has been used before. Any crumb like that deserves the same handling, whoever sent it.

### Does a hardware wallet protect against a dust attack?

Not by itself. A [hardware wallet](/glossary/hardware-wallet) guards your private keys, and a dust attack never goes after keys. The risk lies in which coins go into a transaction, and the wallet software chooses them before the device is asked to sign. Coin control in that software is the defense.

[Use It Once](/rabbit-hole/address-reuse) explains what a reused address gives away, and [Privacy on Bitcoin](/rabbit-hole/bitcoin-privacy) covers the clustering this attack feeds.

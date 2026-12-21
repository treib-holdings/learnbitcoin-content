---
title: "Custodial Lightning Wallet"
searchTitle: "What Is a Custodial Lightning Wallet? Who Holds the Keys"
searchDescription: "In a custodial Lightning wallet a company runs the node and holds the keys, and you hold a balance. Why they are common, what you give up, and how to leave."
slug: custodial-lightning-wallet
draft: false
updated: "2026-12-21"
shortDefinition: "A Lightning wallet where a company runs the node, holds the keys and channels, and owes you a balance. Easy to start with, but the bitcoin is in its hands."
keyTakeaways:
  - "The company's node makes and receives your payments, and your balance is an entry in its records"
  - "It hides the work Lightning asks of a user: a funded channel, room to receive, being online, watching the blockchain, backups"
  - "The company can freeze or lose what it holds, and it sees every payment you make"
  - "Some wallets keep the keys on your phone and rent only the channel work from a provider, which is a different trade"
  - "It suits pocket money; anything you would miss belongs on keys you hold"
sources:
  - { label: "FinCEN - Application of FinCEN's Regulations to Certain Business Models Involving Convertible Virtual Currencies, guidance FIN-2019-G001 (May 9, 2019), section 4.2: wallets where user funds are controlled by third parties are 'hosted wallets' and wallets where users control the funds are 'unhosted wallets'; a hosted wallet provider is an account-based money transmitter; the owner interacts with the host and not with the payment system, and the host has total independent control over the value; the host must identify, verify and monitor its users", url: "https://www.fincen.gov/system/files/2019-05/FinCEN%20Guidance%20CVC%20FINAL%20508.pdf" }
  - { label: "US Securities and Exchange Commission, Office of Investor Education and Assistance - Crypto Asset Custody Basics for Retail Investors, Investor Bulletin (December 12, 2025): third-party custodians 'manage and control access to your crypto assets' private keys'; 'If the third-party custodian is hacked, shuts down, or goes bankrupt, you may lose access to your crypto assets'; with self-custody you manage the private keys yourself, and many wallets generate a seed phrase to restore them", url: "https://www.investor.gov/introduction-investing/general-resources/news-alerts/alerts-bulletins/investor-bulletins/crypto-asset-custody-basics-retail-investors-investor-bulletin-0" }
  - { label: "Federal Deposit Insurance Corporation - Fact Sheet: What the Public Needs to Know About FDIC Deposit Insurance and Crypto Companies (issued July 28, 2022): 'FDIC insurance does not protect against the default, insolvency, or bankruptcy of any non-bank entity, including crypto custodians, exchanges, brokers, wallet providers, and neobanks'", url: "https://www.fdic.gov/news/fact-sheets/crypto-fact-sheet-7-28-22.pdf" }
  - { label: "BOLT 0 - Introduction and Index (Lightning specification): Lightning works by establishing channels, in which two participants lock up bitcoin on the Bitcoin network, 'spendable only with both their signatures'; a bitcoin transaction creates the channel", url: "https://github.com/lightning/bolts/blob/master/00-introduction.md" }
  - { label: "BOLT 5 - Recommendations for On-chain Transaction Handling (Lightning specification): 'Once a local node has some funds at stake, monitoring the blockchain is required to ensure the remote node does not close unilaterally'", url: "https://github.com/lightning/bolts/blob/master/05-onchain.md" }
  - { label: "Bitcoin Optech - Dual funding (topic page): 'receivers who open a new single funded channel can't use it to receive funds until they've spent funds'", url: "https://bitcoinops.org/en/topics/dual-funding/" }
  - { label: "Bitcoin Optech - Async payments (topic page): on Lightning 'the receiver needs to release a secret at the time a payment is received', which requires sender and receiver to be online at the same time; a node on a mobile phone may be disconnected or running in the background", url: "https://bitcoinops.org/en/topics/async-payments/" }
  - { label: "Bitcoin Optech - Watchtowers (topic page): a watchtower acts when a client's counterparty broadcasts an outdated channel close transaction, which lets clients go offline for significant amounts of time; watchtowers are not entrusted with the funds they monitor", url: "https://bitcoinops.org/en/topics/watchtowers/" }
  - { label: "Bitcoin Optech - Just-In-Time (JIT) channels (topic page): when the first payment is received, a service provider creates a funding transaction and adds the payment to it, 'creating a normal channel'", url: "https://bitcoinops.org/en/topics/jit-channels/" }
  - { label: "bLIP 52 - LSPS2: JIT Channel Negotiation (created December 2, 2024): a JIT channel 'allows a client with no Lightning channels to start receiving on Lightning, and have the cost of their inbound liquidity be deducted from their first received payment'; its trust models, and the client's option to wait for confirmation", url: "https://github.com/lightning/blips/blob/master/blip-0052.md" }
  - { label: "LND documentation - Recovering Funds From lnd (docs/recovery.md): 'Fund recovery for lnd will require two pieces of data', the 24-word cipher seed and the encrypted Static Channel Backup file; for on-chain funds alone the seed is enough", url: "https://github.com/lightningnetwork/lnd/blob/master/docs/recovery.md" }
  - { label: "bitcoin.org - Securing your wallet: exchanges and online wallets 'can be hacked, fail, or freeze access to funds'; if you use a custodial service, choose it carefully; keep only small amounts of bitcoins on a computer or mobile device for everyday use", url: "https://bitcoin.org/en/secure-your-wallet" }
  - { label: "LearnBitcoin - Mt. Gox to FTX: The Custody Graveyard (rabbit hole): seven custodian collapses between 2014 and 2023, from Mt. Gox to FTX; every time, customers were locked out of their money", url: "https://www.learnbitcoin.com/rabbit-hole/mt-gox-ftx-graveyard" }
relatedTerms:
  - bolt
  - bolt-11
  - core-lightning-c-lightning
  - counterparty-risk
  - custodial-wallet
  - lightning-channel
  - lightning-channel-capacity
  - lightning-channel-splicing
  - lightning-network
  - lightning-network-daemon-lnd
  - lightning-node
  - lightning-probe
  - lightning-routing
  - wallet
  - wumbo-channels-lightning
  - self-custody
  - not-your-keys-not-your-coins
  - liquidity
  - kyc-know-your-customer
  - static-channel-backup-scb
  - exchange
liveWidget: ~
---

A custodial Lightning wallet is an app or account in which a company runs the [Lightning](/glossary/lightning-network) node, holds the keys and the payment channels, and keeps a record of what it owes you. You see a balance and can pay and be paid over Lightning, but the bitcoin is in the company's hands. It is the Lightning version of a [custodial wallet](/glossary/custodial-wallet), and the trade is the same: less work for you, in return for trusting the company.

## How it works

The company runs one or more Lightning nodes, with channels it has opened and funded. Your wallet is an account in its records. When you pay an invoice, the company's node sends the payment and lowers your balance. When someone pays you, its node receives the money and raises it.

FinCEN, the US regulator of money transmitters, calls this a hosted wallet. Its guidance of May 9, 2019 says the owner "interacts directly with the host, and not with the payment system," and that the host has "total independent control over the value."

## Why so many Lightning wallets are custodial

An on-chain Bitcoin wallet needs little more than a key. Using Lightning with keys of your own takes more, and a custodian hides all of it.

- **A channel.** Lightning works through channels, and a channel is bitcoin that two parties have "locked up on the Bitcoin network," in the specification's words. That takes an on-chain transaction before the first payment.
- **Room to receive.** A channel you fund yourself starts with all the money on your side. Bitcoin Optech notes that receivers who open one "can't use it to receive funds until they've spent funds." The [liquidity](/glossary/liquidity) entry explains why.
- **Being online.** To be paid over Lightning, the receiver "needs to release a secret at the time a payment is received," so both parties have to be online at once. A phone app left in the background may not be.
- **Watching the blockchain.** A channel partner could try to close the channel with an outdated balance. The specification says that once a node has funds at stake, "monitoring the blockchain is required."
- **Backups.** Seed words alone may not be enough. LND's documentation says recovering funds takes "two pieces of data": the seed and a channel backup file.

## The middle ground

Some wallets keep the keys on your phone and buy the channel work from a service provider. With a just-in-time channel, the provider opens a channel to you when your first payment arrives and takes the cost out of that payment. The result is an ordinary channel, spendable only with both parties' signatures once it has confirmed. You depend on the provider for service, but it does not hold your keys.

## What you give up

- **Control of the money.** The SEC's investor bulletin on custody says third-party custodians "manage and control access to your crypto assets' private keys," and that if one "is hacked, shuts down, or goes bankrupt, you may lose access to your crypto assets." US deposit insurance is no help: the FDIC says it "does not protect against the default, insolvency, or bankruptcy of any non-bank entity," wallet providers included.
- **Privacy.** The company's node makes each payment for you, so it sees the amount and the destination every time. In the United States a hosted wallet provider is a money transmitter, and FinCEN's guidance has it identify, verify and monitor its users ([KYC](/glossary/kyc-know-your-customer)).
- **Permission.** A company that holds the money can delay a payment, refuse it or close the account. The wallet guide at bitcoin.org warns that online wallets "can be hacked, fail, or freeze access to funds."

## Where it fits

A custodial Lightning wallet suits money you would otherwise carry as cash, an amount you could lose without much harm. For anything more, the reasoning behind [self-custody](/glossary/self-custody) applies to a Lightning balance just as it does to coins left on an exchange.

## Questions people ask

### What is a custodial Lightning wallet?

It is a Lightning wallet in which a company holds the bitcoin and runs the node, and you hold an account with a balance. It works like a balance at an exchange, with Lightning payments added.

### What is the difference between custodial and non-custodial Lightning wallets?

In a custodial wallet the company holds the keys and the channels, so it can restore your access, and it can also freeze or lose your money. In a non-custodial wallet the keys are on your own device, and channels, backups and being online fall to you or to software you choose. A quick test: a wallet that holds its own keys normally has you write down a [seed phrase](/glossary/seed-phrase) or make a backup at setup. One that asks only for a login is keeping the keys for you.

### Is my money safe in a custodial Lightning wallet?

It is as safe as the company. If the company is hacked, shuts down or goes bankrupt, you may lose access to what it holds, and deposit insurance does not cover it. The custodians that failed between Mt. Gox and FTX held their customers' coins in the same way.

### Can I move from a custodial Lightning wallet to self-custody later?

Yes. A custodial balance is spent like any other, so you can pay it to an invoice made by a wallet whose keys you hold. That wallet needs a channel with room to receive, which some wallets arrange through a provider when the first payment arrives. If the service offers on-chain withdrawals, you can also send the balance to a Bitcoin wallet of your own.

[Mt. Gox to FTX: The Custody Graveyard](/rabbit-hole/mt-gox-ftx-graveyard) goes through what happened to the customers of failed custodians, and [Lightning Routing](/rabbit-hole/lightning-routing) explains the channels and liquidity that a custodian manages for you.

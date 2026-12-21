---
title: "Counterparty Risk"
searchTitle: "Counterparty Risk: What It Is, With Bitcoin Examples"
searchDescription: "Counterparty risk is the chance the other side of a deal fails to pay or deliver. Examples from banks and exchanges, and what holding your own keys changes."
slug: counterparty-risk
draft: false
updated: "2026-12-21"
shortDefinition: "The risk that whoever owes you money or holds your coins fails to hand them over. Bitcoin held with your own keys has none; coins left with a company do."
keyTakeaways:
  - "It exists whenever what you own is really someone else's promise: a deposit, an exchange balance, a loan"
  - "Bitcoin held with your own keys is nobody's promise, so no company's failure can take it"
  - "Hand the keys to an exchange, a lender or a fund and the risk returns"
  - "The 2022 failures turned customer balances into bankruptcy claims, fixed in dollars at 2022 prices"
  - "Holding your own keys removes the counterparty and leaves you to guard against loss, theft and your own mistakes"
sources:
  - { label: "US DOJ, SDNY - founder of Celsius sentenced to 12 years (May 8, 2025): Celsius halted customer withdrawals on June 12, 2022, when hundreds of thousands of customers had $4.7 billion in inaccessible assets on the platform; it filed for bankruptcy on July 13, 2022", url: "https://www.justice.gov/usao-sdny/pr/founder-celsius-sentenced-12-years-fraud-and-market-manipulation" }
  - { label: "Voyager Digital - first-day declaration of Stephen Ehrlich, In re Voyager Digital Holdings (Bankr. S.D.N.Y. 22-10943), Doc 15 (July 6, 2022): on July 1, 2022 the company froze all withdrawals and trading on its platform; the petition date was July 5, 2022", url: "https://storage.courtlistener.com/recap/gov.uscourts.nysb.312840/gov.uscourts.nysb.312840.15.0.pdf" }
  - { label: "CNBC - BlockFi files for bankruptcy as FTX fallout spreads (November 28, 2022): BlockFi filed for Chapter 11 in the District of New Jersey after the implosion of FTX, listing more than 100,000 creditors", url: "https://www.cnbc.com/2022/11/28/blockfi-files-for-bankruptcy-as-ftx-fallout-spreads.html" }
  - { label: "Kroll, FTX case information: FTX Trading Ltd. and its affiliated debtors filed for Chapter 11 on November 11 and 14, 2022; the plan became effective on January 3, 2025", url: "https://restructuring.ra.kroll.com/FTX/" }
  - { label: "Genesis Global Holdco - first-day declaration of A. Derar Islim, In re Genesis (Bankr. S.D.N.Y. 23-10063), Doc 17 (January 20, 2023): Genesis paused all lending and borrowing on November 16, 2022 and filed for Chapter 11 on January 19, 2023", url: "https://storage.courtlistener.com/recap/gov.uscourts.nysb.314889/gov.uscourts.nysb.314889.17.0.pdf" }
  - { label: "Voyager plan administrator - eighth status report, In re Voyager Digital Holdings (Bankr. S.D.N.Y. 22-10943), Doc 1785 (September 25, 2024): with the second distribution, creditors of Voyager Digital, LLC have received a total of 70% of their allowed claims", url: "https://storage.courtlistener.com/recap/gov.uscourts.nysb.312840/gov.uscourts.nysb.312840.1785.0.pdf" }
  - { label: "Celsius Network - notice of effective date and commencement of distributions, In re Celsius Network (Bankr. S.D.N.Y. 22-10964), Doc 4298 (January 31, 2024): allowed claims were valued as of the petition date, July 13, 2022; the illustrative initial distribution was 57.9% in liquid cryptocurrency plus 14.9% in stock of the new mining company", url: "https://storage.courtlistener.com/recap/gov.uscourts.nysb.312902/gov.uscourts.nysb.312902.4298.0.pdf" }
  - { label: "Celsius Network - notice of commencement of second plan distribution, Doc 7871 (November 27, 2024): with the second distribution, each eligible creditor will have received cash or liquid cryptocurrency equal to about 60.4% of the value of its claims as of the petition date", url: "https://storage.courtlistener.com/recap/gov.uscourts.nysb.312902/gov.uscourts.nysb.312902.7871.0.pdf" }
  - { label: "BlockFi plan administrator - third status report and announcement of planned 100% distribution on customer claims, In re BlockFi (Bankr. D.N.J. 22-19361), Doc 2357 (July 22, 2024): a deal monetizing its claims against FTX is sufficient to fund a distribution of 100% of the allowed dollar amount of all allowed customer claims", url: "https://storage.courtlistener.com/recap/gov.uscourts.njb.1094078/gov.uscourts.njb.1094078.2357.0.pdf" }
  - { label: "In re FTX Trading (D. Del. 22-11068), Doc 7090-1 - Digital Assets Conversion Table (filed February 7, 2024): BTC at $16,871.63", url: "https://restructuring.ra.kroll.com/FTX/ExternalCall-DownloadPDF?id1=MzA1ODIxOA%3D%3D&id2=0" }
  - { label: "In re FTX Trading (D. Del. 22-11068), Doc 36154 - FTX Recovery Trust financial report, Q2 2026 (filed August 17, 2026): the plan became effective January 3, 2025; interest on convenience claims accrued from the petition date through their distribution date, February 18, 2025; as of the July 31, 2026 distribution, all allowed interest-bearing claims had received, or been reserved for, a cumulative recovery of at least 100%", url: "https://restructuring.ra.kroll.com/FTX/ExternalCall-DownloadPDF?id1=NDA5NDM1MQ%3D%3D&id2=0" }
  - { label: "mempool.space API - bitcoin price on February 18, 2025 (about $95,800)", url: "https://mempool.space/api/v1/historical-price?currency=USD&timestamp=1739836800" }
  - { label: "Basel Committee on Banking Supervision - Basel Framework, CRE50.1, Counterparty credit risk definitions and terminology: counterparty credit risk is the risk that the counterparty to a transaction could default before the final settlement of the transaction's cash flows", url: "https://www.bis.org/basel_framework/chapter/CRE/50.htm?inforce=20191215&published=20191215" }
  - { label: "FDIC - Understanding Deposit Insurance: the FDIC insures deposits to at least $250,000 per depositor, per ownership category at each FDIC-insured bank; crypto assets are on its list of what is not covered", url: "https://www.fdic.gov/resources/deposit-insurance/understanding-deposit-insurance" }
  - { label: "Satoshi Nakamoto - Bitcoin: A Peer-to-Peer Electronic Cash System (2008), section 1: an electronic payment system based on cryptographic proof instead of trust, allowing any two willing parties to transact directly with each other without the need for a trusted third party; routine escrow mechanisms could easily be implemented to protect buyers", url: "https://www.learnbitcoin.com/bitcoin.pdf" }
  - { label: "LearnBitcoin - Mt. Gox to FTX: The Custody Graveyard (rabbit hole): self-custody moves the risk, it doesn't erase it; proof of reserves isn't proof that an exchange is solvent, because a company can show the assets it holds while saying nothing about what it owes; treat an exchange like a cash register, not a vault", url: "https://www.learnbitcoin.com/rabbit-hole/mt-gox-ftx-graveyard" }
  - { label: "iShares Bitcoin Trust - prospectus dated January 10, 2024, filed with the SEC under Rule 424(b)(3): the assets of the trust consist primarily of bitcoin held by a custodian on behalf of the trust", url: "https://www.sec.gov/Archives/edgar/data/1980994/000143774924001125/bit20240109_424b3.htm" }
  - { label: "BIP 11 - M-of-N Standard Transactions, by Gavin Andresen (assigned October 18, 2011): three-party escrow between buyer, seller and a dispute agent uses a transaction that needs 2 of 3 signatures", url: "https://github.com/bitcoin/bips/blob/master/bip-0011.mediawiki" }
  - { label: "BIP 199 - Hashed Time-Locked Contract transactions (assigned March 27, 2017): a script that lets one party spend the funds by disclosing the preimage of a hash, and lets the other take them back after a timeout", url: "https://github.com/bitcoin/bips/blob/master/bip-0199.mediawiki" }
  - { label: "Bitcoin Wiki - Atomic swap: two parties who own coins exchange them without having to trust a third party; one side claims by revealing a secret, and each side has a refund transaction it can use after a set number of hours if the process halts", url: "https://en.bitcoin.it/wiki/Atomic_swap" }
relatedTerms:
  - clawback-mechanism
  - covenants
  - custodial-lightning-wallet
  - custodial-wallet
  - escrow
  - escrowed-lightning-channel
  - mining-colocation
  - one-way-peg
  - sidechain
  - self-custody
  - not-your-keys-not-your-coins
  - exchange
  - proof-of-reserves
  - rehypothecation
  - multisig
  - atomic-swap
  - spot-bitcoin-etf
  - mt-gox
  - ftx
  - celsius-genesis-3ac-cluster
  - voyager-digital
  - blockfi
  - volatility
liveWidget: ~
---

Counterparty risk is the chance that the other side of a deal fails to do what it promised: a borrower does not repay, or a company holding your money cannot give it back. It exists whenever the thing you own is really someone else's promise. Bitcoin held with your own keys is nobody's promise, which is why the term comes up so often around Bitcoin.

## Where it comes from

Bank regulators use the term for trading: the Basel rules define it as "the risk that the counterparty to a transaction could default before the final settlement of the transaction's cash flows." In everyday use it is wider, and covers anyone you depend on to hold money, complete a trade or honor a contract.

Bank deposits depend on the bank staying solvent, securities on the broker's integrity, and derivatives on the writer being able to pay. Governments backstop some of this: in the United States the FDIC insures bank deposits to at least $250,000 per depositor at each insured bank. Its list of what is not covered includes crypto assets.

## What Bitcoin changes

The Bitcoin [whitepaper](/bitcoin.pdf) set out to allow payments "without the need for a trusted third party." When you hold the [private keys](/glossary/private-key) to your own BTC, no third party can stop you from spending it, freeze your access, demand permission, or go bankrupt and take it with them.

The promise is narrower than it sounds. Holding your own keys removes the counterparty and leaves you with every way of losing the keys: a bad backup, a fire, a thief. Price swings are a separate matter: see [volatility](/glossary/volatility).

## Where it comes back

You take the risk on again the moment you hand keys to anyone else:

- **Exchange accounts** ([custodial wallets](/glossary/custodial-wallet)) depend on the exchange's solvency, custody practices, and willingness to release your funds.
- **Lending platforms** depend on the platform's ability to recover from defaulting borrowers and avoid being a Ponzi.
- **"Yield" products** depend on someone, somewhere, generating that yield without blowing up.
- **Wrapped or pegged bitcoin on other chains** depends on the bridge custodian or smart contract being honest and uncompromised.
- **Shares in a [spot Bitcoin ETF](/glossary/spot-bitcoin-etf)** are a claim on a fund whose bitcoin is held by a custodian.

## The 2022 stress test

The [2022 contagion](/glossary/celsius-genesis-3ac-cluster) was a real-world stress test. Celsius froze withdrawals in June 2022 and [Voyager](/glossary/voyager-digital) did in July. [BlockFi](/glossary/blockfi) and [FTX](/glossary/ftx) filed for bankruptcy that November, and Genesis, which froze its lending business the same month, filed in January 2023. Billions of dollars of customer balances became bankruptcy claims that took years to pay out.

Customers who had moved BTC into "yield" arrangements got some or all of it back, but on the bankruptcy's terms, not theirs. Voyager's creditors had received 70 percent of their allowed claims by September 2024. Celsius creditors got about 60 percent back in cash and crypto over two distributions in 2024, plus shares in a new mining company. BlockFi announced in 2024 that it would pay customer claims in full, and FTX had paid or set aside 100 percent of every allowed customer claim by July 2026. "In full" meant in dollars, though, and 2022 dollars at that. Claims were fixed as of the day each platform filed: Celsius valued its customers' claims as of July 13, 2022, and FTX's conversion table priced bitcoin at $16,871. FTX's first payouts came in 2025, when bitcoin was trading above $90,000. Customers who held their own keys lost nothing.

That is the meaning of "[not your keys, not your coins](/glossary/not-your-keys-not-your-coins)": a balance at a company is a claim on the company.

## How to reduce it

The direct way is to have no counterparty. Coins in a wallet whose keys you hold cannot be frozen or lent out by anyone else, and [self-custody](/glossary/self-custody) covers what that takes.

Where a go-between is needed, the exposure can be kept small: traders can leave on an exchange only what they are trading. Some deals can be built so that no one party can run off with the coins. In a 2-of-3 [multisig](/glossary/multisig) [escrow](/glossary/escrow), buyer, seller and an agent each hold a key and no one of them can move the coins alone. An [atomic swap](/glossary/atomic-swap) pays out when a secret is revealed and refunds after a deadline if it is not.

[Proof of reserves](/glossary/proof-of-reserves) is weaker than it sounds: it shows what a company holds and says nothing about what it owes.

## Questions people ask

### What is counterparty risk in simple terms?

It is the risk that whoever owes you something does not deliver. If you lend money, deposit it, or leave it in an account, you are relying on the other party to pay it back, and they may not.

### What is an example of counterparty risk?

A bank deposit is the everyday one: the balance is only as good as the bank, which is why governments insure deposits. In Bitcoin the standard example is an exchange balance. FTX filed for bankruptcy in November 2022, and its customers' bitcoin balances became claims priced at $16,871 a bitcoin.

### Does Bitcoin have counterparty risk?

Bitcoin itself does not. A coin you hold with your own keys is not anyone's debt, and there is no issuer or custodian behind it who could fail. The risk appears when someone else holds the keys for you: an exchange, a lender, a fund, or a bridge to another chain.

### How do you reduce counterparty risk?

Depend on fewer promises, and on smaller ones. With bitcoin that means holding the keys yourself for whatever you plan to keep, and leaving with a company only what you are using there.

[Mt. Gox to FTX: The Custody Graveyard](/rabbit-hole/mt-gox-ftx-graveyard) goes through seven custodian failures one at a time. The Journey chapter [Keys: What You Actually Hold](/journey/be-your-own-bank) starts from the beginning.

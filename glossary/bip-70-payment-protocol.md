---
title: "BIP 70 (Payment Protocol)"
searchTitle: "BIP 70: The Payment Protocol, Explained"
searchDescription: "BIP 70 let a merchant send a Bitcoin wallet a signed payment request. How it worked, why Bitcoin Core removed it in 2020, and what does the job now."
slug: bip-70-payment-protocol
draft: false
updated: "2026-12-21"
shortDefinition: "A 2013 standard for signed payment requests between a merchant's server and a wallet. Bitcoin Core supported it from 2014 and removed it in 2020."
keyTakeaways:
  - "Three messages: a signed PaymentRequest from the merchant, a Payment sent back by the wallet, and a PaymentACK in reply"
  - "The merchant was identified by an X.509 certificate, the system that authenticates websites"
  - "Bitcoin Core added it in 0.9.0, made it optional in 0.18.0, left it out by default in 0.19.0.1 and removed it in 0.20.0 (June 3, 2020)"
  - "Plain bitcoin: links (BIP 21, now BIP 321) and Lightning invoices do its job today"
  - "Its header in the BIP repository still reads Deployed, a record of past use"
sources:
  - { label: "BIP 70 - Payment Protocol, by Gavin Andresen and Mike Hearn (assigned July 29, 2013; header status Deployed, read December 21, 2026): three messages, PaymentRequest, Payment and PaymentACK, 'encoded using Google's Protocol Buffers, authenticated using X.509 certificates, and communicated over http/https'; the wallet broadcasts the transaction and posts a Payment message to the merchant's payment_url; X.509 certificates are 'the same system used to authenticate web servers'", url: "https://github.com/bitcoin/bips/blob/master/bip-0070.mediawiki" }
  - { label: "BIP 71 - Payment Protocol MIME types, by Gavin Andresen (assigned July 29, 2013; header status Deployed): the media types of the three messages, such as application/bitcoin-paymentrequest", url: "https://github.com/bitcoin/bips/blob/master/bip-0071.mediawiki" }
  - { label: "BIP 72 - bitcoin: uri extensions for Payment Protocol, by Gavin Andresen (assigned July 29, 2013; header status Deployed): an optional 'r' parameter 'whose value is a URL from which a PaymentRequest message should be fetched'", url: "https://github.com/bitcoin/bips/blob/master/bip-0072.mediawiki" }
  - { label: "BIP 21 - URI Scheme, by Nils Schneider and Matt Corallo (assigned January 29, 2012; header status Closed): a bitcoin: link holds an address and optional amount, label and message; 'This BIP has been superseded and replaced with BIP 321'", url: "https://github.com/bitcoin/bips/blob/master/bip-0021.mediawiki" }
  - { label: "BIP 321 - URI Scheme, by Matt Corallo (assigned November 15, 2024; header status Complete): replaces BIP 21; query keys for Lightning BOLT 11 invoices and BOLT 12 offers; any existing BIP 21 implementation 'should automatically be fully compliant'; its proof-of-payment link must not open in a web browser, 'In order to avoid inadvertently revealing the sender's IP address or other information to the recipient'", url: "https://github.com/bitcoin/bips/blob/master/bip-0321.mediawiki" }
  - { label: "BIP 3 - Updated BIP Process: a BIP may be advanced to Deployed on evidence that it 'is in active use'; 'Once Deployed, the BIP is considered final'; 'A BIP may evolve from Deployed to Closed when it is no longer in active use'", url: "https://github.com/bitcoin/bips/blob/master/bip-0003.md" }
  - { label: "Bitcoin Core - doc/bips.md, BIP 70, 71 and 72: Payment Protocol support in the GUI since v0.9.0; can be disabled at build time since v0.18.0; disabled by default at build time since v0.19.0; 'It has been removed as of v0.20.0'", url: "https://github.com/bitcoin/bitcoin/blob/master/doc/bips.md" }
  - { label: "Bitcoin Core 0.9.1 release notes: 'This is a security update'; 'especially important to upgrade if you currently have version 0.9.0 installed and are using the graphical interface'; OpenSSL upgraded for CVE-2014-0160 ('heartbleed'); no code changes between 0.9.0 and 0.9.1", url: "https://github.com/bitcoin/bitcoin/blob/master/doc/release-notes/release-notes-0.9.1.md" }
  - { label: "bitcoin.org - OpenSSL Heartbleed vulnerability (network alert of April 11, 2014): with the Windows version of the Bitcoin Core GUI and no wallet passphrase, 'it is possible that your wallet could be compromised by clicking on a bitcoin: payment request link'", url: "https://bitcoin.org/en/alert/2014-04-11-heartbleed" }
  - { label: "Bitcoin Core 0.18.0 release notes: a new --disable-bip70 build option; 'As the payment protocol has exposed Bitcoin Core to libssl vulnerabilities in the past, builders who don't need BIP70 support are encouraged to use this option to reduce their exposure to future vulnerabilities'", url: "https://github.com/bitcoin/bitcoin/blob/master/doc/release-notes/release-notes-0.18.0.md" }
  - { label: "Bitcoin Core 0.19.0.1 release notes: BIP 70 support in the GUI is no longer built by default; 'If you want to compile Bitcoin Core with BIP70 support in the GUI, you can pass --enable-bip70 to ./configure'", url: "https://github.com/bitcoin/bitcoin/blob/master/doc/release-notes/release-notes-0.19.0.1.md" }
  - { label: "Bitcoin Core 0.20.0 release notes: 'BIP70 support has been fully removed from Bitcoin Core'; 'OpenSSL is no longer used by Bitcoin Core'", url: "https://github.com/bitcoin/bitcoin/blob/master/doc/release-notes/release-notes-0.20.0.md" }
  - { label: "LearnBitcoin - Bitcoin Dev Archive, Bitcoin Core releases: 0.9.0 dated March 18, 2014; 0.18.0, April 30, 2019; 0.19.0.1, November 18, 2019; 0.20.0, June 3, 2020", url: "https://www.learnbitcoin.com/archive/releases" }
  - { label: "Bitcoin Core - CVE-2024-52918, Crash using malicious BIP72 URI (disclosed July 3, 2024): the URL in the r parameter could point to a very large file, 'for which Bitcoin-Qt would try to allocate enough memory and crash'; reported August 12, 2019; the pull request removing BIP 70 was merged October 26, 2019 and released in 0.20.0", url: "https://bitcoincore.org/en/2024/07/03/disclose-bip70-crash/" }
  - { label: "Bitcoin Core pull request 14451 - Add BIP70 deprecation warning and allow building GUI without BIP70 support (James Hilliard, October 9, 2018): 'BIP70 increases attack surface in multiple ways and is difficult for third party wallets to implement in a secure manner'; 'Very few merchants use the standard BIP70 variant supported by Bitcoin Core'", url: "https://github.com/bitcoin/bitcoin/pull/14451" }
  - { label: "James Hilliard - Decoupling BIP70 Payment Protocol from Wallets (bitcoin-dev list, January 1, 2018, archived): 'Many wallets do not support BIP70 and have no near term intention of doing so'; BIP70 'requires large complex PKI dependencies such as X.509 and TLS support'", url: "https://www.learnbitcoin.com/archive/t/2018/decoupling-bip70-payment-protocol-from-wallets#m-992f330f" }
  - { label: "Thomas Voegtlin - BIP70 is dead. What now? (bitcoin-dev list, February 19, 2021, archived): 'I never liked BIP70. It was too complex, had too many features'; 'LN payment requests are signed, do not require SSL, do not require interactivity'", url: "https://www.learnbitcoin.com/archive/t/2021/bip70-is-dead-what-now#m-8dea54c1" }
  - { label: "BOLT 11 - Invoice Protocol for Lightning Payments: 'If the payment succeeds but there is a later dispute, the payer can prove both the signed offer from the payee and the successful payment'", url: "https://github.com/lightning/bolts/blob/master/11-payment-encoding.md" }
relatedTerms:
  - address
  - bip-bitcoin-improvement-proposal
  - bip-75-payment-protocol-enhancements
  - bitcoin-core
  - transaction
  - transaction-fee
  - lightning-invoice
  - bolt-11
  - merchant-adoption
liveWidget: ~
---

BIP 70 is a 2013 standard, written by Gavin Andresen and Mike Hearn, for a short conversation between a merchant's server and a customer's wallet. The wallet received a signed payment request that named the merchant, sent the finished payment back to the merchant's server, and got an acknowledgment to show the customer. Bitcoin Core supported it from 2014 and removed it in 2020.

## How it worked

Without BIP 70, a web shop shows the customer a Bitcoin address and watches the blockchain for the payment. BIP 70 wrapped three messages around that step:

- **PaymentRequest.** The wallet fetched it from the merchant's server. It said where to pay and how much, and could be signed with the merchant's X.509 certificate, "the same system used to authenticate web servers." A wallet that checked the signature showed the name from the certificate, so that customers would approve a payment to "example.com" and not to a string of 34 characters.
- **Payment.** Once the customer approved, the wallet broadcast the transaction and also posted it to a web address the merchant had named, with an address for refunds.
- **PaymentACK.** The merchant's reply, with a message for the wallet to display.

BIP 71 named the file types of the messages, and BIP 72 added an `r` parameter to the `bitcoin:` link, holding the web address where the wallet should fetch the request.

The BIP gives its aim as "a better customer experience and better security against man-in-the-middle attacks on the payment process." The attack it names swaps the merchant's address for an attacker's before the customer approves.

## Why it fell out of use

The signature rested on the web's certificate system, so a wallet had to carry code for certificates and encrypted connections. James Hilliard put the objection to the developers' mailing list in January 2018: BIP 70 "requires large complex PKI dependencies such as X.509 and TLS support ... which have a large attack surface and poor track record when it comes to vulnerabilities."

Bitcoin Core had met the problem early. Version 0.9.0 added the payment protocol to its graphical wallet in March 2014. The next release, 0.9.1, was a security update for the Heartbleed bug in OpenSSL, and the project's alert of April 11, 2014 warned that on Windows a wallet with no passphrase "could be compromised by clicking on a bitcoin: payment request link."

Adoption was thin too. Hilliard's pull request to Bitcoin Core in October 2018 said that "Very few merchants use the standard BIP70 variant supported by Bitcoin Core."

There was a privacy cost as well: under BIP 70 the wallet connected to the merchant's server, to fetch the request and again to deliver the payment. BIP 321, the current standard for payment links, will not let its own proof-of-payment step open a web address, "In order to avoid inadvertently revealing the sender's IP address or other information to the recipient."

## How Bitcoin Core dropped it

- **0.18.0 (2019).** The wallet could be built without BIP 70, and a BIP 70 link brought up a deprecation warning. The release notes gave the reason: "the payment protocol has exposed Bitcoin Core to libssl vulnerabilities in the past."
- **0.19.0.1 (November 2019).** BIP 70 was left out unless whoever built the software asked for it.
- **0.20.0 (June 3, 2020).** "BIP70 support has been fully removed from Bitcoin Core." The same notes say "OpenSSL is no longer used by Bitcoin Core."

On July 3, 2024 the project disclosed a flaw reported to it in August 2019 (CVE-2024-52918): a BIP 72 link could point the wallet at a very large file, "for which Bitcoin-Qt would try to allocate enough memory and crash." Removing BIP 70 was the fix.

## What replaced it

The plain `bitcoin:` link did. BIP 21, from 2012, set its format: an address with an optional amount, label and message. Its header now reads Closed, because BIP 321 has replaced it. Old links still work under the newer text, and one link can also carry a Lightning invoice or a BOLT 12 offer.

The signed request lives on in Lightning. A [Lightning invoice](/glossary/lightning-invoice) is signed by the node being paid, and paying it leaves the payer with proof of payment. Thomas Voegtlin, writing to the mailing list in February 2021, called BIP 70 "too complex" and noted that "LN payment requests are signed, do not require SSL, do not require interactivity."

## Questions people ask

### Why was BIP 70 removed from Bitcoin Core?

It pulled certificate and encryption code into the wallet, which had exposed the software to vulnerabilities in OpenSSL, and few merchants used it. Support became optional in 0.18.0, was left out by default in 0.19.0.1, and was removed in 0.20.0 on June 3, 2020.

### What replaced the payment protocol?

For on-chain payments, the `bitcoin:` link of BIP 21, now specified in BIP 321. For a signed request and a proof of payment, Lightning invoices.

### Is BIP 70 still used?

Bitcoin Core has not supported it since version 0.20.0. Its header in the BIP repository still reads "Deployed", a label that records that a proposal was shown to be in active use; such a BIP can be moved to Closed "when it is no longer in active use," and BIP 70 has not been. Hilliard wrote in 2018 that "Many wallets do not support BIP70 and have no near term intention of doing so."

### What is the difference between BIP 70 and BIP 21?

BIP 21 is a format for a link or QR code: `bitcoin:`, an address, and optional details such as an amount. BIP 70 was a protocol in which the wallet talked to the merchant's server and checked its certificate. BIP 72 joined them by putting the address of a BIP 70 request inside the link.

[The BIP Process](/rabbit-hole/bip-process) explains labels such as Deployed and Closed. The mailing-list threads about BIP 70 are in the [Bitcoin Dev Archive](/archive/bips/70), and [BIP 75](/glossary/bip-75-payment-protocol-enhancements) was a later extension.

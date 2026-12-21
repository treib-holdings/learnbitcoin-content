---
title: "Greenlist"
searchTitle: "Greenlist: What It Means for Bitcoin Addresses"
searchDescription: "A greenlist is a registry of Bitcoin addresses tied to verified identities. Where the word came from in 2013, why developers objected, and what exists now."
slug: greenlist
draft: false
updated: "2026-12-21"
shortDefinition: "A registry of Bitcoin addresses tied to verified identities, so that a business can deal only with addresses on it. The word dates from a 2013 proposal."
keyTakeaways:
  - "A greenlist names addresses that are approved; a blacklist names addresses to refuse"
  - "The word was a company's trademark before Bitcoin Magazine applied it to a Bitcoin address registry in November 2013"
  - "Developers objected that sorting coins into good and bad destroys fungibility"
  - "Today the US Treasury publishes addresses to block, and Swiss and EU rules make companies check who owns a withdrawal address"
  - "Bitcoin itself has no list: the network does not know or care who owns an address"
sources:
  - { label: "Bitcoin Magazine - Brian Cohen, Obama Initiative Spawns Identity Based Bitcoin Greenlist (November 12, 2013): Chicago-based Payment Pathways' Greenlist is a registered trademark that 'dates back to September 2005 and was first used in commerce in June 2007'; 'While the Greenlist predates Bitcoin, this patent filing incorporates Bitcoin into its features'; quotes the application at length", url: "https://bitcoinmagazine.com/business/obama-initiative-spawns-identity-based-bitcoin-greenlist-1384277984" }
  - { label: "US Patent and Trademark Office - patent application publication US 2013/0282580 A1, Systems and Methods for Extending Identity Attributes and Authentication Factors in an ePayment Address Registry (applicant Payment Pathways, Inc., Chicago; inventors Richard J. O'Brien and Andrew Gallant; filed March 15, 2013; published October 24, 2013), paragraph 0069: where 'an anonymous Bitcoin ePayment address is registered in the Greenlist, Anti-Money Laundering (AML) concerns are alleviated because lawful interceptors now have a mechanism to subpoena records of the Identity Provider that functioned as the registrar' (a scanned PDF)", url: "https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/20130282580" }
  - { label: "Forbes - Kashmir Hill, Sanitizing Bitcoin: This Company Wants To Track 'Clean' Bitcoin Accounts (November 13, 2013; Wayback Machine copy of November 15, 2013): Alex Waters, Matt Mellon and Yifu Guo are launching Coin Validation; 'Their plan is to compile a database of the known identities associated with Bitcoin addresses'; Waters: 'We just want to create an ecosystem of clean addresses' and 'it's simple, straightforward and opt in'", url: "https://web.archive.org/web/20131115134036/http://www.forbes.com/sites/kashmirhill/2013/11/13/sanitizing-bitcoin-coin-validation/" }
  - { label: "Bitcoin Magazine - Vitalik Buterin, Why the Bitcoin Greenlist is Structurally Dangerous to the Bitcoin Ecosystem (November 15, 2013): Coin Validation would maintain 'a Bitcoin greenlist - a database of Bitcoin addresses tied to established identities'; 'Some businesses may then choose to only accept payments from green addresses'; the scheme 'has been met with almost universal disapproval from the Bitcoin community'; known owners 'can be used as anchors to discover other address owners as well'", url: "https://bitcoinmagazine.com/business/why-the-bitcoin-greenlist-is-structurally-dangerous-to-the-bitcoin-ecosystem-1384492133" }
  - { label: "Greg Maxwell (gmaxwell) - BitcoinTalk, reply in the thread 'Yifu now working with famed banking family to help government track addresses' (November 13, 2013): 'If you have good and bad coins, that destroys fungibility, rapidly everyone must screen coins they accept or risk being left holding the bag'", url: "https://bitcointalk.org/index.php?topic=333211.msg3574862#msg3574862" }
  - { label: "Greg Maxwell (gmaxwell) - BitcoinTalk, same thread (November 15, 2013), answering a post that said 'Blacklist the greenlist': 'Whitelisting schemes require you to constantly use whitelisted addresses'", url: "https://bitcointalk.org/index.php?topic=333211.msg3588206#msg3588206" }
  - { label: "Adam Back (adam3us) - BitcoinTalk, Coin Validation misunderstands fungibility and could destroy bitcoin (thread opened November 14, 2013): 'Coin blacklist/whitelistng (just different names for the same trend)'; when fungibility degrades 'the utility of the coin goes down, the cost of using the currency goes up'", url: "https://bitcointalk.org/index.php?topic=333882.msg3584447#msg3584447" }
  - { label: "Greg Maxwell (gmaxwell) - BitcoinTalk, reply in Adam Back's thread (November 15, 2013): because of address reuse, 'white/green/black/red/etc listing addresses is not technologically impossible in our ecosystem today'; to stop such lists the default behavior of nearly everyone has to make them ineffective", url: "https://bitcointalk.org/index.php?topic=333882.msg3588292#msg3588292" }
  - { label: "US Treasury, OFAC - FAQ 562 (released March 19, 2018): 'OFAC may add digital currency addresses to the SDN List to alert the public of specific digital currency identifiers associated with a blocked person'", url: "https://ofac.treasury.gov/faqs/562" }
  - { label: "FINMA (Swiss Financial Market Supervisory Authority) - Guidance 02/2019, Payments on the blockchain (August 26, 2019): while a supervised institution cannot send and receive the required payment information, transactions 'are only permitted from and to external wallets if these belong to one of the institution's own customers'; ownership 'must be proven using suitable technical means'; a third party's wallet only after the institution has verified that party's identity", url: "https://www.finma.ch/en/~/media/finma/dokumente/dokumentencenter/myfinma/4dokumentation/finma-aufsichtsmitteilungen/20190826-finma-aufsichtsmitteilung-02-2019.pdf" }
  - { label: "Regulation (EU) 2023/1113 of the European Parliament and of the Council of May 31, 2023 on information accompanying transfers of funds and certain crypto-assets, Article 14(5): for a transfer of more than EUR 1,000 to a self-hosted address the provider 'shall take adequate measures to assess whether that address is owned or controlled by the originator'; Article 40: 'It shall apply from 30 December 2024'", url: "https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32023R1113" }
  - { label: "New York State Department of Financial Services - Industry Letter, General Framework for Greenlisted Coins (September 18, 2023): licensed entities 'do not need the Department's prior approval to list coins included on the Greenlist'; DFS may 'add any coin to the Greenlist; remove any coin from the Greenlist'", url: "https://www.dfs.ny.gov/industry_guidance/industry_letters/il20230918_gen_framework_greenlisted_coins" }
  - { label: "New York State Department of Financial Services - Virtual Currency Business Licensing, section Greenlisted Coins (read December 21, 2026): the table of coins on the Greenlist begins with Bitcoin (BTC)", url: "https://www.dfs.ny.gov/apps_and_licensing/virtual_currency_businesses" }
relatedTerms:
  - address-reuse
  - aml-anti-money-laundering
  - bitlicense
  - fincen
  - kyc-know-your-customer
  - fungibility
  - chain-analysis
  - custodial-wallet
liveWidget: ~
---

A greenlist is a registry of Bitcoin addresses whose owners have proved who they are, kept so that a business can choose to deal only with addresses on it. It is the reverse of a blacklist, which names addresses to refuse. In Bitcoin the word dates from a proposal of November 2013 that developers and users rejected. Bitcoin itself has no such list: the network does not know or care who owns an address.

## Where the word comes from

Greenlist was a trademark before it was a Bitcoin term. Payment Pathways, a Chicago company, used it for a registry that tied payment addresses to identities checked by banks. A patent application the company filed on March 15, 2013 extended the registry to Bitcoin: "a registrant may wish to include a Bitcoin address." Where an address was registered, it said, money-laundering concerns "are alleviated because lawful interceptors now have a mechanism to subpoena records of the Identity Provider that functioned as the registrar of the Bitcoin ePayment address." Bitcoin Magazine wrote about the application on November 12, 2013 under the headline "Obama Initiative Spawns Identity Based Bitcoin Greenlist."

A day later Forbes reported that three businessmen were launching a company called Coin Validation. Their plan was "to compile a database of the known identities associated with Bitcoin addresses." One of the founders, Alex Waters, told the magazine: "We just want to create an ecosystem of clean addresses." On November 15 Vitalik Buterin, writing in Bitcoin Magazine, called that database a Bitcoin "greenlist" and described its use: a business could accept payments only from "green addresses", and so show regulators that it took no money from unknown senders.

## Why developers objected

Buterin reported that the scheme "has been met with almost universal disapproval from the Bitcoin community."

The main objection was [fungibility](/glossary/fungibility), the property that one coin is as good as any other. Greg Maxwell, a Bitcoin developer, wrote on BitcoinTalk on the day of the Forbes article: "If you have 'good' and 'bad' coins, that destroys fungibility, rapidly everyone must screen coins they accept or risk being left holding the bag." Adam Back called blacklisting and whitelisting "just different names for the same trend." Once people are afraid of accepting the wrong coins, he wrote, "the utility of the coin goes down, the cost of using the currency goes up."

Waters had called the system "opt in." Buterin answered that a working greenlist would make it "much more attractive for governments to mandate" one, and noted that Waters himself expected "every user who wants to do business in the U.S." to end up with a registered address.

Privacy was the other objection. Buterin wrote that once even a few owners are known, their addresses become anchors for working out who owns others. A registry would expose people who never joined it.

Maxwell pointed to the weak spot of any such list. "Whitelisting schemes require you to constantly use whitelisted addresses," he wrote. He argued that if a fresh address for every payment became everyone's default, lists of addresses would stop working. That habit is the subject of [address reuse](/glossary/address-reuse).

## What exists today

None of the rules below uses the word greenlist for addresses, and the first is a blacklist.

- **Lists of addresses to block.** Under guidance released on March 19, 2018, the US Treasury's sanctions office "may add digital currency addresses to the SDN List," its list of blocked persons.
- **Checks on who owns an address.** The Swiss regulator FINMA said on August 26, 2019 that, while a firm it supervises cannot pass along the required payment information, it may send to or receive from an outside wallet only if the wallet belongs "to one of the institution's own customers" or to a third party it has identified, with ownership of the wallet proven. An EU regulation that has applied since December 30, 2024 tells a provider sending more than EUR 1,000 to a self-hosted address to "take adequate measures to assess whether that address is owned or controlled by the originator."
- **New York's Greenlist.** This is a different thing with the same name. The state's financial regulator keeps a list of coins, not addresses, that the companies it supervises may offer without its prior approval. Bitcoin is on it.

All of this happens outside Bitcoin. The lists are applied where coins are bought, sold and held for customers, and the network itself has no list of any color.

## Questions people ask

### What is a greenlist in Bitcoin?

It is a registry of Bitcoin addresses tied to verified identities, which a business could use to accept payments only from known senders. The name was given in November 2013 to a database proposed by a company called Coin Validation, and the proposal met wide opposition.

### Is there an official list of approved Bitcoin addresses?

Bitcoin has none. The US Treasury's list names addresses to block. The Swiss and EU rules described above have each company check its own customers' addresses, case by case.

### What is the difference between a greenlist, a whitelist and a blacklist?

A blacklist names what to refuse and lets everything else through. A whitelist or greenlist names what is allowed and refuses the rest. In the 2013 argument the colors ran together: Maxwell wrote of "white/green/black/red/etc listing addresses."

### What is New York's Greenlist?

It is a list, kept by the New York State Department of Financial Services, of coins that the virtual currency companies it supervises may offer without separate approval. It covers coins, not addresses, and Bitcoin is on it. The department can add or remove a coin at any time. Its license for such companies is the [BitLicense](/glossary/bitlicense).

[Privacy on Bitcoin](/rabbit-hole/bitcoin-privacy) shows how exchanges score coins by their history today, and [Use It Once](/rabbit-hole/address-reuse) explains why a fresh address for every payment matters.

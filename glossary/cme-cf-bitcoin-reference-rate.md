---
title: "CME CF Bitcoin Reference Rate"
searchTitle: "CME CF Bitcoin Reference Rate (BRR): How It Is Calculated"
searchDescription: "The CME CF Bitcoin Reference Rate is a once-a-day dollar price for bitcoin. How it is calculated, when it is published, and which futures and funds use it."
slug: cme-cf-bitcoin-reference-rate
linkText:
  - "CME CF Bitcoin Reference Rate"
draft: false
published: "2026-06-15"
updated: "2026-12-21"
shortDefinition: "A once-a-day dollar price for bitcoin, built from an hour of trades on several exchanges. CME futures settle to it; some US spot ETFs use a New York variant."
keyTakeaways:
  - "Published once a day, every day of the year, for 4:00 PM London time, from the trades of the hour before"
  - "The hour is cut into 12 five-minute partitions; the rate is the plain average of each partition's volume-weighted median price"
  - "Final settlement price for CME Bitcoin futures; a 4:00 PM New York variant (BRRNY) is the NAV benchmark for several US spot Bitcoin ETFs"
  - "Calculated from a constituent exchange list (as of August 2026: Bitstamp, Bullish, Coinbase, Crypto.com, Gemini, Kraken, LMAX Digital)"
  - "A benchmark run by a company under UK regulation; Bitcoin itself has no official price"
sources:
  - { label: "CF Benchmarks - CME CF Reference Rates Methodology Guide (version 17.4, August 24, 2026): BRR and BRRNY windows, 12 five-minute partitions, volume-weighted medians; published once per day, every day of the year, between 4:00 and 4:30 p.m. London time; an exchange whose median is more than 5% from the median of all exchanges is disregarded that day; a restatement only before 23:59:59 London time and above 0.10%; an Asia Pacific variant for 4:00 p.m. Hong Kong time; New York variants added in version 11.0 of February 28, 2022", url: "https://docs.cfbenchmarks.com/CME%20CF%20Reference%20Rates%20Methodology.pdf" }
  - { label: "CF Benchmarks - CME CF Constituent Exchanges list (version 13.7, August 24, 2026): BRR constituents, additions and suspensions, Payward group disclosure; CF Benchmarks is authorised by the UK Financial Conduct Authority as a registered Benchmark Administrator", url: "https://docs.cfbenchmarks.com/CME%20CF%20Constituent%20Exchanges.pdf" }
  - { label: "SEC notice on the Teucrium Bitcoin Futures Fund (Federal Register, August 11, 2021): CME Bitcoin futures expire on the last Friday of the month and settle to the BRR at 4:00 PM London", url: "https://www.govinfo.gov/content/pkg/FR-2021-08-11/pdf/2021-17078.pdf" }
  - { label: "iShares Bitcoin Trust ETF - Form 10-K for 2025: bitcoin valued with the CME CF Bitcoin Reference Rate - New York Variant, 3:00-4:00 PM ET window; the digital asset market is a 24-hour marketplace", url: "https://www.sec.gov/Archives/edgar/data/1980994/000143774926006058/bit20251231_10k.htm" }
  - { label: "Chicago Mercantile Exchange Inc. - CFTC Regulation 40.2(a) certification, initial listing of the Bitcoin Futures contract, Submission No. 17-417 (December 1, 2017, filed with and hosted by the CFTC): trading effective Sunday, December 17, 2017, for trade date of Monday, December 18, 2017; the BRR, published since November 2016, was calculated by Crypto Facilities and governed by an oversight committee; six constituent exchanges at the time, two of them suspended, with Bitstamp, GDAX, itBit and Kraken contributing; the criteria for a constituent exchange", url: "https://www.cftc.gov/sites/default/files/filings/ptc/17/12/ptc120117cmedcm001.pdf" }
  - { label: "CME Rulebook, Chapter 350, Bitcoin Futures (Wayback Machine copy of July 1, 2024): each futures contract shall be valued at 5 bitcoin as defined by the CME CF Bitcoin Reference Rate; trading terminates at 4 p.m. London time on the last Friday of the contract month; delivery shall be by cash settlement; the Final Settlement Price is the BRR published at 4 p.m. London time on the Last Trade Date", url: "https://web.archive.org/web/20240701102721id_/https://www.cmegroup.com/content/dam/cmegroup/rulebook/CME/IV/350/350.pdf" }
  - { label: "CF Benchmarks - CME CF Constituent Exchange Criteria (version 8.5, May 11, 2026): trading venues are approved by the Oversight Committee; a venue's volume in the observation window must exceed 3%; it must have processes to identify and impede illegal, unfair or manipulative trading practices and comply with applicable law and regulation", url: "https://docs.cfbenchmarks.com/CME%20CF%20Constituent%20Exchanges%20Criteria.pdf" }
  - { label: "CF Benchmarks - CME CF Real Time Indices Methodology Guide (version 17.0, September 21, 2026): the real time indices, the BRTI among them, are calculated in real time from the order books of the constituent exchanges, as opposed to trade data", url: "https://docs.cfbenchmarks.com/CME%20CF%20Real%20Time%20Indices%20Methodology.pdf" }
  - { label: "Fidelity Wise Origin Bitcoin Fund - Form 10-K for 2025: a US spot bitcoin fund that uses a different benchmark, the Fidelity Bitcoin Reference Rate", url: "https://www.sec.gov/Archives/edgar/data/1852317/000119312526071484/ck0001852317-20251231.htm" }
  - { label: "SEC - Order approving the first eleven spot bitcoin ETPs (Release 34-99306, January 10, 2024)", url: "https://www.sec.gov/files/rules/sro/nysearca/2024/34-99306.pdf" }
relatedTerms:
  - spot-bitcoin-etf
  - nav-net-asset-value
  - futures
  - price-discovery
  - exchange
  - liquidity
  - clearing-price
  - tracking-error
liveWidget: ~
---

The CME CF Bitcoin Reference Rate (BRR) is a US dollar price for one bitcoin, published once a day as of 4:00 PM London time. A London company, CF Benchmarks, calculates it from an hour of trades on a short list of bitcoin [exchanges](/glossary/exchange). It gives regulated products one agreed price to settle against: the bitcoin [futures](/glossary/futures) listed by the Chicago Mercantile Exchange (CME) settle to it, and a sister rate for 4:00 PM New York time values several US [spot Bitcoin ETFs](/glossary/spot-bitcoin-etf).

## The method, step by step

Bitcoin markets run around the clock, and prices differ from one exchange to the next, so bitcoin has no closing price of its own. The BRR builds one from the hour before 4:00 PM in London. The steps below are from the methodology guide dated August 24, 2026:

1. Every trade of bitcoin for US dollars on the listed exchanges between 3:00 and 4:00 PM goes into one list, with its price and size.
2. The hour is cut into 12 partitions of five minutes each.
3. For each partition, the method takes the volume-weighted median price: the price that splits the traded volume in half.
4. The BRR is the plain average of those 12 medians.

The guide gives its reasons. Each partition counts equally, so a single large trade or cluster of trades in one partition has only a limited effect on the result. A median is less swayed than an average by extreme prices on one exchange. Equal weighting also lets a trader match the rate by spreading an order evenly across the 12 partitions.

As a check on the inputs, if one exchange's median price for the hour is more than 5% away from the median across all of them, its trades are left out that day.

## When it is published

The rate comes out once per day, every day of the year including weekends and holidays, between 4:00 and 4:30 PM London time. A calculation error can be corrected until 23:59:59 London time that day, and only if the correction moves the rate by more than 0.10%. After that the number is final.

- **November 14, 2016.** BRR launched, alongside the BRTI (Real-Time Index).
- **December 17, 2017.** CME's cash-settled bitcoin futures opened for trading that Sunday, for the trade date of Monday, December 18. The reference rate had been published every day for 13 months before the first contract traded.
- **February 2022.** CF Benchmarks added the New York variant.
- **January 10, 2024.** The SEC approved the first eleven US spot Bitcoin ETFs. Several of them, including the iShares Bitcoin Trust, value their BTC with the New York variant (BRRNY) at 4:00 PM New York time rather than with the London BRR.

## The exchanges behind it

Constituent exchanges (as of the August 24, 2026 list):

- Bitstamp
- Bullish (added December 2024)
- Coinbase
- Crypto.com (added March 2025)
- Gemini
- Kraken
- LMAX Digital

itBit, a constituent since the 2016 launch, was suspended in July 2026. The list has changed before: when CME certified its futures on December 1, 2017, two of the six constituents were suspended and four were contributing.

An oversight committee approves each exchange against published criteria. An exchange has to account for more than 3% of the trading the rate would draw on, have processes to identify and impede manipulative trading, and comply with the laws that apply to it.

CF Benchmarks is authorized by the UK Financial Conduct Authority as a benchmark administrator. It is part of the Payward, Inc. group of companies, and Payward owns and runs the Kraken exchange, one of the constituents.

## What the BRR is not

The BRR is a constructed price. It draws on seven exchanges out of the many where bitcoin trades and on one hour of the day, so what a person pays on any exchange at any moment will differ from it.

It is also a company's product. An administrator sets the method and a committee picks the exchanges. The administrator says it uses no expert judgment day to day and reserves it for extraordinary circumstances. Bitcoin itself has no administrator and no official price.

The BRTI, its companion, is a real-time index calculated from the exchanges' order books, where the BRR uses completed trades.

## Questions people ask

### How is the BRR calculated?

From one hour of bitcoin-for-dollar trades on its constituent exchanges, 3:00 to 4:00 PM London time. The hour is split into 12 five-minute partitions, a volume-weighted median price is taken for each, and the BRR is the equally weighted average of the 12.

### When is the BRR published?

Once a day, every day of the year, between 4:00 and 4:30 PM London time. Under CME's rulebook, the BRR published at 4 PM London time on a contract's last trading day is that contract's final settlement price.

### What is the New York variant?

BRRNY is the same calculation run on trades from 3:00 to 4:00 PM New York time. US funds value their holdings after 4:00 PM in New York, by which time the London rate is hours old. A third variant does the same for 4:00 PM Hong Kong time.

### Which funds and futures use it?

CME's bitcoin futures: each contract is valued at 5 bitcoin as defined by the BRR, stops trading at 4 PM London time on the last Friday of its month, and is settled in cash at that day's rate. Daily settlement prices come from trading in the futures themselves. Several US spot Bitcoin ETFs use the New York variant for their daily [net asset value](/glossary/nav-net-asset-value), and others use different benchmarks. A fund names its benchmark in its prospectus and annual report.

The rate says what a bitcoin cost in dollars at one moment of the day. It plays no part in how a bitcoin payment settles, which the Journey chapter [How a Payment Works](/journey/how-bitcoin-works) walks through.

---
title: "Volatility"
searchTitle: "Bitcoin Volatility: How It Is Measured, Why It Is High"
searchDescription: "Volatility is how much a price moves. How bitcoin's is measured, why it runs higher than stocks or gold, and how it has changed since 2011."
slug: volatility
draft: false
updated: "2026-12-21"
shortDefinition: "How much and how fast a price moves. Bitcoin's price swings more than gold or a stock index, though less than in its early years."
keyTakeaways:
  - "Measured as the standard deviation of daily price changes, scaled up to a year"
  - "Bitcoin's supply is fixed in advance, so a change in demand shows up in the price"
  - "About 84% a year in 2018 and about 46% in 2026 through early October: lower, and still above stocks and gold"
  - "Six falls of more than half from a record high between 2011 and 2022"
  - "Volatility is one kind of risk among several, and it counts moves up as well as down"
sources:
  - { label: "mempool.space - genesis block 0, mined January 3, 2009", url: "https://mempool.space/block/000000000019d6689c085ae165831e934ff763ae46a2a6c172b3f1b60a8ce26f" }
  - { label: "CoinDesk - Bitcoin's volatility has plunged, but extreme price swings are more frequent than in 2018 (October 10, 2026): about 46% annualized in 2026, 84% in 2018, roughly 47% since 2024", url: "https://www.coindesk.com/markets/2026/10/09/bitcoin-s-volatility-has-plunged-but-extreme-price-swings-are-more-frequent-than-in-2018" }
  - { label: "Cboe - S&P 500 index daily closes (annualized volatility of daily returns, January 2024 to October 9, 2026: about 15%)", url: "https://cdn-api.cboe.com/api/global/us_indices/daily_prices/SPX_History.csv" }
  - { label: "Cboe - Gold ETF Volatility Index (GVZ) daily closes (averaged about 21 from January 2024 to October 9, 2026)", url: "https://cdn-api.cboe.com/api/global/us_indices/daily_prices/GVZ_History.csv" }
  - { label: "IMF Blog - Crypto prices move more in sync with stocks (January 11, 2022): bitcoin and S&P 500 returns correlated 0.01 in 2017-19, 0.36 in 2020-21", url: "https://www.imf.org/en/Blogs/Articles/2022/01/11/crypto-prices-move-more-in-sync-with-stocks-posing-new-risks" }
  - { label: "mempool.space API - bitcoin price history (weekly before 2023): falls of about 79% from December 2017 to January 2019, 76% from October 2021 to November 2022, and 67% from the record of October 6, 2025 ($126,099) to December 5, 2026 ($41,346), read December 21, 2026", url: "https://mempool.space/api/v1/historical-price?currency=USD" }
  - { label: "Brad Barber and Terrance Odean - Trading Is Hazardous to Your Wealth (Journal of Finance, April 2000): the most active households earned 11.4% a year against 17.9% for the market, 1991-1996", url: "https://faculty.haas.berkeley.edu/odean/papers%20current%20versions/individual_investor_performance_final.pdf" }
  - { label: "Cboe Global Indices - Cboe Realized Volatility Index Series methodology (version 2.0, last revised August 5, 2024): the indices measure the annualized standard deviation in the daily price return of an underlying over a specific period; the formula scales the daily figure with 252, the number of trading days in its 12-month window", url: "https://cdn.cboe.com/resources/indices/documents/RVOL_Methodology.pdf" }
  - { label: "Cboe Global Indices - Cboe Volatility Index (VIX) methodology: the index was originally designed to measure the market's expectation of 30-day volatility implied by option prices", url: "https://cdn.cboe.com/api/global/us_indices/governance/Volatility_Index_Methodology_Cboe_Volatility_Index.pdf" }
  - { label: "Coin Metrics - BTC daily reference price since July 18, 2010 (this entry's arithmetic on it: the standard deviation of daily changes was about 2.2% in 2025, or 42% annualized over 365 days, against about 172% for 2011 and 149% for 2013; six falls of more than half from a record high between 2011 and 2022, among them 92.7% from June 8 to November 18, 2011, 83.8% from December 16, 2017 to December 15, 2018 and 76.7% from November 8, 2021 to November 9, 2022, each followed by a new record)", url: "https://community-api.coinmetrics.io/v4/timeseries/asset-metrics?assets=btc&metrics=PriceUSD&frequency=1d&start_time=2010-07-18&page_size=10000" }
  - { label: "Bitcoin Core - src/validation.cpp, GetBlockSubsidy: the subsidy depends only on the block height and 'is cut in half every 210,000 blocks which will occur approximately every 4 years'", url: "https://github.com/bitcoin/bitcoin/blob/master/src/validation.cpp" }
  - { label: "Bank for International Settlements - Annual Economic Report 2018, chapter V, Cryptocurrencies: looking beyond the hype (June 24, 2018): a supply predetermined by a protocol cannot be supplied elastically, so any fluctuation in demand translates into changes in valuation; there is no central agent with the obligation or the incentives to stabilise the value of the currency", url: "https://www.bis.org/publications/aer-2018/cryptocurrencies-looking-beyond-hype" }
  - { label: "US Securities and Exchange Commission - Release No. 34-99306, order approving the listing of spot bitcoin exchange-traded products (January 10, 2024), footnote 36: the spot bitcoin market has grown since 2009 into a 24-hour, global marketplace, unregulated and fragmented", url: "https://www.sec.gov/files/rules/sro/nysearca/2024/34-99306.pdf" }
  - { label: "US Securities and Exchange Commission, Investor.gov - Stock Market Circuit Breakers: a cross-market trading halt can be triggered when the S&P 500 falls 7%, 13% or 20% in a single day; regular trading hours run from 9:30 am to 4:00 pm Eastern", url: "https://www.investor.gov/introduction-investing/investing-basics/glossary/stock-market-circuit-breakers" }
  - { label: "US Securities and Exchange Commission, Investor.gov - What is Risk?: risk is the degree of uncertainty and/or potential financial loss inherent in an investment decision; volatility risk is listed beside business, inflation, interest rate and liquidity risk", url: "https://www.investor.gov/introduction-investing/investing-basics/what-risk" }
  - { label: "Nobel Prize outreach - The Prize in Economic Sciences 2003, popular information: volatility is measured with the standard deviation of returns and varies over time; large changes, upwards or downwards, are often followed by further large fluctuations", url: "https://www.nobelprize.org/prizes/economic-sciences/2003/popular-information/" }
relatedTerms:
  - bear-market
  - bull-market
  - dca-dollar-cost-averaging
  - exchange
  - fiat
  - futures
  - hodl
  - hodl-waves
  - market-capitalization
  - market-depth
  - merchant-adoption
  - minsky-moment
  - paper-hands
  - price-discovery
  - price-floor-btc
  - price-slippage
  - counterparty-risk
  - liquidity
liveWidget: ~
---

Volatility is how much, and how fast, a price moves. A volatile asset swings widely from one day to the next, and a stable one barely moves. Bitcoin's price is volatile: by any conventional measure it moves more than gold or the major stock indexes, though far less than in its early years.

## How volatility is measured

The usual yardstick is the standard deviation of daily price changes, scaled up to a year. Cboe, the US options exchange, describes its own indexes of this kind as "measuring the annualized standard deviation in the daily price return." The scaling multiplies the daily figure by the square root of the number of trading days in a year: 252 in Cboe's formula for stocks, and 365 for bitcoin, which has a price every day.

In 2025 the standard deviation of bitcoin's daily price changes was about 2.2%, worked out from Coin Metrics' daily prices. Multiplied by the square root of 365, that is about 42% a year.

Figures like these are realized volatility, a record of what happened. Implied volatility is read from options prices and shows the swings the market expects.

## How bitcoin compares

Volatility is usually quoted as an annualized percentage. A CoinDesk analysis in October 2026 put bitcoin's at about 46% for 2026 through early October, and roughly 47% since the start of 2024, close to Nvidia's stock. Over the same stretch from January 2024, the S&P 500 index ran at about 15%, and Cboe's gold volatility index, which tracks the swings options traders expect in gold, averaged about 21%.

An IMF study found that bitcoin's returns had almost no link to the S&P 500's in 2017-2019 (a correlation of 0.01). In 2020-2021 the figure rose to 0.36, and the two moved more in step.

## Why bitcoin's price moves so much

**The supply cannot respond.** New bitcoin is issued on a schedule written into the software, "cut in half every 210,000 blocks" whatever the price. The Bank for International Settlements, writing as a critic in 2018, spelled out what follows: a supply set by a protocol cannot be "supplied elastically", so "any fluctuation in demand translates into changes in valuation."

**Nobody steps in.** A central bank can adjust the supply of its currency to steady its value. Bitcoin, in the BIS's words, has "no central agent with the obligation or the incentives to stabilise the value of the currency."

**The market never closes.** The SEC has called bitcoin's spot market "a 24-hour, global marketplace." US stock markets close each afternoon, and circuit breakers can halt all trading when the S&P 500 falls 7%, 13% or 20% in a day.

**Borrowed money.** Some of the larger falls are [Minsky moments](/glossary/minsky-moment), leverage cascades where futures positions and lending exposures are liquidated together.

**It is still being priced.** Bitcoin has existed only since January 2009, and markets are still working out, through [price discovery](/glossary/price-discovery), what a fixed-supply, permissionless monetary asset is worth in a world that did not have one before.

## How it has changed

Volatility has been falling for years as market depth and institutional participation have grown. By the measure above, on Coin Metrics' daily prices, it was roughly 170% for 2011 and 150% for 2013. CoinDesk measured 84% for 2018, against about 46% for 2026 through early October. Big one-day jolts have not gone away, though. By early October 2026, CoinDesk had counted 10 days that year with moves of at least three times recent volatility, more than in all of 2018.

Deep falls are part of the record too. Between 2011 and 2022 the price fell by more than half from a record high six times: by 93% in 2011, and later by 84% from December 2017 to December 2018 and by 77% from November 2021 to November 2022. A new record followed each of the six. A seventh fall began after the record of October 6, 2025: by December 5, 2026, the price was 67% below it. The earlier recoveries describe the past and promise nothing about this fall or any later one.

## What to watch out for

On trading the swings, the best-known evidence comes from stocks. In a classic study of 66,465 US households investing in stocks from 1991 to 1996, the ones that traded most earned 11.4% a year, against 17.9% for the market. [DCA](/glossary/dca-dollar-cost-averaging) is how people who have already decided to buy avoid trying to time the volatility. Whether to buy at all is yours to decide.

None of this touches the network, which issues new coins on the same schedule at any price. Holding through the swings has a name in Bitcoin culture, [HODL](/glossary/hodl).

## Questions people ask

### Why is Bitcoin so volatile?

Mostly because its supply is fixed in advance. When demand rises or falls, no issuer adds or removes coins to steady the price, so the whole change lands on the price. A market that never closes and traders using borrowed money add to the swings.

### How is volatility measured?

As the standard deviation of daily price changes over a period, scaled up to a year. For bitcoin in 2025 that came to about 42%.

### Has Bitcoin's volatility changed over time?

It has fallen. Measured the same way, it was roughly 170% for 2011, 84% for 2018 and 42% for 2025. It is still well above that of stocks or gold.

### Is volatility the same as risk?

No. Volatility measures how much a price moves, and it counts moves up as well as down. Risk is wider: the SEC's guide for investors defines it as "the degree of uncertainty and/or potential financial loss inherent in an investment decision" and lists volatility as one kind among several. For a bitcoin holder the others include a custodian failing ([counterparty risk](/glossary/counterparty-risk)) and lost keys.

The Journey chapter [Fair Questions](/journey/fair-questions) takes up why bitcoin is worth anything and why its price falls. [Rat Poison, Tulips and a Pet Rock](/rabbit-hole/bitcoin-is-dead) goes through what critics said at each crash and what the price did next.

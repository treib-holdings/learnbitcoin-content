---
title: "Fee Estimation"
searchTitle: "Bitcoin Fee Estimation: How a Fee Estimator Picks a Rate"
searchDescription: "Fee estimation predicts the fee rate a Bitcoin transaction needs to confirm within a target number of blocks. How estimators work, and why they sometimes miss."
slug: fee-estimation
draft: false
updated: "2026-12-21"
shortDefinition: "Predicting the fee rate, in sat/vB, that a transaction needs in order to confirm within a chosen number of blocks. It is a forecast from recent data."
keyTakeaways:
  - "An estimate answers one question: what fee rate should confirm within this many blocks"
  - "Bitcoin Core's estimator learns from how long past transactions at each fee rate took to confirm"
  - "Other estimators read the transactions waiting in the mempool at this moment"
  - "No estimator knows what will be broadcast next or when the next block will come, so estimates miss"
  - "A fee that turns out too low can be raised afterwards with fee bumping"
sources:
  - { label: "mempool.space source - fee-api.ts (recommended fees come from the medians of the projected next blocks: fastestFee, halfHourFee, hourFee, economyFee, with minimumFee taken from the mempool's minimum fee)", url: "https://github.com/mempool/mempool/blob/master/backend/src/api/fee-api.ts" }
  - { label: "Bitcoin Core 31 - policy/fees/block_policy_estimator.h (groups transactions into fee rate buckets and tracks how many blocks they take to be mined after entering the mempool; MIN_BUCKET_FEERATE 100 sat/kvB; buckets spaced by a factor of 1.05; starting from the highest bucket, the last one in which a sufficiently high percentage confirmed in time gives the estimate; three sets of records with half-lives of 18 blocks or about 3 hours, 144 blocks or about 1 day and 1008 blocks or about 1 week, tracking confirm delays up to 12, 48 and 1008 blocks; success thresholds of 60%, 85% and 95%; only transactions the node saw enter its mempool are counted; a saved estimates file more than 60 hours old is not read, 'as fee estimates are based on historical data and may be inaccurate if network activity has changed')", url: "https://github.com/bitcoin/bitcoin/blob/31.x/src/policy/fees/block_policy_estimator.h" }
  - { label: "Bitcoin Core 31 - rpc/fees.cpp (estimatesmartfee: confirmation target 1 to 1,008 blocks, clamped to at least 2; the result is never below the mempool minimum fee or the relay minimum)", url: "https://github.com/bitcoin/bitcoin/blob/31.x/src/rpc/fees.cpp" }
  - { label: "Bitcoin Core 29.1 release notes (September 2025) - default minrelaytxfee lowered to 0.1 sat/vB; the minimum returned by the fee estimator and the wallet's fee rates unchanged", url: "https://bitcoincore.org/en/releases/29.1/" }
  - { label: "Bitcoin Core 31.0 release notes (April 2026) - the fee estimator's minimum fee rate bucket lowered from 1 sat/vB to 0.1 sat/vB, matching the default minrelaytxfee", url: "https://bitcoincore.org/en/releases/31.0/" }
  - { label: "Bitcoin Core 31 - wallet/wallet.h (DEFAULT_TRANSACTION_MINFEE 1,000 sat/kvB, which is 1 sat/vB)", url: "https://github.com/bitcoin/bitcoin/blob/31.x/src/wallet/wallet.h" }
  - { label: "Bitcoin Core 31 - wallet/fees.cpp (a fee rate taken from the estimator is raised to the wallet's required fee rate, the higher of -mintxfee and the relay minimum)", url: "https://github.com/bitcoin/bitcoin/blob/31.x/src/wallet/fees.cpp" }
  - { label: "mempool.space - block 840,000, the fourth halving (00:09 UTC, April 20, 2024): median fee rate about 200 sat/vB", url: "https://mempool.space/block/0000000000000000000320283a032748cef8227873ff4872689bf23f1cda83a5" }
  - { label: "Ordinals documentation - Runes specification (the Runes protocol activates on block 840,000)", url: "https://docs.ordinals.com/runes/specification.html" }
  - { label: "Bitcoin Core 31 - policy/fees/block_policy_estimator.cpp (estimateSmartFee returns the max of the feerates calculated with a 60% threshold at target / 2, an 85% threshold at target and a 95% threshold at 2 * target, each at the shortest time horizon that tracks the target; 'It's not possible to get reasonable estimates for confTarget of 1'; a transaction counts only if the node is not behind, it does not depend on other transactions in the mempool and it is not part of a package)", url: "https://github.com/bitcoin/bitcoin/blob/31.x/src/policy/fees/block_policy_estimator.cpp" }
  - { label: "ChainQuery - estimatesmartfee, the help text of the Bitcoin Core RPC call, run against the Bitcoin Core node powering ChainQuery: 'Estimates the approximate fee per kilobyte needed for a transaction to begin confirmation within conf_target blocks if possible'; the fee rate is returned in BTC/kvB; economical mode, the default, uses a shorter time horizon and conservative a longer one; an error is returned if not enough transactions and blocks have been observed (read December 21, 2026, 17:03 UTC: 0.00001003 for a target of 2, 0.00000223 for 6, and 0.0000033 for 6 in conservative mode)", url: "https://chainquery.com/rpc/estimatesmartfee" }
  - { label: "Bitcoin Core 28.0 release notes (published October 2, 2024): the default mode of the estimatesmartfee RPC changed from conservative to economical, 'which is expected to reduce over-estimation for many users, particularly if Replace-by-Fee is an option'", url: "https://bitcoincore.org/en/releases/28.0/" }
  - { label: "Bitcoin Wiki - Confirmation: many block intervals are shorter than 10 minutes and a few much longer ones bring the average up to 10; the network 'can get unlucky and a block won't be found for a whole hour'", url: "https://en.bitcoin.it/wiki/Confirmation" }
  - { label: "LearnBitcoin - The Mempool (rabbit hole): every full node keeps its own mempool; miners take the highest fee rates first, so a transaction paying a low rate on a busy day watches later arrivals go past it", url: "https://www.learnbitcoin.com/rabbit-hole/mempool" }
relatedTerms:
  - absolute-fee
  - accelerator
  - bip-125-replace-fee
  - estimated-confirmation-blocks
  - fee-bumping
  - fee-floor
  - fee-rate-escalation
  - fee-sniping
  - replace-fee-rbf
  - transaction
  - transaction-fee
  - mempool
  - block-time
liveWidget: ~
---

Fee estimation is the job of predicting how many satoshis per virtual byte (sat/vB) a [transaction](/glossary/transaction) has to pay to be confirmed within some target number of blocks. A wallet does it each time it suggests a fee. The answer is a forecast drawn from recent data, so it can come out too low, which means a wait, or too high, which means paying more than was needed.

## Two ways to estimate

Estimators work from one or both of two signals:

- **Current [mempool](/glossary/mempool) state.** How much unconfirmed transaction data is queued up at each fee rate? mempool.space, for example, sorts the waiting transactions into the blocks it expects miners to build next and recommends fee rates from those projected blocks.
- **Recent confirmation history.** How long did transactions at each fee rate take to get mined? Bitcoin Core's estimator works this way.

## How Bitcoin Core's estimator works

Bitcoin Core notes the block height at which each transaction enters its node's mempool, and counts how many blocks pass before the transaction is mined. It sorts transactions into buckets by fee rate, each bucket reaching 5% higher than the one below, and keeps a running tally for every bucket of how quickly its transactions confirmed.

To find the rate for a target, it starts at the highest-paying bucket and works down, stopping at the last bucket where enough transactions made it in time. It asks this three ways: 60% confirmed within half the target, 85% within the target, and 95% within twice the target. The estimate is the highest of the three results.

The tallies fade with age. Bitcoin Core keeps three sets, with half-lives of about 3 hours, 1 day and 1 week, and answers a short target from the short record. An estimate for the next few blocks therefore follows the last few hours, while one for next week leans on a week of history.

Each node learns only from transactions it saw arrive in its own mempool, so two nodes can give different answers.

## estimatesmartfee and the confirmation target

Bitcoin Core exposes its estimator through the [`estimatesmartfee`](https://chainquery.com/rpc/estimatesmartfee) RPC, which takes a target from 1 to 1,008 blocks and treats a target of 1 as 2. That number is the confirmation target: how many blocks you are prepared to wait. [Blocks](/glossary/block-time) average ten minutes apart, so a target of 6 means about an hour.

The result comes in BTC per 1,000 virtual bytes, and multiplying by 100,000 turns it into sat/vB. On December 21, 2026, the Bitcoin Core node powering ChainQuery returned 0.00001003 for a target of 2 blocks, about 1 sat/vB, and 0.00000223 for a target of 6, about 0.22 sat/vB.

The call has two modes. Economical, the default since version 28.0 (October 2024), reacts faster when fees fall. Conservative looks further back and "potentially returns a higher fee rate estimate": for the same 6 blocks it gave about 0.33 sat/vB.

Fee sites and wallets usually offer a few tiers instead. mempool.space's fee API, for example, names its rates fastest, half hour, hour and economy. Lower urgency means a lower fee.

## Floors and spikes

When blocks have room to spare, estimates for every target can fall to the floor. Bitcoin Core's estimator bottomed out at 1 sat/vB until version 31.0 (April 2026) lowered its minimum to 0.1 sat/vB, matching the default relay minimum that version 29.1 had set in September 2025. When Core's own wallet picks a fee from its estimates, it still won't go below 1 sat/vB unless its `-mintxfee` setting is lowered.

When demand jumps, estimates jump with it. On April 20, 2024, when the Runes token protocol switched on at the fourth halving, the median fee rate in block 840,000 was about 200 sat/vB.

## Why estimates miss

A history-based estimate describes the recent past. Bitcoin Core's own code says such estimates "may be inaccurate if network activity has changed". A mempool-based estimate has the opposite blind spot, since it sees the queue as it stands and cannot see the transactions that will arrive a minute later and bid higher. Neither can know when the next block will come. Ten minutes is only an average, and the network "can get unlucky and a block won't be found for a whole hour."

## Questions people ask

### How does Bitcoin fee estimation work?

An estimator predicts the fee rate needed to confirm within a set number of blocks. Some read the transactions waiting in the mempool now and work out what the next blocks will hold. Bitcoin Core instead records how long past transactions at each fee rate took to confirm.

### What is estimatesmartfee?

It is the Bitcoin Core command that returns the node's fee estimate. You give it a confirmation target between 1 and 1,008 blocks, and it answers with a fee rate in BTC per 1,000 virtual bytes and the target the estimate is valid for.

### What is a confirmation target?

The number of blocks within which you want a transaction confirmed. A target of 2 asks for one of the next two blocks, and a target of 144 means about a day. A longer target normally gets a lower fee rate.

### Why was my fee estimate too high or too low?

Too low usually means demand rose after the estimate was made, or the next blocks were slow to arrive. Too high often means the estimator was still remembering a busy spell that had passed. A new node may give no estimate at all until it has watched enough transactions and blocks.

If you underpay and get stuck, see [Fee Bumping](/glossary/fee-bumping). The [Mempool rabbit hole](/rabbit-hole/mempool) explains the queue that every estimate is trying to read. The live fee market is visible in the [Mining rabbit hole section 6](/rabbit-hole/mining) and on the [Node page](/node).

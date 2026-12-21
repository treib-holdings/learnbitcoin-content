---
title: "Transaction Fee"
searchTitle: "Bitcoin Transaction Fee: How It Works and Who Gets It"
searchDescription: "What a Bitcoin transaction fee is, how it is worked out in sats per virtual byte, who collects it, why it spikes, and whether you can pay none."
slug: transaction-fee
draft: false
updated: "2026-12-21"
shortDefinition: "What a sender pays to get a Bitcoin transaction into a block: the inputs minus the outputs. The miner of that block collects it."
keyTakeaways:
  - "Not a separate charge: the fee is whatever the inputs hold beyond what the outputs pay"
  - "Priced by the transaction's size, as a rate in sats per virtual byte (sat/vB), whatever the amount sent"
  - "The miner whose block includes the transaction collects it, on top of the block's new coins"
  - "The rate needed moves with demand for block space: under 1 sat/vB when quiet, over 1,000 at the April 2024 peak"
sources:
  - { label: "mempool.space - block fees vs subsidy chart (has a percentage view of the fee share)", url: "https://mempool.space/graphs/mining/block-fees-subsidy" }
  - { label: "mempool.space API - reward stats for the last 52,560 blocks (fees about 0.6% of revenue as of block 970,650, Oct 2026)", url: "https://mempool.space/api/v1/mining/reward-stats/52560" }
  - { label: "mempool.space API - median fee rates in mined blocks, last 3 years (peak on April 20, 2024)", url: "https://mempool.space/api/v1/mining/blocks/fee-rates/3y" }
  - { label: "Ordinals docs - Runes specification (activates on block 840,000)", url: "https://docs.ordinals.com/runes/specification.html" }
  - { label: "mempool.space - block fee rates chart (in 2026 about a third of blocks had a median fee rate under 1 sat/vB)", url: "https://mempool.space/graphs/mining/block-fee-rates" }
  - { label: "Bitcoin Optech - Transaction size calculator (1 input, 2 outputs: 140.5 vbytes for P2WPKH; 154 for P2TR, a 57.5 vbyte input and two 43 vbyte outputs; 226 for P2PKH, a 148 byte input and two 34 byte outputs; a P2WPKH input is 68 vbytes; witness data counts at its size in bytes divided by four)", url: "https://bitcoinops.org/en/tools/calc-size/" }
  - { label: "Satoshi Nakamoto - Bitcoin whitepaper, section 6, Incentive (2008): 'If the output value of a transaction is less than its input value, the difference is a transaction fee that is added to the incentive value of the block containing the transaction'; once all coins are issued the incentive can transition entirely to transaction fees", url: "https://www.learnbitcoin.com/bitcoin.pdf" }
  - { label: "BIP-141 - Segregated Witness: block weight may not exceed 4,000,000; virtual transaction size is transaction weight divided by 4, so a block holds at most 1,000,000 virtual bytes (the division is this entry's)", url: "https://github.com/bitcoin/bips/blob/master/bip-0141.mediawiki" }
  - { label: "Bitcoin Core source - src/validation.cpp, ConnectBlock: the block reward is nFees + GetBlockSubsidy, and a block whose coinbase transaction pays out more is invalid (bad-cb-amount, 'coinbase pays too much')", url: "https://github.com/bitcoin/bitcoin/blob/master/src/validation.cpp" }
  - { label: "Bitcoin Core source - src/policy/policy.h: DEFAULT_MIN_RELAY_TX_FEE of 100 (satoshis per 1,000 virtual bytes), the default for -minrelaytxfee, 'minimum relay fee for transactions'", url: "https://github.com/bitcoin/bitcoin/blob/master/src/policy/policy.h" }
  - { label: "Bitcoin Core 29.1 release notes (published September 4, 2025): the default minimum relay feerate (-minrelaytxfee) changed to 100 satoshis per kvB; the mempool minimum feerate still changes in response to high volume", url: "https://bitcoincore.org/en/releases/29.1/" }
  - { label: "Bitcoin Core v29.0 source - src/policy/policy.h: DEFAULT_MIN_RELAY_TX_FEE of 1000, the default before version 29.1", url: "https://github.com/bitcoin/bitcoin/blob/v29.0/src/policy/policy.h" }
  - { label: "Bitcoin Core source - src/node/transaction.h: DEFAULT_MAX_RAW_TX_FEE_RATE of COIN / 10; 'By default, a transaction with a fee rate higher than this will be rejected by these RPCs and the GUI'", url: "https://github.com/bitcoin/bitcoin/blob/master/src/node/transaction.h" }
  - { label: "ChainQuery - sendrawtransaction help: maxfeerate, default 0.10, 'Reject transactions whose fee rate is higher than the specified value, expressed in BTC/kvB'", url: "https://chainquery.com/rpc/sendrawtransaction" }
  - { label: "ChainQuery - estimatesmartfee, run against the Bitcoin Core node powering ChainQuery (read December 21, 2026, at block 981,074: 0.00001003 BTC/kvB for a 2-block target and 0.00000235 BTC/kvB for a 6-block target)", url: "https://chainquery.com/rpc/estimatesmartfee" }
  - { label: "mempool.space API - the first payment, in block 170 (January 12, 2009): fee 0", url: "https://mempool.space/api/tx/f4184fc596403b9d638783cf57adfe4c75c605f6356fbc91338530e9831e9e16" }
  - { label: "Bitcoin developer guide - Transactions: 'the full value of the included UTXOs must be spent or given to a miner as a transaction fee', which is why a transaction without a change output pays the whole remainder as fee", url: "https://developer.bitcoin.org/devguide/transactions.html" }
  - { label: "LearnBitcoin - The Life of a Bitcoin (rabbit hole): the first payment, block 170, January 12, 2009", url: "https://www.learnbitcoin.com/rabbit-hole/life-of-a-bitcoin" }
  - { label: "LearnBitcoin - The Mempool (rabbit hole): miners fill a block with the highest fee rates first; a full mempool (300 MB by default in Bitcoin Core) drops the transactions with the lowest fee rates", url: "https://www.learnbitcoin.com/rabbit-hole/mempool" }
  - { label: "LearnBitcoin - Who Pays the Miners? (rabbit hole, December 17, 2026): the fees in every block from 2009 to December 15, 2026", url: "https://www.learnbitcoin.com/rabbit-hole/who-pays-the-miners" }
relatedTerms:
  - absolute-fee
  - accelerator
  - bip-125-replace-fee
  - coinbase-transaction
  - fee-bumping
  - fee-estimation
  - fee-floor
  - fee-rate-escalation
  - fee-sniping
  - full-rbf
  - mining-subsidy
  - replace-fee-rbf
  - transaction
  - transaction-chaining
  - mempool
  - block-subsidy
  - block-reward
  - change-output
  - consolidation-transaction
  - miner
sameAs:
  - "https://en.bitcoin.it/wiki/Miner_fees"
liveWidget: feeCalculator
---

A transaction fee is what a sender pays to have a Bitcoin [transaction](/glossary/transaction) included in a block. It is whatever the transaction's inputs hold beyond what its outputs pay out, and the [miner](/glossary/miner) whose block includes the transaction collects it. The sender sets it, and the going price depends on the transaction's size in bytes, so sending a large sum costs no more than sending a small one.

## Where the fee comes from

A transaction has no line marked "fee". The [whitepaper](/bitcoin.pdf) defines it by subtraction: "If the output value of a transaction is less than its input value, the difference is a transaction fee". Your wallet sets the fee by choosing how much [change](/glossary/change-output) to send back to you. Say it spends a coin of 100,000 sats to pay someone 60,000. If it returns 39,859 sats as change, the 141 sats left over are the fee.

The miner collects in the block's first transaction, the [coinbase transaction](/glossary/coinbase-transaction). It may pay out the block's new coins plus the fees of every transaction in the block, and nodes reject a block that takes more.

## How the fee is calculated

Fees are quoted as a rate, in **sats per virtual byte (sat/vB)**, and the fee is that rate times the transaction's size. A virtual byte is an ordinary byte, except that the signature data of a [SegWit](/glossary/segwit-segregated-witness-bip-141) input counts at a quarter of its real size, which makes newer address types cheaper to spend from.

Bitcoin Optech's size calculator gives these figures for a payment with one input and two outputs:

- Native SegWit ([P2WPKH](/glossary/p2wpkh-pay-witness-public-key-hash)): 140.5 vB
- [Taproot](/glossary/taproot): 154 vB (its input is smaller than P2WPKH's, its outputs bigger)
- Legacy ([P2PKH](/glossary/p2pkh-pay-public-key-hash)): 226 vB

At 10 sat/vB, those would cost 1,405, 1,540 and 2,260 sats. Each extra input adds between 57.5 and 148 vB depending on its type, so a wallet that has to gather many small coins for one payment pays several times as much. That is the argument for a [consolidation](/glossary/consolidation-transaction) while rates are low.

## Why the rate moves

A block has room for 1 million virtual bytes, about 7,000 payments of the simplest kind, and miners fill it from the highest rate down.

- **Low-congestion periods.** Fees drop to 1-3 sat/vB, and in 2026 often below 1 sat/vB.
- **High-congestion periods.** When the Runes token protocol launched at the halving block on April 20, 2024, the median fee rate in mined blocks averaged more than 1,000 sat/vB for several hours.

There is also a [floor](/glossary/fee-floor). A node on Bitcoin Core's default settings will not accept or pass on a transaction that pays less than 100 sats per 1,000 virtual bytes, which is 0.1 sat/vB. The default was ten times that until version 29.1, published on September 4, 2025. A node whose [mempool](/glossary/mempool) fills up drops the cheapest transactions it holds and raises its own minimum until the backlog shrinks.

Your wallet picks a rate through [fee estimation](/glossary/fee-estimation), a guess based on what recent blocks took.

## What fees are for

Long-term, transaction fees are meant to become *the* incentive for miners. In the year to October 2026 they were about 0.6% of [block reward](/glossary/block-reward) revenue (about 6.5% in 2024). On August 26, 2013, the share was 0.97%, a figure [The Crash Course](/rabbit-hole/crash-course-2013) works out from that day's blocks. As the [block subsidy](/glossary/block-subsidy) halves toward zero around 2140, fees become 100% of it. Whether the fee market will be big enough by then to pay for strong security is an open question.

## What to watch out for

**Paying too little.** A transaction that bids below the going rate waits in the mempool, its coins unmoved, and [fee bumping](/glossary/fee-bumping) can raise the bid afterwards.

**Paying too much by accident.** The fee is whatever is left over, so a transaction put together by hand that leaves out the change output gives the whole remainder to the miner. By default, Bitcoin Core's [`sendrawtransaction`](https://chainquery.com/rpc/sendrawtransaction) call refuses a transaction paying more than 0.10 BTC per 1,000 virtual bytes, or 10,000 sat/vB.

## Questions people ask

### How much is a Bitcoin transaction fee?

It is the going rate times the size of your transaction, so there is no single price. On December 21, 2026, the [`estimatesmartfee`](https://chainquery.com/rpc/estimatesmartfee) call on the Bitcoin Core node powering ChainQuery put the rate for confirmation within two blocks at about 1 sat/vB, which is 141 sats for a 140.5 vB payment. For confirmation within six blocks it gave 0.235 sat/vB, about 33 sats. ChainQuery's [fee pressure report](https://chainquery.com/reports/fee-pressure) shows the rates right now.

### Who gets the transaction fee?

The miner whose block includes the transaction. The fees of every transaction in a block are added to the block's new coins, and the miner pays the total to itself in the block's first transaction.

### Why are Bitcoin fees sometimes so high?

A block's room is limited, however many people want to use it. When more transactions are waiting than the next blocks can hold, senders in a hurry outbid one another and the rate climbs until the queue clears. On April 20, 2024, the median rate in mined blocks averaged more than 1,000 sat/vB for several hours.

### Can I send bitcoin without paying a fee?

In practice, no. The rules that make a transaction valid do not require a fee, and the first payment on the chain, in January 2009, paid none. But nodes on Bitcoin Core's default settings do not pass on anything below 0.1 sat/vB, so a zero-fee transaction would not normally reach a miner. At that floor a 140.5 vB payment costs about 14 sats.

See live mempool fee bands on the [Node page](/node) or in the [Mining rabbit hole section 6](/rabbit-hole/mining). [The Mempool](/rabbit-hole/mempool) follows a transaction through the queue, and [Who Pays the Miners?](/rabbit-hole/who-pays-the-miners) counts the fees in every block since 2009.

---
title: "Fee Floor"
searchTitle: "Minimum Bitcoin Transaction Fee: The Fee Floor Explained"
searchDescription: "Bitcoin has no fixed minimum fee. Each node sets a floor, 0.1 sat/vB by default in Bitcoin Core, and demand sets another. What happens to a payment below it."
slug: fee-floor
draft: false
updated: "2026-12-21"
shortDefinition: "An informal name for the lowest fee rate at which a Bitcoin transaction still gets relayed and mined. Nodes set it: 0.1 sat/vB by default in Bitcoin Core."
keyTakeaways:
  - "No consensus rule sets a minimum fee: the floor comes from each node's relay settings and from competition for block space"
  - "Bitcoin Core's default relay minimum is 0.1 sat/vB; it was 1 sat/vB until version 29.1 (September 2025)"
  - "A node whose mempool is full raises its own minimum, reported as mempoolminfee, above the relay default"
  - "A transaction below the floor is not relayed, or waits and is dropped after two weeks by default"
  - "The coins a dropped transaction tried to spend stay unspent and can be sent again"
sources:
  - { label: "Bitcoin Core 29.0 - policy/policy.h (DEFAULT_MIN_RELAY_TX_FEE 1,000 sat/kvB, which is 1 sat/vB)", url: "https://github.com/bitcoin/bitcoin/blob/v29.0/src/policy/policy.h" }
  - { label: "Bitcoin Core 29.1 release notes (September 2025) - default minrelaytxfee lowered to 100 sat/kvB (0.1 sat/vB); it can still be changed with the configuration option; the minimum block feerate, -blockmintxfee, changed to 1 satoshi per kvB; unless the lower defaults are widely adopted, transactions with lower fee rates 'are not guaranteed to propagate or confirm'; the wallet's feerates unchanged", url: "https://bitcoincore.org/en/releases/29.1/" }
  - { label: "Bitcoin Core 31 - policy/policy.h (DEFAULT_MIN_RELAY_TX_FEE 100 sat/kvB, which is 0.1 sat/vB; DEFAULT_BLOCK_MIN_TX_FEE 1 sat/kvB)", url: "https://github.com/bitcoin/bitcoin/blob/31.x/src/policy/policy.h" }
  - { label: "Bitcoin Core 30.0 release notes (October 2025) - minrelaytxfee and incrementalrelayfee defaults restated as 0.1 sat/vB", url: "https://bitcoincore.org/en/releases/30.0/" }
  - { label: "Bitcoin Core 31.0 release notes (April 2026) - in one-parent-one-child package relay the parent can pay less than -minrelaytxfee, even zero; the fee estimator minimum bucket lowered to 0.1 sat/vB", url: "https://bitcoincore.org/en/releases/31.0/" }
  - { label: "mempool.space - block 970,789 (15:45 UTC, October 10, 2026): median fee rate about 0.28 sat/vB, lowest about 0.27", url: "https://mempool.space/block/00000000000000000000eaf9b45110e63316329599163509bb047200297ce813" }
  - { label: "mempool.space - block 840,000, the fourth halving (00:09 UTC, April 20, 2024): fee rates from about 100 sat/vB, median about 200", url: "https://mempool.space/block/0000000000000000000320283a032748cef8227873ff4872689bf23f1cda83a5" }
  - { label: "Ordinals documentation - Runes specification (the Runes protocol activates on block 840,000)", url: "https://docs.ordinals.com/runes/specification.html" }
  - { label: "Bitcoin Core 31 - kernel/mempool_options.h (DEFAULT_MEMPOOL_EXPIRY_HOURS 336, which is two weeks; DEFAULT_MAX_MEMPOOL_SIZE_MB 300)", url: "https://github.com/bitcoin/bitcoin/blob/31.x/src/kernel/mempool_options.h" }
  - { label: "Bitcoin Core 31 - txmempool.cpp (TrimToSize removes the lowest fee rate group first when the mempool is over its size limit, and sets the new mempool minimum fee to the fee rate of what it removed plus the incremental relay fee; GetMinFee lets that minimum decay)", url: "https://github.com/bitcoin/bitcoin/blob/31.x/src/txmempool.cpp" }
  - { label: "BIP 141 - Segregated Witness (block weight at most 4,000,000; virtual size is weight divided by 4)", url: "https://github.com/bitcoin/bips/blob/master/bip-0141.mediawiki" }
  - { label: "Bitcoin Core 31 - chainparams.cpp (mainnet nPowTargetSpacing 10 * 60 seconds)", url: "https://github.com/bitcoin/bitcoin/blob/31.x/src/kernel/chainparams.cpp" }
  - { label: "Bitcoin Core 31 - node/miner.cpp (the block assembler adds mempool groups from the highest fee rate down, and stops at the -blockmintxfee rate)", url: "https://github.com/bitcoin/bitcoin/blob/31.x/src/node/miner.cpp" }
  - { label: "Bitcoin Core GetBlockSubsidy (permalink, Oct 2026) - halves the subsidy every 210,000 blocks, counted in whole satoshis", url: "https://github.com/bitcoin/bitcoin/blob/4bacf21a13c2ed25ef9362ca38f26bf0a67d22c9/src/validation.cpp#L1833-L1844" }
  - { label: "Bitcoin whitepaper (Satoshi Nakamoto, 2008), section 6 - once a predetermined number of coins have entered circulation, the incentive can transition entirely to transaction fees", url: "https://www.learnbitcoin.com/bitcoin.pdf" }
  - { label: "ChainQuery - getmempoolinfo, the help text of the Bitcoin Core RPC call, run against the Bitcoin Core node powering ChainQuery: mempoolminfee is the 'Minimum fee rate in BTC/kvB for tx to be accepted. Is the maximum of minrelaytxfee and minimum mempool fee' (read December 21, 2026, 21:29 UTC: mempoolminfee 0.000001 and minrelaytxfee 0.000001 BTC/kvB, which is 0.1 sat/vB)", url: "https://chainquery.com/rpc/getmempoolinfo" }
  - { label: "Bitcoin Core 31 - init.cpp (the settings' own help text: -minrelaytxfee, fees 'smaller than this are considered zero fee for relaying, mining and transaction creation'; -blockmintxfee, 'Set lowest fee rate ... for transactions to be included in block creation'; -maxmempool; -mempoolexpiry)", url: "https://github.com/bitcoin/bitcoin/blob/31.x/src/init.cpp" }
  - { label: "Bitcoin Core - doc/policy/README.md: policy is 'the node's set of validation rules, in addition to consensus, enforced for unconfirmed transactions'; the rules are local to the node and configurable, and policy is not applied to transactions in blocks", url: "https://github.com/bitcoin/bitcoin/blob/master/doc/policy/README.md" }
  - { label: "Bitcoin Core 31 - txmempool.h (ROLLING_FEE_HALFLIFE 60 * 60 * 12 seconds, the 12-hour half-life of the mempool's rolling minimum fee)", url: "https://github.com/bitcoin/bitcoin/blob/31.x/src/txmempool.h" }
  - { label: "Bitcoin Core 31 - wallet/wallet.h (DEFAULT_TRANSACTION_MINFEE 1,000 sat/kvB, the default for -mintxfee, which is 1 sat/vB)", url: "https://github.com/bitcoin/bitcoin/blob/31.x/src/wallet/wallet.h" }
  - { label: "Bitcoin Core 31 - validation.cpp (the two rejection messages: 'mempool min fee not met' and 'min relay fee not met')", url: "https://github.com/bitcoin/bitcoin/blob/31.x/src/validation.cpp" }
  - { label: "Gloria Zhao - Changing the minimum relay feerate (Delving Bitcoin, July 31, 2025), by the author of the Bitcoin Core change: 'The minimum relay feerate is a DoS protection rule, representing a price per unit bandwidth on this network-wide resource'; sub-1 sat/vB transactions were already being relayed and mined", url: "https://delvingbitcoin.org/t/changing-the-minimum-relay-feerate/1886" }
  - { label: "Anthony Towns and Gloria Zhao - Package Relay Proposal (bitcoin-dev list, May 24, 2022, archived): developers using the phrase for a node's own cut-off, 'above our fee floor' and 'feerate floor is 3sat/vB'", url: "https://www.learnbitcoin.com/archive/t/2022/package-relay-proposal#m-01621367" }
  - { label: "Bitcoin Optech - Default minimum transaction relay feerates (topic page): 'the policy implemented by nodes for ignoring individual unconfirmed transactions whose feerate is below a certain amount'; for Bitcoin Core the threshold 'has for several years been 1 sat/vbyte'", url: "https://bitcoinops.org/en/topics/default-minimum-transaction-relay-feerates/" }
  - { label: "Bitcoin Optech - Transaction size calculator (a payment with one P2WPKH input and two P2WPKH outputs comes to 140.5 vbytes)", url: "https://bitcoinops.org/en/tools/calc-size/" }
  - { label: "ChainQuery - getblockstats, run against the Bitcoin Core node powering ChainQuery for block 840,000 (read December 21, 2026): feerate_percentiles [108, 134, 200, 350, 1063] in sat/vB, the rates at the 10th, 25th, 50th, 75th and 90th percentile of the block's weight; minfeerate 15", url: "https://chainquery.com/rpc/getblockstats" }
  - { label: "LearnBitcoin - The Mempool (rabbit hole): the coins a dropped transaction was trying to spend stay unspent on the chain, and the transaction can be rebroadcast at a higher fee", url: "https://www.learnbitcoin.com/rabbit-hole/mempool" }
relatedTerms:
  - absolute-fee
  - accelerator
  - bip-125-replace-fee
  - estimated-confirmation-blocks
  - fee-bumping
  - fee-estimation
  - fee-rate-escalation
  - fee-sniping
  - replace-fee-rbf
  - transaction
  - transaction-fee
  - mempool
  - dust-limit
  - discard-threshold
  - block-subsidy
liveWidget: ~
---

Fee floor is an informal name for the lowest [fee rate](/glossary/transaction-fee) at which a Bitcoin transaction still gets relayed and mined. No consensus rule sets a minimum fee. The floor comes from settings on each node, above all a minimum relay fee that is 0.1 sat/vB in Bitcoin Core by default, and from whatever the cheapest transactions in recent blocks have been paying.

## One phrase, two meanings

Developers use the phrase for a node's own cut-off: in a 2022 mailing-list thread, Anthony Towns wrote of a transaction "above our fee floor". Others mean the going rate at the bottom of recent blocks. The two get conflated:

- **The relay-policy minimum.** The lowest fee rate a node will *accept* into its mempool and pass on, set in Bitcoin Core by `-minrelaytxfee`. Core's default was 1 sat/vB until version 29.1 (September 2025) lowered it to 0.1 sat/vB; 30.0 restated the same default, and 31.0 (April 2026) lowered the fee estimator's own minimum to match. Below it, a Core node won't take the transaction on its own, though a child transaction that pays enough can sometimes bring a cheaper parent in with it. Each node operator can change the setting.
- **The market floor.** The fee rate the cheapest transactions in recent blocks actually paid. During congestion this can be far above the relay minimum; in quiet periods it can fall close to it.

## The settings behind the relay floor

Bitcoin Core has three, each a rate in BTC per 1,000 virtual bytes (multiply by 100,000 for sat/vB).

- **`-minrelaytxfee`** is the fixed minimum. Its help text says fees "smaller than this are considered zero fee for relaying, mining and transaction creation".
- **`mempoolminfee`** is the node's floor at this moment. A default node keeps up to 300 MB of waiting transactions in its [mempool](/glossary/mempool). Past that, it evicts the lowest-paying ones and sets its minimum just above what it threw out. The raised minimum then decays, halving every 12 hours or faster.
- **`-blockmintxfee`** is the lowest rate a miner's node puts in a block. Its default since 29.1 is 0.001 sat/vB, so on default settings the relay minimum is the one that bites.

On December 21, 2026, [`getmempoolinfo`](https://chainquery.com/rpc/getmempoolinfo) on the Bitcoin Core node powering ChainQuery returned 0.000001 BTC/kvB for both `minrelaytxfee` and `mempoolminfee`. That is 0.1 sat/vB, the default.

The relay minimum exists to make flooding the network cost something. Gloria Zhao, who wrote the change that lowered it, called it "a DoS protection rule, representing a price per unit bandwidth on this network-wide resource."

## How the market floor behaves

- **Quiet periods:** when demand is low, the floor can drop below 1 sat/vB. Block 970,789, mined on October 10, 2026, had fee rates from about 0.27 sat/vB, with a median of about 0.28.
- **Busy periods:** when many people want block space at once, the floor climbs. Block 840,000, mined on April 20, 2024, was both the fourth halving and the block where the Runes token protocol switched on. Its median fee rate was 200 sat/vB, and only a tenth of its space went to transactions paying less than 108.

What sets the market floor:

- **Block space is limited.** A block can hold at most 4 million weight units, which is 1 million virtual bytes, and blocks come about every 10 minutes, roughly 144 a day.
- **Demand varies.** Compare the two blocks above: a median of about 0.28 sat/vB in one, about 200 in the other.
- **Miners pack by fee rate.** Highest-paying transactions get in first; lower-paying ones queue.

Nobody enforces the market floor. Wallets use [fee estimation](/glossary/fee-estimation) to pick a rate that clears it, and a sender who underpays can raise the fee later with [RBF](/glossary/replace-fee-rbf).

The [block subsidy](/glossary/block-subsidy) halves every 210,000 blocks and reaches zero around 2140. After that, fees alone pay miners, as the [whitepaper](/bitcoin.pdf) anticipated.

## Questions people ask

### What is the minimum Bitcoin transaction fee?

Bitcoin's rules set none. In practice the least a transaction can pay and still travel is the relay minimum of the nodes it passes through: 0.1 sat/vB on Bitcoin Core's defaults, about 14 sats for a simple 140.5 vB payment. On a busy day, getting mined costs more.

### What is 1 sat/vB?

One satoshi of fee for each virtual byte of the transaction, where virtual bytes are the transaction's weight divided by four. At 1 sat/vB a 140.5 vB payment costs about 141 sats. It was Bitcoin Core's default relay minimum for years, until version 29.1.

### Can a transaction pay less than 1 sat/vB?

Yes, down to 0.1 sat/vB on nodes running Bitcoin Core 29.1 or later with default settings, and the October 2026 block above shows such transactions being mined. The release notes add a caution: unless the lower defaults are widely adopted, such transactions "are not guaranteed to propagate or confirm". Bitcoin Core's own wallet still stops at 1 sat/vB unless its `-mintxfee` setting is changed.

### Why was my low-fee transaction dropped?

Either it paid less than a node's minimum and was refused, with the message "min relay fee not met" or "mempool min fee not met", or it waited too long. By default a Bitcoin Core node drops a transaction after 336 hours (two weeks), and sooner if its mempool is full and the transaction is among the cheapest. The coins it tried to spend stay unspent and can be sent again at a higher fee.

### What is mempoolminfee?

It is the field of Bitcoin Core's `getmempoolinfo` call that gives the lowest fee rate the node will accept right now. It equals the relay minimum in quiet times, rises above it when the mempool fills, and decays back afterwards.

[The Mempool](/rabbit-hole/mempool) follows a transaction through the queue, and [Who Pays the Miners?](/rabbit-hole/who-pays-the-miners) adds up what the fees come to.

---
title: "Dust"
searchTitle: "What Is Bitcoin Dust? Amounts Too Small to Spend"
searchDescription: "Bitcoin dust is an amount too small to be worth the fee for spending it. What the dust limit is, why tiny payments are refused, and what to do with dust."
slug: dust
draft: false
updated: "2026-12-21"
shortDefinition: "An amount of bitcoin too small to be worth the fee for spending it. Strictly, an output below the dust limit, which nodes will not relay."
keyTakeaways:
  - "Loosely, any coin that costs more in fees to spend than it holds; that line moves with the fee rate"
  - "Strictly, an output under Bitcoin Core's dust limit: 546 satoshis for a legacy output, 294 for native SegWit, 330 for Taproot"
  - "Nodes with default settings will not relay a transaction that creates an output below the limit, which is why very small payments are refused"
  - "Dust in a wallet does not expire: wait for low fees to consolidate it, and leave out any crumb you cannot explain"
sources:
  - { label: "Bitcoin Core - GetDustThreshold in src/policy/policy.cpp: 'If you'd pay more in fees than the value of the output to spend something, then we consider it dust'; 546 satoshis for a legacy output and 294 for P2WPKH at the default dust relay rate of 3,000 sat/kvB; an unspendable output has a threshold of 0; the file holds 'only local node policy logic'", url: "https://github.com/bitcoin/bitcoin/blob/master/src/policy/policy.cpp" }
  - { label: "Bitcoin Core - src/policy/policy.h: DUST_RELAY_TX_FEE of 3000, the 'Min feerate for defining dust'; MAX_DUST_OUTPUTS_PER_TX of 1, the 'Maximum number of ephemeral dust outputs allowed'", url: "https://github.com/bitcoin/bitcoin/blob/master/src/policy/policy.h" }
  - { label: "Bitcoin Core 29.0 release notes - ephemeral dust: a single dust output is allowed in a zero-fee transaction, provided the spender of any of its outputs also spends the dust (April 14, 2025)", url: "https://bitcoincore.org/en/releases/29.0/" }
  - { label: "Bitcoin Core 29.1 release notes - minrelaytxfee and incrementalrelayfee defaults lowered to 100 satoshis per kvB, which is 0.1 sat/vB; the dust feerate is among the rates that 'remain unchanged' (September 4, 2025)", url: "https://bitcoincore.org/en/releases/29.1/" }
  - { label: "Bitcoin Core 30.0 release notes - the same two defaults restated as 0.1 satoshis per vB (October 10, 2025)", url: "https://bitcoincore.org/en/releases/30.0/" }
  - { label: "Bitcoin Optech - Uneconomical outputs (dust) topic: outputs worth less than the fee to spend them; nodes refuse to relay or mine outputs below the dust limit so they do not grow the UTXO set; Optech keeps the word dust for the dust limit; dust attacks use amounts just above it", url: "https://bitcoinops.org/en/topics/uneconomical-outputs/" }
  - { label: "Bitcoin Optech - Transaction size calculator (a P2WPKH input is 68 vbytes: 36-byte outpoint, 1-byte scriptSig length, 4-byte sequence and 27 vbytes of witness; a P2TR scriptPubKey is 34 bytes)", url: "https://bitcoinops.org/en/tools/calc-size/" }
  - { label: "Bitcoin Wiki - Bitcoin faucet (sites that purport to pay bitcoin for free but often pay such paltry sums as to make the effort pointless)", url: "https://en.bitcoin.it/wiki/Bitcoin_faucet" }
  - { label: "BOLT 3 - Bitcoin Transaction and Script Formats, Dust Limits: 'There is no consensus rule in Bitcoin that makes outputs below dust thresholds invalid or unspendable'; Bitcoin Core's thresholds by output type, OP_RETURN outputs 'are never dust'; Trimmed Outputs: Lightning outputs below a peer's dust limit are not produced", url: "https://github.com/lightning/bolts/blob/master/03-transactions.md" }
  - { label: "Bitcoin Core - src/wallet/spend.cpp: the wallet refuses a payment whose output would be dust with the error 'Transaction amount too small'", url: "https://github.com/bitcoin/bitcoin/blob/master/src/wallet/spend.cpp" }
  - { label: "Bitcoin Core - src/wallet/init.cpp, the -discardfee option: 'your tolerance for discarding change by adding it to the fee'; an output is discarded if it is dust at that rate", url: "https://github.com/bitcoin/bitcoin/blob/master/src/wallet/init.cpp" }
  - { label: "Bitcoin Optech - Output linking topic: in a dust attack 'an attacker sends small amounts of bitcoin to addresses that have already appeared on the block chain'", url: "https://bitcoinops.org/en/topics/output-linking/" }
  - { label: "Satoshi Nakamoto - Bitcoin whitepaper (2008), section 10, Privacy: multi-input transactions 'necessarily reveal that their inputs were owned by the same owner'", url: "https://www.learnbitcoin.com/bitcoin.pdf" }
  - { label: "LearnBitcoin - Which Coins Does Your Wallet Spend? (rabbit hole): the two meanings of dust, and what one native-segwit input costs at 1, 10 and 100 sat/vB", url: "https://www.learnbitcoin.com/rabbit-hole/coin-selection" }
relatedTerms:
  - address-reuse
  - discard-threshold
  - dust-attack
  - dust-limit
  - dust-sweeping
  - transaction-fee
  - utxo-unspent-transaction-output
  - consolidation-transaction
  - coin-control
  - effective-value
  - forced-address-reuse
liveWidget: feeCalculator
---

Dust is an amount of bitcoin so small that spending it would cost more in fees than it is worth. People use the word loosely for any coin in that position at the current fee rate, and strictly for an output below the [dust limit](/glossary/dust-limit), a fixed floor under which Bitcoin Core nodes will not pass a transaction along.

## Two meanings of one word

**Loosely: a coin not worth its fee.** A wallet holds separate coins, called [UTXOs](/glossary/utxo-unspent-transaction-output), and each one it spends adds bytes to the transaction. Bytes are what a [fee](/glossary/transaction-fee) pays for. A native SegWit coin (one at a `bc1q` address) takes about 68 vbytes to spend, so spending it costs about 68 satoshis at 1 sat/vB, 680 at 10 sat/vB and 3,400 at 50 sat/vB. A 500-satoshi coin is worth spending at the first rate and costs more than it holds at the other two. Bitcoin Optech calls a coin like that an "uneconomical output" and keeps the word dust for the strict meaning.

**Strictly: an output under the dust limit.** Bitcoin Core's code says: "If you'd pay more in fees than the value of the output to spend something, then we consider it dust". The test ignores the day's fee rate and uses a set one, 3,000 satoshis per 1,000 bytes (3 sat/vB), applied to the bytes of the output plus the bytes of the input that will one day spend it. For a legacy output that is 182 bytes, which gives a limit of 546 satoshis. A native SegWit output comes to 294 satoshis and a Taproot output to 330.

## What the dust limit does

A transaction that creates an output below the limit is treated as non-standard: nodes running Bitcoin Core with its default settings will neither relay it nor mine it. This is a policy of the node software. Bitcoin's consensus rules do not make such an output invalid.

Because the rate is fixed, the limit does not follow the fee market. Bitcoin Core 29.1 lowered the default minimum relay fee to 0.1 sat/vB in September 2025, and its release notes list the dust rate among those left unchanged.

There are two exceptions. An output that can never be spent, such as an [OP_RETURN](/glossary/opreturn) data output, is never dust. And since Bitcoin Core 29.0 (April 2025), a transaction that pays no fee may carry one dust output if a second transaction, relayed with it, spends that output at once. This is called ephemeral dust.

The limit exists because every [full node](/glossary/full-node) keeps a list of all unspent outputs, and an output nobody will ever bother to spend stays on it for good. Bitcoin Optech gives the purpose as preventing "uneconomical outputs that will increase the size of the UTXO set".

## Where dust comes from

- **Rising fees.** A coin worth spending at 1 sat/vB can be dust, in the loose sense, at 50.
- **Small change.** When a payment would leave only a sliver of change, Bitcoin Core's wallet makes no change output and adds the amount to the fee (see [discard threshold](/glossary/discard-threshold)).
- **Faucets and giveaways.** The Bitcoin Wiki says faucet sites often "pay such paltry sums as to make the effort itself pointless".
- **A stranger's crumb.** Someone may send a tiny amount to an address you have already used, to see what you later spend it with. That is a [dust attack](/glossary/dust-attack), which has an entry of its own. Those amounts sit just above the dust limit, since anything smaller would not be relayed.

## What to do with dust

Usually, wait. Fee rates fall as well as rise, and at 1 sat/vB or less many small coins are worth spending again. On a cheap day you can [sweep](/glossary/dust-sweeping) them into one larger coin with a [consolidation transaction](/glossary/consolidation-transaction), so later payments need fewer inputs.

Two cautions apply. Coins spent in one transaction are publicly linked as having the same owner, so combine only coins you do not mind tying together. And leave out any crumb you cannot explain; the dust attack entry says how to handle one. [Coin control](/glossary/coin-control) is the wallet feature for both.

## Questions people ask

### What is dust in Bitcoin?

Dust is an amount of bitcoin too small to be worth the fee for spending it. The word covers both a coin in that position at the going fee rate and an output under the dust limit that nodes enforce. The first changes with the fee market. The second is a fixed number of satoshis.

### What is the dust limit?

It is the smallest output that Bitcoin Core nodes will relay by default: 546 satoshis to a legacy address, 294 to a native SegWit address and 330 to a Taproot address. The figures are the cost of creating and spending the output at a fixed rate of 3 sat/vB. The [dust limit](/glossary/dust-limit) entry has the full list.

### Why can't I send a very small amount of bitcoin?

The payment would create an output below the dust limit, and nodes would not pass the transaction on. Bitcoin Core's wallet refuses to build such a payment and answers "Transaction amount too small". Very small payments are made over the [Lightning Network](/glossary/lightning-network) instead, where a payment does not need an output of its own on the chain.

### What happens to dust in my wallet?

Nothing happens to it by itself. The coin stays yours and stays in your balance, and no rule of Bitcoin expires it or takes it away. It is stuck only for as long as the fee to spend it is higher than its value. When fee rates fall far enough, you can spend or consolidate it.

Go deeper in [Which Coins Does Your Wallet Spend?](/rabbit-hole/coin-selection), on how the fee rate decides which coins are worth spending, and in the [UTXOs](/rabbit-hole/utxos) rabbit hole.

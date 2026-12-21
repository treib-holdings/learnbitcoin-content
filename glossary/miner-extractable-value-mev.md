---
title: "Miner Extractable Value (MEV)"
searchTitle: "What Is MEV? Miner Extractable Value and Bitcoin"
searchDescription: "MEV is the extra profit a miner can take by choosing and ordering the transactions in a block. Where the term comes from, and how much of it applies to Bitcoin."
slug: miner-extractable-value-mev
draft: false
updated: "2026-12-21"
shortDefinition: "The extra profit a miner can take by choosing and ordering the transactions in a block. Large on chains with on-chain trading, small on Bitcoin."
keyTakeaways:
  - "Named in a 2019 paper about trading bots on Ethereum's decentralized exchanges"
  - "It comes from the miner's power to include, leave out and order the transactions in a block"
  - "Small on Bitcoin, where a block is mostly independent payments and their order changes nothing"
  - "Bitcoin's own forms are fees paid to miners outside the transaction and, in theory, fee sniping"
  - "Developers weigh it before adding features, because complex extraction favors the largest miners"
sources:
  - { label: "Philip Daian and seven co-authors - Flash Boys 2.0: Frontrunning, Transaction Reordering, and Consensus Instability in Decentralized Exchanges (arXiv 1904.05234, submitted April 10, 2019): bots bid up transaction fees to obtain priority ordering; such fees are 'just one form of a general phenomenon in DEXes and beyond - what we call miner extractable value (MEV)'; time-bandit attacks, in which miners rewrite blockchain history; 'In a payment system such as Bitcoin, all independent transactions in a block can be seen as executing atomically, making ordering generally unprofitable to manipulate'", url: "https://arxiv.org/abs/1904.05234" }
  - { label: "Bitcoin Optech - Newsletter #201 (May 25, 2022), Miner extractable value discussion: the Alice, Bob and Carol example of a miner cutting a trader out; finding MEV takes computation whose cost does not depend on hash rate, an economy of scale that encourages centralization of mining; the pressure to re-mine blocks; MEV as value 'significantly beyond the amount available from running a simple transaction selection algorithm such as that provided by Bitcoin Core'; Bitcoin's use of UTXOs 'makes it harder to implement the types of protocols that are particularly vulnerable to MEV'; Jeremy Rubin on recursive covenants, which CTV does not enable", url: "https://bitcoinops.org/en/newsletters/2022/05/25/" }
  - { label: "bitcoin-dev mailing list - CTV BIP Meeting #9 Notes (May 19 to 21, 2022; the meeting's IRC log is dated May 17), in the LearnBitcoin archive: 'MEV & consensus stability' among the issues raised about general covenants; alicexbt: also called Maximal Extractable Value 'because value could be extracted by validators, sequencers and others in some chains'; ZmnSCPxj: contract details should be as little revealed as possible, 'to reduce the scope of miner-extractable value'", url: "https://www.learnbitcoin.com/archive/t/2022/ctv-bip-meeting-9-notes" }
  - { label: "Bitcoin Optech - Out-of-band fees (topic page): 'payments made directly to a specific miner (or group of miners) in exchange for confirming one or more transactions'; the payment may even be in a non-bitcoin currency; 'Consistent use of out-of-band fees weakens Bitcoin's censorship resistance', because a payer gains most by paying large miners", url: "https://bitcoinops.org/en/topics/out-of-band-fees/" }
  - { label: "bitcoin-dev mailing list - Out-of-band transaction fees (November 30 to December 1, 2020, started by Sebastian Geisler), in the LearnBitcoin archive: out-of-band transaction accelerators already exist and 'taking fee payment out-of-band can not be effectively prevented'; a standard would probably have slight centralizing effects", url: "https://www.learnbitcoin.com/archive/t/2020/out-of-band-transaction-fees" }
  - { label: "Bitcoin Optech - Fee sniping (topic page): 'Fee sniping occurs when a miner deliberately re-mines one or more previous blocks in order to take the fees from the miners who originally created those blocks'; a problem that may occur as the subsidy diminishes and fees come to dominate block rewards; anti fee sniping with nLockTime", url: "https://bitcoinops.org/en/topics/fee-sniping/" }
  - { label: "Bitcoin Core - src/wallet/spend.cpp, the comment 'Discourage fee sniping': the wallet sets nLockTime 'such that only the next block can include the transaction'; 'the subsidy is high enough, and transaction volume low enough, that fee sniping isn't a problem yet'", url: "https://github.com/bitcoin/bitcoin/blob/master/src/wallet/spend.cpp" }
  - { label: "Bitcoin Optech - Newsletter #344 (March 7, 2025), Private block template marketplace to prevent centralizing MEV: a proposal by Matt Corallo and developer 7d5x9 to let parties bid in public markets for space in block templates; preferential ordering is 'something that transaction creators on Bitcoin already want for various protocols, such as certain colored coin protocols'; left to large miners, it would centralize mining", url: "https://bitcoinops.org/en/newsletters/2025/03/07/" }
  - { label: "LearnBitcoin - The Mempool (rabbit hole), section 5, Fee Rate, Not Absolute Fee: a miner maximizes revenue by including the highest-fee-per-byte transactions first; mining pools sometimes accept transactions out-of-band that are in no public mempool", url: "https://www.learnbitcoin.com/rabbit-hole/mempool" }
relatedTerms:
  - chain-analysis
  - competitive-block-propagation
  - competitive-mining
  - fee-sniping
  - hidden-miner-tax
  - mining
  - mining-algorithm
  - mining-colocation
  - mining-centralization
  - accelerator
  - transaction-fee
  - mempool
  - covenants
  - bip-300-drivechains
  - utxo-unspent-transaction-output
liveWidget: ~
---

Miner extractable value (MEV) is the extra money a miner can make from its power to decide which transactions go into a block and in what order, on top of the [block subsidy](/glossary/block-subsidy) and ordinary fees. The term was coined in 2019 for Ethereum, where trades settle on the chain itself and a miner who sees a trade coming can step in front of it. Bitcoin has much less of it, because a Bitcoin block is mostly a list of independent payments, and shuffling payments does not change who ends up with what.

## Where the term comes from

The name comes from "Flash Boys 2.0", a paper posted on April 10, 2019 by Philip Daian and seven co-authors. They studied bots trading on Ethereum's decentralized exchanges and found them bidding up transaction fees against each other to win an earlier place in a block. Those fees, the authors wrote, are "just one form of a general phenomenon" that they named miner extractable value. The initials are also read as "maximal extractable value," since on some chains the value goes to validators and other parties.

## How a miner extracts it

Bitcoin Optech's newsletter gave a small example on May 25, 2022. Alice sells an asset to Bob for 1 ETH (ether, Ethereum's coin), and Bob has a deal to sell it on to Carol for 2 ETH. Both transactions are public and unconfirmed. A miner can read them, buy from Alice itself, sell to Carol, and keep the 1 ETH that Bob expected to earn. No rule is broken, since choosing and ordering transactions is the miner's job.

The damage goes beyond Bob. Finding these openings takes heavy computation, and that cost is the same for a small miner as for a large one, so large operations come out ahead. A block holding a rich prize also tempts other miners to mine a competing version of it, which makes confirmations less dependable.

## How much of this applies to Bitcoin

Not much, and the paper that named MEV said so: "In a payment system such as Bitcoin, all independent transactions in a block can be seen as executing atomically, making ordering generally unprofitable to manipulate." If Alice pays Bob and Carol pays Dave in the same block, no arrangement of the two payments makes anyone richer. Optech adds that Bitcoin's use of separate [UTXOs](/glossary/utxo-unspent-transaction-output) in place of account balances "makes it harder to implement the types of protocols that are particularly vulnerable to MEV."

A Bitcoin miner normally just fills the block with the transactions that pay the highest fee rate, which Bitcoin Core does out of the box. Optech describes MEV as value "significantly beyond the amount available from running a simple transaction selection algorithm such as that provided by Bitcoin Core," so ordinary fee bidding does not count. This site regards the small amount of MEV as a benefit of keeping Bitcoin's base layer narrow.

## Where Bitcoin does have it

**Out-of-band fees.** These are payments made straight to a miner, outside the transaction, to get it into that miner's blocks. Transaction [accelerators](/glossary/accelerator) work this way. A payer in a hurry gains most by paying the largest miners, and Optech states the risk: "Consistent use of out-of-band fees weakens Bitcoin's censorship resistance." Opening [a bitcoin-dev thread](/archive/t/2020/out-of-band-transaction-fees) on the subject in November 2020, Sebastian Geisler wrote that "taking fee payment out-of-band can not be effectively prevented."

**[Fee sniping](/glossary/fee-sniping).** A miner could re-mine a recent block to take its fees instead of building on top of it. Bitcoin Core's wallet sets a lock time on each transaction so that it cannot go into a block earlier than the next one, and a comment in that code says "the subsidy is high enough, and transaction volume low enough, that fee sniping isn't a problem yet."

**New protocols.** Optech's newsletter of March 7, 2025 says a guaranteed place in a block's order is "something that transaction creators on Bitcoin already want for various protocols, such as certain colored coin protocols." It covers a proposal for a public market in block space, meant to keep that service from becoming a private business of the largest miners. The same worry returns when developers debate giving Bitcoin's scripts more power. At [a May 2022 meeting](/archive/t/2022/ctv-bip-meeting-9-notes) about one such proposal, OP_CHECKTEMPLATEVERIFY, Jeremy Rubin listed MEV among the concerns he had heard about recursive [covenants](/glossary/covenants), which that proposal does not enable.

## Questions people ask

### What is MEV in simple terms?

It is profit a miner makes from controlling what goes into a block and in what order, beyond the new coins and the normal fees. The textbook case is a miner that sees someone else's profitable trade waiting to confirm and puts its own transaction ahead of it.

### Does Bitcoin have MEV?

A little. Miners can be paid directly, outside the transaction, to include it, and in theory a miner could re-mine a block to take its fees. What Bitcoin lacks is the large source found elsewhere, which is trading that settles on the chain and can be front-run.

### How is MEV on Bitcoin different from MEV on other chains?

On a chain built for on-chain trading, many transactions in a block act on the same market, so their order decides who profits. A Bitcoin block is mostly independent payments, each spending its own coins, and reordering them changes nothing. Bitcoin developers treat MEV mainly as a risk to weigh before adding features.

### What is an out-of-band payment to a miner?

It is a fee paid to a miner directly instead of through the transaction. Optech defines out-of-band fees as "payments made directly to a specific miner (or group of miners)" to get one or more transactions confirmed. The payment need not even be in bitcoin.

[The Mempool](/rabbit-hole/mempool) rabbit hole shows how miners pick transactions by fee rate. [Who Pays the Miners?](/rabbit-hole/who-pays-the-miners) counts the fees in every block since 2009.

---
title: "Anchor Outputs"
searchTitle: "Anchor Outputs: How Lightning Channels Bump Fees"
searchDescription: "Anchor outputs are two small outputs on a Lightning commitment transaction that let either side raise its fee with CPFP. Why channels need them, how they work."
slug: anchor-outputs
linkText:
  - "Anchor Outputs"
  - "Lightning Anchor Commitment"
draft: false
updated: "2026-12-22"
shortDefinition: "Two small outputs on a Lightning commitment transaction, one for each side of the channel, that let either side raise the fee after broadcast, using CPFP."
keyTakeaways:
  - "The usual name is anchor outputs: one 330-satoshi output for each side of the channel on every commitment transaction"
  - "A commitment transaction is signed long before it is broadcast, so its fee is a guess; an anchor lets its owner add fees later with a child transaction (CPFP)"
  - "Every other output carries a one-block delay, which leaves each side exactly one output to spend before the transaction confirms"
  - "Added to the Lightning specification in 2020; the 2021 revision, with zero-fee HTLC transactions, is the one implementations adopted"
  - "A node with anchor channels keeps some on-chain bitcoin in reserve to pay for a fee bump"
sources:
  - { label: "BOLT #3 - to_local_anchor and to_remote_anchor outputs (option_anchors): spent 'to provide incentive to mine the transaction, using child-pays-for-parent'; each anchor locks to its owner's funding key; fixed at 330 sats, 'the default dust limit for P2WSH'; anyone can sweep an unspent anchor after 16 blocks; why every non-anchor output is CSV locked", url: "https://github.com/lightning/bolts/blob/master/03-transactions.md#to_local_anchor-and-to_remote_anchor-output-option_anchors" }
  - { label: "Bitcoin Optech - Anchor outputs (topic page and implementation history): what the outputs are for, the 1 OP_CHECKSEQUENCEVERIFY condition on all other outputs, the dependence on CPFP carve-out and package relay, and dated entries for each implementation", url: "https://bitcoinops.org/en/topics/anchor-outputs/" }
  - { label: "LND v0.13.0-beta release notes - anchor channels become the default (June 2021)", url: "https://github.com/lightningnetwork/lnd/releases/tag/v0.13.0-beta" }
  - { label: "eclair v0.14.0 release notes - non-anchor channels removed, zero-fee commitments opt-in (May 2026)", url: "https://github.com/ACINQ/eclair/blob/master/docs/release-notes/eclair-v0.14.0.md" }
  - { label: "BOLTs PR #1228 - Zero-fee commitments using v3 transactions (merged May 2026)", url: "https://github.com/lightning/bolts/pull/1228" }
  - { label: "BOLT #3 - shared_anchor output (zero_fee_commitments, P2A)", url: "https://github.com/lightning/bolts/blob/master/03-transactions.md#shared_anchor-output-zero_fee_commitments" }
  - { label: "BIP 431 - Topology Restrictions for Pinning (TRUC, version 3 transactions)", url: "https://github.com/bitcoin/bips/blob/master/bip-0431.mediawiki" }
  - { label: "BOLT 2 - Peer Protocol for Channel Management, update_fee: under the legacy format there is no general way to raise a commitment transaction's fee with child-pays-for-parent, so the fee payer should keep a margin of 'say 5x the expected fee requirement'; with option_anchors the fee only has to be enough to enter the mempool", url: "https://github.com/lightning/bolts/blob/master/02-peer-protocol.md" }
  - { label: "BOLT 5 - Recommendations for On-chain Transaction Handling, Generation of HTLC Transactions: with anchors the HTLC transactions 'have a zero fee and MUST be combined with other inputs to arrive at a reasonable fee'; Revoked Transaction Close Handling: a cheating node can pin spends of its HTLC outputs", url: "https://github.com/lightning/bolts/blob/master/05-onchain.md" }
  - { label: "BOLT 9 - Assigned Feature Flags: bits 22/23, option_anchors, 'Anchor commitment type with zero fee HTLC transactions'", url: "https://github.com/lightning/bolts/blob/master/09-features.md" }
  - { label: "BOLTs PR #688 - Anchor outputs, opened by joostjager (merged August 19, 2020): two anchors of 330 sats paid for by the initiator; 1 OP_CHECKSEQUENCEVERIFY on the to_remote output so that the carve-out 'works as intended'; HTLC transactions signed so that an input can be attached to increase the fee", url: "https://github.com/lightning/bolts/pull/688" }
  - { label: "BOLTs PR #824 - feature: define option_zero_htlc_tx_fee (feature 22/23), opened by halseth (merged August 30, 2021): an extension of the anchor format that 'hinders the fee siphoning attack' by making the second-stage HTLC transactions zero fee", url: "https://github.com/lightning/bolts/pull/824" }
  - { label: "Matt Corallo - CPFP Carve-Out for Fee-Prediction Issues in Contracting Applications (eg Lightning) (bitcoin-dev mailing list, November 29, 2018): the proposal for one extra small child with a single unconfirmed parent; it works for a commitment transaction that 'has only two immediately-spendable (ie non-CSV) outputs', each spendable by one counterparty", url: "https://www.learnbitcoin.com/archive/m/c3f68b73-84c6-7428-4bf6-b47802141392%40mattcorallo.com" }
  - { label: "Bitcoin Core 0.19.0.1 release notes - Mempool and transaction relay: 'Allows one extra single-ancestor transaction per package' (the CPFP carve-out), so that one participant in a protocol such as Lightning cannot fill the package and block the other's fee bump", url: "https://bitcoincore.org/en/releases/0.19.0.1/" }
  - { label: "Bitcoin Core 28.0 release notes - P2P and network changes: limited package relay when a parent transaction is below the mempool minimum feerate; TRUC (version 3) transactions and Pay To Anchor become standard", url: "https://bitcoincore.org/en/releases/28.0/" }
  - { label: "Bitcoin Core 29.0 release notes - ephemeral dust: a single dust output is allowed in a transaction that pays zero fee, the rule a zero-fee commitment's small shared anchor relies on", url: "https://bitcoincore.org/en/releases/29.0/" }
  - { label: "Bitcoin Optech Newsletter #112 (August 26, 2020) - BOLTs #688 adds anchor outputs to the LN specification: two extra outputs, one for each counterparty, for CPFP fee bumping of transactions 'signed days or weeks earlier'", url: "https://bitcoinops.org/en/newsletters/2020/08/26/" }
  - { label: "Bitcoin Optech Newsletter #165 (September 8, 2021) - BOLTs #824: in the earlier protocol presigned HTLC spends could include fees, which opened a fee-stealing attack; in the new one 'all presigned HTLC spends use zero fee'", url: "https://bitcoinops.org/en/newsletters/2021/09/08/" }
  - { label: "Bitcoin Optech Newsletter #184 (January 26, 2022) - Eclair #2134 enables anchor outputs by default; users need to keep UTXOs available for CPFP", url: "https://bitcoinops.org/en/newsletters/2022/01/26/" }
  - { label: "Bitcoin Optech Newsletter #289 (February 14, 2024) - Core Lightning #6785 makes anchor-style channels the default on Bitcoin", url: "https://bitcoinops.org/en/newsletters/2024/02/14/" }
  - { label: "LND v0.12.0-beta release notes - 'anchor commitment types are now the default' where both nodes signal support; the format is 'in line with a proposed BOLT change'; on-chain funds must be available in the wallet for fee bumping", url: "https://github.com/lightningnetwork/lnd/releases/tag/v0.12.0-beta" }
  - { label: "Bitcoin Optech Newsletter #154 (June 23, 2021) - LND 0.13.0-beta 'improves feerate management by making anchor outputs the default commitment transaction format'", url: "https://bitcoinops.org/en/newsletters/2021/06/23/" }
  - { label: "Bitcoin Optech Newsletter #24 (December 4, 2018) - CPFP carve-out: what child-pays-for-parent is, why Bitcoin Core limits related transactions, and how a malicious counterparty can exploit the limits", url: "https://bitcoinops.org/en/newsletters/2018/12/04/" }
  - { label: "Bitcoin Optech - CPFP carve out topic: a relay policy that lets one transaction exceed the package limits 'if that transaction only has one unconfirmed ancestor', so both parties to a contract get a chance to fee bump", url: "https://bitcoinops.org/en/topics/cpfp-carve-out/" }
relatedTerms:
  - fee-bumping
  - fee-rate-escalation
  - fraudulent-channel-close
  - htlc-hashed-time-locked-contract
  - lightning-channel
  - lightning-network
  - checksequenceverify-csv
  - mempool
  - dust-limit
  - lightning-network-penalty
sameAs:
  - "https://bitcoinops.org/en/topics/anchor-outputs/"
liveWidget: ~
---

Anchor outputs are two small outputs added to a [Lightning channel](/glossary/lightning-channel)'s commitment transaction, one for each side of the channel. They let either side raise the transaction's fee after it has been broadcast, by spending its anchor in a second transaction that pays more. A commitment transaction built this way is sometimes called an anchor commitment.

## The problem: a fee chosen in advance

The commitment transaction is the one that closes a channel when one side acts alone. Both sides sign a fresh one every time the balance changes, and that signature fixes its fee long before anyone knows whether it will be broadcast. Bitcoin Optech states the risk: a fee rate that is too low "may prevent the commitment transaction from confirming before any timelocks contained within it expire, allowing funds to be stolen."

The older format had no general way to add to the fee later, so the specification advised whoever paid it to keep a wide margin, "say 5x the expected fee requirement".

## How anchor outputs work

With anchors, the commitment transaction is still signed in advance, but its fee only has to get it into [mempools](/glossary/mempool). It carries two extra outputs of 330 satoshis each: one that you can spend straight away and one that your partner can.

If you broadcast the commitment and it does not confirm, you spend your anchor in a new transaction with a higher fee. A miner cannot collect that fee without confirming the commitment as well, so the two are weighed together. This is [child-pays-for-parent (CPFP)](/glossary/fee-bumping).

BOLT 3 fixes each anchor at 330 satoshis, the default [dust limit](/glossary/dust-limit) for that type of output, and the side that opened the channel pays for both. The child pays its fee from ordinary on-chain bitcoin in the node's wallet: LND's release notes of June 2021 say a node with these channels "must keep on-chain funds around in case unilateral fee bumping is needed".

## What the one-block CSV does

With anchors, every other output of the commitment transaction carries the condition `1 OP_CHECKSEQUENCEVERIFY`: it cannot be spent until the commitment has been in a block. Bitcoin Core limits how many unconfirmed descendants a transaction may have in a node's mempool (25 at the time), and a dishonest partner could use up that allowance to leave no room for your fee bump, an attack called pinning.

Bitcoin Core 0.19 added an exception that Matt Corallo had proposed in November 2018, the CPFP carve-out: one more child is accepted if it is small and the commitment is its only unconfirmed parent. That protects you only if your partner has a single output to hang transactions from, so each anchor is tied to one side's key and the one-block lock covers the rest. In BOLT 3's words, "This is also the reason that every non-anchor output on the commit tx is CSV locked."

## Anchors and zero-fee HTLC anchors

Anchor outputs joined the specification on August 19, 2020. A close by one side can leave payments in flight, and each is settled by a further pre-signed transaction (an [HTLC](/glossary/htlc-hashed-time-locked-contract) transaction). In the 2020 design these still carried a fee fixed in advance, and in September 2020 a way for a channel partner to steal those fees was described.

The revision, proposed in December 2020 and merged on August 30, 2021, sets those fees to zero: the HTLC transactions "have a zero fee and MUST be combined with other inputs to arrive at a reasonable fee." The specification now calls this version `option_anchors`, and it is the one implementations adopted. LND made anchor channels its default in June 2021 (version 0.13), eclair followed in 2022 and Core Lightning in 2024. Eclair version 0.14.0, released in May 2026, dropped support for non-anchor channels altogether.

## The successor: zero-fee commitments

Also in May 2026, the spec added a successor called zero-fee commitments. The two per-party anchors give way to a single shared anchor that anyone can spend, a standard output type called pay-to-anchor (P2A). The commitment is also built as a version 3 transaction, which opts it into stricter relay rules called TRUC (Topologically Restricted Until Confirmation) that are designed to make pinning harder. The commitment itself usually pays no fee, and the child transaction carries all of it.

Zero-fee commitments depend on relay rules added in [Bitcoin Core](/glossary/bitcoin-core) 28.0 and 29.0. As of October 2026 eclair offers them only as an opt-in feature.

## What to watch out for

The fee signed into the commitment still matters: if it is below what a node's mempool accepts, the node refuses the transaction before a child can help. Bitcoin Optech notes that anchors are fully effective only with package relay, and Bitcoin Core 28.0 added a limited form of it. Some pinning also remains possible: BOLT 5 warns that a cheating node "can pin spends of its HTLC-timeout/HTLC-success outputs".

## Questions people ask

### What are anchor outputs?

They are two outputs of 330 satoshis on a Lightning commitment transaction, one for each side of the channel. Either side can spend its own in a follow-up transaction with a higher fee, to get the commitment confirmed when its signed fee has turned out too low.

### How does CPFP fee bumping work on a commitment transaction?

The node that broadcast the commitment spends its anchor, together with some of its own on-chain bitcoin, in a child transaction whose fee is large enough for both. Miners can include the child only if they include the parent.

### What is the difference between anchors and zero-fee HTLC anchors?

The anchors are the same. The 2020 version left a pre-set fee on the transactions that settle payments in flight. The 2021 version signs those with no fee, and whoever broadcasts one attaches an input to pay for it.

The [Mempool](/rabbit-hole/mempool) rabbit hole covers CPFP and stuck transactions, and [Lightning Routing](/rabbit-hole/lightning-routing) covers channels.

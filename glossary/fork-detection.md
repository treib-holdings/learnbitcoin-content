---
title: "Fork Detection"
searchTitle: "Fork Detection: How to See a Fork From a Bitcoin Node"
searchDescription: "How a Bitcoin Core node operator can see a fork: what getchaintips lists, the two chain warnings the node raises today, and what outside monitors add."
slug: fork-detection
draft: false
updated: "2026-12-21"
shortDefinition: "Watching for competing chains of blocks. Bitcoin Core lists every chain tip it knows with getchaintips and warns by itself in only two narrow cases."
keyTakeaways:
  - "A plain description more than a formal term; Bitcoin Core's developers use it for the node's own checks for competing chains"
  - "getchaintips lists every chain tip a node knows, with a status and the length of each side branch"
  - "Most entries are one-block stale blocks, left when two miners find a block at nearly the same time"
  - "Bitcoin Core raises a chain warning in two cases: an invalid chain with over six blocks' more work, and unknown new rules activating"
  - "A node lists only the tips it has heard of, which is why public monitors compare several nodes side by side"
sources:
  - { label: "bitcoin-data/stale-blocks - public dataset of stale blocks (between 28 and 93 a year from 2022 through 2025, as of October 2026); its README says 'Stale block data can be queried via the getchaintips RPC of Bitcoin Core'", url: "https://github.com/bitcoin-data/stale-blocks" }
  - { label: "ChainQuery - getchaintips, with Bitcoin Core's help text: 'Return information about all known tips in the block tree, including the main chain as well as orphaned branches'; branchlen is 'zero for main chain, otherwise length of branch connecting the tip to the main chain'; the five statuses. Run on December 21, 2026 at 23:56 UTC it listed 47 tips", url: "https://chainquery.com/rpc/getchaintips" }
  - { label: "Bitcoin Core source - src/rpc/blockchain.cpp, getchaintips (read December 21, 2026): a valid-fork tip 'was probably the active block once, but was reorganized'; a valid-headers tip 'was probably never part of the most-work chain'", url: "https://github.com/bitcoin/bitcoin/blob/master/src/rpc/blockchain.cpp" }
  - { label: "Bitcoin Core source - src/kernel/warning.h (read December 21, 2026): the two chain warnings, UNKNOWN_NEW_RULES_ACTIVATED and LARGE_WORK_INVALID_CHAIN", url: "https://github.com/bitcoin/bitcoin/blob/master/src/kernel/warning.h" }
  - { label: "Bitcoin Core source - src/validation.cpp (read December 21, 2026): the warning 'Found invalid chain more than 6 blocks longer than our best chain. This could be due to database corruption or consensus incompatibility with peers.'; the warning 'Unknown new rules activated'; the node follows 'the chain with the most work in it' that is not known to be invalid", url: "https://github.com/bitcoin/bitcoin/blob/master/src/validation.cpp" }
  - { label: "Bitcoin Core source - src/node/kernel_notifications.cpp (read December 21, 2026): setting a warning runs the -alertnotify command", url: "https://github.com/bitcoin/bitcoin/blob/master/src/node/kernel_notifications.cpp" }
  - { label: "Bitcoin Core source - src/init.cpp, help text of -alertnotify: 'Execute command when an alert is raised (%s in cmd is replaced by message)'", url: "https://github.com/bitcoin/bitcoin/blob/master/src/init.cpp" }
  - { label: "ChainQuery - getblockchaininfo, with Bitcoin Core's help text: the warnings field is a list of 'any network and blockchain warnings'. Run on December 21, 2026 at 23:56 UTC the list was empty", url: "https://chainquery.com/rpc/getblockchaininfo" }
  - { label: "Bitcoin Core pull request #15471 - rpc/gui: Remove 'Unknown block versions being mined' warning (merged February 26, 2019): 'Due to miners inserting garbage into the version numbers causing false positives, the current version signalling has become completely useless'", url: "https://github.com/bitcoin/bitcoin/pull/15471" }
  - { label: "Bitcoin Core pull request #19905 - Remove dead CheckForkWarningConditionsOnNewFork (merged November 18, 2020): 'The function has several code and logic bugs, which prevent it from working at all'; 'In the future it could make sense to add a fork detection somewhere outside' that code", url: "https://github.com/bitcoin/bitcoin/pull/19905" }
  - { label: "Bitcoin Core pull request #33553 - validation: Improve warnings in case of chain corruption (merged December 9, 2025): an old check dated from 'when we had more sophisticated fork detection that could lead to false positives' during the first sync", url: "https://github.com/bitcoin/bitcoin/pull/33553" }
  - { label: "Bitcoin Fork Monitor (forkmonitor.info) - its own description (read December 21, 2026): 'Monitors multiple Bitcoin node implementations simultaneously to detect consensus discrepancies and chain forks'", url: "https://forkmonitor.info/" }
  - { label: "LearnBitcoin - The 2013 Chain Fork (rabbit hole): 'For seven hours and forty-one minutes in March 2013 the Bitcoin network was split in two'", url: "https://www.learnbitcoin.com/rabbit-hole/2013-chain-fork" }
relatedTerms:
  - airdrop-btc-fork
  - bitcoin-cash
  - blockchain
  - chain-split
  - corrupted-chain-state
  - fork
  - fork-watcher
  - reorg-reorganization
  - stale-block
  - orphan-block
  - safe-mode-bitcoin-core
  - bitcoin-core-rpc
  - bip-50
liveWidget: ~
---

Fork detection means noticing that there is more than one chain of blocks: that the network, or your own node, has a rival to the chain it follows. It is a plain description more than a formal term. Bitcoin Core has no feature by that name, and its developers use the phrase for the node's own checks for competing chains, most of which have been removed. What an operator has today is a command that lists every chain tip the node knows, two narrow warnings, and outside monitors.

## Most forks are routine

Two miners sometimes find a block at nearly the same moment. For a short while there are two tips, and when the next block arrives, nodes on the losing side switch over in a [reorg](/glossary/reorg-reorganization). Near-simultaneous block finds leave dozens of stale blocks a year (between 28 and 93 a year from 2022 through 2025 in the bitcoin-data/stale-blocks dataset), and 2-block reorgs are rare.

The fork worth detecting is the other kind, a [chain split](/glossary/chain-split), where nodes disagree about the rules and each group keeps building its own chain.

## What getchaintips shows

[`getchaintips`](https://chainquery.com/rpc/getchaintips) returns "all known tips in the block tree, including the main chain as well as orphaned branches". Each tip comes with its height, its hash, a `branchlen` (the length of the branch that joins it to the main chain) and a status.

| Status | What Bitcoin Core's help text says |
|---|---|
| `active` | This is the tip of the active main chain, which is certainly valid |
| `valid-fork` | This branch is not part of the active chain, but is fully validated |
| `valid-headers` | All blocks are available for this branch, but they were never fully validated |
| `headers-only` | Not all blocks for this branch are available, but the headers are valid |
| `invalid` | This branch contains at least one invalid block |

Comments in the source code explain the two commonest. A `valid-fork` tip "was probably the active block once, but was reorganized", and a `valid-headers` tip "was probably never part of the most-work chain".

On December 21, 2026, the Bitcoin Core node powering ChainQuery listed 47 tips: the active one at height 981,111 and 46 side branches, the oldest at height 881,780. Forty-four of the branches were one block long and two were two blocks long. None was `invalid`. A list like that is mostly the debris of ordinary block races.

## What the node warns about by itself

In the source code as it stood on December 21, 2026, Bitcoin Core raises a chain warning in two cases.

- **An invalid chain with much more work.** The node has seen a chain it rejects that is "more than 6 blocks longer than our best chain". The message adds that this "could be due to database corruption or consensus incompatibility with peers", so the node itself may be the one out of step.
- **Unknown new rules.** A rule change this version does not recognize has activated.

An active warning appears in the `warnings` field of [`getblockchaininfo`](https://chainquery.com/rpc/getblockchaininfo), and the `-alertnotify` option runs a command of the operator's choosing when one is raised. On the same day the ChainQuery node's list was empty.

Two older checks are gone. A warning about unfamiliar version numbers in recent blocks was dropped in February 2019, because miners' use of the version field kept setting it off falsely. The detector for long valid forks was deleted in November 2020, after a developer showed that bugs kept it from working at all. So a valid rival chain raises no warning. With more work than the node's own chain it becomes the node's chain, and with less it sits in the `getchaintips` list.

## What one node cannot see

A node lists only the tips it has heard of, and it judges every block by its own rules. Public monitors therefore run several versions and implementations side by side and compare their tips. forkmonitor.info is one, and the [fork watcher](/glossary/fork-watcher) entry covers it.

## Questions people ask

### How do I know if my Bitcoin node is on a fork?

Run `getchaintips` and look past the one-block branches for a branch that keeps growing or one marked `invalid`, and check the `warnings` field of `getblockchaininfo`. Then compare your node's best block hash with an independent node or a public fork monitor, since a node cannot report a chain it has never heard of.

### What does getchaintips return?

A list of every chain tip the node knows, the active one and the end of each side branch. Each has a height, a hash, the branch's length and one of five statuses.

### Does Bitcoin Core warn me about a fork?

Only in two cases: an invalid chain with more than six blocks' more work than its own, and the activation of rules it does not know. It does not warn about short forks or valid side chains.

[The 2013 Chain Fork](/rabbit-hole/2013-chain-fork) follows a split that lasted seven hours and forty-one minutes, and the [safe mode](/glossary/safe-mode-bitcoin-core) entry has the history of the node's fork warnings.

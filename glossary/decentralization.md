---
title: "Decentralization"
searchTitle: "Decentralization: What It Means and How Bitcoin Does It"
searchDescription: "Decentralization means no single party runs a system. What that looks like in Bitcoin, which parts are spread out, and which parts are concentrated."
slug: decentralization
draft: false
updated: "2026-12-21"
shortDefinition: "No single person, company or government is in charge. In Bitcoin, thousands of independent computers check the same rules and nobody can overrule them."
keyTakeaways:
  - "A decentralized system has no central point that can be shut down, pressured or bribed"
  - "Anyone can run a Bitcoin node, and every node checks every block against the rules its owner chose"
  - "A rule change takes hold only if the people running nodes adopt it: in 2017, 83% of the hash power was not enough"
  - "Some parts are concentrated: five pools found 77% of blocks in the year to December 21, 2026"
  - "It is a matter of degree, judged part by part"
sources:
  - { label: "LearnBitcoin - Decentralization (rabbit hole): pools don't own the hash rate, and individual miners point their hardware at whichever pool they choose; Bitcoin Core dominates by node count; developers can propose changes and can't impose them; decentralization costs throughput and convenience; the test of whether ten specific people, coordinating, could change the rules, freeze funds or shut it down", url: "https://www.learnbitcoin.com/rabbit-hole/decentralization" }
  - { label: "Satoshi Nakamoto - Bitcoin v0.1 released, the Cryptography Mailing List (January 8, 2009): 'It's completely decentralized with no server or central authority'", url: "https://www.metzdowd.com/pipermail/cryptography/2009-January/014994.html" }
  - { label: "Paul Baran - On Distributed Communications: I. Introduction to Distributed Communications Networks (RAND memorandum RM-3420-PR, 1964), section I: a network to let stations talk with one another after an enemy attack; networks factor into centralized (star) and distributed (grid or mesh); the centralized network 'is obviously vulnerable as destruction of a single central node destroys communication between the end stations'; a set of stars joined into a larger star is sometimes called decentralized, 'because complete reliance upon a single point is not always required'", url: "https://www.rand.org/pubs/research_memoranda/RM3420/RM3420-chapter1.html" }
  - { label: "Satoshi Nakamoto - Bitcoin: A Peer-to-Peer Electronic Cash System (2008), abstract and sections 1 and 12: the main benefits are lost if a trusted third party is still required; nodes can leave and rejoin the network at will", url: "https://www.learnbitcoin.com/bitcoin.pdf" }
  - { label: "Bitcoin Wiki - Full node: a transaction or block that violates the consensus rules is absolutely rejected, 'even if every other node on the network thinks that it is valid'; for full nodes, miners can only reorder or remove transactions", url: "https://en.bitcoin.it/wiki/Full_node" }
  - { label: "LearnBitcoin - Fair Questions (Journey chapter): anyone can run a node, and thousands of people and organizations do; when China banned mining in 2021, blocks came more slowly for some weeks and never stopped; most people buy and sell through an exchange, which usually holds its customers' coins and which a government can order to freeze an account", url: "https://www.learnbitcoin.com/journey/fair-questions" }
  - { label: "BIP 3 - Updated BIP Process, by Murch (assigned January 9, 2025; status: Deployed): the BIP process has no council or committee that accepts proposals, 'The BIP Process does not have such a decision body'; after a BIP is complete, 'it is up to the Bitcoin community to evaluate, adopt, ignore, or reject a BIP'", url: "https://github.com/bitcoin/bips/blob/master/bip-0003.md" }
  - { label: "Digital Currency Group - Bitcoin Scaling Agreement at Consensus 2017, the New York Agreement (May 23, 2017, archived): activate SegWit and 'a 2 MB hard fork within six months'; as of May 25, 2017 the signers represented 58 companies and 83.28% of hashing power", url: "https://web.archive.org/web/20171223044102/https://medium.com/@DCGco/bitcoin-scaling-agreement-at-consensus-2017-133521fe9a77" }
  - { label: "Mike Belshe - Segwit2x Final Steps (bitcoin-segwit2x list, November 8, 2017, archived): 'it is clear that we have not built sufficient consensus for a clean blocksize upgrade at this time'; the organizers suspend the planned 2MB upgrade", url: "https://www.learnbitcoin.com/archive/lists/segwit2x/t/2017/segwit2x-final-steps#m-e7b6eb8c" }
  - { label: "mempool.space API - mining pool shares over the last year (live; read December 21, 2026, 14:53 UTC: Foundry USA 14,430 of 52,225 blocks, 27.6%; with AntPool, F2Pool, ViaBTC and SpiderPool, the five largest found 40,437 blocks, 77.4%)", url: "https://mempool.space/api/v1/mining/pools/1y" }
  - { label: "LearnBitcoin - Mining (rabbit hole), section 8: most miners don't solo-mine, they join a pool; the hash rate in a pool comes from individual miners, who can switch pools at will; Stratum V2 enables miners, not pools, to choose which transactions go into blocks", url: "https://www.learnbitcoin.com/rabbit-hole/mining" }
  - { label: "Stratum V2 specification - Job Declaration Protocol: coordinates custom work, 'avoiding scenarios where Pools are unilaterally imposing work on miners'; pools that opt in 'are only responsible for accounting shares and distributing rewards'", url: "https://github.com/stratum-mining/sv2-spec/blob/main/06-Job-Declaration-Protocol.md" }
  - { label: "Cambridge Centre for Alternative Finance - Cambridge Digital Mining Industry Report: Global Operations, Sentiment, and Energy Use (April 2025): among the mining firms surveyed, Bitmain had an 82.0% share of the market for mining machines, MicroBT 15.0% and Canaan 2.1%; the United States had 75.4% of reported activity, a share the report says may be overstated", url: "https://www.jbs.cam.ac.uk/wp-content/uploads/2025/04/2025-04-cambridge-digital-mining-industry-report.pdf" }
  - { label: "Cambridge Judge Business School - Cambridge study: sustainable energy rising in Bitcoin mining (April 28, 2025): a survey of 49 digital mining firms; the US at 75.4% of total reported Bitcoin mining activity, followed by Canada at 7.1%", url: "https://www.jbs.cam.ac.uk/2025/cambridge-study-sustainable-energy-rising-in-bitcoin-mining/" }
  - { label: "Cambridge Judge Business School - New data reveals timeline of China's bitcoin mining exodus (July 15, 2021): China's share of total Bitcoin mining power fell from 75.5% in September 2019 to 46% in April 2021, before the crackdown its government announced in June 2021", url: "https://www.jbs.cam.ac.uk/2021/new-data-reveals-timeline-of-chinas-bitcoin-mining-exodus/" }
  - { label: "Bitcoin Core - CONTRIBUTING.md: an open contributor model where anyone is welcome to contribute; no particular concept of 'Bitcoin Core developers' in the sense of privileged people; 'some hierarchy is necessary for practical purposes', so repository maintainers are responsible for merging pull requests", url: "https://github.com/bitcoin/bitcoin/blob/master/CONTRIBUTING.md" }
relatedTerms:
  - anti-sybil-mechanism
  - byzantine-fault-tolerance
  - consensus-parameter
  - decentralized-exchange-dex
  - mining-centralization
  - mining-colocation
  - proof-work-pow
  - full-node
  - node
  - node-headcount
  - miner
  - mining-pool
  - pooled-mining
  - geographic-mining-distribution
  - bitcoin-governance
  - bitcoin-core
  - bip-bitcoin-improvement-proposal
  - counterparty-risk
  - self-custody
liveWidget: ~
---

Decentralization means that no single person, company or government is in charge of a system. Decisions and record-keeping are spread across many independent participants, so there is no head office to close and nobody whose word binds everyone else. The announcement of Bitcoin's first release, on January 8, 2009, called it "completely decentralized with no server or central authority."

## Where the word comes from

In 1964 Paul Baran, writing for RAND, compared ways to wire a communications network that had to survive an attack. A centralized network, he wrote, "is obviously vulnerable as destruction of a single central node destroys communication between the end stations." A set of linked hubs is "sometimes called a 'decentralized' network, because complete reliance upon a single point is not always required."

A bank is the centralized shape. It keeps one ledger, and whoever runs it can freeze an account or reverse a payment, or be ordered to. The Bitcoin [whitepaper](/bitcoin.pdf) set out to do without that "trusted third party."

## How Bitcoin spreads control

**Checking the rules.** A [full node](/glossary/full-node) is a computer that checks every block and every payment against the rules in the software its owner chose to run. A block that breaks a rule is rejected, in the Bitcoin Wiki's words, "even if every other node on the network thinks that it is valid." Thousands of people and organizations run one.

**Adding blocks.** A [miner](/glossary/miner) competes to add the next block, and miners can join or leave at will. They choose which valid payments go in and in what order, but the rules for what counts as valid are not theirs to set.

**Changing the rules.** Nobody can push an update to every node. A proposal is written up as a [BIP](/glossary/bip-bitcoin-improvement-proposal), and the BIP process says of itself that it has no "decision body": it is "up to the Bitcoin community to evaluate, adopt, ignore, or reject" each one. That was tested in 2017. Companies speaking for 83.28% of the network's hashing power agreed to a hard fork to 2 MB blocks, and on November 8 the organizers called it off, writing that they had "not built sufficient consensus." [The Block Size War](/rabbit-hole/block-size-war) tells the story.

## Where Bitcoin is concentrated

**Mining pools.** Most miners join a pool, and the pool decides what goes into the blocks its members work on. In the year to December 21, 2026, the largest pool found 27.6% of all blocks and the five largest found 77.4%. The machines still belong to the miners, who can point them at another pool. A newer protocol, Stratum V2, lets a miner choose its own transactions and leaves the pool "only responsible for accounting shares and distributing rewards." [Mining centralization](/glossary/mining-centralization) covers the risks.

**Hardware and geography.** Cambridge's 2025 survey of mining firms put one manufacturer, Bitmain, at 82% of the market for mining machines. The United States had 75.4% of the mining the firms reported, a share Cambridge says may be overstated.

**Software.** Most nodes run one program, [Bitcoin Core](/glossary/bitcoin-core). Its contributor guide says there are no "privileged people", and also that "some hierarchy is necessary for practical purposes": maintainers merge the changes. They cannot make anyone install a release.

**Custody.** Most people buy through an exchange, which usually holds its customers' coins. For those coins a company is back in the middle, one a government can order to freeze an account. That is [counterparty risk](/glossary/counterparty-risk).

## Why decentralization matters

Bitcoin's other promises depend on this one. If a board could vote to raise the 21 million limit, or one company could be ordered to block a payment, neither the limit nor the open access would be worth much.

The hardest test came in 2021. China held 46% of the world's mining that April, by Cambridge's count, and in June its government announced a crackdown on it. Blocks came more slowly for some weeks and kept coming.

What you give up is convenience: a decentralized system has no help desk, and nobody in it can undo your mistake.

## What to watch out for

The word is used loosely. Plenty of projects call themselves decentralized while a company, a foundation or a few large holders can still change the rules. A fair test is to ask whether a small group, acting together, could rewrite the rules, freeze funds or switch the system off.

## Questions people ask

### What does decentralization mean in simple terms?

Nobody is in charge. A decentralized system is run by many independent participants who follow shared rules, and no one of them can change those rules, block a user or turn the system off alone. The opposite is a centralized system, where one organization holds that power.

### Is Bitcoin decentralized?

In the ways that matter most, yes: anyone can run a node, every node checks the rules for itself, and nobody can force a rule change on the rest. Some parts are concentrated, though. A few pools assemble most blocks, and most nodes run Bitcoin Core. It is a matter of degree.

### Who controls Bitcoin?

No one person or organization. Developers write the software and cannot make anyone run it. Miners build the blocks and cannot make a node accept an invalid one. Each node operator enforces the rules they chose, so a change takes hold only when enough of them adopt it. [Bitcoin governance](/glossary/bitcoin-governance) describes how changes get made.

### Which parts of Bitcoin are concentrated?

Mining pools are the plainest case: in the year to December 21, 2026, five pools found 77.4% of all blocks. Mining machines come mostly from one maker, most nodes run one program, and many coins sit with exchanges.

The [Decentralization](/rabbit-hole/decentralization) rabbit hole goes deeper, with the measurements and the 2017 fight. For the two jobs anyone can take up, see [Mining](/rabbit-hole/mining) and [Run Your Own Node](/rabbit-hole/run-your-own-node).

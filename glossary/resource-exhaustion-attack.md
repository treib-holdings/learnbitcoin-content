---
title: "Resource Exhaustion Attack"
searchTitle: "Resource Exhaustion Attack: How Bitcoin Nodes Resist DoS"
searchDescription: "A resource exhaustion attack tries to use up a node's memory, CPU, disk or bandwidth. The limits Bitcoin Core sets against it, and the bugs it has fixed."
slug: resource-exhaustion-attack
draft: false
updated: "2026-12-22"
shortDefinition: "A denial-of-service attack that tries to use up a node's memory, CPU, disk or bandwidth so that the node slows down, stalls or crashes."
keyTakeaways:
  - "Aimed at a node's capacity: memory, processor time, disk, bandwidth and connection slots"
  - "Nodes defend with caps on mempool, message and transaction sizes, per-peer rate limits, and by disconnecting peers that break protocol rules"
  - "An ongoing problem: as of October 2026, Bitcoin Core's security advisories list denial-of-service fixes as recent as October 2025"
  - "Fixes ship before the details are published, so running a maintained release is the main protection"
  - "It needs no mining power and changes nothing on the chain, unlike a 51% attack"
sources:
  - { label: "Bitcoin Core 31.1 source - src/kernel/mempool_options.h: DEFAULT_MAX_MEMPOOL_SIZE_MB is 300, the default cap on mempool memory use (released July 2026)", url: "https://raw.githubusercontent.com/bitcoin/bitcoin/v31.1/src/kernel/mempool_options.h" }
  - { label: "Bitcoin Core 31.1 source - src/txmempool.cpp: TrimToSize evicts the lowest-feerate transactions while the mempool is over its cap and raises the mempool minimum fee above the fee rate it evicted (released July 2026)", url: "https://raw.githubusercontent.com/bitcoin/bitcoin/v31.1/src/txmempool.cpp" }
  - { label: "Bitcoin Core 31.1 source - src/net.h: 125 connections by default in that version, with slots for 8 full-relay, 2 block-relay-only and 1 feeler outbound connection taken out of the total before inbound peers get theirs; no message over 4 MB accepted; -maxuploadtarget unlimited by default (released July 2026)", url: "https://raw.githubusercontent.com/bitcoin/bitcoin/v31.1/src/net.h" }
  - { label: "Bitcoin Core 32.0 release notes (October 2026): the default maximum number of automatic peer connections (-maxconnections) 'has increased from 125 to 200'; by default 'transaction-relaying peers may use at most 50% of inbound connection slots'; 'The number of automatic outbound connections is unchanged'", url: "https://github.com/bitcoin/bitcoin/blob/v32.0/doc/release-notes.md" }
  - { label: "Bitcoin Core 31.1 source - src/net_processing.cpp: one Misbehaving() call marks a peer to be disconnected and discouraged; an INV message with more than 50,000 entries counts as misbehavior; address records are processed at 0.1 per second per peer on average (released July 2026)", url: "https://raw.githubusercontent.com/bitcoin/bitcoin/v31.1/src/net_processing.cpp" }
  - { label: "Bitcoin Core 31.1 source - src/banman.h: bans are set by hand with setban; misbehaving peers are discouraged instead of banned, as they once were; discouraged peers are never connected to, not gossiped and preferred for eviction; neither banning nor discouragement protects against denial of service, since an attacker can reconnect from another IP address (released July 2026)", url: "https://raw.githubusercontent.com/bitcoin/bitcoin/v31.1/src/banman.h" }
  - { label: "Bitcoin Core 31.1 source - src/policy/policy.h: transactions over 400,000 weight units are not relayed; default cluster limit of 64 transactions (released July 2026)", url: "https://raw.githubusercontent.com/bitcoin/bitcoin/v31.1/src/policy/policy.h" }
  - { label: "Bitcoin Core 31.1 source - src/policy/policy.cpp: signature hashing costs O(ninputs*txsize), and the 400,000 weight-unit cap mitigates CPU exhaustion attacks (released July 2026)", url: "https://raw.githubusercontent.com/bitcoin/bitcoin/v31.1/src/policy/policy.cpp" }
  - { label: "Bitcoin Core 31.1 source - src/consensus/consensus.h: block weight limit of 4,000,000 and block signature-operation cost limit of 80,000 (released July 2026)", url: "https://raw.githubusercontent.com/bitcoin/bitcoin/v31.1/src/consensus/consensus.h" }
  - { label: "BIP 143 - Transaction Signature Verification for Version 0 Witness Program: legacy hashing grows with the square of the sigop count, a 1 MB transaction with 5,569 sigops could take 25 seconds to verify against about 2 seconds for a 1 MB block in 2015, and the new digest applies only to version 0 witness programs", url: "https://github.com/bitcoin/bips/blob/master/bip-0143.mediawiki" }
  - { label: "Bitcoin Core - CVE-2018-17144 full disclosure: the bug had both a denial-of-service component and an inflation vulnerability (September 20, 2018)", url: "https://bitcoincore.org/en/2018/09/20/notice/" }
  - { label: "Bitcoin Core - security advisories: remote crashes and memory or CPU exhaustion from malformed or spammed P2P messages (addr, getdata, INV, headers), and two disk-filling bugs fixed in v30.0 on October 10, 2025 (list as of October 2026); the same page gives the disclosure policy, read December 21, 2026: low severity bugs are disclosed two weeks after a major version with the fix is released, medium and high severity bugs two weeks after the last affected release reaches end of life", url: "https://bitcoincore.org/en/security-advisories/" }
  - { label: "Bitcoin Core - Disclosure of CVE-2015-3641 (July 3, 2024): received messages could be as large as 32 MiB, and 'An attacker could force a node to allocate this much RAM per connection'; the limit was cut to 2 MiB and later set at 4 MB; fixed in 0.10.1, released April 27, 2015", url: "https://bitcoincore.org/en/2024/07/03/disclose_receive_buffer_oom/" }
  - { label: "Bitcoin Core - CVE-2024-52919, Remote crash due to addr message spam (July 31, 2024): spamming addr messages could overflow a 32-bit counter in the address manager and crash the node; fix released in v22.0", url: "https://bitcoincore.org/en/2024/07/31/disclose-addrman-int-overflow/" }
  - { label: "Bitcoin Core - CVE-2024-52919, Remote crash due to addr message spam, part 2 (April 28, 2025): v22.0 limited insertions to 1 address per peer every 10 seconds; v29.0, released April 14, 2025, made the identifier 64-bit", url: "https://bitcoincore.org/en/2025/04/28/disclose-cve-2024-52919/" }
  - { label: "Bitcoin Core - CVE-2019-25220, Memory DoS due to headers spam (September 18, 2024): before v24.0.1 chains of low-difficulty headers could be used to remotely crash a node; since the fix a node first verifies that a presented chain has enough work before storing it; 24.0.1 released December 12, 2022", url: "https://bitcoincore.org/en/2024/09/18/disclose-headers-oom/" }
  - { label: "Bitcoin Core - Disclosure of CVE-2024-35202 (October 8, 2024): before v25.0 an attacker could remotely crash a node by triggering an assertion in the blocktxn message handling of compact block relay; 25.0 released May 25, 2023", url: "https://bitcoincore.org/en/2024/10/08/disclose-blocktxn-crash/" }
  - { label: "Bitcoin Core - Disclosure of DoS due to inv-to-send sets growing too large (October 8, 2024): 'Network conditions in early May 2023 triggered this DoS and affected block and transaction propagation'; sorting the sets took nearly all the time of the P2P communication thread; fixed in v25.0", url: "https://bitcoincore.org/en/2024/10/08/disclose-large-inv-to-send/" }
  - { label: "Bitcoin Core - CVE-2025-54604, Disk filling from spoofed self connections (October 24, 2025): a log-filling bug of low severity, fixed by rate-limiting the log; fix released in v29.1 and v30.0", url: "https://bitcoincore.org/en/2025/10/24/disclose-cve-2025-54604/" }
  - { label: "Bitcoin Core - CVE-2025-54605, Disk filling from invalid blocks (October 24, 2025): a node logged every invalid block of certain kinds, so repeating one could fill the disk; fixed by rate-limiting the log in v29.1 and v30.0", url: "https://bitcoincore.org/en/2025/10/24/disclose-cve-2025-54605/" }
  - { label: "Satoshi Nakamoto - Bitcoin whitepaper (2008), sections 4 and 11: the honest chain outpaces competitors while a majority of CPU power is honest; an attacker with a faster chain 'can only try to change one of his own transactions to take back money he recently spent'", url: "https://www.learnbitcoin.com/bitcoin.pdf" }
relatedTerms:
  - eclipse-attack
  - fee-sniping
  - griefing-attack
  - node-autoban
  - peer-management
  - mempool
  - bip-143
  - bip-152-compact-blocks
  - full-node
liveWidget: ~
---

A resource exhaustion attack is a denial-of-service attack in which the attacker tries to use up a target [node](/glossary/node)'s CPU, memory, disk or bandwidth so that the node slows down, stalls or crashes. A stalled node cannot process new transactions and blocks. Bitcoin Core defends itself mainly with limits on what any single message, transaction or connection can cost it.

## What an attacker goes after

- **Memory.** Flood the network with low-fee transactions to fill up each node's [mempool](/glossary/mempool). Bitcoin Core caps it at 300 MB of memory by default. When the mempool is full, the node evicts the transactions paying the lowest fee rate and raises the minimum fee rate it will accept, so the spam has to actually pay competitive fees, which gets expensive.
- **CPU.** With Bitcoin's original signature scheme, checking each signature means hashing data that grows with the size of the whole transaction. BIP 143 gives a 2015 example: a normal 1 MB block took about 2 seconds to verify, but a single 1 MB transaction with 5,569 signature operations could take 25 seconds. [BIP 143](/glossary/bip-143) fixed this for the new inputs SegWit introduced. Older-style inputs still work the old way, so Bitcoin Core will not relay a transaction heavier than 400,000 weight units, a tenth of a block. Its code says this cap "mitigates CPU exhaustion attacks."
- **Bandwidth.** Send oversized or endless messages. Bitcoin Core rejects any message over 4 MB, disconnects a peer that sends an `INV` message listing more than 50,000 items, and processes on average no more than one address every ten seconds from each peer.
- **Connection slots.** Open many incoming connections. Bitcoin Core allows 200 connections by default since version 32.0 (125 before) and keeps 11 of them for connections it opens itself (8 full-relay, 2 block-relay-only and 1 "feeler"), so incoming peers can never take them all.
- **Disk.** Bitcoin Core 30.0 (October 2025) fixed two bugs of this kind: an attacker could fill a node's disk by faking connections from the node to itself over a long time, or by sending it invalid blocks over and over. In both cases the node wrote to its log every time.

## The layers of defense

- **Consensus rules.** Limits every node enforces on blocks, such as the block weight limit of 4 million weight units and a cap on signature operations per block.
- **Relay policy.** Rules each node applies to unconfirmed transactions and to its peers: the caps above, and a default limit of 64 linked unconfirmed transactions in one cluster.
- **Per-peer consequences.** A peer that breaks certain protocol rules is disconnected after a single offense, and its address is "discouraged" (see [node autoban](/glossary/node-autoban)).

Bitcoin Core's own code points out the limit of blocking peers: neither banning nor discouraging an address protects against a denial-of-service attack, because the attacker can reconnect from another IP address. The other defenses cap the cost of a message, transaction or connection whoever sends it.

## Bugs found and fixed

Bitcoin Core's security advisories describe places where a limit was missing:

- **Oversized messages (CVE-2015-3641).** Until version 0.10.1 (April 27, 2015) a peer could make a node set aside up to 32 MiB of memory per connection for one message. The fix led to today's 4 MB cap.
- **Address spam (CVE-2024-52919).** Enough `addr` messages could overflow a counter and crash the node. Version 22.0 added the limit of one address per peer every ten seconds, and 29.0 (April 2025) widened the counter.
- **Header spam (CVE-2019-25220).** Long chains of low-difficulty block headers could fill a node's memory and crash it. Since 24.0.1 (December 12, 2022) a node checks that such a chain has enough work behind it before storing it.
- **Compact block replies (CVE-2024-35202).** A bad `blocktxn` message in [compact block](/glossary/bip-152-compact-blocks) relay could crash a node. Fixed in 25.0 (May 2023).

One problem showed up on the live network. In early May 2023 heavy transaction traffic left nodes spending nearly all their network time sorting lists of transactions to announce, which slowed the relay of blocks and transactions. Version 25.0 fixed it that month.

Details come out late on purpose. Under the project's policy, medium and high severity bugs are disclosed two weeks after the last affected release reaches end of life. The fix is in maintained releases long before that, so keeping a node on one is the main protection.

## Questions people ask

### What is a resource exhaustion attack?

It is a denial-of-service attack that works by using something up: memory, processor time, disk space, bandwidth or connection slots. Against a Bitcoin node it comes as spam or malformed messages meant to stall it or crash it.

### How does Bitcoin Core defend against denial of service?

With limits on what any one message, transaction or peer can cost. By default it caps the mempool at 300 MB, refuses messages over 4 MB and will not relay transactions over 400,000 weight units. A peer that breaks certain protocol rules is disconnected.

### Has a Bitcoin node ever been crashed this way?

Bitcoin Core's advisories describe bugs through which a peer could have crashed or stalled a node, among them CVE-2019-25220 and CVE-2024-35202. Both were fixed before the advisories came out. Of CVE-2018-17144, a crash bug that was also an inflation bug, the 2018 disclosure says: "We are unaware of any attempts to exploit this vulnerability." The advisories do record the May 2023 slowdown on the live network.

### How is this different from a 51% attack?

A 51% attack needs a majority of the network's mining power and is aimed at the chain: the whitepaper says such an attacker "can only try to change one of his own transactions to take back money he recently spent." A resource exhaustion attack needs no mining power and is aimed at individual nodes.

[Run Your Own Node](/rabbit-hole/run-your-own-node) covers what a node asks of a computer and a connection. An [eclipse attack](/glossary/eclipse-attack) isolates a node instead.

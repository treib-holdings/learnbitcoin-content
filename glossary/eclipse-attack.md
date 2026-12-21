---
title: "Eclipse Attack"
searchTitle: "Eclipse Attack: Cutting a Bitcoin Node Off From Its Peers"
searchDescription: "An eclipse attack takes over every connection a Bitcoin node has, so it sees only what the attacker shows it. How it works and how Bitcoin Core defends itself."
slug: eclipse-attack
draft: false
updated: "2026-12-21"
shortDefinition: "An attack that takes over every connection a node has to other nodes, so the attacker decides which blocks and transactions it sees."
keyTakeaways:
  - "The attacker fills all of a node's connections, cutting it off from honest peers"
  - "An eclipsed full node still checks every block; the attacker controls which blocks and transactions reach it"
  - "Described for Bitcoin in a 2015 paper; three of its countermeasures shipped in Bitcoin Core 0.10.1 that April"
  - "Later defenses: feeler connections, test-before-evict, block-relay-only peers and anchors"
  - "One connection to an honest peer is enough to break the eclipse"
sources:
  - { label: "Ethan Heilman, Alison Kendler, Aviv Zohar and Sharon Goldberg - Eclipse Attacks on Bitcoin's Peer-to-Peer Network (24th USENIX Security Symposium, August 2015): the attacker monopolizes all of the victim's incoming and outgoing connections; nodes made eight outgoing connections and accepted up to 117 incoming; 32 distinct /24 address blocks (8192 addresses) or a botnet of 4600 bots succeed with at least 85% probability, and 400 bots sufficed on live nodes; disclosed to the Bitcoin Core developers in 02/2015; countermeasures 1, 2 and 6 deployed in v0.10.1", url: "https://www.usenix.org/system/files/conference/usenixsecurity15/sec15-paper-heilman.pdf" }
  - { label: "USENIX - presentation page for the paper, with its abstract: an adversary controlling a sufficient number of IP addresses can monopolize all connections to and from a victim bitcoin node, then use the victim for N-confirmation double spending, selfish mining and adversarial forks", url: "https://www.usenix.org/conference/usenixsecurity15/technical-sessions/presentation/heilman" }
  - { label: "Bitcoin Core 0.10.1 release notes, P2P protocol and network code: addrman's bucket placement made deterministic (countermeasure 1 against eclipse attacks); 'Do not bias outgoing connections towards fresh addresses (countermeasure 2 against eclipse attacks)'; 'Scale up addrman (countermeasure 6 against eclipse attacks)'", url: "https://github.com/bitcoin/bitcoin/blob/master/doc/release-notes/release-notes-0.10.1.md" }
  - { label: "bitcoin.org - Bitcoin Core version 0.10.1 released (27 April 2015)", url: "https://bitcoin.org/en/release/v0.10.1" }
  - { label: "Bitcoin Core 0.14.0 release notes (published March 8, 2017): #8282, 'Feeler connections to increase online addrs in the tried table', by Ethan Heilman", url: "https://bitcoincore.org/en/releases/0.14.0/" }
  - { label: "Bitcoin Core 0.17.0 release notes (published October 3, 2018): #9037, 'Add test-before-evict discipline to addrman', by Ethan Heilman", url: "https://bitcoincore.org/en/releases/0.17.0/" }
  - { label: "Bitcoin Core 0.19.0.1 release notes: by default the node now makes two additional outbound connections used only for block relay; no transactions or addr messages are processed on them; they 'should make some partitioning attacks more difficult to carry out' (#15759)", url: "https://bitcoincore.org/en/releases/0.19.0.1/" }
  - { label: "Bitcoin Core 0.20.0 release notes (published June 3, 2020): a new -asmap option diversifies connections by Autonomous System; it is experimental, 'so the legacy /16 prefix mapping of IP addresses remains the default'", url: "https://bitcoincore.org/en/releases/0.20.0/" }
  - { label: "Bitcoin Core 0.21.0 release notes (published January 14, 2021): the client writes anchors.dat at shutdown with the addresses of its two outbound block-relay-only peers and tries to reconnect to them at the next start, which 'prevents an attacker from using node restarts to trigger a complete change in peers' (#17428)", url: "https://bitcoincore.org/en/releases/0.21.0/" }
  - { label: "Bitcoin Core 26.0 release notes (published December 6, 2023): nodes with multiple reachable networks actively try to keep at least one outbound connection to each, which 'improves individual resistance to eclipse attacks' (#27213)", url: "https://bitcoincore.org/en/releases/26.0/" }
  - { label: "Bitcoin Core source - src/node/connection_types.h: feeler connections are short-lived connections made to check that a node is alive, used for test-before-evict and to move addresses from the new table to the tried table; block-relay-only connections help prevent partition attacks and, by not relaying transactions or addresses, are harder for a third party to detect; anchors are read from anchors.dat", url: "https://github.com/bitcoin/bitcoin/blob/master/src/node/connection_types.h" }
  - { label: "Bitcoin Core source - src/addrman.h, 'Stochastic address manager': design goal 'Make sure no (localized) attacker can fill the entire table with his nodes/addresses'; addresses are sorted into buckets by address range (/16 for IPv4), or by AS if an asmap is provided; before a good address replaces one in the tried table a feeler connection to the old address is attempted", url: "https://github.com/bitcoin/bitcoin/blob/master/src/addrman.h" }
  - { label: "Bitcoin Core source - src/net.h: 8 full-relay and 2 block-relay-only automatic outgoing connections; the feeler loop runs once every 2 minutes and the extra block-relay-only connection loop once every 5 minutes", url: "https://github.com/bitcoin/bitcoin/blob/master/src/net.h" }
  - { label: "Bitcoin Core source - src/net.cpp, ThreadOpenConnections: outbound IPv4/IPv6 connections, other than feelers, must be to distinct network groups; a periodic extra block-relay-only peer syncs headers, 'to make eclipse attacks very difficult to pull off, because every few minutes we're finding a new peer to learn headers from'", url: "https://github.com/bitcoin/bitcoin/blob/master/src/net.cpp" }
  - { label: "Bitcoin Core documentation - doc/tor.md, Privacy recommendations: a node that listens on multiple networks (a bridge node) increases 'the cost and complexity of launching eclipse and partition attacks'", url: "https://github.com/bitcoin/bitcoin/blob/master/doc/tor.md" }
  - { label: "Bitcoin Core documentation - doc/i2p.md: there may be fewer I2P peers than Tor or IP ones, so 'using I2P alone without other networks may make a node more susceptible to Sybil attacks'", url: "https://github.com/bitcoin/bitcoin/blob/master/doc/i2p.md" }
  - { label: "Satoshi Nakamoto - Bitcoin: A Peer-to-Peer Electronic Cash System (2008), section 5: 'Nodes accept the block only if all transactions in it are valid and not already spent'", url: "https://www.learnbitcoin.com/bitcoin.pdf" }
  - { label: "Bitcoin Optech - Eclipse attacks (topic page): an eclipse attack occurs 'when a node is isolated from all honest peers but remains connected to at least one malicious peer'; an index of the Bitcoin Core changes made against it", url: "https://bitcoinops.org/en/topics/eclipse-attacks/" }
relatedTerms:
  - dedicated-ip-nodes
  - i2p-invisible-internet-project
  - node
  - race-attack
  - replay-attack
  - resource-exhaustion-attack
  - tor-hidden-service
  - peer-discovery
  - peer-management
  - asmap
  - double-spend
  - full-node
sameAs:
  - "https://bitcoinops.org/en/topics/eclipse-attacks/"
liveWidget: ~
---

An eclipse attack cuts one Bitcoin [node](/glossary/node) off from the rest of the network. The attacker takes over every connection the node has to other nodes, so everything it hears about new blocks and transactions comes from the attacker. The node keeps running, but it sees only what the attacker chooses to show it.

## How it works

On Bitcoin's network a peer is known only by its internet address, and a node [learns addresses](/glossary/peer-discovery) from the peers it already has. It keeps them in tables on disk and picks from those tables whenever it needs a new connection. An eclipse attack goes after the tables.

The attack was worked out for Bitcoin in 2015 by Ethan Heilman, Alison Kendler, Aviv Zohar and Sharon Goldberg, in the paper "Eclipse Attacks on Bitcoin's Peer-to-Peer Network". At the time a node made eight outgoing connections and, if it could be reached from the internet, accepted up to 117 incoming ones. The paper's attacker connects to the victim again and again from addresses it controls. That fills the victim's table of addresses known to work with the attacker's own, while the table of untried addresses is flooded with junk. Then the attacker waits for the node to restart. On restart the node picks all eight outgoing connections from the poisoned tables, and the attacker takes the incoming slots as well.

The main cost was addresses. By the paper's estimate an attacker holding 32 blocks of internet addresses (8,192 addresses in all), or a botnet of 4,600 machines, could eclipse a victim with at least 85% probability. In tests on the authors' own live nodes, 400 machines were enough.

## What the attacker gains

An eclipsed full node still checks every block and transaction against the rules, so the attacker cannot make it accept coins that do not exist. What the attacker controls is which blocks and transactions reach the node, and whether anything the node sends gets out.

That is enough for a [double spend](/glossary/double-spend). The attacker pays an eclipsed merchant with one transaction and sends a conflicting one to everyone else. The merchant's node cannot pass its copy on, and the other one confirms. If some miners are eclipsed too, the attacker can show the merchant confirmations on a chain the rest of the network will discard. An eclipsed miner wastes its work on blocks the network will never accept.

## How Bitcoin Core defends against it

The authors told Bitcoin Core's developers in February 2015, and version 0.10.1, released that April, shipped three of their countermeasures. An address now always lands in the same slot of a table, so sending it again gains nothing. The node stopped favoring the freshest addresses, and the tables were made four times larger.

- **Feeler connections** (0.14.0, March 2017). About every two minutes the node makes a short test connection to an address it has not tried, which keeps its table of working addresses stocked.
- **Test before evict** (0.17.0, October 2018). Before a new address replaces an old one in that table, the node tries the old one and keeps it if it still answers.
- **Block-relay-only connections** (0.19.0.1). Two more outgoing connections carry blocks and nothing else, no transactions or addresses, which makes them harder for an outsider to detect.
- **Anchors** (0.21.0, January 2021). At shutdown the node saves the addresses of those two peers and reconnects to them at the next start. The release notes say this "prevents an attacker from using node restarts to trigger a complete change in peers."
- **Spread-out peers.** Outgoing connections must go to different address ranges, and an optional map, [asmap](/glossary/asmap), groups addresses by network operator instead. Since 26.0 (December 2023) a node that can reach several networks keeps at least one outgoing connection on each.

## Is your node at risk?

The attack in the paper was aimed at the software of early 2015 and at nodes that accept incoming connections, and it needed thousands of addresses and a restart. A node on a current release is a harder target. An eclipse has to be total: one connection to an honest peer breaks it.

Old software is one remaining risk, since the defenses above help only a node that has them. Relying on one small network is another. Bitcoin Core's I2P guide warns that "using I2P alone without other networks may make a node more susceptible to Sybil attacks." Its [Tor](/glossary/tor-hidden-service) guide says a node listening on more than one network raises "the cost and complexity of launching eclipse and partition attacks."

## Questions people ask

### What is an eclipse attack?

It is an attack on a single node's network connections. The attacker takes over all of them, so the node is isolated from honest peers and sees only the blocks and transactions the attacker lets through.

### How does an eclipse attack work?

The attacker feeds the victim so many addresses it controls that the victim's tables of known peers hold little else. When the node restarts and chooses new peers, it chooses the attacker's. In the 2015 paper this took a few thousand internet addresses.

### How does Bitcoin Core defend against eclipse attacks?

It makes the address tables hard for one party to fill: the node tests an old address before replacing it and spreads outgoing connections across address ranges and networks. It also keeps two block-relay-only peers that are hard to spot, and reconnects to them after a restart.

### Is my node at risk of an eclipse attack?

Less than in 2015, if you run a current release, because Bitcoin Core has added defenses in one release after another. An eclipse needs every one of your connections, so a single honest peer defeats it. The setups to avoid are outdated software and a node that uses one small network alone.

For what a node of your own checks and how to set one up, see [Run Your Own Node](/rabbit-hole/run-your-own-node).

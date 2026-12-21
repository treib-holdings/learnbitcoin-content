---
title: "Node Headcount"
searchTitle: "How Many Bitcoin Nodes Are There? How Nodes Are Counted"
searchDescription: "Nobody can count every Bitcoin node. How crawlers count the reachable ones, how the rest are estimated, and why the published figures differ so widely."
slug: node-headcount
draft: false
updated: "2026-12-21"
shortDefinition: "This glossary's label for the number of Bitcoin nodes. Crawlers count the nodes that accept connections; the rest can only be estimated, so figures differ."
keyTakeaways:
  - "\"Node headcount\" is this glossary's label; the usual term is node count"
  - "A crawler only captures listening nodes (Tor and I2P included), missing those that refuse inbound connections"
  - "Nodes that accept no incoming connections cannot be counted, only estimated"
  - "Crawlers list addresses, so a node that listens on two networks can be counted twice"
  - "Ask what a figure includes: reachable nodes only, an estimate of the rest, or nodes that have left Bitcoin's main chain"
sources:
  - { label: "bitnodes.io - independent rebuild of the Bitnodes crawler, run by Rodrigo Martinez and not affiliated with the original project (25,514 reachable nodes on October 9, 2026)", url: "https://bitnodes.io" }
  - { label: "Bitnodes crawler README, Addy Yeow's original code (sends getaddr messages recursively, starting from a set of seed nodes)", url: "https://github.com/ayeowch/bitnodes" }
  - { label: "BTC Nodes API - bitnodes.io snapshot of October 9, 2026, 19:28 UTC (25,514 nodes, main chain at height 970,671; 1,829 nodes with Knots user agents report heights off the main chain: 656 stuck at 961,639 and 1,173 near 976,430, ahead of the main chain)", url: "https://btcnodes.io/api/v1/snapshots/1791574083/" }
  - { label: "Luke Dashjr - Bitcoin node software chart, listening nodes plus his estimate of non-listening ones (about 106,000 at 15:00 UTC on October 10, 2026; its per-version list puts about 7,900 nodes on Knots builds that enforce BIP-110, about 5,000 of them on 29.4.1 or 29.4.2)", url: "https://luke.dashjr.org/programs/bitcoin/files/charts/software.html" }
  - { label: "Luke Dashjr - Bitcoin node count history chart (listening plus estimated non-listening nodes: 104,388 at 00:00 UTC on October 10, 2026)", url: "https://luke.dashjr.org/programs/bitcoin/files/charts/historical.html" }
  - { label: "Bitcoin Knots v29.4.1 release notes, published by Luke Dashjr (September 2, 2026) - a backward-incompatible protocol change that switches Knots to a BLAKE2b proof of work", url: "https://github.com/bitcoinknots/bitcoin/releases/tag/v29.4.1.knots20260508" }
  - { label: "BTC Nodes - reachable nodes split by IPv4, IPv6, onion and I2P (same operator and snapshots as the rebuilt bitnodes.io; 12,510 of the 25,514 nodes on October 9, 2026 were onion addresses)", url: "https://btcnodes.io/nodes/" }
  - { label: "BTC Nodes API - snapshot of December 21, 2026, 20:46 UTC (23,174 entries: 11,733 Tor, 4,823 I2P, 5,799 IPv4, 811 IPv6 and 8 CJDNS; its chain check, against block 970,000 of Bitcoin's main chain, reads 'checkpoint_verified' for all 23,174, with unknown ones left out)", url: "https://btcnodes.io/api/v1/snapshots/1797885972/" }
  - { label: "BTC Nodes - API documentation: snapshot responses 'are keyed by ADDRESS:PORT'; a new snapshot 'is generally available approximately every 10 minutes'", url: "https://btcnodes.io/api/" }
  - { label: "Luke Dashjr - data file behind the node count history chart, one row a day (the row for 00:00 UTC on December 21, 2026: 4,867 listening and 82,421 estimated non-listening nodes, 87,288 in all)", url: "https://luke.dashjr.org/programs/bitcoin/files/charts/data/history.txt" }
  - { label: "Luke Dashjr - data file behind the node software chart: for each kind of node software, a 'listening' count and an 'est_unreachable' figure", url: "https://luke.dashjr.org/programs/bitcoin/files/charts/data/uainfo.json" }
  - { label: "Bitcoin Wiki - Clearing Up Misconceptions About Full Nodes (written March 2016): 'Nobody knows exactly how many full nodes there are'; not all nodes have open ports that can be probed, 'because they are behind firewalls or because their users have configured them to not listen for connections'; a rough estimate credited to theymos, June 6, 2016, of 29,170 full nodes when Bitnodes listed 5,834 listening; open-port nodes 'help bootstrap new nodes by uploading historical blocks'; 'the only node that matters is the one you use'", url: "https://en.bitcoin.it/wiki/Clearing_Up_Misconceptions_About_Full_Nodes" }
  - { label: "Matthias Grundmann, Hedwig Amberg and Hannes Hartenstein (Karlsruhe Institute of Technology) - On the Estimation of the Number of Unreachable Peers in the Bitcoin P2P Network by Observation of Peer Announcements (February 25, 2021): 'While the number of reachable peers can be measured, it is inherently difficult to determine the number of unreachable peers'; their method, which watches the addresses nodes announce, found 'about 31,000 unreachable peers providing useful services were active per day at the end of the year 2020' and by their own validation 'finds about 50 %' of such peers", url: "https://arxiv.org/abs/2102.12774" }
  - { label: "Karlsruhe Institute of Technology, DSN Research Group - Bitcoin Network Monitor: charts 'based on measurements conducted for research purposes', with the methodology in a technical report", url: "https://www.dsn.kastel.kit.edu/bitcoin/" }
  - { label: "Bitcoin Core 32.1 - doc/reduce-traffic.md: 'By default, Bitcoin Core allows up to 200 connections to different peers, 11 of which are outbound. You can therefore, have at most 189 inbound connections'; listening can be switched off with -listen=0", url: "https://github.com/bitcoin/bitcoin/blob/v32.1/doc/reduce-traffic.md" }
  - { label: "LearnBitcoin - Decentralization (rabbit hole): the node counts beside the other measures of who controls Bitcoin", url: "https://www.learnbitcoin.com/rabbit-hole/decentralization" }
relatedTerms:
  - bitcoin-satellite
  - byzantine-fault-tolerance
  - dedicated-ip-nodes
  - decentralization
  - eclipse-attack
  - full-node
  - hidden-service-node
  - node
  - node-autoban
  - node-operator
  - node-synchronization
  - node-uptime
  - peer-discovery
  - bitcoin-knots
  - tor-hidden-service
  - i2p-invisible-internet-project
liveWidget: ~
---

"Node headcount" is this glossary's label for the answer to a common question: how many Bitcoin [nodes](/glossary/node) are there? The usual name is the node count, and nobody knows it exactly. Nodes that accept incoming connections can be found and counted. The rest can only be estimated, which is why figures published in 2026 run from about 23,000 to more than 100,000.

## Why nobody can count them all

Bitcoin has no sign-up and no list of members. A counter finds a node by connecting to it, and many nodes cannot be connected to. By default Bitcoin Core 32.1 makes up to 11 outgoing connections and accepts as many as 189 incoming ones. A node behind a firewall that lets nothing in, or one whose operator has set `-listen=0`, receives none. It checks blocks like any other node, and no crawl will ever find it.

Researchers at the Karlsruhe Institute of Technology put the problem this way in 2021: "While the number of reachable peers can be measured, it is inherently difficult to determine the number of unreachable peers".

## Two kinds of count

- **Reachable (listening) nodes.** Public crawlers (Bitnodes is the best known) start from a few seed nodes, keep asking peers for more addresses, and count every IPv4, IPv6, Tor and I2P node that accepts an inbound connection. The bitnodes.io site, an independent rebuild of the original Bitnodes by a new operator, counted 25,514 on October 9, 2026, including 1,829 Knots nodes that no longer follow Bitcoin's main chain. This is the public-facing fraction of the network.
- **All nodes.** Includes everything reachable plus everything behind NAT, residential firewalls, or simply not advertising itself for inbound. Nobody can connect to these to count them, so any total is an estimate. Luke Dashjr's node counter includes an estimate for them, and it put the total at about 104,000 on October 10, 2026. Dashjr maintains Bitcoin Knots, and that total includes several thousand Knots nodes running versions that no longer follow Bitcoin's main chain.

Readings taken on December 21, 2026 show the same gap. BTC Nodes, where the operator of bitnodes.io publishes the crawler's data, listed 23,174 reachable addresses, 16,556 of them on Tor or I2P. The file behind Dashjr's history chart gave 4,867 listening nodes and an estimate of 82,421 that do not listen, about 87,000 together.

## Why the counts differ

Different methods produce different numbers. bitnodes.io counts only the nodes it can reach, while Luke Dashjr's counter adds its estimate of the ones it can't. Three other things move the figures.

- **What counts as one.** The crawler's list is keyed by address and port. A node that listens on both IPv4 and Tor appears in it twice.
- **Which chain.** The October figure above included 1,829 nodes that had left the main chain. The December snapshot counts only addresses checked against a block of Bitcoin's main chain. Take those 1,829 out of October's count and it comes to 23,685.
- **How the unseen are estimated.** Every method works from indirect signs. A 2016 estimate on the Bitcoin Wiki, credited to theymos, started from the 40 full nodes connected to one listening node and arrived at 29,170 full nodes, when Bitnodes listed 5,834 listening. The Karlsruhe group watched the addresses that nodes announce to each other and found about 31,000 unreachable nodes that offer services to others active per day at the end of 2020. They judged that the method catches about half of such nodes. Dashjr's files give a listening count and an estimate of the rest without saying how the estimate is made.

## What the number is good for

The count is a rough gauge. Reachable nodes do one job the others cannot: the Bitcoin Wiki notes that they "help bootstrap new nodes by uploading historical blocks". Past that, the same page lists the idea that the number of such nodes matters among its myths, and answers that "the only node that matters is the one you use".

Who runs the nodes, and where, matters as much as the total. 20K nodes all run from one cloud provider would be more centralized than 5K nodes spread across home internet connections in 80 countries.

## Questions people ask

### How many Bitcoin nodes are there?

Nobody knows exactly. On December 21, 2026, one public crawler listed 23,174 reachable addresses, and Luke Dashjr's counter, which adds an estimate for nodes that cannot be reached, showed about 87,000. Any figure is one method's answer on one day.

### How are Bitcoin nodes counted?

A crawler connects to a few known nodes, asks each for the addresses of others, and repeats until nothing new turns up. Every address that answers counts as a reachable node. Nodes that take no incoming connections never answer, so their number is estimated from indirect signs, such as the addresses nodes announce to one another.

### Why do node counts differ so much?

They count different things. One figure covers reachable addresses only, and another adds an estimate of unreachable nodes. Counts also differ on whether they include nodes that have left Bitcoin's main chain, and a node listening on several networks can be counted once for each.

### Who counts Bitcoin nodes?

Volunteers and researchers do, and there is no official count. Bitnodes, created by Addy Yeow, was the best-known crawler, and bitnodes.io is now an independent rebuild under a new operator. Luke Dashjr, who maintains Bitcoin Knots, publishes an estimate of all nodes. A research group at the Karlsruhe Institute of Technology publishes measurements of the network.

[Node](/glossary/node) explains what the machines being counted do, [Peer Discovery](/glossary/peer-discovery) covers how they find each other, and the [Decentralization](/rabbit-hole/decentralization) rabbit hole sets the count beside the other measures of who controls Bitcoin.

---
title: "Peer Discovery"
searchTitle: "Peer Discovery: How a Bitcoin Node Finds Other Nodes"
searchDescription: "How a new Bitcoin node finds its first peers: DNS seeds, the fixed seeds built into Bitcoin Core, and the addr and addrv2 messages nodes send each other."
slug: peer-discovery
draft: false
updated: "2026-12-21"
shortDefinition: "How a Bitcoin node finds other nodes to connect to: a few DNS seeds and built-in addresses to get started, then addresses that nodes pass to one another."
keyTakeaways:
  - "Bitcoin has no central list of nodes, so each node keeps its own address book and keeps filling it"
  - "A new node asks DNS seeds, domain names written into the software, for the addresses of some running nodes"
  - "If that brings nothing, it falls back on a list of node addresses built into the program"
  - "After the first connection, nodes tell each other about addresses with the addr and addrv2 messages"
  - "DNS seeds carry some trust, so Bitcoin Core asks them as little as it can"
sources:
  - { label: "Bitcoin developer guide - P2P Network, section Peer Discovery: 'When started for the first time, programs don't know the IP addresses of any active full nodes'; they query DNS names called DNS seeds, hardcoded into Bitcoin Core, which answer with the IP addresses of full nodes that may accept new incoming connections; the seeds are maintained by Bitcoin community members; their results 'are not authenticated', so a malicious seed operator or man-in-the-middle could return only an attacker's nodes, and programs should not rely on DNS seeds exclusively; once connected, peers send addr messages, 'a fully decentralized method of peer discovery'; Bitcoin Core keeps known peers in a persistent on-disk database", url: "https://developer.bitcoin.org/devguide/p2p_network.html" }
  - { label: "Bitcoin developer reference - P2P Networking, sections Addr and GetAddr: a peer that wants incoming connections sends its own address to its peers unsolicited and some of them pass it on; an addr message holds up to 1,000 entries, each with a time, the node's services, a 16-byte IP address and a port; getaddr asks a peer for an addr or addrv2 message", url: "https://developer.bitcoin.org/reference/p2p_networking.html" }
  - { label: "Bitcoin Core source - src/kernel/chainparams.cpp: the DNS seeds for the main network, each with a comment naming its operator (seven of them when read on December 21, 2026, seed.bitcoin.sprovoost.nl among them), and the fixed seeds loaded from chainparams_seed_main", url: "https://github.com/bitcoin/bitcoin/blob/master/src/kernel/chainparams.cpp" }
  - { label: "Bitcoin Core documentation - doc/dnsseed-policy.md, Expectations for DNS Seed operators: 'Bitcoin Core attempts to minimize the level of trust in DNS seeds, but DNS seeds still pose a small amount of risk for the network'; results must be 'fairly selected and functioning Bitcoin nodes'; logging of queries is limited to what the service needs; an operator is expected not to sell or transfer control of the seed", url: "https://github.com/bitcoin/bitcoin/blob/master/doc/dnsseed-policy.md" }
  - { label: "Bitcoin Core source - src/net.cpp: with no known peers the node queries all DNS seeds; otherwise it first tries known addresses for 11 seconds, or 5 minutes with 1,000 or more of them, then queries 3 seeds at a time, to make 'fewer identifying DNS requests' and give 'seeds less influence on the network topology'; at most 32 addresses are taken from one seed; fixed seeds are added after 60 seconds with an empty address book, or at once when DNS seeding is off and no peers were named (read December 21, 2026)", url: "https://github.com/bitcoin/bitcoin/blob/master/src/net.cpp" }
  - { label: "Bitcoin Core documentation - contrib/seeds/README.md: the utility that generates 'the seeds.txt list that is compiled into the client'", url: "https://github.com/bitcoin/bitcoin/blob/master/contrib/seeds/README.md" }
  - { label: "Bitcoin Core - contrib/seeds/nodes_main.txt: the fixed seeds for the main network, which include .onion and .b32.i2p addresses beside IP addresses (read December 21, 2026)", url: "https://github.com/bitcoin/bitcoin/blob/master/contrib/seeds/nodes_main.txt" }
  - { label: "Bitcoin Core documentation - doc/release-process.md: 'Update hardcoded seeds' is a step before every major release", url: "https://github.com/bitcoin/bitcoin/blob/master/doc/release-process.md" }
  - { label: "Bitcoin Core source - src/net_processing.cpp: a node sends getaddr once to each peer it connects out to, 'to help populate/update our addrman', and not to block-relay-only peers; it broadcasts its own address on average every 24 hours; a relayed address goes on to 1 or 2 peers; an addr message holds at most 1,000 records (read December 21, 2026)", url: "https://github.com/bitcoin/bitcoin/blob/master/src/net_processing.cpp" }
  - { label: "Bitcoin Core source - src/addrman.h, the stochastic address manager: tables are dumped to peers.dat; addresses not yet connected to go into 1024 'new' buckets, with 64 of them open to any one source group, and addresses known to be accessible into 256 'tried' buckets; the goal is to 'Make sure no (localized) attacker can fill the entire table with his nodes/addresses'", url: "https://github.com/bitcoin/bitcoin/blob/master/src/addrman.h" }
  - { label: "BIP 155 - addrv2 message, by Wladimir J. van der Laan (assigned February 27, 2019): the 'fixed 16-byte IP address is replaced by a network ID and a variable-length address', so that Tor v3, I2P and CJDNS addresses can be gossiped; up to 1,000 addresses in a message", url: "https://github.com/bitcoin/bips/blob/master/bip-0155.mediawiki" }
  - { label: "Bitcoin Core 0.21.0 release notes - adds Tor v3 support 'and rumoring them over the network to other peers using BIP155'; the node writes anchors.dat at shutdown with its two outbound block-relay-only peers and reconnects to them at the next start, which 'prevents an attacker from using node restarts to trigger a complete change in peers'", url: "https://bitcoincore.org/en/releases/0.21.0/" }
  - { label: "Bitcoin Core - 0.21.0 release announcement (published January 14, 2021)", url: "https://bitcoincore.org/en/2021/01/14/release-0.21.0/" }
  - { label: "Bitcoin Core source - src/init.cpp, help text: -dnsseed ('Query for peer addresses via DNS lookup, if low on addresses'), -fixedseeds, -seednode ('Connect to a node to retrieve peer addresses, and disconnect'), -addnode and -connect ('Connect only to the specified node')", url: "https://github.com/bitcoin/bitcoin/blob/master/src/init.cpp" }
  - { label: "ChainQuery - getnodeaddresses: 'Return known addresses, after filtering for quality and recency. These can potentially be used to find new peers in the network'", url: "https://chainquery.com/rpc/getnodeaddresses" }
relatedTerms:
  - bip-159
  - dedicated-ip-nodes
  - eclipse-attack
  - node
  - node-autoban
  - node-headcount
  - node-operator
  - node-synchronization
  - bip-155-addr-v2
  - peer-management
  - peer-bookmark
  - i2p-invisible-internet-project
  - tor-hidden-service
sameAs:
  - "https://en.bitcoin.it/wiki/Network"
  - "https://en.bitcoin.it/wiki/Satoshi_Client_Node_Discovery"
liveWidget: ~
---

Peer discovery is how a Bitcoin [node](/glossary/node) finds other nodes to connect to. Bitcoin has no central server and no master list of who is running it, so every node keeps its own address book and has to fill it from somewhere. A new node gets its first addresses from a few domain names written into the software, and after that nodes pass addresses to one another.

## Starting from nothing: DNS seeds

"When started for the first time," the Bitcoin developer guide says, "programs don't know the IP addresses of any active full nodes." To find some, Bitcoin Core looks up a short list of domain names called DNS seeds. Each is run by a member of the Bitcoin community and answers a DNS lookup with the IP addresses of nodes that may accept new connections.

The names are in Bitcoin Core's source code, each with a comment naming who runs it. As of December 21, 2026, the list for the main network has seven, `seed.bitcoin.sprovoost.nl` among them. A policy document sets out what is expected of an operator: results that are "fairly selected and functioning Bitcoin nodes", no logging of lookups beyond what the service needs, and no selling or handing over of the seed.

Bitcoin Core leans on the seeds as little as it can. A node with an empty address book asks all of them. A node that already knows some addresses tries those first, for 11 seconds, or for five minutes if it knows a thousand or more. Only then does it ask seeds, three at a time, keeping at most 32 addresses from any one. The code gives the reasons: fewer lookups that could identify the user, and less influence for the seeds over who connects to whom.

## The fallback: fixed seeds

Bitcoin Core also carries a list of node addresses compiled into the program and updated before every major release. If the address book is still empty a minute after startup, the node loads that list. It loads it at once when DNS seeds are switched off and the operator has named no peers. A node set to connect only over Tor or [I2P](/glossary/i2p-invisible-internet-project) is in that position, because Bitcoin Core turns DNS seeding off for it, and the fixed list holds `.onion` and `.b32.i2p` addresses for the purpose.

## After the first contact: addr and addrv2

Once a node is connected, it no longer depends on seeds. It sends a `getaddr` message to peers it has connected out to, and a peer can answer with an `addr` message listing up to 1,000 nodes it knows. A node that accepts incoming connections also announces its own address to its peers, about once a day on average, and each peer passes an announcement on to one or two others.

The original `addr` message gives each address a fixed 16 bytes, enough for IPv4 and IPv6. [BIP 155](/glossary/bip-155-addr-v2) defined `addrv2`, which labels each address with its network and lets the length vary, so that Tor v3, I2P and CJDNS addresses can be passed along too. Bitcoin Core has used it since version 0.21.0 (January 2021).

## The address book

Bitcoin Core saves what it learns in a file named `peers.dat`, so a node that has run before can usually reconnect without asking any seed. Addresses the node has only heard about and addresses it has connected to are kept in separate "new" and "tried" tables, and where a new address is filed depends partly on who supplied it, which limits one source to a fraction of the space. The code states the goal: to "make sure no (localized) attacker can fill the entire table with his nodes/addresses". The [getnodeaddresses](https://chainquery.com/rpc/getnodeaddresses) call returns addresses from the book, and [peer management](/glossary/peer-management) covers which of them a node connects to.

## What to watch out for

The danger is an [eclipse attack](/glossary/eclipse-attack). If every address a node learns belongs to one attacker, the attacker controls what the node sees of the network. The developer guide warns that DNS seed results "are not authenticated", so a dishonest seed operator, or someone tampering with the lookup, could return only an attacker's nodes. The limits on seed use described above are one defense. Since version 0.21.0 Bitcoin Core also records two of its peers at shutdown and reconnects to them at the next start, so that a restart cannot be used to replace all of a node's peers.

An operator can also name peers by hand with `-addnode` or `-connect`, or turn the seeds off with `-dnsseed=0`. [Peer bookmark](/glossary/peer-bookmark) describes those settings.

## Questions people ask

### How does a Bitcoin node find other nodes?

On its first start it looks up DNS seeds, a few domain names written into the software, and gets back the IP addresses of some running nodes. Once connected to any of them, it asks for more addresses and saves them. From then on it mostly uses its own saved list, which other nodes keep adding to.

### What are DNS seeds?

DNS seeds are domain names, listed in Bitcoin Core's source code, that answer a DNS lookup with the IP addresses of Bitcoin nodes. Members of the Bitcoin community run them under a published set of expectations. A node uses them to get started and when it runs low on addresses.

### What is the addr message?

`addr` is the message one node sends another to share the addresses of nodes it knows, up to 1,000 at a time. It is sent in reply to `getaddr`, and also unprompted when a node announces itself.

### What is addrv2?

`addrv2` is the newer form of `addr`, defined in BIP 155. The old message has a fixed 16 bytes for each address, which cannot hold a Tor v3 or I2P address. `addrv2` labels each address with its network and lets the length vary.

[Run Your Own Node](/rabbit-hole/run-your-own-node) walks through setting up a node that does all of this by itself.

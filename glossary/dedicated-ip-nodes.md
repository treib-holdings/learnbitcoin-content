---
title: "Dedicated IP (for Nodes)"
searchTitle: "Reachable Bitcoin Nodes: Port 8333, Public IP and Privacy"
searchDescription: "What lets other nodes connect to yours: port 8333, a router that lets them in, and a public IP address that need not be fixed. And what it costs in privacy."
slug: dedicated-ip-nodes
draft: false
updated: "2026-12-21"
shortDefinition: "This glossary's label for a reachable (listening) node: one that other nodes can connect to at a public IP address. Useful to others, at some cost in privacy."
keyTakeaways:
  - "\"Dedicated IP\" is this glossary's label; Bitcoin Core's documentation speaks of a node that is listening, or reachable"
  - "Bitcoin Core listens on port 8333 by default, but a home router has to let the incoming connections through"
  - "The public IP address need not be fixed: the node finds its own address and announces it to its peers"
  - "A node that accepts no incoming connections is still a full node that checks every block and transaction"
  - "A reachable node's IP address is public. A Tor onion service or I2P lets a node accept connections without showing it"
sources:
  - { label: "Bitcoin Core 32.1 source - src/init.cpp, the help text of the network options: -listen 'Accept connections from outside'; -port 'Listen for connections on <port>'; -discover 'Discover own IP addresses (default: 1 when listening and no -externalip or -proxy)'; -externalip 'Specify your own public address'; -natpmp 'Use PCP or NAT-PMP to map the listening port'", url: "https://github.com/bitcoin/bitcoin/blob/v32.1/src/init.cpp" }
  - { label: "Bitcoin Core 32.1 source - src/net.h: DEFAULT_LISTEN is true, so a node listens unless told otherwise", url: "https://github.com/bitcoin/bitcoin/blob/v32.1/src/net.h" }
  - { label: "Bitcoin Core 32.1 source - src/kernel/chainparams.cpp: the default port of the main network is 8333", url: "https://github.com/bitcoin/bitcoin/blob/v32.1/src/kernel/chainparams.cpp" }
  - { label: "Bitcoin Core 32.1 source - src/mapport.h: DEFAULT_NATPMP is true, so the node asks the router to map its listening port by default", url: "https://github.com/bitcoin/bitcoin/blob/v32.1/src/mapport.h" }
  - { label: "Bitcoin Core 32.1 source - src/net.cpp: with discovery on, the node sometimes gives a peer the address that peer sees it at, 'in case it has a better idea of our address than we do'", url: "https://github.com/bitcoin/bitcoin/blob/v32.1/src/net.cpp" }
  - { label: "Bitcoin Core 32.1 source - src/net_processing.cpp: AVG_LOCAL_ADDRESS_BROADCAST_INTERVAL, the 'Average delay between local address broadcasts', is 24 hours", url: "https://github.com/bitcoin/bitcoin/blob/v32.1/src/net_processing.cpp" }
  - { label: "Bitcoin Core 32.1 - doc/reduce-traffic.md: 'By default, Bitcoin Core allows up to 200 connections to different peers, 11 of which are outbound. You can therefore, have at most 189 inbound connections'; a major part of the traffic is 'serving historic blocks to other nodes'; 'new nodes require other nodes that are willing to serve historic blocks'; -maxuploadtarget and -listen=0 reduce traffic", url: "https://github.com/bitcoin/bitcoin/blob/v32.1/doc/reduce-traffic.md" }
  - { label: "Bitcoin Core 32.1 - doc/tor.md, Tor support in Bitcoin: behind a Tor proxy, 'This will already anonymize all outgoing connections'; 'Bitcoin Core automatically creates an onion service to listen on'; 'If you don't care too much about hiding your node, and want to be reachable on IPv4 as well', use -discover and open port 8333; 'both addresses of a dual-stack system may be easily linkable using traffic analysis'", url: "https://github.com/bitcoin/bitcoin/blob/v32.1/doc/tor.md" }
  - { label: "Bitcoin Core 32.1 - doc/i2p.md, I2P support in Bitcoin Core: 'It is possible to run Bitcoin Core as an I2P (Invisible Internet Project) service and connect to such services'; inbound I2P connections are accepted by default once -i2psam is set", url: "https://github.com/bitcoin/bitcoin/blob/v32.1/doc/i2p.md" }
  - { label: "Bitcoin Core 32.1 - doc/JSON-RPC-interface.md, section Security: by default the RPC interface 'can only be accessed by a client running on the same computer'; 'Do not enable RPC connections over the public Internet'", url: "https://github.com/bitcoin/bitcoin/blob/v32.1/doc/JSON-RPC-interface.md" }
  - { label: "Bitcoin Core 32.1 source - src/chainparamsbase.cpp: the default RPC port on the main network is 8332", url: "https://github.com/bitcoin/bitcoin/blob/v32.1/src/chainparamsbase.cpp" }
  - { label: "Bitcoin.org - Running a Full Node, section Network Configuration: 'Servers connected directly to the Internet usually don't require any special configuration'; 'Home connections are usually filtered by a router or modem'; many routers do not allow automatic configuration; enabling inbound connections by hand means 'Giving your computer a static (unchanging) internal IP address' and forwarding port 8333 to it", url: "https://bitcoin.org/en/full-node" }
  - { label: "Bitcoin Wiki - Full node: 'A subset of full nodes also accept incoming connections and upload old blocks to other peers on the network. This happens if the software is run with -listen=1 as is default'; a user short of bandwidth 'can use -listen=0' and still run 'a fully-validating node'", url: "https://en.bitcoin.it/wiki/Full_node" }
  - { label: "Bitcoin Wiki - Clearing Up Misconceptions About Full Nodes (written March 2016): 'Nodes with open ports are able to upload blocks to new full nodes. In all other ways they are the same as nodes with closed ports'", url: "https://en.bitcoin.it/wiki/Clearing_Up_Misconceptions_About_Full_Nodes" }
  - { label: "BTC Nodes - API documentation (read December 21, 2026): the crawler's record of a reachable node holds 'protocol version, user agent, connected since, services, height, hostname, city, country code, latitude, longitude, timezone, ASN, and organization name'", url: "https://btcnodes.io/api/" }
  - { label: "Tor Project - How do Onion Services work?: 'Onion services don't need open ports because they punch through NAT. They only establish outgoing connections'", url: "https://community.torproject.org/onion-services/overview/" }
  - { label: "LearnBitcoin - Run Your Own Node (rabbit hole): the router setting in Bitcoin Core, what a node shows of your home's IP address, and whether it should use Tor", url: "https://www.learnbitcoin.com/rabbit-hole/run-your-own-node" }
relatedTerms:
  - asmap
  - bitcoin-satellite
  - i2p-invisible-internet-project
  - node
  - node-autoban
  - node-headcount
  - node-operator
  - node-synchronization
  - node-uptime
  - tor-hidden-service
  - peer-discovery
  - hidden-service-node
  - eclipse-attack
  - full-node
liveWidget: ~
---

"Dedicated IP" is this glossary's label for a Bitcoin [node](/glossary/node) that other nodes can connect to at a public IP address. Bitcoin Core's documentation speaks instead of a node that is listening, or reachable. Such a node does not need an address that never changes. It needs a port that lets connections in, and in return for serving other nodes it gives up some privacy.

## What makes a node reachable

Bitcoin Core listens for incoming connections unless told otherwise. The setting is `-listen`, which the program's help text describes as "Accept connections from outside", and the port is 8333 unless `-port` changes it.

On a server wired straight to the internet that is usually all it takes. A home connection, bitcoin.org's guide notes, is "usually filtered by a router or modem". Bitcoin Core 32.1 asks the router to open the port by itself (the `-natpmp` setting, on by default), which works only where the router supports the request. Where it doesn't, an owner who wants the node reachable forwards the port by hand: give the computer a fixed address inside the home network, then have the router send incoming connections on port 8333 to it.

A node that nothing can reach still works. By default Bitcoin Core 32.1 makes up to 11 outgoing connections and accepts as many as 189 incoming ones, and a node behind a closed port has only the first kind. The Bitcoin Wiki sums up the difference: nodes with open ports "are able to upload blocks to new full nodes. In all other ways they are the same as nodes with closed ports."

## Does the IP address have to be fixed?

No. The "static IP" in setup guides is the computer's address inside the home, which the router's forwarding rule depends on. Bitcoin Core does not need the public one to stay the same.

With `-discover` on, as it is by default for a listening node, Bitcoin Core finds its own IP addresses, and its code allows that a peer may have "a better idea of our address than we do". The node announces its address to its peers about once a day on average, and [peer discovery](/glossary/peer-discovery) carries it further. An operator who would sooner state the address can set `-externalip`.

## What a reachable node gives

New nodes need something to download from. Bitcoin Core's documentation says a major part of a node's traffic is "serving historic blocks to other nodes", and reminds operators that "new nodes require other nodes that are willing to serve historic blocks". The `-maxuploadtarget` setting limits the bandwidth this takes.

## What it costs in privacy

A reachable node's IP address is public, because other nodes must learn it to connect. Crawlers that [count nodes](/glossary/node-headcount) publish what they find: one crawler's record of a node holds its software version, a city and the name of the network operator. Anyone can see that a Bitcoin node runs at that address.

Bitcoin Core can also accept connections without showing an IP address. Where Tor is running and set up to allow it, the program creates an onion service for itself, and the Tor Project says onion services "don't need open ports", so the router is left alone. [I2P](/glossary/i2p-invisible-internet-project) is a second network a node can listen on.

Bitcoin Core's Tor guide words the open-port choice plainly: "If you don't care too much about hiding your node, and want to be reachable on IPv4 as well", turn on `-discover` and open port 8333. It adds that a node listening both ways can have its two addresses linked by someone who watches the traffic.

## Questions people ask

### Does a Bitcoin node need a static IP address?

No. A node that accepts incoming connections may need a fixed address inside the home network, so that the router's forwarding rule keeps working. Its public IP address does not have to stay the same.

### What port does a Bitcoin node use?

Port 8333 on the main network, for connections between nodes. Port 8332 is the RPC port, through which programs control the node. By default it answers only programs on the same computer, and Bitcoin Core's documentation says not to enable RPC connections over the public internet.

### Do I have to accept incoming connections?

No. The Bitcoin Wiki says a user short of bandwidth can set `-listen=0` and still run "a fully-validating node". The node checks every block and transaction as before, with fewer nodes connected to it.

### How do I hide my node's IP address?

Run it over Tor or I2P. Bitcoin Core's Tor guide says that putting the node behind a Tor proxy "will already anonymize all outgoing connections", and a node with an onion service can still be reached by others.

[Run Your Own Node](/rabbit-hole/run-your-own-node) covers the router setting and whether a home node should use Tor. [Privacy on Bitcoin](/rabbit-hole/bitcoin-privacy) covers the leaks that hiding an IP address does not close.

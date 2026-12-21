---
title: "JSON-RPC over Tor"
searchTitle: "Bitcoin Core RPC Over Tor: What Works and What Is Safe"
searchDescription: "Reaching a Bitcoin Core node's RPC port through a Tor onion service: how it differs from running a node over Tor, and why Bitcoin Core's docs warn against it."
slug: json-rpc-over-tor
draft: false
updated: "2026-12-21"
shortDefinition: "Reaching a Bitcoin Core node's RPC port through a Tor onion service. A do-it-yourself set-up, not a Bitcoin Core feature, and one its docs warn against."
keyTakeaways:
  - "Bitcoin Core's own docs advise against exposing RPC this way and recommend a VPN or SSH tunnel instead"
  - "Bitcoin Core's Tor support is for connections between nodes: the onion service it creates has one port open, and it is not the RPC port"
  - "RPC over Tor is made in Tor's own configuration, by sending an onion service's port to the RPC port on the same machine"
  - "Tor hides the node's location and encrypts the connection, but anyone who learns the onion name can reach the RPC port"
sources:
  - { label: "Bitcoin Core documentation - doc/JSON-RPC-interface.md, section Security (read December 21, 2026): the RPC interface lets other programs control Bitcoin Core, 'including the ability to spend funds from your wallets'; by default it 'can only be accessed by a client running on the same computer'; it uses authentication but not encryption, so login credentials are sent as clear text; remote settings are 'only meant' for secure private networks or connections otherwise secured, 'e.g. using a VPN or port forwarding with SSH or stunnel'; 'Do not enable RPC connections over the public Internet'; exposing it '(even using something like a Tor onion service) could expose you to unconsidered vulnerabilities'", url: "https://github.com/bitcoin/bitcoin/blob/master/doc/JSON-RPC-interface.md" }
  - { label: "Bitcoin Core documentation - doc/tor.md, Tor support in Bitcoin: running behind a Tor proxy; 'Bitcoin Core automatically creates an onion service to listen on. The goal is to increase the number of available onion nodes'; a manually made service uses the P2P listen port, '8333 by default'; 'Onion services created automatically (as in section 2) always have only one port open' (read December 21, 2026)", url: "https://github.com/bitcoin/bitcoin/blob/master/doc/tor.md" }
  - { label: "Bitcoin Core source - src/torcontrol.cpp: the command that creates the node's onion service, with a comment noting that the service's port is always the default P2P port, to avoid decloaking nodes that use other ports", url: "https://github.com/bitcoin/bitcoin/blob/master/src/torcontrol.cpp" }
  - { label: "Bitcoin Core source - src/chainparamsbase.cpp: the default RPC port on the main network is 8332", url: "https://github.com/bitcoin/bitcoin/blob/master/src/chainparamsbase.cpp" }
  - { label: "Bitcoin Core issue #20114 - Can't access bitcoind over Tor (opened October 9, 2020): a user expects the node's own onion name to answer RPC; a contributor explains that the Tor controller in bitcoind creates an onion service only for the P2P port 'and not for the rpc', and gives the line to add to Tor's configuration; another replies 'The RPC port is not meant to be reachable for attackers no matter how strong password you've set' and that the project assumes an attacker cannot connect to the RPC port", url: "https://github.com/bitcoin/bitcoin/issues/20114" }
  - { label: "Tor Project - How do Onion Services work?: 'Onion services are services that can only be accessed over Tor'; an onion service's IP address is protected; its traffic 'is encrypted from the client to the onion host'; onion services 'don't need open ports because they punch through NAT'", url: "https://community.torproject.org/onion-services/overview/" }
  - { label: "Tor Project - Set up Your Onion Service: the HiddenServiceDir line names the directory holding the service's keys; 'The HiddenServicePort line specifies a virtual port', and traffic arriving on it is redirected to a local port such as 127.0.0.1:80", url: "https://community.torproject.org/onion-services/setup/" }
  - { label: "Tor Project - Client Authorization: 'a method to make an Onion Service private and authenticated', requiring a credential from each client; 'If no authorization is configured, the service will be accessible to anyone with the onion address'", url: "https://community.torproject.org/onion-services/advanced/client-auth/" }
  - { label: "LearnBitcoin - Run Your Own Node (rabbit hole): RPC answers only programs on the same computer; 'A wallet and a node in the same home do not need it, because that traffic never leaves your network'", url: "https://www.learnbitcoin.com/rabbit-hole/run-your-own-node" }
relatedTerms:
  - bitcoin-core
  - bitcoin-core-rpc
  - hidden-service-node
  - node-operator
  - tor-hidden-service
  - rpc-whitelist
  - i2p-invisible-internet-project
liveWidget: ~
---

"JSON-RPC over Tor" is a plain description of a set-up that some people build for their own node: reaching a Bitcoin Core node's control interface, its [RPC](/glossary/bitcoin-core-rpc) port, through a Tor onion service, so that the node can be given commands from elsewhere without opening a port to the internet. It is not a Bitcoin Core feature, and Bitcoin Core has no setting that does it. Its own Tor support is for the connections between nodes, and its documentation warns against exposing RPC to the internet, an onion service included.

## A node over Tor and RPC over Tor

| | A node over Tor | RPC over Tor |
|---|---|---|
| What travels | Blocks and transactions, passed between nodes | Commands to your own node, and its answers |
| Default port | 8333 | 8332 |
| Who is meant to connect | Any Bitcoin node | Programs you control |
| In Bitcoin Core | Built in, with its own guide | Not offered, and warned against |

Bitcoin Core's Tor guide covers the left-hand column. Pointed at a Tor proxy, the node makes its outgoing connections through Tor. If it can also reach Tor's control port, it "automatically creates an onion service to listen on" so that other nodes can connect to it. The guide notes that a service made this way always has only one port open, and that port is the one for other nodes.

RPC is the channel through which other programs give the node commands, and a valid login can spend from the node's wallets. By default, the documentation says, it "can only be accessed by a client running on the same computer".

## How the set-up is made

An onion service is defined in Tor's own configuration file. A line there, `HiddenServicePort`, names a port and says where traffic arriving on it should be sent, and someone who wants remote RPC points it at the RPC port on the same machine. Tor then delivers each connection to Bitcoin Core locally, which is why the same-computer rule does not stop it. The program at the far end must connect through Tor too, and it still needs the RPC user name and password.

In October 2020 a user asked on Bitcoin Core's issue tracker why the onion name their node had created would not answer RPC commands. A contributor explained that Bitcoin Core creates an onion service for the port other nodes use and not for RPC. Another added a warning: "The RPC port is *not* meant to be reachable for attackers no matter how strong password you've set."

## What Tor adds and what it leaves open

The Tor Project says onion services "don't need open ports because they punch through NAT", so nothing changes on the home router. The service's IP is hidden. The traffic "is encrypted from the client to the onion host", which matters because RPC by itself sends the login unencrypted.

What stays open is the RPC port itself.

- **Anyone with the onion name can knock.** Unless Tor's client authorization is switched on, which makes each visitor present a key, "the service will be accessible to anyone with the onion address." Only the RPC password then stands between that visitor and the node.
- **The interface was not built for strangers.** Bitcoin Core's documentation says RPC has not been hardened against arbitrary internet traffic, and that exposing it "(even using something like a Tor onion service) could expose you to unconsidered vulnerabilities."

## What the documentation recommends instead

Bitcoin Core's settings for remote RPC are, by its own account, only meant for private networks or for connections secured some other way, and it names a VPN and port forwarding with SSH as examples. With either, a stranger cannot reach the RPC port at all.

Where a remote program needs only a few commands, an [RPC whitelist](/glossary/rpc-whitelist) can limit its login to those, though the documentation does not count that as a robust boundary. A wallet in the same home as the node needs none of this, because that traffic never leaves the home network.

## Questions people ask

### Can I use Bitcoin Core's RPC over Tor?

It can be made to work, because Tor can send an onion service's port to any program on the same machine. Bitcoin Core does not set it up and has no option for it, and its documentation advises against exposing RPC this way.

### What is the difference between running a node over Tor and RPC over Tor?

Running a node over Tor changes how it talks to other nodes: blocks and transactions travel through Tor, and other nodes do not see its IP. RPC over Tor puts the node's control channel, the one that can spend from its wallets, behind an onion name. Bitcoin Core supports the first. The second is something people add in Tor's configuration.

### Is it safe to control my node remotely?

Bitcoin Core's documentation says not to enable RPC connections over the public internet, and to use only a private network or a connection secured separately, such as a VPN or an SSH tunnel. It extends the caution to onion services. Whatever the route, anyone who obtains a working RPC login can spend from the node's wallets.

[Run Your Own Node](/rabbit-hole/run-your-own-node) covers connecting a wallet to your own node and whether the node should use Tor. The [Tor hidden service](/glossary/tor-hidden-service) entry explains onion services for the node-to-node side.

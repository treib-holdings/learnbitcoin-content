---
title: "I2P (Invisible Internet Project)"
searchTitle: "What Is I2P? The Invisible Internet Project and Bitcoin"
searchDescription: "I2P is an anonymity network, separate from Tor, that hides a computer's IP address. How it works, how it differs from Tor, and how a Bitcoin node uses it."
slug: i2p-invisible-internet-project
draft: false
updated: "2026-12-21"
shortDefinition: "An anonymity network, separate from Tor, that hides a computer's IP address. Bitcoin Core nodes have been able to connect over it since version 22.0 (2021)."
keyTakeaways:
  - "A volunteer-run network that passes traffic through several encrypted hops to hide where it comes from"
  - "By its own account built for services inside the network, where Tor is built mainly for reaching the ordinary internet"
  - "Bitcoin Core has supported it since version 22.0 (September 2021), through a separately running I2P router"
  - "Bitcoin Core's guide warns against using I2P alone: there may be fewer peers, and the first sync can be very slow"
sources:
  - { label: "Bitcoin Core documentation - doc/i2p.md, I2P support in Bitcoin Core: a running I2P router with the SAM bridge is required, and i2prouter (Java) and i2pd (C++) are the two named; 'bitcoind -i2psam=127.0.0.1:7656' suffices in a typical situation; support was added in version 22.0 and 'there may be fewer I2P peers than Tor or IP ones', so I2P alone 'may make a node more susceptible to Sybil attacks'; the initial block download over I2P alone 'can be very slow'; a persistent address is generated and its key saved in i2p_private_key; 'the receiver of an inbound connection sees the address of the initiator', unlike Tor; a node that does not accept inbound I2P connections uses a random transient address for each outbound one; the node shares bandwidth with the I2P network by default; a node on several networks may have its identities correlated (read December 21, 2026)", url: "https://github.com/bitcoin/bitcoin/blob/master/doc/i2p.md" }
  - { label: "Bitcoin Core 22.0 release notes - 'Added support for running Bitcoin Core as an I2P (Invisible Internet Project) service and connect to such services'", url: "https://bitcoincore.org/en/releases/22.0/" }
  - { label: "Bitcoin Core - 22.0 release announcement (published September 13, 2021)", url: "https://bitcoincore.org/en/2021/09/13/release-22.0/" }
  - { label: "The Invisible Internet Project - home page: I2P 'is a decentralized, privacy-focused network that allows people to communicate and share information anonymously', routing data 'through multiple encrypted layers across volunteer-operated nodes, hiding both the sender's and receiver's locations' (the project's site, formerly at geti2p.net, which now forwards here)", url: "https://i2p.net/en/" }
  - { label: "The Invisible Internet Project - I2P: A Scalable Framework for Anonymous Communication: the software taking part in the network is a router and the anonymous endpoints are destinations; a tunnel is 'a directed path through an explicitly selected list of routers' with layered encryption, 'so each of the routers can only decrypt a single layer'; tunnels carry messages one way, outbound or inbound; in active development since early 2003", url: "https://i2p.net/en/docs/overview/intro/" }
  - { label: "The Invisible Internet Project - Garlic Routing: the term was coined by Michael J. Freedman in 2000 as an extension of onion routing in which multiple messages are bundled together; I2P calls the bundled messages cloves; I2P's use of the term 'has not always been precise', and as layered encryption garlic routing is identical to onion routing", url: "https://i2p.net/en/docs/overview/garlic-routing/" }
  - { label: "The Invisible Internet Project - I2P vs Other Privacy Networks (the project's own comparison, updated October 2025): I2P's primary focus is hidden services and P2P applications, Tor's is clearnet anonymity via exits; I2P uses unidirectional tunnels and a distributed network database, Tor bidirectional circuits and nine directory authorities; 'Every I2P router routes for others', where in Tor a small relay subset serves a majority who are clients", url: "https://i2p.net/en/docs/overview/comparison/" }
  - { label: "BIP 155 - addrv2 message, by Wladimir J. van der Laan (assigned February 27, 2019): a new message to gossip longer node addresses, 'required to support new-generation Onion addresses, I2P, and potentially other networks that have longer endpoint addresses than fit in the 128 bits of the current addr message'; I2P is network ID 0x05, with a 32-byte address", url: "https://github.com/bitcoin/bips/blob/master/bip-0155.mediawiki" }
  - { label: "Bitcoin Core 26.0 release notes - 'Nodes with multiple reachable networks will actively try to have at least one outbound connection to each network. This improves individual resistance to eclipse attacks and network level resistance to partition attacks'", url: "https://bitcoincore.org/en/releases/26.0/" }
  - { label: "Bitcoin Wiki - Weaknesses, section Sybil attack (the page Bitcoin Core's I2P guide links to for the term): 'If an attacker attempts to fill the network with clients that they control, you would then be very likely to connect only to attacker nodes'", url: "https://en.bitcoin.it/wiki/Weaknesses" }
  - { label: "LearnBitcoin - Run Your Own Node (rabbit hole), section Should it use Tor?: a node that makes all its connections through Tor does not show its home IP address to the nodes it connects to", url: "https://www.learnbitcoin.com/rabbit-hole/run-your-own-node" }
relatedTerms:
  - dedicated-ip-nodes
  - eavesdropping-attack
  - eclipse-attack
  - hidden-service-node
  - node
  - node-operator
  - onion-routing-lightning
  - tor-hidden-service
  - bip-155-addr-v2
  - peer-discovery
  - peer-management
liveWidget: ~
---

I2P, the Invisible Internet Project, is an anonymity network: a network of volunteer-run computers that pass one another's traffic through several encrypted hops, so that the two ends of a connection do not learn each other's IP address. It is a separate network from Tor and does a similar job. Bitcoin Core has been able to reach other nodes over I2P since version 22.0, released on September 13, 2021.

## How I2P works

Everyone who uses I2P runs a program called a router. A message travels through a tunnel, which the project's documentation describes as "a directed path through an explicitly selected list of routers". It is wrapped in layers of encryption, so that each router on the path can remove only one layer. Tunnels are one-way: a participant has outbound tunnels for what it sends and inbound tunnels for what it receives.

That layering is the idea behind Tor's onion routing too. I2P calls its version garlic routing, a term for onion routing in which several messages are bundled into one encrypted package. The project has been in active development since early 2003.

A service inside I2P is reached at a "destination", a cryptographic identifier that takes the place of an IP address. A Bitcoin node shows its own as a long address ending in `.b32.i2p`.

## I2P and Tor

Both networks hide IP addresses by relaying encrypted traffic through volunteers, and they were built with different jobs in mind. In the I2P project's own comparison, Tor's primary focus is anonymous access to the ordinary internet through exit relays, and I2P's is services and peer-to-peer applications that stay inside the network. The same page says that every I2P router routes traffic for others, while in Tor a small set of relays serves a majority who are only clients. That is one side's account and should be read as such.

For a Bitcoin node, one difference matters in practice. Bitcoin Core's documentation notes that on I2P "the receiver of an inbound connection sees the address of the initiator", which is not so on Tor. A node that accepts incoming I2P connections has one lasting I2P address, and its peers see it. A node set not to accept them uses a random, temporary address for each outgoing connection.

## Bitcoin over I2P

Bitcoin Core does not contain I2P. It talks to a separately running I2P router through an interface called SAM, and one setting, `-i2psam`, tells it where that interface is listening. The documentation names two routers: the I2P project's own, written in Java, and i2pd, a lighter one in C++. The first time Bitcoin Core connects, it creates the node's I2P address and saves the key in a file named `i2p_private_key`.

I2P addresses are too long for the original address message of Bitcoin's peer-to-peer protocol. [BIP 155](/glossary/bip-155-addr-v2) added the `addrv2` message so that nodes could pass along Tor v3, I2P and other long addresses, which is how I2P addresses travel in ordinary [peer discovery](/glossary/peer-discovery).

A node can be on several networks at once: the ordinary internet, [Tor](/glossary/tor-hidden-service) and I2P. Since version 26.0, a Bitcoin Core node that can reach several networks tries to keep at least one outgoing connection on each, which its release notes say improves resistance to [eclipse attacks](/glossary/eclipse-attack).

## What to watch out for

Bitcoin Core's I2P guide is frank about the limits.

- **I2P alone is thin.** There "may be fewer I2P peers than Tor or IP ones", the guide says, so a node that uses nothing else may be more exposed to a Sybil attack, in which an attacker fills the network with nodes they control.
- **The first sync is slow.** Downloading the whole chain over I2P alone "can be very slow". The guide suggests using a second network, such as Tor, at the same time.
- **It shares your bandwidth.** By default an I2P router carries other people's traffic as well as your own. The guide strongly discourages turning that down.
- **Two networks can be linked.** A node that listens on both the ordinary internet and I2P helps the Bitcoin network, but someone who connects to it on both may be able to tell that the two addresses belong to one node.

## Questions people ask

### Is I2P the same as Tor?

No. They are separate networks that run separate software. Both hide IP addresses by relaying encrypted traffic through volunteers. The I2P project describes Tor as focused on anonymous access to the ordinary internet and I2P as focused on services inside its own network.

### Does Bitcoin work over I2P?

Yes. Bitcoin Core added it in version 22.0 (September 13, 2021), whose release notes read: "Added support for running Bitcoin Core as an I2P (Invisible Internet Project) service and connect to such services." A node can use I2P together with the ordinary internet and Tor, or by itself, though the documentation warns that there may be fewer peers that way.

### How do I run a Bitcoin node on I2P?

Start an I2P router with its SAM interface switched on, then start Bitcoin Core with `-i2psam=127.0.0.1:7656`, the usual address of that interface. Bitcoin Core creates an I2P address for the node and begins connecting to I2P peers. The [getnetworkinfo](https://chainquery.com/rpc/getnetworkinfo) call lists the node's own addresses, the I2P one among them.

### What is garlic routing?

It is I2P's name for the way it wraps messages. Each message is encrypted in layers, one for each router on its path, and several messages can be bundled into one package. I2P's own documentation says that, as layered encryption, garlic routing is the same thing as onion routing, and that the project has not always used the term precisely.

[Run Your Own Node](/rabbit-hole/run-your-own-node) covers setting up a node and whether it should use Tor. [Privacy on Bitcoin](/rabbit-hole/bitcoin-privacy) covers the leaks that hiding an IP address does not close.

---
title: "Onion Routing (Lightning)"
searchTitle: "Onion Routing: How Lightning Hides a Payment's Path"
searchDescription: "Onion routing wraps the route of a Lightning payment in layers of encryption, so each node learns only its next step. How it works, and how Tor differs."
slug: onion-routing-lightning
draft: false
updated: "2026-12-21"
shortDefinition: "The way Lightning wraps a payment's route in layers of encryption, so each node that forwards it learns only its own next step."
keyTakeaways:
  - "The sender picks the whole route and wraps it in one layer of encryption per node"
  - "A forwarding node learns the node before it, the node after it, the amount and the deadline"
  - "The packet's routing data is always 1,300 bytes, so a node cannot tell how long the route is or where it sits on it"
  - "Tor uses the same idea in a different design; Lightning's packet format is Sphinx, specified in BOLT 4"
  - "It hides the path, but nodes that compare notes can still match a payment by its hash and timing"
sources:
  - { label: "BOLT 4 - Onion Routing Protocol (Lightning specification): the route is constructed by the origin node; the routing is based on the Sphinx construction; forwarding nodes learn only their predecessor and successor, not the length of the route or their position in it; hop_payloads is always 1,300 bytes and is padded so the route length cannot be deduced; encrypted error messages return to the origin node; route blinding is a lightweight technique to provide recipient anonymity; packet association by traffic analysis is not precluded", url: "https://github.com/lightning/bolts/blob/master/04-onion-routing.md" }
  - { label: "George Danezis and Ian Goldberg - Sphinx: A Compact and Provably Secure Mix Format (IEEE Symposium on Security and Privacy, May 2009): a message format for relaying anonymized messages within a mix network, hiding the path length and the relay's position", url: "https://www.cypherpunks.ca/~iang/pubs/Sphinx_Oakland09.pdf" }
  - { label: "Roger Dingledine, Nick Mathewson and Paul Syverson - Tor: The Second-Generation Onion Router (USENIX Security Symposium, August 2004): each node in a circuit knows its predecessor and successor but no other nodes; in place of a single multiply encrypted onion, Tor builds circuits with a telescoping design, negotiating session keys with each successive hop; location-hidden services", url: "https://svn-archive.torproject.org/svn/projects/design-paper/tor-design.pdf" }
  - { label: "Tor Specifications - Creating circuits: the client creates a circuit with the first onion router, then extends it to each subsequent router in turn", url: "https://spec.torproject.org/tor-spec/creating-circuits.html" }
  - { label: "Tor Project - History: in 1995 David Goldschlag, Michael G. Reed and Paul Syverson at the U.S. Naval Research Lab created the first research designs and prototypes of onion routing; the later NRL onion routing project was named Tor", url: "https://www.torproject.org/about/history/" }
  - { label: "Free Haven - Anonymity Bibliography: the Sphinx paper appeared in the Proceedings of the 30th IEEE Symposium on Security and Privacy, May 2009, and the Tor design paper in the Proceedings of the 13th USENIX Security Symposium, August 2004", url: "https://www.freehaven.net/anonbib/" }
  - { label: "BOLT 7 - P2P Node and Channel Discovery: a node_announcement may list a Tor v3 onion service among the addresses where the node accepts incoming connections", url: "https://github.com/lightning/bolts/blob/master/07-routing-gossip.md" }
  - { label: "BOLT 11 - Invoice Protocol for Lightning Payments: an invoice carries the public key of the payee node, or lets the payer recover it from the signature", url: "https://github.com/lightning/bolts/blob/master/11-payment-encoding.md" }
  - { label: "Bitcoin Optech - Point Time Locked Contracts (PTLCs) topic: all the HTLCs of a routed payment use the same preimage and hash lock, which links them when they are routed through surveillance nodes; each point lock can use different keys", url: "https://bitcoinops.org/en/topics/ptlc/" }
  - { label: "Lightning Routing rabbit hole - section 8, What Each Hop Knows: middle hops are blind to the endpoints, while the first and the last hop can often guess who is next to them", url: "https://www.learnbitcoin.com/rabbit-hole/lightning-routing" }
  - { label: "Privacy on Bitcoin rabbit hole - a Lightning payment does not land on the chain", url: "https://www.learnbitcoin.com/rabbit-hole/bitcoin-privacy" }
relatedTerms:
  - eavesdropping-attack
  - gossip-protocol-lightning
  - i2p-invisible-internet-project
  - lightning-network
  - lightning-node
  - lightning-routing
  - lightning-sphinx
  - tor-hidden-service
  - htlc-hashed-time-locked-contract
  - lightning-invoice
  - payment-point
  - routing-node
liveWidget: ~
ogImage: "/diagrams/og/onion-routing.png?v=2"
ogImageAlt: "A frame from LearnBitcoin's onion routing animation. Bob (highlighted in orange) is peeling the outermost layer of a three-ring onion with an orange payload at its center, marked with an envelope: Dave's payment instructions. A 'knows: prev = Alice, next = Carol / nothing else' callout sits above the onion, with the caption 'Bob sees: forward to Carol. Nothing else.' below it. Visualizes Lightning onion routing: each hop sees only its own layer."
---

<figure>
  <video
    src="/videos/onion-routing.mp4"
    poster="/videos/posters/onion-routing.png"
    autoplay
    muted
    loop
    playsinline
    controls
    controlslist="nodownload noplaybackrate noremoteplayback"
    preload="metadata"
    aria-label="Animated walkthrough of Lightning's Sphinx onion routing protocol. Alice constructs a four-layer onion inside out: an orange payload for Dave at the center, marked with an envelope and labeled 'amount + payment secret' (his payment instructions, not the preimage), then a wrap for Eve, a wrap for Carol, and an outermost wrap for Bob. Each route node flashes orange as Alice writes its layer. The onion travels Alice to Bob; Bob peels his outer layer with a callout 'knows: prev = Alice, next = Carol, nothing else.' Then Carol peels, then Eve peels, each with their own privacy callout showing what they can and cannot see. Dave receives just the payload, which tells him the payment is his. Then an orange R, the preimage, appears inside Dave's own node: he made it with the invoice. He reveals R to get paid, and R travels back along the route through Eve, Carol, and Bob to Alice, each node lighting up as it passes. Closes with the pillars 'Onion routing. The privacy is the peeling.'"
  ></video>
  <figcaption>Three intermediate hops, three wraps. Each node sees only its own layer.</figcaption>
</figure>

Onion routing is a way of sending a message through a chain of relays so that no single relay knows both where it started and where it is going. The sender wraps the message in layers of encryption, one per relay, and each relay can open only its own layer, which tells it where to pass the rest. The [Lightning Network](/glossary/lightning-network) wraps the route of every payment this way, so a node in the middle does not learn who is paying or who is being paid.

## How the onion is built

On Lightning the paying wallet chooses the whole route. Say Alice pays Dave through Bob, Carol and Eve. Her wallet writes short instructions for each of them: which channel to forward on, how much, and the deadline to attach. It works from the far end back, encrypting Dave's instructions first, then wrapping a layer for Eve around them, then Carol's, then an outer layer for Bob. Each layer uses a key that only Alice and that one node can work out.

The packet travels with the payment. Bob removes his layer and reads his instructions: forward this amount to Carol. The rest is sealed to him, so he passes it on. Carol and Eve do the same. Dave opens the last layer and finds the details that mark the payment as his, including the payment secret from his [invoice](/glossary/lightning-invoice). The money itself moves as a chain of [HTLCs](/glossary/htlc-hashed-time-locked-contract), one per channel.

The packet format is called [Sphinx](/glossary/lightning-sphinx), after a 2009 paper by George Danezis and Ian Goldberg on networks for anonymous messages. Lightning's version is specified in BOLT 4.

## What a routing node can see

A forwarding node has to know the node it got the payment from, the node it passes it to, the amount and the deadline. BOLT 4 says the rest stays hidden: forwarding nodes "cannot learn which other nodes, besides their predecessor or successor, are part of the packet's route; nor can they learn the length of the route or their position within it."

The routing data in the packet is always 1,300 bytes, however many hops there are. A node that strips its layer pads the data back to full length, because otherwise the packet would shrink at every hop and give the route's length away. Nothing in the packet tells Bob whether Alice is the payer or one more relay.

Dave is nearly as blind. The packet carries a one-time key in place of Alice's identity, so he learns that the payment came through Eve and nothing about where it began. If the payment fails partway, the node that could not forward it sends an encrypted error message back along the route to Alice.

## Onion routing and Tor

Onion routing began with three researchers at the U.S. Naval Research Lab in 1995, and Tor, the network behind Tor Browser, grew out of that work. In both, each relay knows the one before it and the one after it, and no others.

The designs differ. Tor builds a circuit one relay at a time, agreeing keys with each, and then sends traffic through it. Lightning packs the entire route into a single packet that goes out with one payment, with no circuit to build first. The relays differ too: on a Lightning route they are Lightning nodes joined by payment channels.

A Lightning node can also list a [Tor onion service](/glossary/tor-hidden-service) as the place where other nodes connect to it. That hides where the node sits on the internet, and it is separate from how payments are wrapped.

## What it does not hide

- **Your neighbors.** The first node on a route gets the payment over a channel it shares with the sender, and the last delivers it over a channel it shares with the recipient. Neither can be sure it is at the end of the route, but it can often guess.
- **The recipient, from the sender.** An ordinary invoice names the node to pay. Newer invoices can use blinded paths, where the recipient prepares the last stretch of the route and hands it over already encrypted. BOLT 4 calls this "a lightweight technique to provide recipient anonymity."
- **Links between hops.** Every HTLC along a route is locked to the same hash, so two nodes on the route that compare notes can tell they handled one payment. Timing is a second clue: BOLT 4 says its design does not rule out matching packets "via traffic analysis." [Payment points](/glossary/payment-point) would give each hop a different lock.

It is still a gain over paying on-chain, where the payment lands in a public record.

## Questions people ask

### What is onion routing?

Onion routing relays a message through several computers with one layer of encryption for each. Every relay removes a layer and learns only where to send the message next. No relay sees the whole path.

### How does the Lightning Network use onion routing?

The payer's wallet picks the route and builds one fixed-size packet holding encrypted instructions for every node on it. The packet travels with the payment, and each node can decrypt only its own instructions. The format is Sphinx, specified in BOLT 4.

### Is onion routing the same as Tor?

Tor is one network built on onion routing, and Lightning is another. Both let each relay see only its neighbors. Tor builds a circuit hop by hop and carries internet traffic over it, while Lightning sends one self-contained packet per payment between Lightning nodes.

### What can a Lightning routing node see?

It sees the node that handed it the payment, the node it forwards to, the amount, the deadline and the payment hash. It cannot see the sender, the recipient, how long the route is or where on the route it sits. A node at either end can sometimes guess that it is at the end.

The [Lightning Routing rabbit hole](/rabbit-hole/lightning-routing) covers how a wallet picks the route, why payments fail, and what each hop knows.

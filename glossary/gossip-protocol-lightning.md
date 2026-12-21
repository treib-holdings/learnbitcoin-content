---
title: "Gossip Protocol (Lightning)"
searchTitle: "Gossip Protocol: How Lightning Nodes Learn About Channels"
searchDescription: "A gossip protocol spreads news from node to node with no central server. How Lightning uses one to map its channels, and what the map leaves out."
slug: gossip-protocol-lightning
draft: false
updated: "2026-12-21"
shortDefinition: "How Lightning nodes tell each other which channels exist and what they charge, passing the news from peer to peer until every node has a map."
keyTakeaways:
  - "No central directory: each node passes channel news to its peers, and they pass it on"
  - "Three messages, defined in BOLT 7: channel_announcement, channel_update and node_announcement"
  - "A channel is announced with proof: four signatures and a real, unspent funding output on Bitcoin"
  - "Gossip carries fees and limits, never balances, and unannounced (private) channels are left out"
sources:
  - { label: "BOLT 7 - P2P Node and Channel Discovery (Lightning specification): the three gossip messages; a channel_announcement carries two node signatures and two bitcoin signatures, refers to the funding output by short_channel_id, is ignored if that output is spent, and must not be sent before 6 confirmations; channel_update carries the base fee, the proportional fee, cltv_expiry_delta, the minimum and maximum HTLC and a disable bit; gossip is flushed once every 60 seconds; queries by block range and by timestamp; a spent channel is removed after 72 confirmations and a channel may be pruned when its latest channel_update is older than two weeks", url: "https://github.com/lightning/bolts/blob/master/07-routing-gossip.md" }
  - { label: "BOLT 0 - Introduction and Index (Lightning specification), Network Topology: to make a payment, a participant needs to know what channels it can send through, and participants tell each other about channel and node creation, and updates", url: "https://github.com/lightning/bolts/blob/master/00-introduction.md" }
  - { label: "BOLT 2 - Peer Protocol for Channel Management: the announce_channel bit of open_channel says whether the initiator wishes to advertise the channel publicly to the network", url: "https://github.com/lightning/bolts/blob/master/02-peer-protocol.md" }
  - { label: "BOLT 4 - Onion Routing Protocol: the route is constructed by the origin node; a forwarding node may return temporary_channel_failure for a transient error in the outgoing channel, such as channel capacity reached", url: "https://github.com/lightning/bolts/blob/master/04-onion-routing.md" }
  - { label: "BOLT 11 - Invoice Protocol for Lightning Payments: the r field holds extra routing information for a private route, and an invoice from a node with no public channel must include at least one", url: "https://github.com/lightning/bolts/blob/master/11-payment-encoding.md" }
  - { label: "Bitcoin Core documentation - Reduce Traffic (doc/reduce-traffic.md): a Bitcoin node relays blocks and transactions to the peers it is connected to", url: "https://github.com/bitcoin/bitcoin/blob/master/doc/reduce-traffic.md" }
  - { label: "Lightning Routing rabbit hole - section 3, Gossip: capacity is public and balance is private; private (unannounced) channels suit end users who do not want to route for others and are reached through route hints in the invoice; section 6, Why Payments Fail", url: "https://www.learnbitcoin.com/rabbit-hole/lightning-routing" }
relatedTerms:
  - autopilot-lightning
  - bolt
  - bridge-node-lightning
  - churn-lightning
  - core-lightning-c-lightning
  - lightning-channel
  - graph-pruning
  - lightning-gossip-pruning
  - lightning-network
  - lightning-network-daemon-lnd
  - lightning-node
  - lightning-routing
  - lightning-channel-capacity
  - lightning-invoice
  - lightning-node-alias
  - onion-routing-lightning
liveWidget: ~
---

A gossip protocol is a way for the computers in a network to share news without a central server: each one tells the few it is connected to, they tell theirs, and before long everyone has heard. The [Lightning Network](/glossary/lightning-network) uses one so that every node can learn which payment channels exist, which nodes run them and what they charge to forward a payment. A wallet needs that map before it can plan a route.

## Why Lightning needs it

A Lightning payment can cross several channels on its way to the recipient, and the paying node picks the path itself. To do that it has to know which channels are out there. No company keeps the list. BOLT 7, the part of the Lightning specification on node and channel discovery, describes mechanisms "that do not rely on a third-party to disseminate the information."

Bitcoin's own network spreads news in the same general way, with each node relaying new transactions and blocks to the peers it is connected to.

## The three messages

**`channel_announcement`** says that a channel exists between two nodes, and proves it. It points to the Bitcoin transaction output that funds the channel, by block height, position in the block and output number, and carries four signatures: one from each node's Lightning key and one from each of the two Bitcoin keys the output pays to. A node that receives it checks the signatures and looks up the output, and ignores the message if the output is not there or has been spent. An announcement may not be sent until the funding transaction has six confirmations.

**`channel_update`** gives one side's terms for forwarding through the channel: a base fee, a fee in proportion to the amount, the number of blocks it needs between the incoming and outgoing deadlines, and the smallest and largest payment it will forward. Each side publishes its own, and sends a new one when its terms change or when it wants to mark the channel as disabled.

**`node_announcement`** describes a node: a name of its choosing (its [alias](/glossary/lightning-node-alias)), a color, and the network addresses where other nodes can connect to it. Nodes ignore it unless the sender already has a known channel, which the specification gives as a guard against denial-of-service attacks.

## How the news spreads

When a node receives a valid message that is newer than what it has, it updates its own copy of the map and queues the message for its peers. The specification asks nodes to send queued gossip in batches, once every 60 seconds, which keeps the chatter down.

A node that is new, or has been offline, can catch up by asking a peer for the channels funded within a range of blocks, or for only the gossip from a certain time onward.

Every node ends up with its own copy of the public channel graph. The copies can differ for a while, because a change takes time to reach everyone.

## What gossip leaves out

**Balances.** An announcement shows which on-chain output funds a channel, so the channel's total size is public. No gossip message says how that money is split between the two sides right now. A wallet can choose a route that looks fine on the map and have the payment fail at a channel with too little on the sending side. It then tries another path.

**Unannounced channels.** Announcing a channel is optional. The node that opens a channel sets a flag saying whether it wants the channel advertised, and both nodes have to sign the announcement. A channel that is never announced, often called a private channel, works normally for its two owners, which suits a node that pays and gets paid but does not forward for others. To be paid through one, the owner puts its details in the [invoice](/glossary/lightning-invoice) as a routing hint.

An announced channel is very public. In the words of BOLT 7, the announcement "ties each on-chain Bitcoin key to the associated Lightning node key," so anyone can see which funding output belongs to which pair of nodes.

## Keeping the map current

Nodes watch the blockchain for funding outputs being spent. Once a spend has 72 confirmations, the channel is treated as closed and removed from the map. Channels whose owners have gone quiet are handled by age: if the latest `channel_update` from either side is more than two weeks old, a node may drop the channel. The entry on [graph pruning](/glossary/graph-pruning) has more.

## Questions people ask

### What is a gossip protocol?

A gossip protocol spreads information through a network the way a rumor spreads through a town. Each node passes what it has learned to the nodes it is connected to, and they pass it on, so no central server is needed. Lightning's version is defined in BOLT 7.

### How do Lightning nodes learn about channels?

From their peers. When a channel is opened and announced, the news travels from node to node as a `channel_announcement`, followed by `channel_update` messages with each side's fees. Every node checks the messages and builds its own map from them.

### What is a channel announcement?

It is the gossip message that tells the network a channel exists. It names the two nodes, points to the Bitcoin output that funds the channel, and carries signatures from both nodes' Lightning keys and both funding keys. Other nodes ignore it if the output is not there or has been spent.

### Are private (unannounced) channels gossiped?

No. A channel is announced only if the node that opened it asked for that and both sides signed. The owner of an unannounced channel shares its details directly, as routing hints inside an invoice. Other nodes never see it on their maps.

The [Lightning Routing rabbit hole](/rabbit-hole/lightning-routing) picks up from here: how a wallet uses the map to find a path, and why payments fail when the map and the balances disagree.

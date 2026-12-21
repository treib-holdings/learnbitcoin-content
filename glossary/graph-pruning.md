---
title: "Graph Pruning"
searchTitle: "Graph Pruning: How Lightning Nodes Drop Dead Channels"
searchDescription: "Graph pruning is how a Lightning node removes closed and long-silent channels from its map of the network. The two-week rule and LND's zombie channels."
slug: graph-pruning
draft: false
updated: "2026-12-21"
shortDefinition: "How a Lightning node clears closed channels, and channels silent for two weeks, out of its own map of the network. The phrase is the one LND uses."
keyTakeaways:
  - "A node removes a channel from its map once the funding output is spent, and may remove one whose latest update is over two weeks old"
  - "The Lightning specification calls this pruning the network view; graph pruning and zombie channel are LND's words"
  - "Pruning changes one node's own map: it closes nothing and moves no bitcoin"
  - "Nodes resend their channel updates so that other nodes do not prune them"
  - "It is unrelated to a pruned Bitcoin node, which deletes old blocks"
sources:
  - { label: "BOLT 7 - P2P Node and Channel Discovery (Lightning specification), 'Pruning the Network View' and 'Recommendation on Pruning Stale Entries': a node should monitor funding transactions, and remove a channel from its local network view once the spend of its funding output has 72 confirmations, a delay that lets a new announcement show the channel 'was spliced and not closed'; a node may prune a channel when the latest channel_update in either direction is older than two weeks (1209600 seconds), as its own policy, because 'both sides need to be active in order for the channel to be usable'; the example of two endpoints that have lost their private keys", url: "https://github.com/lightning/bolts/blob/master/07-routing-gossip.md" }
  - { label: "LND source - graph/builder.go: DefaultChannelPruneExpiry of 14 days, after which a channel 'is marked as a zombie channel eligible for pruning'; GraphPruneInterval, how often the graph is examined 'to garbage collect zombie channels'; a channel is a zombie when both edges are stale, or either one under StrictZombiePruning; the log line 'Graph pruning complete'", url: "https://github.com/lightningnetwork/lnd/blob/master/graph/builder.go" }
  - { label: "LND - sample-lnd.conf: routing.strictgraphpruning, off by default, prunes a channel 'if only a single edge is seen as being stale', which 'results in a more compact channel graph'", url: "https://github.com/lightningnetwork/lnd/blob/master/sample-lnd.conf" }
  - { label: "LND source - server.go: the graph builder is started with a GraphPruneInterval of one hour, and the gossiper with a RebroadcastInterval of 24 hours", url: "https://github.com/lightningnetwork/lnd/blob/master/server.go" }
  - { label: "LND source - discovery/gossiper.go: RebroadcastInterval is the longest LND waits between sending channel updates for its active channels, so that it is not seen as 'having zombie channels'; processZombieUpdate decides whether a new channel update should 'resurrect a given zombie edge'", url: "https://github.com/lightningnetwork/lnd/blob/master/discovery/gossiper.go" }
  - { label: "LND source - graph/db/graph.go: DeleteChannelEdges removes channels from the database and marks them as zombies, so that they cannot be added again", url: "https://github.com/lightningnetwork/lnd/blob/master/graph/db/graph.go" }
  - { label: "LND README: the Lightning Network Daemon (lnd) is a complete implementation of a Lightning Network node", url: "https://github.com/lightningnetwork/lnd/blob/master/README.md" }
  - { label: "Core Lightning source - gossipd/gossmap_manage.c, prune_network: quotes the BOLT 7 two-week rule and removes a channel unless both sides' updates are recent enough ('both ends must refresh!'); the log line 'Pruning channel ... from network view'", url: "https://github.com/ElementsProject/lightning/blob/master/gossipd/gossmap_manage.c" }
  - { label: "Core Lightning source - common/gossip_constants.h: GOSSIP_PRUNE_INTERVAL of 1209600 seconds, quoting BOLT 7; a refresh update is sent one day before the deadline", url: "https://github.com/ElementsProject/lightning/blob/master/common/gossip_constants.h" }
  - { label: "Eclair source - router/StaleChannels.scala: a channel is stale if it is older than two weeks (2016 blocks) and has a channel update older than two weeks; 'we should not wait for *both* channel updates to be stale', because with one inactive side a payment is very unlikely to get through", url: "https://github.com/ACINQ/eclair/blob/master/eclair-core/src/main/scala/fr/acinq/eclair/router/StaleChannels.scala" }
  - { label: "Eclair README: Eclair (French for Lightning) is a Scala implementation of the Lightning Network", url: "https://github.com/ACINQ/eclair/blob/master/README.md" }
  - { label: "LDK source - lightning/src/routing/gossip.rs, remove_stale_channels_and_tracking: 'This can be used regularly to prune the network graph of channels that likely no longer exist'; there is no formal requirement that nodes re-broadcast their channel updates every two weeks", url: "https://github.com/lightningdevkit/rust-lightning/blob/main/lightning/src/routing/gossip.rs" }
  - { label: "LDK (rust-lightning) README: LDK is an implementation of the Lightning Network protocol; its project name is the Lightning Development Kit", url: "https://github.com/lightningdevkit/rust-lightning/blob/main/README.md" }
  - { label: "Bitcoin Core source - src/init.cpp, help text of the -prune option: 'Reduce storage requirements by enabling pruning (deleting) of old blocks'", url: "https://github.com/bitcoin/bitcoin/blob/master/src/init.cpp" }
  - { label: "LearnBitcoin - Lightning Routing (rabbit hole), section 3, Gossip: every node builds a local view of the public graph, and a node's channel graph is its understanding of who has channels with whom and at what fees", url: "https://www.learnbitcoin.com/rabbit-hole/lightning-routing" }
relatedTerms:
  - inactive-channel
  - lightning-invoice
  - pruning-mode
  - gossip-protocol-lightning
  - lightning-gossip-pruning
  - lightning-routing
  - lightning-channel
  - lightning-network-daemon-lnd
  - core-lightning-c-lightning
  - bolt
liveWidget: ~
---

Graph pruning is the housekeeping a Lightning node does on its map of the network. The node removes channels that have been closed, and it may remove channels whose owners have sent no update for two weeks. The phrase is the one used by LND, one of the programs that run a Lightning node. The Lightning specification describes the same job under the heading "Pruning the Network View".

## The map, and how it goes stale

A wallet has to choose a route before it sends a payment, so every Lightning node keeps its own map of the public channels, often called the channel graph. It builds the map from [gossip](/glossary/gossip-protocol-lightning): messages in which nodes announce their channels and the fees they charge.

Gossip says that a channel exists. It has no message for a channel that has closed, and an owner who loses the keys or unplugs the machine just stops sending. BOLT 7, the part of the specification that covers gossip, gives the example of two nodes that have both lost their private keys: they can neither update their channel nor close it, and without pruning it would be "forwarded to other peers indefinitely."

## The two rules in BOLT 7

**Closed channels.** A channel's announcement points to the Bitcoin output that funds it, and a node should watch those outputs on the blockchain. When one is spent and the spend has 72 confirmations, the node should remove the channel from its map and treat it as closed. The wait is there for [splices](/glossary/lightning-channel-splicing), which spend the funding output too: it gives a new announcement time to arrive and show that the channel was spliced, not closed.

**Stale channels.** Each side of a channel publishes its own `channel_update`, stamped with the time. If the latest update from either side is more than two weeks old (1,209,600 seconds), a node may prune the channel. One silent side is enough because, in the specification's words, "both sides need to be active in order for the channel to be usable." This is a recommendation. The specification leaves it to each node as its own policy, which must not be enforced on others.

A node that wants to stay on other nodes' maps therefore has to resend its updates even when nothing has changed. LND does so about once a day, and Core Lightning one day before the two weeks run out.

## Zombie channels, and what each program calls it

LND's developers call a stale channel a zombie and its removal graph pruning: the log reports "Graph pruning complete" after closed channels have been cleared. LND looks through its graph for zombies once an hour. It keeps an index of the ones it has removed, so that old gossip cannot put them back, and a fresh update from a channel's owners can bring one back onto the map.

Other programs use other words. Core Lightning logs that it is "Pruning channel ... from network view", and LDK, the Lightning Development Kit, documents a function to "prune the network graph".

They also differ on how strict to be. By default LND treats a channel as a zombie only when both sides have gone quiet. Core Lightning and Eclair follow the BOLT 7 recommendation, where one stale side is enough. Two honest nodes can therefore hold maps of different sizes.

## What pruning does not do

Pruning edits one node's own copy of the map. It does not close the channel, and no bitcoin moves. The node simply stops considering that channel when it plans a route.

It is also unrelated to a pruned Bitcoin node. [Pruning mode](/glossary/pruning-mode) in Bitcoin Core deletes old blocks to save disk space, and has nothing to do with Lightning's map.

## Questions people ask

### What is graph pruning in Lightning?

It is how a Lightning node keeps its map of the network current. The node deletes channels whose funding output has been spent, and may delete channels with no `channel_update` from one of their two sides in two weeks. "Graph pruning" is LND's phrase; BOLT 7 calls it pruning the network view.

### What is a zombie channel?

It is LND's word for a channel that is still open on the blockchain but whose owners have stopped sending updates. Once neither side has sent one for 14 days, LND marks the channel as a zombie and removes it from its graph. If a fresh update arrives later, the channel can be restored.

### Does pruning close a channel or cost anyone money?

No. A channel is closed by a Bitcoin transaction that spends its funding output, and pruning is only a change to another node's map. The practical effect on the owners is that a node which has pruned their channel will not route payments through it.

### What does routing.strictgraphpruning do in LND?

It makes LND prune a channel when only one of its two sides has gone stale. LND's sample configuration file says this "results in a more compact channel graph." The setting is off unless the operator turns it on.

The [Lightning Routing](/rabbit-hole/lightning-routing) rabbit hole shows how nodes build the graph from gossip and how a wallet finds a path across it.

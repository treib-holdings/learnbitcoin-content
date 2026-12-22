---
title: "Payment Point"
slug: payment-point
draft: false
updated: "2026-12-22"
shortDefinition: "The public key that locks a PTLC, a proposed replacement for the hash that locks a Lightning payment today. A signature that reveals the secret number behind the key claims the payment."
keyTakeaways:
  - "A point lock uses a public key where an HTLC uses a hash"
  - "Each hop can be given a different point, so the hops of one payment cannot be matched by a shared value"
  - "PTLCs are still a proposal: Lightning's peer protocol adds payments to a channel as HTLCs (December 22, 2026)"
sources:
  - { label: "Bitcoin Optech - Point Time Locked Contracts (topic page): PTLCs 'can replace the use of HTLCs in LN payment channels' and 'can be more private and use less block space'; with a hash lock all payments on a route use the same preimage, which 'creates a link between those payments'; point locks are 'locked using a public key' and 'there is nothing about the point lock that correlates different payments'", url: "https://bitcoinops.org/en/topics/ptlc/" }
  - { label: "BlockstreamResearch/scriptless-scripts - Multi-Hop Locks from Scriptless Scripts: the recipient chooses z at random and sends the sender z*G; the sender picks a random scalar for every node; nodes 'can not determine (absent timing and coin amount analysis) if they are on the same path'; the locks also enable 'improved proof of payment and atomic multi path payments'", url: "https://github.com/BlockstreamResearch/scriptless-scripts/blob/master/md/multi-hop-locks.md" }
  - { label: "Lightning specification - BOLT 2, peer protocol for channel management (read December 22, 2026): payments are added to a channel with the update_add_htlc message; the document does not mention PTLCs", url: "https://github.com/lightning/bolts/blob/master/02-peer-protocol.md" }
relatedTerms:
  - htlc-hashed-time-locked-contract
  - adaptor-signature
  - lightning-routing
  - lightning-sphinx
  - schnorr-signature
  - taproot
liveWidget: ~
---

A payment point is the public key that locks a PTLC (point time locked contract), a proposed replacement for the HTLC that carries a Lightning payment today. An HTLC is locked by a hash and opened with the data behind it. A PTLC is locked by a point on Bitcoin's elliptic curve, which is a public key, and opened by a signature that can only be completed with the secret number behind that point.

Why change the lock. In an HTLC payment every hop on the route uses the same hash. Bitcoin Optech states the cost: the shared hash "creates a link between those payments" if they are published on-chain or routed through nodes that are watching. Two nodes on one route can tell they handled the same payment by comparing the hash.

A payment point removes the shared value. The receiver picks a secret number `z` and gives the sender the point `z * G`, where `G` is the curve's generator. The sender then picks a different random number for each hop and shifts the lock by it, so each hop sees a different point. When the receiver claims the payment, the secret travels back along the route, and each hop adjusts it by its own number to claim from the hop before. In Optech's words, "there is nothing about the point lock that correlates different payments".

What PTLCs would bring:

- **Better routing privacy.** Hops can no longer be linked by a shared payment hash. Timing and amounts can still give a route away.
- **Multipath payments** whose parts either all complete or none do.
- **Less block space.** The lock can be folded into the keys and signatures a spend already needs, so a point lock can take no extra room on-chain.

Where it stands. A point lock is opened with an [adaptor signature](/glossary/adaptor-signature), which is far easier to build with the Schnorr signatures that Taproot brought to Bitcoin in 2021. Lightning has not made the change. On December 22, 2026 its peer protocol still added payments to a channel as HTLCs, and Optech's record of the PTLC work is a list of proposals and discussions.

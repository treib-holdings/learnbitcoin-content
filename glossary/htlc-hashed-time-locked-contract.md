---
title: "HTLC (Hashed Time-Locked Contract)"
searchTitle: "HTLC Explained: The Contract Behind Lightning Payments"
searchDescription: "A hashed time-locked contract pays whoever shows a secret before a deadline and refunds the sender after it. It is how Lightning payments cross channels."
slug: htlc-hashed-time-locked-contract
draft: false
updated: "2026-12-20"
shortDefinition: "A payment locked by a secret and a deadline: the receiver claims it by revealing the secret, or the sender gets it back once the deadline passes."
keyTakeaways:
  - "Two ways to spend: the receiver with the secret (preimage), or the sender after a deadline"
  - "Every routed Lightning payment is a chain of HTLCs, one per channel along the route"
  - "The channels stay open: an HTLC is added and removed inside each channel, off-chain"
  - "Also used for atomic swaps and submarine swaps"
sources:
  - { label: "BIP 199 - Hashed Time-Locked Contract transactions (2017)", url: "https://github.com/bitcoin/bips/blob/master/bip-0199.mediawiki" }
  - { label: "Bitcoin Optech - Hash Time Locked Contract (HTLC) topic (accessed 2026-10-13)", url: "https://bitcoinops.org/en/topics/htlc/" }
  - { label: "Joseph Poon and Thaddeus Dryja - The Bitcoin Lightning Network: Scalable Off-Chain Instant Payments, section 4, Hashed Timelock Contract (2016)", url: "https://lightning.network/lightning-network-paper.pdf" }
  - { label: "Bitcoin Optech - Submarine swaps topic (accessed 2026-10-13)", url: "https://bitcoinops.org/en/topics/submarine-swaps/" }
  - { label: "Bitcoin Optech - Point Time Locked Contracts (PTLCs) topic (accessed 2026-10-13)", url: "https://bitcoinops.org/en/topics/ptlc/" }
  - { label: "Lightning Labs - Announcing our first Lightning mainnet release, lnd 0.4-beta (2018-03-15)", url: "https://lightning.engineering/posts/2018-03-15-lnd-beta/" }
  - { label: "BOLT 2 - Peer Protocol for Channel Management: payments in an open channel are made with HTLCs (update_add_htlc, update_fulfill_htlc with a 32-byte payment_preimage that must SHA256-hash to the payment_hash, update_fail_htlc); a forwarding node that learns the preimage must fulfill the incoming HTLC; cltv_expiry_delta of at least 34 blocks if in doubt", url: "https://github.com/lightning/bolts/blob/master/02-peer-protocol.md" }
  - { label: "BOLT 3 - Bitcoin Transaction and Script Formats: offered and received HTLC outputs on the commitment transaction (revocation key, payment preimage, or timeout with OP_CHECKLOCKTIMEVERIFY), and the to_self_delay enforced with OP_CHECKSEQUENCEVERIFY", url: "https://github.com/lightning/bolts/blob/master/03-transactions.md" }
  - { label: "BIP 65 - OP_CHECKLOCKTIMEVERIFY (an output unspendable until some point in the future)", url: "https://github.com/bitcoin/bips/blob/master/bip-0065.mediawiki" }
  - { label: "BIP 112 - CHECKSEQUENCEVERIFY (spending paths restricted by the age of the output)", url: "https://github.com/bitcoin/bips/blob/master/bip-0112.mediawiki" }
  - { label: "Lightning Routing rabbit hole", url: "https://www.learnbitcoin.com/rabbit-hole/lightning-routing" }
relatedTerms:
  - atomic-multi-path-payment-amp
  - atomic-swap
  - atomic-swap-refill
  - bolt-11
  - bridge-node-lightning
  - checklocktimeverify-cltv
  - eltoo
  - escrow
  - escrowed-lightning-channel
  - fraud-proof
  - fraudulent-channel-close
  - griefing-attack
  - hash-puzzle
  - htlc-invoice
  - htlc-preimage-manager
  - lightning-channel
  - lightning-channel-splicing
  - lightning-network
  - lightning-payment
  - lightning-routing
  - payment-channel
  - payment-point
  - routing-node
  - submarine-swap
  - time-locked-contract
  - checksequenceverify-csv
  - onion-routing-lightning
sameAs:
  - "https://en.bitcoin.it/wiki/Hash_Time_Locked_Contracts"
  - "https://bitcoinops.org/en/topics/htlc/"
liveWidget: ~
---

A Hashed Time-Locked Contract (HTLC) is a Bitcoin payment with two locks on it. The receiver can take the money by revealing a secret number, called the **preimage**, that matches a fingerprint of it (a hash) fixed in advance. If the receiver never reveals it, the sender can take the money back once a deadline has passed. HTLCs are what let a [Lightning](/glossary/lightning-network) payment travel through other people's channels without any of them being able to keep it.

## How the lock works

In script form, roughly:

```
IF hash(provided value) == target_hash AND signed by receiver THEN
  pay to receiver
ELSE IF current_time > deadline AND signed by sender THEN
  pay back to sender
END
```

Each branch also needs a signature: a revealed preimage says nothing about who should be paid, so without one anyone who saw the secret could claim the funds.

The deadline uses Bitcoin's time-lock opcodes, `OP_CHECKLOCKTIMEVERIFY` (BIP 65) and `OP_CHECKSEQUENCEVERIFY` (BIP 112). Without it, money could sit locked forever, waiting for a secret that never comes.

On Lightning the secret is 32 bytes, and the fingerprint is its SHA-256 hash, called the payment hash. The receiver makes up the secret and puts its hash in the invoice.

## HTLCs inside a payment channel

A [payment channel](/glossary/payment-channel) is money two people lock in one on-chain output that needs both their signatures. They pay each other by signing new versions of a transaction that splits that money between them. These commitment transactions stay off the chain unless someone closes the channel without the other's help.

When a payment is in flight, the two sides add an HTLC to the next commitment transaction as an extra output holding the amount being paid. The Lightning specification (BOLT 3) gives that output three ways to be spent: by the receiving side with the preimage, by the offering side after the timeout, and at once by the channel partner if whoever broadcast the commitment used an old, cancelled version. Once the payment succeeds or fails, both sides sign a new commitment without the HTLC, with the money moved or returned. The channel stays open, ready for the next payment.

## How a routed payment uses them

Alice does not need a channel with Carol to pay her. If Alice has a channel with Bob and Bob has one with Carol, the payment can go Alice to Bob to Carol, and on the real network it can cross many hops through the mesh. One open channel can reach anyone the network can route to.

1. Carol makes a secret and gives Alice its hash in an invoice.
2. Alice offers Bob an HTLC for the amount plus Bob's fee, which Bob can claim if he shows the secret before a deadline.
3. Bob offers Carol an HTLC for the amount, locked to the same hash, with an earlier deadline.
4. Carol reveals the secret to Bob and is paid. Bob now knows the secret, shows it to Alice and is paid too.

The deadlines step down along the route so each hop has time to collect after it pays out; the specification calls that margin `cltv_expiry_delta` and suggests at least 34 blocks if in doubt. If a hop fails or goes offline, the HTLCs are cancelled, or they time out, and the money goes back. A [routing node](/glossary/routing-node) can refuse to forward a payment, but it cannot take the money.

## Other uses

- **[Atomic swaps](/glossary/atomic-swap).** Both sides lock funds with the same hash, so claiming one side reveals the secret that unlocks the other.
- **[Submarine swaps](/glossary/submarine-swap).** On-chain bitcoin is swapped for Lightning bitcoin through a provider. Both legs pay the same HTLC, so the provider cannot collect one without releasing the other.

## Where it came from, and what may replace it

The idea of a payment locked by a hash and limited by a clock goes back at least to forum posts from 2012. Joseph Poon and Thaddeus Dryja built multi-hop payments on it in their Lightning Network paper, and every routed Lightning payment has used it since the first mainnet releases in 2018.

HTLCs have a known weakness: every hop of a payment uses the same hash, so anyone watching several hops can link them. [Payment Points](/glossary/payment-point), or PTLCs, would give every hop a different lock and use less block space. Taproot brought the Schnorr signatures they need; Lightning still runs on HTLCs, and the move to PTLCs remains an open upgrade discussion.

## Questions people ask

### What is an HTLC?

A Hashed Time-Locked Contract is a Bitcoin payment the receiver can claim only by revealing a secret, and that goes back to the sender if the secret is not revealed before a deadline. It is the building block of routed Lightning payments.

### What are payment channels?

A payment channel is bitcoin two people lock together on the blockchain so they can pay each other many times without a new on-chain transaction each time. Each payment changes how the locked amount is split, and both sign the new split. Payments to anyone else travel as HTLCs through other channels, and the channel stays open throughout.

### How does Lightning payment routing work?

The payer's wallet finds a path of channels to the receiver, and each node along it forwards the payment as an HTLC locked to the same secret, with deadlines that shorten toward the receiver. When the receiver reveals the secret to collect, it passes back along the path and every hop is paid. If any hop fails, the HTLCs are cancelled or time out and the payer gets the money back.

### What happens if a Lightning payment gets stuck?

The HTLC's deadline is the safety net. If the payment can neither complete nor be cancelled, the money comes back once the timeout passes, though in the worst case a channel has to be closed on-chain to enforce it. No hop along the route can keep the funds.

The [Lightning Routing rabbit hole](/rabbit-hole/lightning-routing) explains how wallets find routes, why payments fail and what each hop can see.

---
title: "Audiobook Model (Lightning)"
searchTitle: "Streaming Payments on Lightning: Paying by the Minute"
searchDescription: "How podcast apps send small Lightning payments for each minute played: the value tag in the feed, keysend, splits between recipients, and what to watch for."
slug: audiobook-model-lightning
draft: false
updated: "2026-12-21"
shortDefinition: "This glossary's label for streaming payments: small Lightning payments an app sends for each minute of audio played. The listener chooses the amount."
keyTakeaways:
  - "\"Audiobook model\" is this glossary's label; the usual name is streaming payments"
  - "A podcast's feed lists who gets paid and in what shares, and the listener's app sends the payments"
  - "The amount is the listener's choice, zero included, so it is a tip by the minute and not a paywall"
  - "The payments use keysend, a Lightning payment with no invoice and no proof of payment"
  - "An app may add up many minutes and send them as one payment to keep fees down"
sources:
  - { label: "Podcast namespace (Podcastindex-org) - The 'podcast:value' Specification, version 1.4 by Dave Jones with Gigi, Evan Feenstra and Paul Itoi (September 1, 2021): play-to-pay; any amount the listener chooses, including zero; the calculation is always per minute and payments may be batched; splits between recipients, with the example of 100 sats a minute split 50, 40 and 10; keysend and AMP as methods; an amount can be as low as one millisatoshi", url: "https://github.com/Podcastindex-org/podcast-namespace/blob/main/docs/examples/value/value.md" }
  - { label: "Podcast namespace - the podcast:value tag: it names the payment layer, the transport method and a suggested amount, and holds one or more valueRecipient elements; its example is type lightning, method keysend", url: "https://github.com/Podcastindex-org/podcast-namespace/blob/main/docs/tags/value.md" }
  - { label: "Podcast namespace - the podcast:medium tag: the kinds of feed it lists include podcast, music, video, film and audiobook", url: "https://github.com/Podcastindex-org/podcast-namespace/blob/main/docs/tags/medium.md" }
  - { label: "bLIP 10 - Podcasting 2.0 Streaming payments, Boosts and Boostagrams (created January 24, 2022, status Active): per-minute sending is called stream and manual payments boosts; 'the Value for Value system'; the fields each payment carries; applications outside podcasting have no need to implement it", url: "https://github.com/lightning/blips/blob/master/blip-0010.md" }
  - { label: "bLIP 3 - Keysend (Valentine Wallace, created December 8, 2021, status Active): a Lightning payment with no invoice, for which the payer chooses the preimage; drawbacks: no proof of payment, and keysend is expected to be deprecated in favor of offers or AMP", url: "https://github.com/lightning/blips/blob/master/blip-0003.md" }
  - { label: "Bitcoin Optech - Spontaneous payments (topic page, also indexed as Keysend): one Lightning node paying another without receiving an invoice first, commonly done with keysend as of 2022", url: "https://bitcoinops.org/en/topics/spontaneous-payments/" }
  - { label: "Bitcoin Optech Newsletter #141 (March 24, 2021): an audio player combined with keysend lets users listen to podcasts while streaming payments to the publisher", url: "https://bitcoinops.org/en/newsletters/2021/03/24/" }
  - { label: "lightning-dev mailing list - Olaoluwa Osuntokun, Re: Onion messages rate-limiting (July 1, 2022): 'someone is doing like streaming payments for a live stream', the phrase as Lightning developers use it", url: "https://www.mail-archive.com/lightning-dev@lists.linuxfoundation.org/msg02904.html" }
  - { label: "BOLT 0 - Introduction and Index: the BOLTs describe a layer-2 protocol for off-chain bitcoin transfer, relying on on-chain transactions for enforcement if necessary", url: "https://github.com/lightning/bolts/blob/master/00-introduction.md" }
  - { label: "Bitcoin Core - GetDustThreshold in src/policy/policy.cpp: the dust threshold of a P2WPKH output is 294 satoshis at the default dust relay rate of 3,000 sat/kvB", url: "https://github.com/bitcoin/bitcoin/blob/master/src/policy/policy.cpp" }
relatedTerms:
  - atomic-multi-path-payment-amp
  - core-lightning-c-lightning
  - lightning-network
  - lightning-network-daemon-lnd
  - lightning-payment
  - lightning-routing
  - micropayment
  - lightning-invoice
  - satoshi-unit
liveWidget: ~
---

"Audiobook model" is this glossary's own label for what is usually called streaming payments: an app sends a small [Lightning](/glossary/lightning-network) payment for each minute of audio it plays, and stops when the listener stops. The practice is documented for podcasts, where it is part of what is known as "value for value". The phrase "audiobook model" appears neither in the Lightning specifications nor in the podcasting specification that defines these payments.

## How the payments are set up

The rules come from outside Lightning, in the podcast namespace: a set of extensions to RSS, the feed format that podcasts are published in. One of its tags, `podcast:value`, lets a show's feed say who should be paid and in what shares: a host, a co-host and a producer, for example. A recipient is typically named by the public key of a Lightning node.

A compatible app starts sending when the listener presses play. The specification calls this "Play-to-pay, rather than the traditional Pay-to-play paywall approach", and says the amount "can be any amount the listener chooses, including zero".

The sum is worked out once for each minute of the recording, whatever the playback speed. In the specification's example, a listener who picks 100 sats a minute sends 50 to the host, 40 to the co-host and 10 to the producer, which comes to 3,000 sats over half an hour. An app may add up 15 or 60 minutes and send them as one payment, which keeps fees down.

## Keysend: paying with no invoice

An ordinary Lightning payment starts with an [invoice](/glossary/lightning-invoice) that the recipient makes. These payments use keysend instead, which bLIP 3 calls "a type of lightning payment that does not require the payee to provide an invoice". With an invoice, the recipient makes up the secret that the payment is locked to. With keysend, the payer's app makes up that secret and sends it along inside the payment.

A second document, bLIP 10, sets out the note that travels with each payment: the show, the episode, the position in the episode, and whether the payment is a `stream` (the per-minute kind) or a `boost` (a one-off that the listener sends by hand, with a message if they like).

## What to watch out for

- **It is a tip, paid by the minute.** A listener who pays nothing still gets the audio: the specification lets an app ignore a feed's payment details when the listener chooses not to pay.
- **There is no receipt.** A paid invoice leaves the payer able to prove the payment. bLIP 3 lists the loss of that proof among keysend's drawbacks, since the payer supplied the secret and no invoice was paid.
- **Each payment says what was playing.** The show, and usually the episode and the position in it, go to the recipient with the money. A sender's name is optional and, in bLIP 10's words, "not checked by signatures".
- **Keysend may be replaced.** bLIP 3 says keysend "is expected to be deprecated in favor of a more well-developed spontaneous payment solution", and names two candidates: BOLT 12 offers and [AMP](/glossary/atomic-multi-path-payment-amp). The podcasting specification already accepts AMP as a method.

Paying by the minute is a different bargain from a subscription. Whether it scales to displace subscriptions and ads is an open commercial question. The technical infrastructure for it is real and working in 2026.

## Questions people ask

### What is the audiobook model in Lightning?

It is this glossary's label for streaming payments: an app pays a few sats for each minute of audio played. The podcast namespace does count audiobooks among the kinds of feed it describes, next to podcasts, music and video, but it has no separate payment model for them.

### Do I have to pay to hear a podcast that uses streaming payments?

No. The specification that defines the payments leaves the amount to the listener, zero included. An amount named in the feed is a suggestion, and the listener must be able to change it.

### Does the app send a payment every minute?

Not necessarily. The amount is always worked out per minute, but an app may save up the minutes and send them together, every 15 minutes or once an hour. Each recipient named in the feed is sent a payment of their own.

### Why do streaming payments use Lightning and not ordinary Bitcoin transactions?

The amounts are too small for the blockchain. By default, 294 sats is the smallest payment to a native SegWit address that Bitcoin Core nodes will relay (the [dust](/glossary/dust) limit). Lightning payments are made off-chain, inside channels that are already open, and the podcasting specification notes that an amount can be as low as one millisatoshi, a thousandth of a sat.

[Lightning Routing](/rabbit-hole/lightning-routing) shows how a Lightning payment of any size finds its way from one node to another.

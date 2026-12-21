---
title: "Lightning Invoice"
searchTitle: "Lightning Invoice: What It Is and What Is Inside One"
searchDescription: "A Lightning invoice is a one-time request for a bitcoin payment over Lightning. What the string contains, when it expires, and why to pay it only once."
slug: lightning-invoice
draft: false
updated: "2026-12-21"
shortDefinition: "A one-time request for a Lightning payment: a string or QR code from the recipient that tells the payer's wallet who to pay, how much, and by when."
keyTakeaways:
  - "Made by the recipient and shown to the payer as a QR code or a string that starts with lnbc"
  - "Carries a payment hash, a payment secret, a description and the recipient's signature; the amount is optional"
  - "Expires one hour after it was made unless the invoice sets another time"
  - "Meant to be paid once: after payment the secret behind it is no longer secret"
  - "A BOLT 12 offer is the reusable kind: each payer's wallet uses it to fetch a fresh invoice"
sources:
  - { label: "BOLT 11 - Invoice Protocol for Lightning Payments (Lightning specification): a QR-code-ready protocol; the lnbc prefix and the optional amount; the tagged fields (payment hash, payment secret, description or its hash, payee node key, expiry with a default of 3,600 seconds, fallback on-chain address, routing information for a private route); a payer should not attempt payment after the timestamp plus the expiry; the payer can prove both the signed offer from the payee and the successful payment", url: "https://github.com/lightning/bolts/blob/master/11-payment-encoding.md" }
  - { label: "BOLT 12 - Negotiation Protocol for Lightning Payments (offers): the limitations of BOLT 11, among them that invoices are actively dangerous if two payment attempts are made; a merchant publishes an offer and every user requests a unique invoice over the Lightning network; proof of payment shows that an invoice was paid, not who paid it; offers start with lno; an invoice's default expiry is 7,200 seconds", url: "https://github.com/lightning/bolts/blob/master/12-offer-encoding.md" }
  - { label: "BOLTs PR #798 - Offers (merged September 2024)", url: "https://github.com/lightning/bolts/pull/798" }
  - { label: "Bitcoin Optech - Offers (topic page and implementation history)", url: "https://bitcoinops.org/en/topics/offers/" }
  - { label: "LND - release notes for v0.22.0-beta (released December 18, 2026): a node can now receive BOLT 12 offers; receive is off by default and is turned on with protocol.bolt12-offers and db.use-native-sql", url: "https://github.com/lightningnetwork/lnd/blob/v0.22.0-beta/docs/release-notes/release-notes-0.22.0.md" }
  - { label: "BOLT 4 - Onion Routing Protocol: the payload for the last node carries the payment secret from the invoice; if the payment hash has already been paid, the final node may treat the hash as unknown or may accept the payment", url: "https://github.com/lightning/bolts/blob/master/04-onion-routing.md" }
  - { label: "LND API docs - AddInvoice (expiry defaults to 86,400 seconds, 24 hours)", url: "https://lightning.engineering/api-docs/api/lnd/lightning/add-invoice/" }
  - { label: "Core Lightning docs - invoice (expiry defaults to 604,800 seconds, 1 week)", url: "https://docs.corelightning.org/reference/invoice" }
  - { label: "Lightning Routing rabbit hole - how the payer's wallet finds a route once it has read the invoice", url: "https://www.learnbitcoin.com/rabbit-hole/lightning-routing" }
relatedTerms:
  - bolt-11
  - graph-pruning
  - htlc-invoice
  - htlc-preimage-manager
  - lightning-network
  - lightning-payment
  - lightning-refund-invoice
  - lightning-routing
  - htlc-hashed-time-locked-contract
  - onion-routing-lightning
  - gossip-protocol-lightning
sameAs:
  - "https://github.com/lightning/bolts/blob/master/11-payment-encoding.md"
liveWidget: ~
---

A Lightning invoice is a request for one payment over the [Lightning Network](/glossary/lightning-network). The person being paid creates it in their wallet and shows it to the payer as a QR code or a long string of text, which on Bitcoin's main network begins with `lnbc`. The payer's wallet reads from it who to pay, how much, and what will count as proof that the payment arrived.

## What is inside an invoice

The standard format is [BOLT 11](/glossary/bolt-11). The readable start of the string gives the network and the amount: `lnbc2500u` asks for 2,500 millionths of a bitcoin, which is 0.0025 BTC. The rest is encoded data:

- **Amount.** Optional. An invoice with no amount lets the payer choose, which suits donations.
- **Payment hash.** The fingerprint of a secret, called the preimage, that the recipient will give up in return for payment.
- **Payment secret.** A second random value, which stops nodes along the route from probing the recipient.
- **Recipient's node key.** Written out, or recovered from the signature.
- **Description.** A short note on what the payment is for, or the hash of a longer one. Every invoice must carry one or the other.
- **Expiry.** How long the invoice is good for.
- **Routing hints.** Optional directions for reaching a node whose channels are not publicly announced.
- **Fallback address.** Optional: an on-chain Bitcoin address to use if the Lightning payment fails.
- **Timestamp and signature.** When the invoice was made, and the recipient node's signature over all of it.

Anyone who sees an invoice can read all of this, including which node is being paid, so share it only with the payer.

## How it gets paid

The recipient's wallet makes up the preimage and puts only its hash in the invoice. The payer's wallet finds a route and sends a payment locked to that hash through a chain of [HTLCs](/glossary/htlc-hashed-time-locked-contract). The recipient collects by revealing the preimage, which passes back along the route until it reaches the payer.

That makes the preimage a receipt. The invoice is signed by the recipient and names the hash, so a payer who holds both can show that this invoice was paid. In the words of BOLT 11, "the payer can prove both the signed offer from the payee and the successful payment." The proof has a limit, which BOLT 12 points out: it shows that an invoice was paid, not who paid it.

## Invoices expire

If an invoice does not state its own lifetime, BOLT 11 sets it at one hour (3,600 seconds) from the timestamp. After that the payer's wallet should not attempt the payment and the recipient's node should not accept it. Node software often writes a longer expiry into the invoices it creates: LND's default is 24 hours, and Core Lightning's is one week.

If an invoice has expired, ask the recipient for a new one.

## Pay an invoice once

Invoices are meant to be paid once. When a payment settles, the preimage stops being a secret, because the payer and every node on the route have seen it. If a second payment to the same hash passed through one of those nodes, that node could keep it instead of forwarding it. The BOLT 12 spec lists the danger of paying one invoice twice among BOLT 11's limitations.

The specification lets the recipient's node refuse a second payment to a hash that has already been paid, but does not require it. Use a fresh invoice for every payment.

## BOLT 12 offers

A newer format, **BOLT 12 offers**, addresses some of BOLT 11's limitations. An offer is reusable, because each payer's wallet uses it to request a fresh invoice over Lightning, and blinded paths let the recipient keep its node hidden. Offers were merged into the Lightning spec in September 2024, without the built-in recurring payments that earlier drafts included.

An offer is a string too, beginning with `lno`. A merchant can publish one on a web page or as a QR code and leave it there. The invoices issued behind an offer last two hours unless they say otherwise.

As of October 2026 Core Lightning, eclair and LDK support offers. LND's version 0.22.0, released December 18, 2026, can receive payments to offers; the feature is off by default.

## Questions people ask

### What is a Lightning invoice?

A Lightning invoice is a payment request created by the person being paid. It is a string of text, often shown as a QR code, that tells the payer's wallet which node to pay, how much, and the hash the payment must be locked to. It is good for one payment.

### What is inside a Lightning invoice?

A payment hash, a payment secret, a description (or its hash), a timestamp and the recipient node's signature are always there. The amount, an expiry time, routing hints and an on-chain fallback address are optional.

### Do Lightning invoices expire?

Yes. Under BOLT 11 an invoice is valid for one hour from its timestamp unless it states a different expiry, and node software often sets a longer one. Once it has expired, the payer should not pay it and the recipient should not accept payment.

### Can a Lightning invoice be paid twice?

It should not be. After the first payment, the secret that unlocks the money is known to every node the payment passed through, and one of them could claim a second payment for itself. For repeated payments, use a fresh invoice each time or a reusable BOLT 12 offer.

### What is BOLT 12?

BOLT 12 is the part of the Lightning specification that defines offers. An offer is a reusable payment code: the payer's wallet uses it to ask the recipient's node for a fresh invoice over the Lightning Network itself, and then pays that invoice. It was merged into the specification in September 2024.

The [Lightning Routing rabbit hole](/rabbit-hole/lightning-routing) covers what happens after the wallet reads the invoice: finding a route, and trying again when one fails.

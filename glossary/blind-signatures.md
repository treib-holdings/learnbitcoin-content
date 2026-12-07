---
title: "Blind Signatures (1982)"
slug: blind-signatures
linkText:
  - "blind signatures"
  - "blind signature"
draft: false
published: "2026-12-07"
shortDefinition: "A signature made by a signer who cannot see what is being signed. David Chaum proposed it in August 1982 so that a bank could issue digital money without being able to tell who paid whom. Bitcoin took the other road: no bank, and a public record."
keyTakeaways:
  - "Presented by David Chaum of the University of California, Santa Barbara at the Crypto 82 workshop held there August 23 to 25, 1982, and printed in its proceedings in 1983, pages 199 to 203"
  - "A blind signature is made by a signer who cannot see what is signed. A bank can sign a digital note this way, and when the note comes back it cannot tell which customer it belonged to"
  - "The paper explains it with an envelope lined with carbon paper: a signature on the outside leaves a copy on the slip inside"
  - "The bank still signs every note and keeps the list of notes already spent, which is what stops a note being spent twice"
  - "Bitcoin's whitepaper, which does not name Chaum, calls a mint that checks every payment the weak point and replaces its list with a public record. Blind signatures are used today by ecash mints, which hand out tokens against collateral such as bitcoin"
sources:
  - { label: "David Chaum - Blind Signatures for Untraceable Payments (in Advances in Cryptology: Proceedings of Crypto 82, pages 199-203; the copy on David Chaum's own site, PDF): the problem, the envelope lined with carbon paper, the thirteen steps of a payment, the bank's list of cleared notes, and every quotation from the paper here", url: "https://chaum.com/wp-content/uploads/2022/01/Chaum-blind-signatures.pdf" }
  - { label: "Springer - Advances in Cryptology: Proceedings of Crypto 82, edited by David Chaum, Ronald L. Rivest and Alan T. Sherman (the book's page; its front matter says the workshop was held August 23-25, 1982, at the University of California, Santa Barbara, and that Plenum Press published it in 1983)", url: "https://link.springer.com/book/10.1007/978-1-4757-0602-4" }
  - { label: "Springer - the publisher's record of the paper (DOI 10.1007/978-1-4757-0602-4_18): pages 199-203, 1983", url: "https://doi.org/10.1007/978-1-4757-0602-4_18" }
  - { label: "Satoshi Nakamoto - Bitcoin: A Peer-to-Peer Electronic Cash System (2008), sections 2 and 10: the mint that checks every transaction for double spending, what is wrong with it, transactions announced publicly, and privacy by keeping public keys anonymous", url: "https://www.learnbitcoin.com/bitcoin.pdf" }
  - { label: "Satoshi Nakamoto - P2P Foundation forum, February 15, 2009 (Satoshi Nakamoto Institute): 'the old Chaumian central mint stuff', and the centrally controlled nature of the e-currency systems that failed", url: "https://satoshi.nakamotoinstitute.org/posts/p2pfoundation/2/" }
  - { label: "Bitcoin Optech - Ecash topic: a mint uses blind signatures so that it cannot learn which users were involved in a transaction; users usually give the mint collateral such as bitcoins, and need to trust the mint to store their money and accept honest redemptions", url: "https://bitcoinops.org/en/topics/ecash/" }
relatedTerms:
  - new-directions-in-cryptography
  - double-spend
  - second-layer
  - whitepaper
  - public-key
  - private-key
  - satoshi-nakamoto
sameAs:
  - "https://doi.org/10.1007/978-1-4757-0602-4_18"
liveWidget: ~
---

"Automation of the way we pay for goods and services is already underway", begins "Blind Signatures for Untraceable Payments", a five-page paper that David Chaum, of the computer science department at the University of California, Santa Barbara, presented at a cryptography workshop there in August 1982. It asked what happens to privacy when paying moves onto computers, and it proposed a new kind of signature as the answer.

**The problem.** When every payment runs through a computer, somebody holds the record. Chaum wrote that a third party who knows the payee, amount and time of each payment a person makes can learn "a great deal about the individual's whereabouts, associations and lifestyle". Banknotes and coins keep that private. He granted that they have troubles of their own: no proof that you paid, theft, and money that moves unseen for bribes and black markets. He wanted a system that answered both worries.

**The proposal.** A blind signature is made by a signer who cannot see what is being signed. The paper explains it with stationery. Put a slip of paper in an envelope lined with carbon paper. Whoever signs the outside of the envelope leaves a copy of the signature on the slip inside, without seeing the slip. Take the slip out and it carries a real signature, and the signer cannot tell which envelope it came from.

For money it works like this. You make up a note, which is a number chosen at random, and send it to your bank wrapped so that the bank cannot read it. The bank signs it and takes a dollar from your account. You take off the wrapping and hold a note with the bank's signature on it that the bank has never seen. You pay it to a shop. The shop sends it to the bank, which checks its own signature and credits the shop's account. The bank knows the note is good and cannot tell which customer it was signed for.

**Why Bitcoin does not use it.** The bank is still in the middle of every payment. It signs each note, and it keeps what the paper calls a "comprehensive list of cleared notes", so that nobody can [spend the same note twice](/glossary/double-spend). The payer is hidden from the bank, but the system cannot run without the bank.

Satoshi Nakamoto's [whitepaper](/glossary/whitepaper) does not name Chaum. It describes the same kind of arrangement, a "trusted central authority, or mint, that checks every transaction for double spending", and says what is wrong with it: "the fate of the entire money system depends on the company running the mint". Bitcoin's answer was to let everyone keep the list. Every payment is announced to the whole network, and the network agrees on the order in which payments arrived. That removes the bank, and it makes every payment public, which is the opposite of what Chaum's notes did. The whitepaper says privacy can still be had by "keeping public keys anonymous".

In February 2009 Satoshi wrote of "the old Chaumian central mint stuff", and of the e-currency companies that had failed since the 1990s: "it was only the centrally controlled nature of those systems that doomed them".

**The fine print.**

- **It was an idea, not a working system.** The paper says so: "No actual example cryptosystem is presented." It sets out what such a signature has to do and how it would be used, and gives no working example of one.
- **1982 or 1983.** Both years are cited. The workshop, Crypto 82, met from August 23 to 25, 1982. Its proceedings, where the paper fills pages 199 to 203, were printed in 1983. Chaum was one of the book's three editors.
- **It was not built for secrecy alone.** The same paper asks for proof of payment, for a way to identify who was paid "under exceptional circumstances", and for stolen notes to be stopped. Chaum's claim was more privacy and better auditing than the systems of his day.
- **Blind signatures are used around Bitcoin today.** In an ecash system a user gives a mint something of value, usually bitcoin in the systems built around Bitcoin, and gets blind-signed tokens back, so the mint cannot see who pays whom. The users have to trust the mint to keep their money and to honor the tokens. That is the 1982 trade again: privacy from the bank, and a bank that has to be trusted. See [second layer](/glossary/second-layer).

**Read it:** [Blind Signatures for Untraceable Payments](https://chaum.com/wp-content/uploads/2022/01/Chaum-blind-signatures.pdf) (PDF, five pages, on David Chaum's own site).

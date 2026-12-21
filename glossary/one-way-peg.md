---
title: "One-Way Peg"
searchTitle: "What Is a One-Way Peg? Proof of Burn, With No Way Back"
searchDescription: "A one-way peg destroys bitcoin to create coins on another chain, with no return path. How proof of burn works and how it differs from a two-way peg."
slug: one-way-peg
draft: false
updated: "2026-12-21"
shortDefinition: "A way to move bitcoin to another chain by destroying it on Bitcoin. The other chain creates new coins for the burn, and nothing can come back."
keyTakeaways:
  - "Bitcoin is destroyed on its own chain, and the other chain creates coins when it sees the burn"
  - "The name is from the 2014 sidechains paper, which set it against the two-way peg the paper proposed"
  - "The peg works in one direction: the new coin cannot cost more than a bitcoin, and it can cost less"
  - "There is no redemption. The only way back is to sell the new coins to someone for bitcoin"
  - "Counterparty's burn of January 2014 created a token for about a month at a sliding rate, which is not a lasting peg"
sources:
  - { label: "Back, Corallo, Dashjr, Friedenbach, Maxwell, Miller, Poelstra, Timon and Wuille - Enabling Blockchain Innovations with Pegged Sidechains (October 22, 2014): an early solution was to 'transfer' coins by destroying bitcoins in a publicly recognisable way, detected by a new blockchain to allow creation of new coins; footnote 4, 'This is also known as a one-way peg, to contrast with two-way peg'; 'it allows only unidirectional transfers between chains'; with a two-way peg, sidechain coins can be redeemed for an equal number of parent chain coins, which provides an exit strategy; Bitcoin script is not expressive enough to verify an SPV proof", url: "https://blockstream.com/sidechains.pdf" }
  - { label: "Adam Back - Re: [Bitcoin-development] is there a way to do bitcoin-staging? (mailing list, October 14, 2013; the post the sidechains paper cites for the one-way transfer): a 'betacoin' chain with no mining reward; a bitcoin moves in by being marked as transferred, 'It cant be reanimated, its dead'; 'not really a destruction, but a move'; this respects the 21 million coin cap and keeps betacoin bugs from flowing back; the cost of a betacoin is capped at one BTC, and 'The reverse is market priced'", url: "https://gnusha.org/pi/bitcoindev/20131014180807.GA32082@netbook.cypherspace.org/" }
  - { label: "Adam Back - [Bitcoin-development] 2-way pegging (mailing list, March 16, 2014): 'an update on 1-way pegging (aka bitcoin staging ...)'; a secure 2-way peg is also possible, with some change to Bitcoin to support it", url: "https://gnusha.org/pi/bitcoindev/20140316225819.GA19846@netbook.cypherspace.org/" }
  - { label: "Bitcoin Wiki - Proof of burn: 'a method for distributed consensus and an alternative to Proof of Work and Proof of Stake', which 'can also be used for bootstrapping one cryptocurrency off of another'; burning means sending coins to a verifiably unspendable address; Counterparty's currency was distributed by a proof of burn process", url: "https://en.bitcoin.it/wiki/Proof_of_burn" }
  - { label: "Counterparty documentation - What is XCP?: the total supply of XCP was created by proof-of-burn between January 2 and February 3, 2014; anyone could destroy bitcoins by sending them to 1CounterpartyXXXXXXXXXXXXXXXUWLpVr; each 1 BTC burned created between 1,000 and 1,500 XCP, more for earlier burns", url: "https://docs.counterparty.io/docs/basics/what-is-xcp/" }
  - { label: "Counterparty documentation - What is the history of Counterparty?: XCP 'was not pre-mined and was not sold in an ICO'; 'About 2,130 BTC were destroyed'", url: "https://docs.counterparty.io/docs/basics/what-is-the-history-of-counterparty/" }
  - { label: "Counterparty documentation - What is Counterparty?: 'an extension to the Bitcoin protocol'; 'All Counterparty transactions are Bitcoin transactions with additional data'", url: "https://docs.counterparty.io/docs/basics/what-is-counterparty/" }
  - { label: "Ruben Somsen - 21 Million Bitcoins to Rule all Sidechains: The Perpetual One-way Peg (April 3, 2020; Wayback Machine copy of December 18, 2022, because the live page refuses automated readers): the one-way peg is burning bitcoins to receive tokens on another chain, and moving back would be impossible other than by trading with someone; earlier projects such as Counterparty allowed burning only for a limited period; he proposes a perpetual one-way peg; the token can become worth less than one bitcoin; 'This concept is now known as Spacechains'", url: "https://web.archive.org/web/20221218210259/http://medium.com/@RubenSomsen/21-million-bitcoins-to-rule-all-sidechains-the-perpetual-one-way-peg-96cb2f8ac302" }
  - { label: "Bitcoin Core source - src/script/script.h, IsUnspendable: a script that begins with OP_RETURN is 'guaranteed to fail at execution, regardless of the initial stack'", url: "https://github.com/bitcoin/bitcoin/blob/master/src/script/script.h" }
relatedTerms:
  - counterparty-risk
  - sidechain
  - peg
  - peg-out
  - bitcoin-bridge
  - burn-address
  - opreturn
liveWidget: ~
---

A one-way peg moves bitcoin to another blockchain by destroying it. The owner sends the coins to a place on Bitcoin from which they can never be spent, and the other chain, seeing that, creates the same number of its own coins. Nothing can come back. The name comes from the 2014 paper that proposed [sidechains](/glossary/sidechain), which used it for this older idea "to contrast with two-way peg", the mechanism the paper went on to describe.

## How it works

1. **Burn.** The owner sends bitcoin to an output nobody can spend. An [`OP_RETURN`](/glossary/opreturn) output is provably unspendable. The other common choice is a [burn address](/glossary/burn-address), one for which nobody is known to hold a key.
2. **Proof.** The burn sits in Bitcoin's public record, where anyone can check it. That record is the proof of burn.
3. **Mint.** The other chain's rules create new coins for whoever proves a burn.

Adam Back described the scheme on the bitcoin-development mailing list on October 14, 2013, as a way to try out changes to Bitcoin with real value at stake. His "betacoin" chain would have no mining reward. A coin would enter it only when a bitcoin had been marked as transferred: "It cant be reanimated, its dead." He called that "not really a destruction, but a move", one that kept to the 21 million coin limit. By March 2014 he was calling the idea "1-way pegging".

## Why the peg holds in one direction only

Back's post gives the reasoning. A betacoin could never cost more than one bitcoin, because a buyer could always burn a bitcoin and make one. The other way round had no such anchor, and Back left that price to the market. Someone who wants bitcoin again has to find a buyer for the new coins and take what the buyer will pay. If the other chain fails, its coins can fall to nothing while the bitcoin stays destroyed.

Back counted the missing return path as protection for Bitcoin: with nothing able to flow back, a bug on the new chain could not reach coins that had stayed behind.

## One-way and two-way pegs

The sidechains paper called the one-way version a partial solution, "since it allows only unidirectional transfers between chains". In a two-way peg the bitcoin is locked, and can be released when the sidechain's coins are handed back. The paper said this gives holders a way out if the other chain's software is abandoned.

That exit has a cost: something must decide when to release the locked coins. Bitcoin's script cannot check what happened on another chain, so somebody's keys have to sign each release. The paper's own stopgap was a federation (see [peg-in](/glossary/peg), [peg-out](/glossary/peg-out) and [Bitcoin bridge](/glossary/bitcoin-bridge)). A one-way peg locks nothing, so it has no key holders to trust, and it has no exit.

## Proof of burn in practice

The best-known burn is Counterparty's. Counterparty is a protocol built on Bitcoin: its transactions are Bitcoin transactions that carry extra data. Its documentation says that between January 2 and February 3, 2014, anyone could send bitcoin to `1CounterpartyXXXXXXXXXXXXXXXUWLpVr`, and that each bitcoin burned created between 1,000 and 1,500 of its XCP tokens, with the better rate for earlier burns. About 2,130 BTC were destroyed.

That was a one-time distribution of a new token. With a closing date and a sliding rate, nothing tied XCP to bitcoin afterwards. Ruben Somsen made the same point in April 2020, when he proposed a "perpetual one-way peg" for experimental chains: one token for each bitcoin burned, with no closing date. He has since named the design spacechains.

## Questions people ask

### What is a one-way peg?

It is a transfer of bitcoin to another chain by destruction. The bitcoin is sent where it can never be spent, the other chain creates its own coins in return, and no mechanism brings them back.

### What is the difference between a one-way and a two-way peg?

A one-way peg destroys the bitcoin, so the move is final. A two-way peg locks the bitcoin and can release it when the other chain's coins are handed back. The second kind needs someone to sign each release, and so someone to trust.

### What is proof of burn?

It is public evidence that coins were destroyed: a transaction anyone can see that sends them to an output nobody can spend. Another system can read that evidence and issue its own coins in return. The Bitcoin Wiki also uses the name for a proposed way of choosing who makes the next block, as an alternative to proof of work.

### Can you get bitcoin back from a one-way peg?

Not through the peg. The burned bitcoin is gone for good, and nothing on either chain will release it. The only route back is to sell the new coins to someone for bitcoin, at a market price that can be well below one for one.

[Sidechain](/glossary/sidechain) and [Bitcoin Bridge](/glossary/bitcoin-bridge) describe the two-way designs in use, and [Burn Address](/glossary/burn-address) covers where burned coins go.

---
title: "Burn Address"
slug: burn-address
draft: false
updated: "2026-12-20"
shortDefinition: "An address for which no private key is known, effectively removing any BTC sent there from circulation."
keyTakeaways:
  - "No key is known for it, which is not the same as no key existing"
  - "Coins sent there are treated as gone: nobody can sign for them"
  - "An OP_RETURN output is the provable way to destroy coins. A burn address is not"
sources:
  - { label: "Bitcoin Wiki - Vanitygen: the difficulty table puts a key search for 1BitcoinEaterAddressDontSend at about 3.3e33 years", url: "https://en.bitcoin.it/wiki/Vanitygen" }
  - { label: "Murch, Bitcoin Stack Exchange, November 15, 2016 - on the eater address: 'someone obviously made up the sentence and then adapted the last few places' so that it passes the checksum test", url: "https://bitcoin.stackexchange.com/a/49650" }
  - { label: "Ava Chow, Bitcoin Stack Exchange, July 2, 2017 - 'the burn addresses technically have a private key'; why provably unspendable outputs are the better way to destroy coins", url: "https://bitcoin.stackexchange.com/a/55131" }
  - { label: "David Grayson, Bitcoin Stack Exchange, February 1, 2015 - asked whether any address can be shown to have no private key: 'As far as I know, the answer to that is no.'", url: "https://bitcoin.stackexchange.com/a/35844" }
  - { label: "Pieter Wuille, Bitcoin Stack Exchange, September 20, 2021 - OP_RETURN makes an output 'noticably and provably unspendable' (the spelling is the answer's); a coin sent to an ordinary address whose key was thrown away is unspendable too, but that cannot be proven to anyone", url: "https://bitcoin.stackexchange.com/a/109748" }
  - { label: "Bitcoin Core 31.3 source - src/script/script.h, IsUnspendable: a script that begins with OP_RETURN is 'guaranteed to fail at execution' and is not kept among the unspent outputs", url: "https://github.com/bitcoin/bitcoin/blob/v31.3/src/script/script.h#L558-L566" }
  - { label: "Murch, Bitcoin Stack Exchange, June 14, 2021 - on the all-zero address: 'the private key can be presumed to be unknown', and what finding one would take", url: "https://bitcoin.stackexchange.com/a/107024" }
  - { label: "stacks-network/stacks-core on GitHub, version 0.17.0 - config.py: the all-zero hash and its address named as the burn address", url: "https://github.com/stacks-network/stacks-core/blob/v0.17.0/blockstack/lib/config.py#L583-L584" }
  - { label: "PhantomPhreak, BitcoinTalk, January 2, 2014 - the Counterparty developer introduces the address 1CounterpartyXXXXXXXXXXXXXXXUWLpVr for burning bitcoin", url: "https://bitcointalk.org/index.php?topic=395761.msg4275791#msg4275791" }
  - { label: "Kris Oosthoek, Kelvin Lubbertsen and Georgios Smaragdakis, Delft University of Technology - Bitcoin Battle: Burning Bitcoin for Geopolitical Fun and Profit (arXiv 2503.13052, March 17, 2025): the payments of February 2022 that destroyed over 7 bitcoin to carry messages in Russian", url: "https://arxiv.org/abs/2503.13052" }
  - { label: "Glassnode Studio - Probably Lost Supply: bitcoin not active since July 2010 (read December 20, 2026: 1.4354 million BTC)", url: "https://studio.glassnode.com/charts/supply.ProbablyLost?a=BTC" }
  - { label: "Fortune, November 25, 2017 - reporting Chainalysis's first estimate: 2.78 million bitcoin lost on a low estimate, 3.79 million on a high one (as the Internet Archive saved it on December 2, 2017)", url: "https://web.archive.org/web/20171202031318/http://fortune.com/2017/11/25/lost-bitcoins/" }
relatedTerms:
  - address
  - address-reuse
  - b32-address
  - coin-freeze
  - opreturn
  - private-key
  - vanity-address
  - volatility
liveWidget: ~
---

A burn address is a Bitcoin address for which no private key is known. Coins sent there are treated as gone, because nobody can produce the signature that would move them.

That is very strong evidence, and it is not proof. As Bitcoin Core developer Ava Chow has put it, "the burn addresses technically have a private key". Nobody knows one, and finding one would mean undoing a 160-bit hash by guessing.

Three things people call a burn address:

- **Typed addresses.** `1BitcoinEaterAddressDontSendf59kuE` was not found by a [vanity address](/glossary/vanity-address) search. By every sign the text was typed by hand, and only the last six characters were worked out so that the checksum passes. So the hash it encodes was never derived from any key. Nobody we could find has said they made it.
- **The all-zero address.** `1111111111111111111114oLvT2` is simply what a hash of twenty zero bytes looks like when written as an address. Nobody had to make it, and at least one project built on Bitcoin has used it on purpose as the place to destroy coins.
- **`OP_RETURN` outputs.** Strictly speaking these aren't addresses at all. They are outputs with a script that can never be satisfied, and Bitcoin Core doesn't keep them among its unspent outputs (UTXOs). Unlike the first two, they are provably unspendable. People use them to put data on the chain (timestamps, commitments, attestations).

Why anyone deliberately burns BTC:

- **Proof of burn.** In January 2014 the developers of Counterparty, a system built on top of Bitcoin, asked people to send bitcoin to `1CounterpartyXXXXXXXXXXXXXXXUWLpVr` and gave out their own tokens in return. Real money on the line, with no way back.
- **Making a statement.** In February 2022 somebody destroyed over 7 bitcoin to attach messages in Russian to hundreds of payments.

Bitcoin also drops out of use by accident: lost seed phrases, dead drives, keys nobody can recover. That is a different thing from burning, and much larger, and nobody can count it. A coin whose key is lost looks the same on Bitcoin's record as a coin whose owner is waiting. Published estimates run from about 1.4 million to 3.8 million BTC, and most of them rest on a rule about how long a coin must sit still before it is called lost.

Sending to a burn address is irreversible by design. There is no recovery process and no human you can appeal to. If you're doing it, do it carefully.

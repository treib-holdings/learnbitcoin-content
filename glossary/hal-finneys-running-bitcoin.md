---
title: "Hal Finney's Running Bitcoin"
searchTitle: "Running Bitcoin: Hal Finney's 2009 Tweet and What It Meant"
searchDescription: "Hal Finney tweeted 'Running bitcoin' on January 10, 2009, and received the first bitcoin payment a day later. Who he was, and what the record shows."
slug: hal-finneys-running-bitcoin
draft: false
updated: "2026-12-21"
shortDefinition: "Hal Finney's two-word tweet of January 10, 2009, posted when he started the first release of Bitcoin. A day later he received the first bitcoin payment."
keyTakeaways:
  - "'Running bitcoin' is the whole text of a tweet by the cryptographer Hal Finney, posted two days after Bitcoin's first release"
  - "By his own account he was the first person besides Satoshi to run the software"
  - "He received the first bitcoin payment from one person to another: 10 BTC in block 170, stamped 03:30 UTC on January 12, 2009"
  - "The chain names nobody: that the payment went from Satoshi to Finney is known from Finney's own words"
  - "In 2013 he wrote of Satoshi as another person, someone he had corresponded with by email"
sources:
  - { label: "Hal Finney (@halfin) - Running bitcoin (X, 7:33 pm Pacific on January 10, 2009, which was 03:33 UTC on January 11)", url: "https://x.com/halfin/status/1110302988" }
  - { label: "Satoshi Nakamoto - Bitcoin v0.1 released (Cryptography Mailing List, January 8, 2009)", url: "https://www.metzdowd.com/pipermail/cryptography/2009-January/014994.html" }
  - { label: "mempool.space - block 170 transaction, 10 BTC from Satoshi to Hal Finney (January 12, 2009)", url: "https://mempool.space/tx/f4184fc596403b9d638783cf57adfe4c75c605f6356fbc91338530e9831e9e16" }
  - { label: "Hal Finney - Bitcoin and me (Bitcoin Talk, March 19, 2013): emailed Satoshi about bugs over the next few days, mined several early blocks, ALS diagnosis in August 2009, moved his coins to an offline wallet for his heirs", url: "https://bitcointalk.org/index.php?topic=155054.0" }
  - { label: "mempool.space - genesis block 0, mined January 3, 2009", url: "https://mempool.space/block/000000000019d6689c085ae165831e934ff763ae46a2a6c172b3f1b60a8ce26f" }
  - { label: "Alcor CEO Max More, reposted by Eugen Leitl - Hal Finney cryopreserved (Cryptography Mailing List, August 29, 2014): declared dead on August 28, 2014", url: "https://www.metzdowd.com/pipermail/cryptography/2014-August/022644.html" }
  - { label: "Hal Finney - reply to 'Bitcoin v0.1 released' (Cryptography Mailing List, dated January 10, 2009 by the archive): 'Congratulations to Satoshi on this first alpha release. I am looking forward to trying it out.'", url: "https://www.metzdowd.com/pipermail/cryptography/2009-January/015004.html" }
  - { label: "Hal Finney - reply to 'Bitcoin P2P e-cash paper' (Cryptography Mailing List, November 7, 2008): 'Bitcoin seems to be a very promising idea', followed by questions about rules the paper did not spell out", url: "https://www.metzdowd.com/pipermail/cryptography/2008-November/014827.html" }
  - { label: "Hal Finney - RPOW - Reusable Proofs of Work (his announcement of August 15, 2004, forwarded to the Cryptography Mailing List): a server that takes hashcash and gives out signed tokens 'which I call Reusable Proof of Work (RPOW) tokens'", url: "https://www.metzdowd.com/pipermail/cryptography/2004-August/007362.html" }
  - { label: "Hal on Bitcoin Talk (January 16, 2011) - 'This was actually a test payment Satoshi sent to me during debugging'; 'I didn't know it was the first transaction until today'", url: "https://bitcointalk.org/index.php?topic=2818.msg38684#msg38684" }
  - { label: "ChainQuery - getblock: run it with the hash of block 170 to read the block's time, 1231731025, which is 03:30:25 UTC on January 12, 2009, and its two transactions", url: "https://chainquery.com/rpc/getblock" }
  - { label: "LearnBitcoin - The Life of a Bitcoin (rabbit hole): Finney's answers of January 2011 about the ten bitcoin, the 50 BTC of block 9 split into 10 and 40, and where the coins went", url: "https://www.learnbitcoin.com/rabbit-hole/life-of-a-bitcoin" }
relatedTerms:
  - bip-42
  - bitcoin-pizza-day
  - block-height
  - block-reward
  - block-subsidy
  - coinbase-transaction
  - genesis-block
  - halving-halvening
  - satoshi-nakamoto
  - whitepaper
  - pgp
  - hashcash
  - cpu-mining
liveWidget: ~
---

"Running bitcoin" is a two-word message that the cryptographer Hal Finney posted on Twitter on January 10, 2009, two days after [Satoshi Nakamoto](/glossary/satoshi-nakamoto) released the first version of the Bitcoin software. He meant it literally: the program was running on his computer. By his own account Finney was the first person besides Satoshi to run it, and a day after the tweet he received the first bitcoin payment sent from one person to another.

## The tweet and the week around it

Bitcoin had launched a week earlier, when Satoshi mined the [genesis block](/glossary/genesis-block). Satoshi announced Bitcoin v0.1 on the Cryptography Mailing List on January 8, 2009. The release was a Windows program. Once started it connected to other nodes by itself, and an option named Generate Coins set it mining.

Finney replied on the list: "Congratulations to Satoshi on this first alpha release. I am looking forward to trying it out." The archive dates that reply January 10, the day of the tweet. He downloaded the software, ran it, and tweeted those two words. It's the most quietly important tweet in Bitcoin's history.

"Running bitcoin" the tweet has become a cultural touchstone in Bitcoin. It captures, in the simplest possible language, what early Bitcoiners did: download the software and run a node. That ethos hasn't changed.

## Who Hal Finney was

Hal Finney was a legendary cryptographer. In his own telling he got his start on an early version of [PGP](/glossary/pgp), working with Phil Zimmermann, and ran the first cryptographically based anonymous remailer. He also authored RPOW, an earlier reusable-proof-of-work system. Announced in August 2004, it was a server that took [Hashcash](/glossary/hashcash) proofs and gave back signed tokens that could be passed from person to person.

He welcomed Bitcoin before there was software to run. "Bitcoin seems to be a very promising idea," he told the mailing list on November 7, 2008, a week after the [whitepaper](/glossary/whitepaper) was announced there, and then asked a long list of questions about rules the paper did not spell out.

## The first bitcoin payment

He was the second person ever known to run Bitcoin. On January 12, 2009, Satoshi sent him 10 BTC in block 170, the first known Bitcoin transaction from one person to another. [The Life of a Bitcoin](/rabbit-hole/life-of-a-bitcoin) follows those coins to today. In those first few days he also traded emails with Satoshi, mostly reporting bugs that Satoshi then fixed.

The tweet's January 10 is Pacific time; by UTC, the clock Bitcoin's record keeps, it was 03:33 on January 11. Block 170 is stamped 03:30:25 UTC on January 12, a few minutes short of a full day later.

The payment spent the 50 BTC reward of block 9. Ten went to a new key and 40 went back to the key they came from. The chain shows keys and amounts and names nobody: that the sender was Satoshi and the receiver Finney is known from Finney, who in 2011 called it "a test payment Satoshi sent to me during debugging". He had spent the ten two months earlier without knowing what they were.

## After 2009

In 2013 he wrote a Bitcoin Talk post, [Bitcoin and me](https://bitcointalk.org/index.php?topic=155054.0), looking back on those days; in it he says he was diagnosed with ALS in August 2009. He wrote that he had mined several blocks in the first days, then switched the program off because it made his computer run hot, and later moved his coins to an offline wallet, hoping they would be worth something to his heirs.

He died on August 28, 2014. His body was cryonically preserved by the Alcor Life Extension Foundation, a choice consistent with the broader transhumanist current that ran through the early cypherpunk community. Hal's [Bitcoin Talk profile](https://bitcointalk.org/index.php?action=profile;u=2436) was still online as of October 2026.

## Questions people ask

### What does "Running bitcoin" mean?

It is the whole text of a tweet by Hal Finney, dated January 10, 2009. He had just started the first release of the Bitcoin software, which joined the network by itself and could mine.

### Who was Hal Finney?

He was a cryptographer who worked on PGP from its early versions and built RPOW, a system of reusable proof-of-work tokens, in 2004. He welcomed the Bitcoin paper on the cryptography mailing list in November 2008 and ran the software within days of its release.

### When did Hal Finney receive the first Bitcoin transaction?

In block 170, which carries the time 03:30:25 UTC on January 12, 2009. In United States time zones that was still the evening of January 11. The transaction pays 10 BTC out of the 50 BTC reward of block 9, and you can read the block yourself with ChainQuery's [getblock](https://chainquery.com/rpc/getblock) or in any block explorer.

### Was Hal Finney Satoshi Nakamoto?

Finney's own account treats Satoshi as another person. In "Bitcoin and me" he describes an email conversation with Satoshi in January 2009 and says that at the time "I thought I was dealing with a young man of Japanese ancestry who was very smart and sincere." He notes that Satoshi's true identity has since become a mystery. This entry reports his words and takes no position of its own. See [Satoshi Nakamoto](/glossary/satoshi-nakamoto) for the only other person who can plausibly claim that level of early Bitcoin credibility.

[The Life of a Bitcoin](/rabbit-hole/life-of-a-bitcoin) starts with Finney's own answer about those ten bitcoin and follows them from block 170 to today.

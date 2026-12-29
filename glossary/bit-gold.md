---
title: "Bit Gold (2005)"
slug: bit-gold
linkText:
  - "Bit gold"
  - "Bitgold"
draft: false
published: "2026-12-29"
shortDefinition: "Nick Szabo's design for a digital money that nobody issues: strings of bits made scarce by the computing work they cost, time-stamped and entered in a public record of who owns them. He published it on his blog on December 29, 2005 and dates the idea to 1998. Satoshi Nakamoto later called Bitcoin an implementation of it and of Wei Dai's b-money."
keyTakeaways:
  - "Nick Szabo published the design on his blog, Unenumerated, on December 29, 2005. By his own account he came up with it in 1998, on a private mailing list, at the same time as Wei Dai was working out b-money"
  - "A computer does costly work to answer a public challenge. The answer is time-stamped and entered in a registry of owners kept by many servers, and it supplies the challenge for the next piece"
  - "Owning bit gold means being the latest owner in the registry's chain of title. It does not depend on being the only one who holds the bits"
  - "Szabo named the weak spot himself: a much faster machine could flood the market, so pieces from different times would be worth different amounts and dealers would have to bundle them into equal units"
  - "The whitepaper does not mention it. Hal Finney pointed to it a week after the whitepaper was announced, and in July 2010 Satoshi wrote that Bitcoin is an implementation of Wei Dai's b-money proposal and of Szabo's"
  - "His blog now shows the post under December 27, 2008. Its address, its first comments and the Internet Archive's copy of March 2006 all carry December 29, 2005"
sources:
  - { label: "Nick Szabo - Bit gold, Unenumerated, Thursday, December 29, 2005, as the Internet Archive saved it on March 29, 2006: the post under its first date, the blog's note about its author, and every quotation from the post here", url: "https://web.archive.org/web/20060329122942/http://unenumerated.blogspot.com/2005/12/bit-gold.html" }
  - { label: "Nick Szabo - Bit gold, the same post on his blog as it stands today (read December 24, 2026): it shows Saturday, December 27, 2008; the address keeps /2005/12/, and the blog's own comment feed dates the first three comments December 29 and 30, 2005", url: "https://unenumerated.blogspot.com/2005/12/bit-gold.html" }
  - { label: "Nick Szabo - Bitcoin, what took ye so long?, Unenumerated, May 28, 2011: the year 1998 and the private mailing list, 'were mostly not described in public until 2005', who went on to implement such a scheme, and the two things he says Nakamoto did differently", url: "https://unenumerated.blogspot.com/2011/05/bitcoin-what-took-ye-so-long.html" }
  - { label: "Nick Szabo - Intrapolynomial Cryptography, marked Copyright (c) 1999, as the Internet Archive saved it on December 17, 2001, its earliest copy: 'proposals like hashcash, MicroMint, bit gold'", url: "https://web.archive.org/web/20011217091748/http://szabo.best.vwh.net/intrapoly.html" }
  - { label: "Hal Finney - RPOW - Reusable Proofs of Work, the front page of rpow.net as the Internet Archive saved it on September 2, 2004: 'Nick Szabo has coined the term bit gold for information objects which are provably costly to create'", url: "https://web.archive.org/web/20040902080416/http://www.rpow.net/" }
  - { label: "Hal Finney - RPOW - Reusable Proofs of Work, his announcement of August 15, 2004, as forwarded to the Cryptography Mailing List the same day (the list's archive at metzdowd.com)", url: "https://www.metzdowd.com/pipermail/cryptography/2004-August/007362.html" }
  - { label: "Satoshi Nakamoto - Bitcoin P2P e-cash paper, Cryptography Mailing List, October 31, 2008 (the same archive): the message that announced the whitepaper", url: "https://www.metzdowd.com/pipermail/cryptography/2008-October/014810.html" }
  - { label: "Hal Finney - Bitcoin P2P e-cash paper, Cryptography Mailing List, November 7, 2008 (the same archive): his reply, with its footnote that links Szabo's post", url: "https://www.metzdowd.com/pipermail/cryptography/2008-November/014827.html" }
  - { label: "Satoshi Nakamoto - BitcoinTalk, in the thread 'They want to delete the Wikipedia article', a post dated July 20, 2010 and last edited July 22, 2010", url: "https://bitcointalk.org/index.php?topic=342.msg4508#msg4508" }
  - { label: "Satoshi Nakamoto - Bitcoin: A Peer-to-Peer Electronic Cash System (2008): section 3, Timestamp Server; section 4, Proof-of-Work, on difficulty; section 6, Incentive, on new coins and gold miners; and the eight references, which name neither Szabo nor bit gold", url: "https://www.learnbitcoin.com/bitcoin.pdf" }
relatedTerms:
  - b-money
  - hashcash
  - digital-time-stamping
  - proof-work-pow
  - difficulty
  - fungibility
  - mining
  - whitepaper
  - satoshi-nakamoto
liveWidget: ~
---

"A long time ago I hit upon the idea of bit gold." So begins a post that Nick Szabo put on his blog, Unenumerated, on Thursday, December 29, 2005. Szabo had a degree in computer science and was finishing one in law. The post describes a money that nobody issues, kept scarce the way gold is: by what it costs to make. Bitcoin's [whitepaper](/glossary/whitepaper) followed less than three years later. It does not mention bit gold, but its author later did.

**The problem.** "The problem, in a nutshell, is that our money currently depends on trust in a third party for its value." Szabo's evidence was the inflations of the twentieth century. Gold was different. Precious metals, he wrote, "have an unforgeable scarcity due to the costliness of their creation", and that once gave people money whose value was largely independent of any third party. But metal is costly to test and risky to ship, and "you can't pay online with metal". He wanted the same scarcity in something a network can carry: "unforgeably costly bits", made and passed on "with minimal dependence on trusted third parties".

**The proposal.** A computer takes a public string of bits, the challenge, and computes an answer to it with a function meant to take a known amount of computing. Szabo listed three names then in use for such a function. One was "proof of work function", and he called the answer the proof of work. Then:

- The answer is time-stamped, by "several different timestamp services so that no particular timestamp service need be substantially relied on".
- The challenge and the stamped answer go into "a distributed property title registry for bit gold": a record of who owns which piece, kept by many servers so that no single one has to be relied on.
- The newest piece of bit gold supplies the challenge for the next one, so each piece is tied to the one before.

Owning bit gold does not mean holding the bits. It means being the latest owner on record, at the end of a chain of signed transfers. In Szabo's words, Alice's control rests on "her lead position in the unforgeable chain of title".

**The flaw he named.** What a piece cost to make depends on the machine that made it. Someone with a far better machine could, Szabo wrote, "swamp the market with bit gold". His answer was the time-stamp: it shows when a piece was made, and from that a buyer can judge what making it cost at the time. So pieces from different periods would be worth different amounts. Bit gold "acts more like collector's items than like gold", he wrote. It would not be [fungible](/glossary/fungibility) by itself: dealers would have to bundle pieces "into larger units of approximately equal value".

**What Bitcoin kept, and what it changed.** Much of this is in Bitcoin: computers doing costly work, each result tied to the one before, time-stamping, and ownership as a place in a public record that no single party keeps. The whitepaper reaches for the same metal. New coins, it says, are "analogous to gold miners expending resources to add gold to circulation".

In 2011 Szabo named two things Bitcoin did differently.

- **Who keeps the record.** In his design, helping to keep the registry did not take the costly work. Bitcoin, he wrote, ["improved a significant security shortcoming that my design had"](https://unenumerated.blogspot.com/2011/05/bitcoin-what-took-ye-so-long.html) by "requiring a proof-of-work to be a node" in the network that keeps the record. That lessens the threat of one dishonest party controlling most of the nodes.
- **What a piece is worth.** His design left it to a market to price the pieces of each period against one another. Bitcoin changes how hard the puzzle is. "To compensate for increasing hardware speed", the whitepaper says, the [difficulty](/glossary/difficulty) follows the pace at which blocks are found. Szabo's verdict: "I can't decide whether this aspect of Bitcoin is more feature or more bug, but it does make it simpler."

**What was said of it.** The whitepaper cites [b-money](/glossary/b-money) and [Hashcash](/glossary/hashcash). It names neither Szabo nor bit gold. A week after it was announced, Hal Finney wrote on the same mailing list that Szabo had written "many years ago" about bit gold, "and this could be an implementation of that concept". In July 2010, in a forum thread about Wikipedia's article on Bitcoin, [Satoshi Nakamoto](/glossary/satoshi-nakamoto) put it this way: "Bitcoin is an implementation of Wei Dai's b-money proposal" and "Nick Szabo's Bitgold proposal".

**The fine print.**

- **1998, by his own account.** In 2011 Szabo wrote that he came up with the bit gold ideas in 1998, "at the same time and on the same private mailing list where Dai was coming up with b-money", and that they "were mostly not described in public until 2005". We have seen no record from 1998, so the timeline uses the day of the post.
- **The name was out before the design.** An essay of Szabo's marked 1999 speaks of "proposals like hashcash, MicroMint, bit gold" and describes none of them. The Internet Archive's earliest copy of it is from December 2001. In 2004 Finney's website for RPOW said that Szabo "has coined the term" bit gold.
- **His page now says 2008.** Szabo's blog shows the post under Saturday, December 27, 2008. Its address still reads /2005/12/, the blog's own feed dates its first three comments December 29 and 30, 2005, and the Internet Archive's copy of March 29, 2006 shows Thursday, December 29, 2005. Finney's message of 2008 and Satoshi's post of 2010 both link to that address.
- **Szabo did not build it.** The post says that Hal Finney "has implemented a variant of bit gold called RPOW (Reusable Proofs of Work)", which Finney had announced in August 2004. By Szabo's count in 2011, only Finney, with RPOW, and Nakamoto "were motivated enough to actually implement such a scheme".

**Read it:** [Bit gold](https://unenumerated.blogspot.com/2005/12/bit-gold.html) on Nick Szabo's blog, where it now carries the 2008 date, or [the same post as the Internet Archive saved it on March 29, 2006](https://web.archive.org/web/20060329122942/http://unenumerated.blogspot.com/2005/12/bit-gold.html).

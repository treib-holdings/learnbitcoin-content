---
title: "Hashcash (1997)"
slug: hashcash
linkText:
  - "Hashcash"
draft: false
published: "2026-12-10"
shortDefinition: "A postage stamp for email, paid for in computer time. Adam Back announced it on March 28, 1997, to make spam expensive. Bitcoin's whitepaper names it as the model for its proof-of-work."
keyTakeaways:
  - "Announced by Adam Back on the cypherpunks mailing list on March 28, 1997, with a first program to download. His 2002 paper, which the whitepaper cites as reference 6, gives the date as May 1997"
  - "The sender's computer has to find a string whose hash starts with a given pattern, some number of bits long. Finding one takes many tries, and checking one takes a hash or two"
  - "It was built as postage against spam and the abuse of free services. A stamp is made out to one recipient and cannot be passed on, so it was never money"
  - "The whitepaper's section 4 calls for 'a proof-of-work system similar to Adam Back's Hashcash'. A Bitcoin miner searches the same way, for a block whose hash begins with enough zero bits"
  - "Bitcoin changed what the work is for. It is no longer a stamp on a message: it decides which record of payments counts, and the amount required rises and falls with the computing power at work"
sources:
  - { label: "Adam Back - [ANNOUNCE] hash cash postage implementation, cypherpunks mailing list, dated Fri, 28 Mar 1997 16:52:26 GMT (the copy on hashcash.org): the scheme, the 17-bit example, double spending protection, the uses against spam, and every quotation from the announcement here", url: "http://www.hashcash.org/papers/announce.txt" }
  - { label: "Adam Back - Hashcash - A Denial of Service Counter-Measure, dated 1st August 2002 (PDF, ten pages): its abstract dates the first proposal to May 1997; the prior work by Dwork and Naor, why the cost-function is called a mint, and the fixed target suggested by Hal Finney and Thomas Boschloo (section 5)", url: "http://www.hashcash.org/papers/hashcash.pdf" }
  - { label: "Satoshi Nakamoto - Bitcoin: A Peer-to-Peer Electronic Cash System (2008), section 4, Proof-of-Work, and reference 6: 'a proof-of-work system similar to Adam Back's Hashcash', the scan for a hash that begins with a number of zero bits, the longest chain, and the difficulty that follows a moving average", url: "https://www.learnbitcoin.com/bitcoin.pdf" }
  - { label: "Cynthia Dwork and Moni Naor - Pricing via Processing or Combatting Junk Mail, in Advances in Cryptology - CRYPTO '92 (the conference was held in Santa Barbara, August 16-20, 1992; Springer, 1993, pages 139-147; the publisher's record)", url: "https://doi.org/10.1007/3-540-48071-4_10" }
  - { label: "High Court of England and Wales - Crypto Open Patent Alliance v Wright, [2024] EWHC 1198 (Ch), judgment of Mr Justice Mellor, May 20, 2024 (The National Archives, Find Case Law), paragraphs 661 to 668: the emails between Satoshi Nakamoto, Adam Back and Wei Dai of August 20 to 22, 2008, and Wei Dai's undated reply, as the court prints them", url: "https://caselaw.nationalarchives.gov.uk/ewhc/ch/2024/1198" }
relatedTerms:
  - proof-work-pow
  - hash
  - nonce
  - difficulty
  - mining
  - double-spend
  - b-money
  - whitepaper
  - satoshi-nakamoto
liveWidget: ~
---

"A partial hash collision based postage scheme" is the heading of a message that Adam Back sent to the cypherpunks mailing list on March 28, 1997. It came with a program, which he called hashcash. Eleven years later Satoshi Nakamoto's [whitepaper](/glossary/whitepaper) named it as the model for the work Bitcoin's miners do.

**The problem.** Sending an email costs the sender almost nothing, so sending a million costs almost nothing too. The same was true of other free services on the internet of 1997, such as the remailers that passed messages on with the sender's name removed. Anyone could flood them.

**The proposal.** Make the sender's computer do some work first. Hashcash asks it for a string whose [hash](/glossary/hash) starts with a given pattern, some number of bits long. There is no shortcut to finding one. The computer tries one value after another until one fits, and each extra bit doubles the number of tries it should expect to make. Checking takes a hash or two. In Back's words, such stamps "can be made arbitrarily expensive to compute (by choosing the desired number of bits of collision), and yet can be verified instantly".

His example was a 17-bit stamp. The program estimated 9 seconds on his machine and found one in 57,450 tries. For email he suggested 20 bits. At the speed his machine reported, one message would cost its sender a minute or two. A million would take what he reckoned as "100 MIP years", which is "more compute than they've got", and he wrote that this "would put spammers out of business overnight".

A stamp is worked out on the recipient's name and the day's date, so it cannot be used again for somebody else. The recipient keeps a list of the stamps already seen. The announcement calls that "Double spending protection".

**What Bitcoin took from it.** Section 4 of the whitepaper says: "we will need to use a proof-of-work system similar to Adam Back's Hashcash". A miner does what a Hashcash sender does. It changes a number in the block, the [nonce](/glossary/nonce), until the block's hash "begins with a number of zero bits".

The purpose is different. In Hashcash the work is postage on one message. In Bitcoin the work settles which record of payments is the real one: "the longest chain, which has the greatest proof-of-work effort invested in it". The amount of work is not fixed either. Bitcoin raises and lowers the [difficulty](/glossary/difficulty) to keep blocks arriving at a steady pace, and it uses the SHA-256 hash where the 1997 program used SHA-1. See [proof-of-work](/glossary/proof-work-pow).

**The fine print.**

- **It was not money.** A stamp is made by the sender, for one recipient, and is worth nothing to anyone else. The announcement sets it beside the digital cash of the day as a second way to pay postage: "Hashcash is free, all you've got to do is burn some cycles on your PC."
- **March or May 1997.** The announcement is dated March 28, 1997, and says Back had been talking about the scheme "on the crypto lists for the last few days". His 2002 paper says it was first proposed "in May 1997". The timeline uses the date on the announcement.
- **The whitepaper cites the later paper.** Its reference 6 is "Hashcash - A Denial of Service Counter-Measure", dated August 1, 2002, which gathers five years of uses and improvements.
- **The zero bits came later.** The 1997 program matched the leading bits of another hash. The 2002 paper credits Hal Finney and Thomas Boschloo with the simpler idea of a fixed target, and picks a string of zeros for it. That is the form Bitcoin uses.
- **Someone had been there before.** Back's paper says that when he published he "was not aware of the prior work by Dwork and Naor". At a cryptography conference in August 1992, Cynthia Dwork and Moni Naor had proposed making a sender's computer pay a price in processing to fight junk mail.
- **Satoshi checked the citation with Back.** On August 20, 2008, Satoshi wrote to him: "I'm getting ready to release a paper that references your Hashcash paper and I wanted to make sure I have the citation right." He said the paper "finds a new use for hash-based proof-of-work as a way to make e-cash work". In that draft Hashcash was reference 5. Back's reply pointed him to [b-money](/glossary/b-money), which went in as reference 1 and moved Hashcash to 6. The emails are printed in a 2024 judgment of the High Court in London.

**Read it:** [the announcement of March 28, 1997](http://www.hashcash.org/papers/announce.txt) (plain text) and [Hashcash - A Denial of Service Counter-Measure](http://www.hashcash.org/papers/hashcash.pdf) (PDF, ten pages), both on hashcash.org.

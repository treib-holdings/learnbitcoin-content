---
title: "b-money (1998)"
slug: b-money
linkText:
  - "b-money"
draft: false
published: "2026-12-10"
shortDefinition: "A design for money with no bank, which Wei Dai put before the cypherpunks mailing list on November 26, 1998: everyone keeps a copy of who owns what, and new money is made by computing work. Dai never turned it into a program. It is reference 1 in Bitcoin's whitepaper."
keyTakeaways:
  - "Wei Dai announced it on the cypherpunks mailing list on November 26, 1998, in one sentence of a message headed 'PipeNet 1.1 and b-money'; the text itself was on his web page"
  - "In its first protocol every participant keeps a database of how much money belongs to each pseudonym, and a payment is a signed message broadcast to all of them"
  - "New money goes to whoever broadcasts the solution to a computational problem that took real effort to solve"
  - "Dai called that first protocol impractical, because it needs a broadcast channel that reaches everyone at once. His second protocol hands the accounts to a set of servers"
  - "The whitepaper cites it once, as reference 1, where it says transactions must be publicly announced. Satoshi learned of b-money from Adam Back in August 2008, after the paper was drafted"
sources:
  - { label: "Wei Dai - b-money (the text on Wei Dai's own site, plain text): the two protocols, the creation and transfer of money, contracts, the appendix on money creation, and every quotation from the text here", url: "https://www.weidai.com/bmoney.txt" }
  - { label: "Wei Dai - PipeNet 1.1 and b-money, cypherpunks mailing list (the cypherpunks.venona.com archive, as saved by the Internet Archive on February 11, 2026): the message, with its own date line, Thu, 26 Nov 1998 15:33:49 -0800. It is the copy Dai himself pointed Satoshi to", url: "https://web.archive.org/web/20260211205927/http://cypherpunks.venona.com/date/1998/11/msg00941.html" }
  - { label: "The same message in the Cypherpunks Mailing List Archive at cryptoanarchy.wiki: message ID 19981126153349.A12001@eskimo.com, filed under November 27, 1998, with a relay's date line of 00:07:43 UTC", url: "https://mailing-list-archive.cryptoanarchy.wiki/archive/1998/11/0e3ccb59b898d6b3dc41250477bb70f593e29f5519439e1ad189bd7fa9234d45" }
  - { label: "Satoshi Nakamoto - Bitcoin: A Peer-to-Peer Electronic Cash System (2008), section 2, Transactions, and reference 1: 'transactions must be publicly announced [1], and we need a system for participants to agree on a single history of the order in which they were received'", url: "https://www.learnbitcoin.com/bitcoin.pdf" }
  - { label: "Wei Dai/Satoshi Nakamoto 2009 Bitcoin emails (gwern.net; three emails provided publicly by Wei Dai): Satoshi to Dai, August 22, 2008, 'Citation of your b-money page'; Dai's reply; Satoshi to Dai, January 10, 2009", url: "https://gwern.net/doc/bitcoin/2008-nakamoto" }
  - { label: "High Court of England and Wales - Crypto Open Patent Alliance v Wright, [2024] EWHC 1198 (Ch), judgment of Mr Justice Mellor, May 20, 2024 (The National Archives, Find Case Law), paragraphs 661 to 668: the emails between Satoshi Nakamoto, Adam Back and Wei Dai of August 20 to 22, 2008, and Wei Dai's undated reply, as the court prints them", url: "https://caselaw.nationalarchives.gov.uk/ewhc/ch/2024/1198" }
  - { label: "Wei Dai - comment on LessWrong, February 25, 2011: his understanding that Satoshi had not read his article before reinventing the idea, learned about it afterward and credited him in the paper", url: "https://www.lesswrong.com/posts/ijr8rsyvJci2edxot/making-money-with-bitcoin?commentId=hbEu9ue9eymNzaF2J" }
  - { label: "Wei Dai - comment on LessWrong, March 15, 2014: 'I didn't take any steps to code up b-money', and why", url: "https://www.lesswrong.com/posts/YdfpDyRpNyypivgdu/aalwa-ask-any-lesswronger-anything?commentId=XKwphuwm366RegQ3d" }
  - { label: "Wei Dai - b-money as the Internet Archive saved it on February 19, 1999, from his earlier page: the text without its appendix, which is in the copy saved on May 2, 1999", url: "https://web.archive.org/web/19990219124653/http://www.eskimo.com:80/%7Eweidai/bmoney.txt" }
relatedTerms:
  - hashcash
  - bit-gold
  - blind-signatures
  - crypto-anarchist-manifesto
  - double-spend
  - proof-work-pow
  - public-key
  - node
  - whitepaper
  - satoshi-nakamoto
liveWidget: ~
---

["Also available there is a description of b-money, a new protocol for monetary exchange and contract enforcement for pseudonyms."](https://web.archive.org/web/20260211205927/http://cypherpunks.venona.com/date/1998/11/msg00941.html) With that one sentence, in a message mostly about another project of his, Wei Dai told the cypherpunks mailing list on November 26, 1998 about a short text he had put on his web page. Ten years later it became the first reference in Satoshi Nakamoto's [whitepaper](/glossary/whitepaper).

**The problem.** Dai was thinking about people who deal with each other only under pseudonyms, known by a [public key](/glossary/public-key) and nothing else. To work together they need two things: money, and "a way to enforce contracts". Both had always come from governments and the institutions they back, which serve people they can name. He set out to describe how they could be "provided to and by untraceable entities".

**The proposal.** The text gives two protocols. In the first there is no bank at all: "every participant maintains a (seperate) database of how much money belongs to each pseudonym". To pay, Alice broadcasts a signed message that says how much she gives and to whom. Everyone who hears it takes the amount from her account and adds it to the other one, unless she does not have it, "in which case the message is ignored".

New money comes from work. "Anyone can create money by broadcasting the solution to a previously unsolved computational problem", so long as everyone can tell how much computing the solution took and the answer is good for nothing else.

Dai called this first protocol "impractical", because it leans on a broadcast channel that reaches everybody at the same moment and cannot be jammed. In his second protocol only some of the participants, the servers, keep the accounts. Each server puts up a deposit that it loses if it is caught cheating, and each must publish its books so that anyone can check them.

**What Bitcoin shares with it, and what it adds.** The whitepaper cites b-money once, in section 2: "transactions must be publicly announced [1]". That much is the same. In Bitcoin a payment is a signed message sent to the whole network, every [node](/glossary/node) keeps the record, and new coins go to those who do computing work.

The same sentence goes on to name the second thing needed: "we need a system for participants to agree on a single history of the order in which they were received". Dai's first protocol leans on the channel for that: if everyone hears every message at the same moment, everyone's books agree. Without such a channel, two people can hear two payments in a different order and end up with different books. Bitcoin settles the order with the chain of [proof-of-work](/glossary/proof-work-pow), which gives every node the same order without a perfect channel and without trusted servers.

**The fine print.**

- **It was a description, not a program.** The 1998 text ends with a hope, that it is "a step toward making crypto-anarchy a practical as well as theoretical possibility". Dai wrote in 2014: "I didn't take any steps to code up b-money. Part of it was because b-money wasn't a complete practical design yet".
- **Dai saw the weak spot in making money.** In b-money the number of new units depends on what the computing cost, measured against a basket of goods. An appendix that Dai added a few months later begins: "One of the more problematic parts in the b-money protocol is money creation." Nobody can be sure what computing costs, because the machines improve fast and not always in public. Bitcoin does not try to measure it. It issues coins on a fixed schedule and adjusts how hard the work is.
- **November 26 or 27.** The message's own date line reads Thursday, November 26, 1998, 15:33:49, eight hours behind UTC. One archive files it under the 27th, from a later date line on its copy, 34 minutes after the sender's.
- **Satoshi found it late.** In August 2008 Satoshi sent Adam Back a draft of the whitepaper and asked him to check the [Hashcash](/glossary/hashcash) citation. Back mentioned b-money. Satoshi answered: "I wasn't aware of the b-money page, but my ideas start from exactly that point." The next day, August 22, he wrote to Dai to ask what year to give in the citation. His own guess was 2006. Dai replied that it "was announced on the cypherpunks mailing list in 1998".
- **What the two said afterward.** On January 10, 2009, Satoshi wrote to Dai that he had released Bitcoin: "I think it achieves nearly all the goals you set out to solve in your b-money paper." Dai wrote in 2011 that, as he understood it, Satoshi "didn't even read my article before reinventing the idea himself. He learned about it afterward and credited me in his paper."
- **Contracts are a large part of it.** Three of the first protocol's five steps are about agreements between pseudonyms: deposits against default, an arbitrator named in advance, and what everyone does if the parties cannot agree.

**Read it:** [b-money](https://www.weidai.com/bmoney.txt) (plain text, on Wei Dai's own site).
